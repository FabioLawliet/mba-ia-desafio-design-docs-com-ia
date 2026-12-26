# FDD: Sistema de Webhooks de Notificação de Pedidos

Especificação de implementação. O porquê das escolhas está nos [ADRs](adrs/README.md), a proposta geral no [RFC](RFC.md) e os requisitos de produto no [PRD](PRD.md).

**Como ler:** itens marcados com **[DER-nn]** não foram ditos na reunião. São detalhes que o código ou uma decisão tomada nos obriga a definir, e estão reunidos em [Detalhamentos derivados](#detalhamentos-derivados) para revisão.

## Contexto e motivação técnica

`OrderService.changeStatus` (`src/modules/orders/order.service.ts`) executa, em uma transação: leitura do pedido, validação da transição, movimento de estoque, atualização do status e gravação do histórico. Nada avisa sistemas externos, e os clientes compensam com polling em `GET /orders`.

Fazer a chamada HTTP dentro dessa transação prenderia locks no banco à velocidade do cliente. Por isso o evento é gravado na transação e enviado por outro processo.

## Objetivos técnicos

| ID | Objetivo |
| --- | --- |
| FDD-OBJ-01 | Nenhuma mudança de status commitada sem o evento correspondente, quando houver webhook interessado |
| FDD-OBJ-02 | Primeira tentativa de envio em menos de 10 s após a mudança de status, em operação normal (worker no ar e sem fila acumulada) |
| FDD-OBJ-03 | Nenhuma chamada HTTP externa dentro da transação de pedidos |
| FDD-OBJ-04 | Nenhum evento perdido por queda do worker ou do endpoint do cliente |
| FDD-OBJ-05 | Nenhuma dependência nova em `package.json`, como aplicação do reuso máximo ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) |

## Escopo e exclusões

**Incluso:** módulo `src/modules/webhooks`, worker, quatro tabelas, sete endpoints, assinatura, reenvio, DLQ e replay.

**Excluído:**
- Aviso por e-mail quando um webhook falha (próxima fase).
- Rate limiting de envio (observar e decidir depois).
- Painel visual (projeto separado do time de frontend).
- Arquivamento de linhas entregues na outbox.
- Vários workers em paralelo e ordenação global.
- Recebimento de webhooks de clientes.
- Evento de criação de pedido: só `changeStatus` publica. Como nenhuma transição leva a `PENDING` (`src/modules/orders/order.status.ts`), assinar esse status não gera eventos.

## Modelo de dados

A ser adicionado em `prisma/schema.prisma`, com as convenções atuais (UUID em `Char(36)`, `@@map` em snake_case).

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  statuses                Json      // OrderStatus[]
  secret                  String    @db.VarChar(255)
  previousSecret          String?   @db.VarChar(255)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)

  @@index([customerId])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36) // X-Event-Id
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  @@unique([eventId, webhookId])
  @@index([status, createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  success        Boolean
  payload        String   @db.MediumText
  responseStatus Int?
  responseBody   String?  @db.Text
  errorCode      String?  @db.VarChar(64)
  durationMs     Int
  attemptedAt    DateTime // início do envio, preenchido pelo worker

  @@index([webhookId, attemptedAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  outboxId     String    @db.Char(36)
  webhookId    String    @db.Char(36)
  eventId      String    @db.Char(36)
  payload      String    @db.MediumText
  reason       String    @db.VarChar(500)
  createdAt    DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  @@index([webhookId])
  @@index([createdAt])
  @@map("webhook_dead_letter")
}
```

O model `Customer` ganha o campo inverso `webhooks Webhook[]`. Pontos que merecem atenção:

- **Uma linha de outbox por endpoint [DER-01].** Um cliente pode ter vários webhooks, e cada um tem seu próprio ciclo de tentativas. As linhas de uma mesma mudança compartilham o `eventId`.
- **Sem chave estrangeira para `orders` ou `webhooks` [DER-02].** `OrderService.delete` apaga pedidos `CANCELLED`. Uma FK restritiva quebraria essa operação, e uma em cascata apagaria eventos ainda não enviados. O payload é um snapshot e não precisa do pedido.
- **Payload em `MediumText`, não em `Json` nem `Text` [DER-03].** O tipo JSON do MySQL reordena chaves, e queremos os mesmos bytes em todo reenvio. `Text` comporta 65.535 bytes, um a menos que o limite de 64 KB: um payload grande falharia na inserção e reverteria a mudança de status.
- **Índice da outbox.** `[status, createdAt]` segue a reunião. Linhas à espera de reenvio também são `PENDING` e serão lidas e descartadas a cada busca. Vale medir com `EXPLAIN` se o volume crescer.

## Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

Arquivo novo: `src/modules/webhooks/webhook.publisher.ts`.

```ts
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const webhooks = await tx.webhook.findMany({
    where: { customerId: order.customerId, active: true },
    select: { id: true, statuses: true },
  });
  const interested = webhooks.filter((w) => (w.statuses as OrderStatus[]).includes(toStatus));
  if (interested.length === 0) return;

  const eventId = uuidv4();
  const payload = JSON.stringify(buildPayload(eventId, order, fromStatus, toStatus));
  await tx.webhookOutbox.createMany({
    data: interested.map((w) => ({ eventId, webhookId: w.id, orderId: order.id, payload })),
  });
}
```

1. `changeStatus` valida a transição, movimenta estoque, atualiza o pedido e grava o histórico, como hoje.
2. Chama `await publishWebhookEvent(tx, order, from, to)`.
3. A função busca webhooks ativos do cliente e filtra pelo status de destino. Sem interessados, não insere nada.
4. Gera o `eventId`, renderiza o payload e insere uma linha `PENDING` por webhook.
5. Qualquer erro se propaga e o Prisma reverte tudo, inclusive o status.

A função não faz I/O externo nem captura exceções.

### FDD-FLUXO-02: Processamento pelo worker

Arquivos novos: `src/worker.ts` (ciclo de vida) e `src/modules/webhooks/webhook.processor.ts` (lógica).

1. **Recuperação.** No início de cada ciclo, inclusive o primeiro, toda linha em `PROCESSING` é um envio interrompido: o worker caiu ou não conseguiu gravar o resultado. Ela é tratada como tentativa falha e segue o FLUXO-03 **[DER-04]**. Isso só é seguro com uma única instância e envio sequencial: o deploy deve parar o worker antigo antes de subir o novo.
2. **Busca.** A cada 2 s, seleciona linhas `PENDING` com `nextAttemptAt <= agora`, por `createdAt` crescente, em batch pequeno **[DER-05]**.
3. **Reserva.** Marca a linha como `PROCESSING` e incrementa `attempts`, no mesmo update. Contar antes do envio impede que um evento que derruba o worker, ou cujo resultado nunca é gravado, seja reenviado sem limite.
4. **Verificações.** Carrega o webhook. Se foi removido ou está inativo, se falta a secret ou se o payload passa de 64 KB (`Buffer.byteLength(payload, 'utf8') > 65536`), a linha vai direto para a DLQ. São condições que o reenvio automático não resolve: exigem uma ação, como reativar o webhook e fazer o replay **[DER-06]**.
5. **Envio.** Guarda o horário de início em `attemptedAt`, calcula a assinatura e faz `POST` com timeout de 10 s. Do corpo da resposta lê só o começo, até o limite definido em **[DER-07]**, e cancela o resto.
6. **Registro.** Em uma transação, grava a tentativa em `webhook_deliveries` e atualiza a outbox: `DELIVERED` se o status for 2xx, ou o fluxo de reenvio. O status decide o resultado: falha ou demora ao ler o corpo de uma resposta 2xx não a transforma em erro.
7. **Encerramento.** Em `SIGINT` ou `SIGTERM`, aguarda o envio em curso, encerra o ciclo e só então desconecta o Prisma e sai. Os sinais são os de `src/server.ts`, mas aquele encerramento não espera o trabalho em curso e não deve ser copiado.

O processamento é sequencial. Um ciclo só começa depois que o anterior termina.

```mermaid
stateDiagram-v2
  [*] --> PENDING: inserção em changeStatus
  PENDING --> PROCESSING: worker reserva
  PROCESSING --> DELIVERED: resposta 2xx
  PROCESSING --> PENDING: falha ou interrupção, com reenvios restantes
  PROCESSING --> FAILED: reenvios esgotados ou falha definitiva
  FAILED --> PENDING: replay por ADMIN
  DELIVERED --> [*]
```

### FDD-FLUXO-03: Retry

```ts
export const RETRY_DELAYS_MS = [
  60_000, // 1 min
  5 * 60_000, // 5 min
  30 * 60_000, // 30 min
  2 * 3_600_000, // 2 h
  12 * 3_600_000, // 12 h
] as const;
```

São cinco reenvios após o envio inicial, ou seja, até seis chamadas. É a nossa leitura das "5 tentativas" da reunião, a confirmar **[DER-16]**.

1. `attempts` já conta o envio que falhou, pois é incrementado na reserva.
2. Se `attempts <= 5`, a linha volta a `PENDING` com `nextAttemptAt = agora + RETRY_DELAYS_MS[attempts - 1]`. O projeto usa `noUncheckedIndexedAccess`, então o código deve tratar o índice ausente.
3. Se `attempts === 6`, os cinco reenvios se esgotaram e o evento segue para a DLQ.

O reenvio usa o mesmo payload e o mesmo `X-Event-Id`. `X-Timestamp` e `X-Signature` são recalculados.

### FDD-FLUXO-04: DLQ e replay

**Entrada.** Em uma transação, insere em `webhook_dead_letter` (payload, motivo e timestamp) e marca a linha da outbox como `FAILED` **[DER-08]**. O log `webhook_dead_lettered` traz o `deadLetterId`, necessário para o replay.

**Replay**, em uma transação:
1. Busca o item. Ausente: `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Se o webhook foi removido: `404 WEBHOOK_NOT_FOUND`. Se está inativo: `409 WEBHOOK_INACTIVE`.
3. Preenche `replayedAt` e `replayedById` com `updateMany`, filtrando por `id` e `replayedAt: null`. Se nenhuma linha mudou, outro replay chegou antes: `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` **[DER-09]**. Ler e testar antes de gravar permitiria dois replays simultâneos.
4. Devolve a linha da outbox a `PENDING`, com `attempts = 0` e `nextAttemptAt = agora`. O `eventId` não muda.
5. Registra em log quem executou.

Se o evento falhar de novo, um novo item de DLQ é criado.

## Contratos públicos

Base: `/api/v1`. Todos os endpoints exigem `Authorization: Bearer <JWT>`. Os corpos da API usam camelCase, como o restante do projeto. O payload enviado ao cliente usa snake_case, como definido na reunião.

Erros seguem o formato de `src/middlewares/error.middleware.ts`:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

Comuns a todos: `400 VALIDATION_ERROR` e `401 UNAUTHORIZED`.

| ID | Método e rota | Role | Sucesso |
| --- | --- | --- | --- |
| FDD-CONTRATO-01 | `POST /webhooks` | Qualquer | 201 |
| FDD-CONTRATO-02 | `GET /webhooks?customerId=` | Qualquer | 200 |
| FDD-CONTRATO-03 | `PATCH /webhooks/:id` | Qualquer | 200 |
| FDD-CONTRATO-04 | `DELETE /webhooks/:id` | Qualquer | 204 |
| FDD-CONTRATO-05 | `POST /webhooks/:id/rotate-secret` | Qualquer | 200 |
| FDD-CONTRATO-06 | `GET /webhooks/:id/deliveries` | Qualquer | 200 |
| FDD-CONTRATO-07 | `POST /admin/webhooks/dead-letter/:id/replay` | `ADMIN` | 202 |
| FDD-CONTRATO-08 | Requisição enviada ao cliente | n/a | 2xx |

### FDD-CONTRATO-01: Cadastrar webhook

`POST /api/v1/webhooks`

```json
{
  "customerId": "7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

`201 Created`

```json
{
  "id": "c1b7a7c2-52c7-4d0e-8f53-3f1f0a3f9e20",
  "customerId": "7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada, exibida apenas aqui e na rotação>",
  "createdAt": "2026-10-05T12:00:00.000Z",
  "updatedAt": "2026-10-05T12:00:00.000Z"
}
```

- `customerId` vem no corpo, porque o JWT identifica o usuário do sistema, não o cliente.
- `statuses` é uma lista não vazia de `OrderStatus`.
- A secret é gerada por nós e nunca aceita como entrada **[DER-10]**.

Erros: `400 WEBHOOK_INVALID_URL` (ver a [regra de URL](#integração-com-o-sistema-existente)), `404 NOT_FOUND` (cliente inexistente).

### FDD-CONTRATO-02: Listar webhooks de um cliente

`GET /api/v1/webhooks?customerId=7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11&page=1&pageSize=20`

Sem corpo de requisição. `customerId` é obrigatório. `200 OK`, no formato `PaginatedResponse`:

```json
{
  "data": [
    {
      "id": "c1b7a7c2-52c7-4d0e-8f53-3f1f0a3f9e20",
      "customerId": "7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-10-05T12:00:00.000Z",
      "updatedAt": "2026-10-05T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

A secret nunca aparece na listagem.

### FDD-CONTRATO-03: Editar webhook

`PATCH /api/v1/webhooks/:id`, com qualquer combinação de `url`, `statuses` e `active`:

```json
{ "statuses": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

`200 OK`

```json
{
  "id": "c1b7a7c2-52c7-4d0e-8f53-3f1f0a3f9e20",
  "customerId": "7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-10-05T12:00:00.000Z",
  "updatedAt": "2026-10-05T13:30:00.000Z"
}
```

Mudar `statuses` vale para eventos futuros. Mudar `url` vale também para os pendentes, pois o worker lê a URL no envio.

**Efeito de `active: false`:** novos eventos deixam de ser gravados, e os pendentes que vencerem nesse período vão para a DLQ. Para enviá-los, é preciso reativar o webhook e fazer o replay de cada um.

Erros: `400 WEBHOOK_INVALID_URL`, `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-04: Remover webhook

`DELETE /api/v1/webhooks/:id`. Sem corpo na requisição nem na resposta. `204 No Content`.

Eventos pendentes desse webhook vão para a DLQ com motivo `WEBHOOK_NOT_FOUND`, como evidência: não podem mais ser reprocessados. O histórico de entregas permanece no banco, mas deixa de ser acessível pela API. Erro: `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-05: Rotacionar secret

`POST /api/v1/webhooks/:id/rotate-secret`, sem corpo **[DER-11]**. `200 OK`

```json
{
  "id": "c1b7a7c2-52c7-4d0e-8f53-3f1f0a3f9e20",
  "secret": "<nova secret>",
  "previousSecretExpiresAt": "2026-10-06T14:00:00.000Z"
}
```

A secret anterior vale por mais 24 horas. Uma segunda rotação nesse intervalo descarta a mais antiga antes de completar 24 h, pois o modelo guarda no máximo duas. A reunião não previu esse caso, e a decisão cabe à Sofia **[DER-17]**. Erro: `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-06: Histórico de entregas

`GET /api/v1/webhooks/:id/deliveries`. Sem corpo de requisição. Retorna as tentativas mais recentes primeiro, com `page` e `pageSize` (padrão e máximo de 100). `200 OK`

```json
{
  "data": [
    {
      "id": "5f0c5b1e-6a53-4a62-9f43-0b7a2a0f3c55",
      "eventId": "0d9f3b7a-8e2e-4c39-a1cf-6b9b1f2f7d10",
      "attempt": 1,
      "success": false,
      "payload": { "event_id": "0d9f3b7a-8e2e-4c39-a1cf-6b9b1f2f7d10", "event_type": "order.status_changed" },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_DELIVERY_FAILED",
      "durationMs": 142,
      "attemptedAt": "2026-10-05T14:00:01.358Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

O `payload` do exemplo foi abreviado. A API devolve o conteúdo completo enviado. Erro: `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-07: Replay da DLQ

`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, sem corpo. `202 Accepted`, porque o envio ocorre depois:

```json
{
  "deadLetterId": "e2a4c1de-7f0b-4b1e-9f57-2c9a4d1b8e33",
  "eventId": "0d9f3b7a-8e2e-4c39-a1cf-6b9b1f2f7d10",
  "status": "PENDING",
  "replayedAt": "2026-10-06T09:00:00.000Z"
}
```

Erros: `403 FORBIDDEN`, `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `404 WEBHOOK_NOT_FOUND`, `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, `409 WEBHOOK_INACTIVE`.

### FDD-CONTRATO-08: Requisição enviada ao cliente

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracao.cliente.example
Content-Type: application/json
X-Event-Id: 0d9f3b7a-8e2e-4c39-a1cf-6b9b1f2f7d10
X-Webhook-Id: c1b7a7c2-52c7-4d0e-8f53-3f1f0a3f9e20
X-Timestamp: 2026-10-05T14:00:01.358Z
X-Signature: sha256=<hmac em hexadecimal>
```

```json
{
  "event_id": "0d9f3b7a-8e2e-4c39-a1cf-6b9b1f2f7d10",
  "event_type": "order.status_changed",
  "timestamp": "2026-10-05T14:00:00.000Z",
  "order_id": "a3f1c9d4-1b7e-4f5a-8c21-9d0e6b7f4a02",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "7b0e8d0e-3c0f-4a53-9b0c-0d5a3f1f7a11",
  "total_cents": 25990
}
```

- `timestamp`, no corpo, é o momento da mudança de status e não varia. `X-Timestamp` é o momento do envio e muda a cada tentativa.
- Os itens do pedido não são enviados. O cliente pode consultar `GET /api/v1/orders/:id`.
- Qualquer resposta 2xx em até 10 s confirma o recebimento. O corpo da resposta não é interpretado.

#### Assinatura

`X-Signature` é o HMAC-SHA256 dos bytes exatos do corpo, com a secret do endpoint. Nas 24 horas após uma rotação, o header traz as duas assinaturas, a da secret nova primeiro **[DER-12]**:

```
X-Signature: sha256=<hmac com a nova>,sha256=<hmac com a anterior>
```

O cliente aceita a requisição se qualquer uma conferir. A comparação deve ser em tempo constante e usar o corpo bruto, antes do parse.

## Matriz de erros previstos

**Respostas HTTP da API**

| ID | Código | Status | Quando |
| --- | --- | --- | --- |
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL malformada, sem https, com credenciais ou longa demais |
| FDD-ERRO-03 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Item da DLQ inexistente |
| FDD-ERRO-04 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Item já reprocessado |
| FDD-ERRO-05 | `WEBHOOK_INACTIVE` | 409 | Replay para webhook inativo |

**Falhas do worker**, gravadas em `errorCode` e no motivo da DLQ

| ID | Código | Quando | Reenvia? |
| --- | --- | --- | --- |
| FDD-ERRO-06 | `WEBHOOK_TIMEOUT` | Sem resposta em 10 s | Sim |
| FDD-ERRO-07 | `WEBHOOK_DELIVERY_FAILED` | Resposta fora de 2xx | Sim |
| FDD-ERRO-08 | `WEBHOOK_NETWORK_ERROR` | Falha de DNS, conexão ou TLS | Sim |
| FDD-ERRO-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` | Payload acima de 64 KB | Não, vai para a DLQ |
| FDD-ERRO-10 | `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret. É só uma guarda: a coluna é obrigatória e a secret é sempre gerada. Nunca se envia sem assinatura | Não, vai para a DLQ |
| FDD-ERRO-11 | `WEBHOOK_ATTEMPT_INTERRUPTED` | Envio interrompido, encontrado na recuperação | Sim |

`WEBHOOK_NOT_FOUND` e `WEBHOOK_INACTIVE` também aparecem como motivo de DLQ. `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados na reunião, só pelo nome no caso do último, cujo uso definimos aqui. Os demais seguem o mesmo prefixo **[DER-13]**.

## Estratégias de resiliência

| ID | Estratégia | Definição |
| --- | --- | --- |
| FDD-RES-01 | Timeout | 10 s por chamada, com `AbortSignal.timeout(10_000)` |
| FDD-RES-02 | Retry e backoff | 5 reenvios: 1 min, 5 min, 30 min, 2 h, 12 h |
| FDD-RES-03 | Fallback | DLQ e replay manual. Não há canal alternativo nesta fase |
| FDD-RES-04 | Recuperação de interrupção | A cada ciclo, linhas em `PROCESSING` contam como tentativa falha. Pode duplicar um envio, o que at-least-once permite |
| FDD-RES-05 | Isolamento da API | O worker é outro processo, e sua queda não afeta pedidos |
| FDD-RES-06 | Limite de payload | 64 KB, verificado antes do envio e não na transação, para não bloquear a mudança de status |
| FDD-RES-07 | Erro no ciclo | Falha inesperada em um evento é registrada e não encerra o loop. A linha é retomada no ciclo seguinte **[DER-04]** |

Redirecionamentos não são seguidos (`redirect: 'manual'`) e contam como falha, pois poderiam levar a uma URL sem https **[DER-14]**.

## Observabilidade

A reunião só definiu o log de quem faz o replay. O restante desta seção é proposta nossa **[DER-18]**. Seguindo o reuso máximo, usamos só o Pino, que o projeto já tem: métricas saem de logs estruturados e consultas às tabelas, e o tracing é por correlação de ids. Uma stack dedicada seria outra decisão.

### Logs

Eventos em snake_case, como `server_started` e `http_request`. O worker usa `logger.child({ component: 'webhook-worker' })`.

| ID | Evento | Nível | Campos |
| --- | --- | --- | --- |
| FDD-OBS-01 | `webhook_delivery_succeeded` | info | eventId, webhookId, orderId, attempt, responseStatus, durationMs |
| FDD-OBS-02 | `webhook_delivery_failed` | warn | os mesmos, mais errorCode e nextAttemptAt |
| FDD-OBS-03 | `webhook_dead_lettered` | error | deadLetterId, eventId, webhookId, reason |
| FDD-OBS-04 | `webhook_dead_letter_replayed` | info | deadLetterId, eventId, userId, requestId |
| FDD-OBS-05 | `webhook_worker_cycle` | debug, ou info se houver eventos | fetched, durationMs, oldestPendingAgeMs |

Secrets e assinaturas nunca são registradas. O objeto `Webhook` completo nunca deve ser passado ao logger: a ocultação do Pino é uma segunda barreira e só cobre os níveis configurados.

### Métricas

| ID | Métrica | Origem |
| --- | --- | --- |
| FDD-OBS-06 | Atraso entre evento e primeira tentativa (meta: abaixo de 10 s) | Menor `webhook_deliveries.attemptedAt` de cada evento e webhook, menos `webhook_outbox.createdAt` (o menor, porque o replay reinicia `attempt`) |
| FDD-OBS-07 | Taxa de sucesso por webhook | `webhook_deliveries.success` |
| FDD-OBS-08 | Pendentes prontos para envio e idade do mais antigo | `webhook_outbox` |
| FDD-OBS-09 | Itens na DLQ sem replay | `webhook_dead_letter` com `replayedAt` nulo, exceto motivo `WEBHOOK_NOT_FOUND`, que não admite replay |
| FDD-OBS-10 | Envios por minuto por webhook, base para decidir sobre rate limiting | `webhook_deliveries` |

### Tracing

**FDD-OBS-11.** O `eventId` liga outbox, tentativas, DLQ, logs e o `X-Event-Id` recebido pelo cliente. O `orderId` liga o evento a `order_status_history`. Na API, o `requestId` de `src/middlewares/request-logger.middleware.ts` identifica quem disparou um replay.

## Dependências e compatibilidade

- **Runtime:** Node >= 20, já exigido em `package.json`, oferece `fetch`, `AbortSignal.timeout` e `crypto`. `uuid`, `zod`, `pino` e `@prisma/client` já são dependências.
- **Banco:** MySQL 8.0. A migration só cria tabelas, e o banco pode ser migrado antes do deploy do código.
- **API:** só rotas novas. Os contratos de `/orders` não mudam.
- **Ordem de deploy:** migration, API, worker. Eventos gravados antes de o worker subir ficam pendentes e são enviados depois.
- **Prazo e pessoas:** revisão de segurança da Sofia, com pelo menos dois dias úteis, antes do deploy.

## Integração com o sistema existente

Alterações a fazer na implementação. Nenhuma foi feita neste pacote, que é só documental.

| ID | Arquivo | Integração |
| --- | --- | --- |
| FDD-INT-01 | `src/modules/orders/order.service.ts` | Em `changeStatus`, chamar `publishWebhookEvent` após `tx.orderStatusHistory.create` e antes da releitura do pedido |
| FDD-INT-02 | `src/shared/errors/http-errors.ts` | Reutilizar as classes de erro, com exceção de `NotFoundError` (abaixo) |
| FDD-INT-03 | `src/middlewares/validate.middleware.ts` | Validar body, query e params com os schemas do módulo |
| FDD-INT-04 | `src/middlewares/error.middleware.ts` | Nenhuma alteração: já trata `AppError` |
| FDD-INT-05 | `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas e `requireRole('ADMIN')` no replay, como em `src/modules/users/user.routes.ts` |
| FDD-INT-06 | `src/app.ts` | Montar repository, service e controller em `buildControllers` |
| FDD-INT-07 | `src/routes/index.ts` | Adicionar `webhooks` a `Controllers` e registrar `/webhooks` e `/admin/webhooks` |
| FDD-INT-08 | `src/shared/logger/index.ts` | Incluir `secret`, `previousSecret`, `*.secret` e `*.previousSecret` em `redactPaths`. O curinga cobre só um nível e não alcança o campo na raiz |
| FDD-INT-09 | `src/config/database.ts` | O worker importa `prisma` deste módulo. Como é outro processo, recebe instância própria |
| FDD-INT-10 | `src/config/env.ts` | O worker usa a mesma validação e, por isso, também exige `JWT_SECRET`, mesmo sem usá-la |
| FDD-INT-11 | `src/server.ts` | Modelo para `src/worker.ts` em bootstrap, sinais e log de erro fatal, mas não no encerramento, que não aguarda o trabalho em curso |
| FDD-INT-12 | `prisma/schema.prisma` | Quatro models, um enum e a relação inversa em `Customer` |
| FDD-INT-13 | `package.json` | Script `worker`: `node --env-file=.env dist/worker.js`, no padrão de `start`. O build já inclui `src/**/*.ts` |
| FDD-INT-14 | `tests/setup.ts` | Limpar as tabelas novas no `beforeEach` |

**Em `changeStatus`:**

```ts
await tx.orderStatusHistory.create({ /* como hoje */ });
await publishWebhookEvent(tx, order, from, to); // única linha nova
const refreshed = await tx.order.findUnique({ /* como hoje */ });
```

O `order` lido no início da transação já tem todos os campos do payload. O construtor de `OrderService` não muda, e os testes em `tests/orders.test.ts` devem continuar passando.

**Classes de erro.** `NotFoundError` fixa o código `NOT_FOUND` no construtor. Usá-la faria a API responder o código errado, então o erro do módulo estende `AppError`, em `src/modules/webhooks/webhook.errors.ts`:

```ts
export class WebhookNotFoundError extends AppError {
  constructor() {
    super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND');
  }
}
```

`BadRequestError` e `ConflictError` aceitam código e servem de base para as demais.

**Validação de URL.** `validate` transforma qualquer `ZodError` em `VALIDATION_ERROR`. Para que a regra de https fique em Zod e a resposta seja `WEBHOOK_INVALID_URL`, o body declara `url` como texto, e o service aplica `webhookUrlSchema.safeParse(url)` e lança o erro do módulo. O mesmo schema recusa URLs com mais de 2048 caracteres, que não cabem na coluna, e URLs com `usuario:senha@`, que o `fetch` rejeita **[DER-15]**.

**Estrutura do módulo** (todos os arquivos abaixo serão criados na implementação)

```
src/worker.ts
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts
├── webhook.repository.ts
├── webhook.routes.ts
├── webhook.schemas.ts
├── webhook.errors.ts
├── webhook.publisher.ts
├── webhook.signature.ts
└── webhook.processor.ts
```

## Critérios de aceite técnicos

| ID | Critério |
| --- | --- |
| FDD-CA-01 | Mudar o status com webhook interessado cria uma linha `PENDING` por webhook, com o mesmo `eventId` |
| FDD-CA-02 | Uma falha forçada na inserção da outbox mantém status, histórico e estoque inalterados |
| FDD-CA-03 | Sem webhook interessado, nada é inserido |
| FDD-CA-04 | Em operação normal, a primeira tentativa começa em menos de 10 s |
| FDD-CA-05 | Com o endpoint sempre em falha, há 6 chamadas nos intervalos definidos e um item na DLQ |
| FDD-CA-06 | Endpoint que demora mais de 10 s gera `WEBHOOK_TIMEOUT` e reenvio |
| FDD-CA-07 | `X-Signature` confere com um HMAC calculado de forma independente sobre o corpo recebido |
| FDD-CA-08 | Nas 24 h após a rotação, as duas secrets validam. Depois, só a nova |
| FDD-CA-09 | Reenvios e replay mantêm `X-Event-Id` e corpo |
| FDD-CA-10 | Encerrar o worker à força durante um envio não perde o evento |
| FDD-CA-11 | Replay com `OPERATOR` responde 403. Com `ADMIN`, reenvia e registra o usuário |
| FDD-CA-12 | Cadastro com `http://` responde `400 WEBHOOK_INVALID_URL` |
| FDD-CA-13 | A secret só aparece nas respostas de criação e rotação, e nunca nos logs |
| FDD-CA-14 | Alterar o pedido após o evento não altera o payload enviado |
| FDD-CA-15 | Os testes existentes continuam passando |
| FDD-CA-16 | Uma falha ao gravar o resultado do envio não deixa a linha presa nem ultrapassa seis chamadas |
| FDD-CA-17 | Dois replays simultâneos do mesmo item resultam em um 202 e um 409 |

## Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| FDD-RISCO-01 | Endpoints lentos atrasam a fila, pois o envio é sequencial e os reenvios, mais antigos, passam à frente dos eventos novos. Um batch de 10 em timeout leva 100 s | Alta | Alto | Medir FDD-OBS-06 e decidir sobre paralelismo por endpoint ([RFC, questão 5](RFC.md#questões-em-aberto)) |
| FDD-RISCO-02 | Dois workers no ar durante um deploy duplicam envios e quebram a ordem | Média | Médio | Parar o antigo antes de subir o novo. O cliente deduplica |
| FDD-RISCO-03 | Consultas extras alongam a transação de `changeStatus`, cujo limite padrão no Prisma é de 5 s | Baixa | Alto | Índice em `customerId`, uma leitura e um `createMany` |
| FDD-RISCO-04 | Secret exposta em log ou no banco | Média | Alto | Redação no logger, revisão da Sofia e definição da proteção em repouso |
| FDD-RISCO-05 | Duas requisições simultâneas de mudança de status geram dois eventos da mesma transição. `changeStatus` lê o pedido sem lock, comportamento anterior a esta feature | Baixa | Médio | Registrar como limitação. A correção pertence ao módulo de pedidos |
| FDD-RISCO-06 | URL cadastrada aponta para a rede interna | Média | Alto | Decisão da Sofia antes do deploy ([RFC, questão 3](RFC.md#questões-em-aberto)) |

## Detalhamentos derivados

Itens que a reunião não definiu e que a implementação exige. A coluna "Deriva de" mostra a decisão ou o código que os motiva. Devem ser confirmados na revisão.

| ID | Detalhamento | Deriva de |
| --- | --- | --- |
| DER-01 | Uma linha de outbox por endpoint, com `eventId` compartilhado | Cliente com vários webhooks e identificador único por evento |
| DER-02 | Outbox, entregas e DLQ sem FK para pedidos ou webhooks | `OrderService.delete` apaga pedidos cancelados |
| DER-03 | Payload em `MediumText` | Snapshot imutável e limite de 64 KB |
| DER-04 | Contar a tentativa na reserva e retomar linhas `PROCESSING` a cada ciclo, como tentativa falha | Garantia at-least-once e limite de tentativas |
| DER-05 | Tamanho do batch como constante. Sugestão inicial de 10, a calibrar | "Batch pequeno", sem número definido |
| DER-06 | Falhas que o reenvio automático não resolve vão direto para a DLQ | Erro, e não truncamento, acima de 64 KB |
| DER-07 | Tabela `webhook_deliveries`, com uma linha por tentativa e `attemptedAt` no início do envio. Do corpo da resposta, lê e guarda só o começo, com sugestão inicial de 4 KB, bem abaixo dos 65.535 bytes de `Text`. Sucesso é qualquer 2xx | Histórico com payload, resposta e tempo |
| DER-08 | A linha da outbox permanece como `FAILED`, além do item na DLQ | Status "falhou" listado na reunião |
| DER-09 | Bloqueio de replay repetido, com autor gravado no banco | Auditoria do replay |
| DER-10 | Secret gerada com `crypto.randomBytes(32)`, exibida só na criação e na rotação | Secret gerada por nós e devolvida na criação |
| DER-11 | Rota `POST /webhooks/:id/rotate-secret` | Rotação pela API, sem rota definida |
| DER-12 | Prefixo `sha256=` e duas assinaturas durante a rotação | As duas secrets valem por 24 h |
| DER-13 | Códigos `WEBHOOK_*` além dos três citados | Prefixo obrigatório no módulo |
| DER-14 | Redirecionamentos tratados como falha | TLS obrigatório |
| DER-15 | Regra de https em Zod, acionada pelo service, com recusa de URL longa ou com credenciais | `validate` sempre responde `VALIDATION_ERROR` |
| DER-16 | "5 tentativas" lidas como cinco reenvios após o envio inicial | Cinco intervalos e "quase 15 horas" até a última tentativa ([ADR-002](adrs/ADR-002-retry-com-backoff-e-dlq.md)) |
| DER-17 | Segunda rotação em 24 h descarta a secret mais antiga | Validade paralela de 24 h, sem previsão para rotações seguidas ([RFC, questão 3](RFC.md#questões-em-aberto)) |
| DER-18 | Conjunto de logs, métricas e correlação, exceto o log do replay | Metas e riscos da reunião, com os recursos que o projeto já tem |
