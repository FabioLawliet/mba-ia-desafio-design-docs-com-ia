# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead), responsável por abrir o documento de design |
| **Status** | Em revisão |
| **Data** | 25/12/2026 (redação). A reunião de origem foi em uma quinta-feira, 09:00, sem data registrada na transcrição |
| **Revisores** | Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (Produto) |
| **Documentos relacionados** | [PRD](PRD.md), [FDD](FDD.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhooks HTTP de saída quando o status de um pedido mudar. O evento é gravado em uma tabela outbox no MySQL, na mesma transação da mudança de status. Um worker em processo separado consulta essa tabela a cada 2 segundos e faz os envios, assinados com HMAC-SHA256. Falhas são reenviadas com backoff por quase 15 horas e, depois disso, vão para uma dead letter queue com replay manual.

A garantia é at-least-once, com ordem por pedido enquanto não houver reenvios. Não há infraestrutura nova. A estimativa é de três sprints, incluindo a revisão de segurança.

**O que pedimos aos revisores:** validar a proposta e responder às [questões em aberto](#questões-em-aberto). As questões 1 a 5 precisam de resposta antes do código que delas depende.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para saber em tempo real quando seus pedidos mudam de status. Hoje fazem polling em `GET /orders`, o que deixa a integração lenta e cara. A Atlas indicou que pode migrar para um concorrente se não houver entrega até o fim do trimestre. Para eles, qualquer atraso abaixo de 10 segundos é tempo real.

No sistema atual, a mudança de status acontece em `OrderService.changeStatus`, em uma transação que atualiza o pedido, grava o histórico e movimenta estoque. Não existe mecanismo de eventos, fila ou processo em segundo plano. O fluxo é só de saída: os clientes recebem, não enviam.

## Proposta técnica

```mermaid
flowchart LR
  subgraph API["Processo da API"]
    A[changeStatus] -->|mesma transação| B[(MySQL<br/>orders + webhook_outbox)]
    C[CRUD de webhooks<br/>histórico e replay] --> B
  end
  subgraph W["Processo do worker"]
    D[Polling a cada 2 s]
  end
  B --> D
  D -->|HTTPS + HMAC| E[Endpoint do cliente]
  D -->|reenvios esgotados| F[(webhook_dead_letter)]
```

1. **Captura.** Ao mudar o status, a transação também grava o evento, com o payload já renderizado. Só há gravação se algum webhook ativo do cliente quiser aquele status. Se a gravação falhar, a mudança de status é revertida.
2. **Envio.** Um único worker, em processo Node próprio, lê os eventos pendentes mais antigos e chama o endpoint do cliente, com timeout de 10 segundos.
3. **Falhas.** Cinco reenvios, após 1 min, 5 min, 30 min, 2 h e 12 h. Depois disso o evento vai para a DLQ, de onde um `ADMIN` pode recolocá-lo na outbox.
4. **Segurança.** URL obrigatoriamente https, assinatura do corpo com secret única por endpoint e rotação com 24 h de validade paralela.
5. **Idempotência.** Cada evento tem um UUID estável, enviado em `X-Event-Id`, para o cliente deduplicar.
6. **Configuração.** API autenticada para cadastrar, listar, editar e remover webhooks, rotacionar a secret e consultar entregas recentes.

O código entra como mais um módulo do projeto, com os padrões atuais de erro, log, validação e autorização. Contratos, modelo de dados e fluxos detalhados estão no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | A favor | Trade-off que levou ao descarte |
| --- | --- | --- | --- |
| RFC-ALT-01 | Chamada HTTP síncrona em `changeStatus` | Sem tabela nem processo novo | Um cliente lento travaria mudanças de status de outros pedidos, e um cliente fora do ar forçaria a escolha entre rollback e perda do evento |
| RFC-ALT-02 | Redis Streams ou fila dedicada | Ferramenta própria para filas | Mais infraestrutura para um time pequeno operar. A outbox no MySQL atende |
| RFC-ALT-03 | Trigger de banco em vez de polling | Reação imediata | O MySQL não notifica processos externos. O ganho não compensa o improviso, já que 2 s cabem no limite de 10 s |
| RFC-ALT-04 | Garantia exactly-once | Cliente não precisaria deduplicar | Exige coordenação dos dois lados e muito mais complexidade |
| RFC-ALT-05 | Retry indefinido, ou só três tentativas | Nunca desistir, ou desistir cedo | Indefinido deixa eventos pendurados para sempre. Três não cobrem uma manutenção de duas horas |

## Questões em aberto

**Lacunas que encontramos ao cruzar a transcrição com o código. Exigem resposta:**

1. **RFC-QA-01: isolamento entre clientes (Sofia, Marcos).** O CRUD foi liberado para qualquer usuário autenticado, "por enquanto". Porém o JWT não carrega cliente, e o modelo `User` não tem vínculo com `Customer`. Assim, um usuário que representa a Atlas poderia ler ou alterar webhooks da Nova Cargo. Aceitamos isso na primeira versão?
2. **RFC-QA-02: role ADMIN em cadastro aberto (Sofia).** O replay exige `ADMIN`, mas `POST /auth/register` é público e aceita `role: "ADMIN"` no corpo. Enquanto for assim, a restrição não protege. Corrigir isso está fora desta feature, mas afeta sua segurança.
3. **RFC-QA-03: proteção da secret e destino das chamadas (Sofia).** Quatro pontos não foram discutidos: como guardar a secret em repouso, já que ela precisa ser recuperável; se `X-Timestamp` deve entrar na assinatura, pois hoje só o corpo é assinado; se devemos bloquear URLs que apontem para a rede interna; e o que fazer com uma segunda rotação em menos de 24 h. Neste último caso, o desenho atual descarta a secret mais antiga antes do prazo decidido. A alternativa é recusar a rotação ou manter mais de duas secrets.
4. **RFC-QA-04: significado de "5 tentativas" (Diego).** Adotamos cinco reenvios após o envio inicial, a única leitura que fecha com as "quase 15 horas". Confirmam? Ver [ADR-002](adrs/ADR-002-retry-com-backoff-e-dlq.md).
5. **RFC-QA-05: um cliente lento atrasa os demais (Diego, Bruno).** Com worker único e sequencial, seis envios em timeout, mesmo que de um só cliente, ocupam 60 segundos e estouram o limite de 10 s para todos. **Recomendação dos autores, não discutida na reunião:** no mesmo processo, enviar em paralelo para endpoints diferentes e em sequência dentro de cada um, o que preserva a ordem por pedido. A resposta define a estrutura do worker, por isso é necessária antes de codá-lo.
6. **RFC-QA-06: ordem durante reenvios (Diego, Marcos).** Se o evento `PAID` falhar e aguardar 1 minuto, `PROCESSING` pode chegar antes. Propomos documentar a limitação e orientar o cliente a usar o `timestamp` do evento. A alternativa é segurar os eventos seguintes do mesmo pedido, ao custo de atrasá-los.
7. **RFC-QA-07: descoberta de itens na DLQ (Marcos, Diego).** O replay recebe um id, mas nenhum endpoint de consulta à DLQ foi pedido. Na primeira versão, o id sairia do log ou do banco. É suficiente?

**Pontos adiados na reunião:**

8. **RFC-QA-08: rate limiting de envio.** Cinquenta mudanças em um minuto geram cinquenta chamadas ao mesmo cliente. Decisão: observar e decidir depois.
9. **RFC-QA-09: permissões mais restritas no CRUD.** Sofia prevê endurecer no futuro, sem data nem critério.
10. **RFC-QA-10: escala para vários workers.** Particionar por `order_id` ou usar lock pessimista. Fica para quando houver necessidade.

## Impacto e riscos

**Impacto no sistema**
- **Pedidos:** `changeStatus` ganha uma leitura e possíveis inserções na transação. É a única alteração de comportamento em código existente.
- **Operação:** um segundo processo para implantar e monitorar.
- **Banco:** quatro tabelas novas e uma consulta de polling a cada 2 segundos.
- **Prazo:** três sprints, contra a expectativa da Atlas, registrada na reunião, de fim de novembro. Sofia precisa de pelo menos dois dias úteis de revisão antes do deploy.

**Riscos principais**

| ID | Risco | Mitigação |
| --- | --- | --- |
| RFC-RISCO-01 | Falha no módulo de webhooks impede mudanças de status | Função de publicação mínima, sem I/O externo, e testes de rollback |
| RFC-RISCO-02 | Endpoints lentos atrasam todos os clientes | Timeout de 10 s, medição do atraso e resposta à questão 5 |
| RFC-RISCO-03 | Worker parado sem ninguém perceber | Log periódico e acompanhamento da idade do evento pendente mais antigo |
| RFC-RISCO-04 | Acesso indevido a webhooks de outro cliente ou ao replay | Resposta às questões 1 e 2 antes do deploy |

## Decisões relacionadas

- [ADR-001: Padrão Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Retry com backoff exponencial e DLQ](adrs/ADR-002-retry-com-backoff-e-dlq.md)
- [ADR-003: HMAC-SHA256 com secret por endpoint](adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-004: At-least-once com X-Event-Id](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
- [ADR-005: Worker separado em polling](adrs/ADR-005-worker-separado-em-polling.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload e filtro na inserção](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
