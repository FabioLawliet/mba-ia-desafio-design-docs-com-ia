# Tracker de Rastreabilidade

Liga cada item dos documentos à sua origem na transcrição (`TRANSCRICAO.md`) ou no código.

- **Localização:** `[hh:mm] Nome` para a transcrição e caminho do arquivo para o código. Mais de uma origem é separada por ponto e vírgula.
- **Tipo "Detalhamento derivado":** o item não foi dito na reunião. A localização aponta a fala ou o código que o torna necessário. Esses itens dependem de confirmação na revisão.
- **Riscos:** a origem é o fato que gera o risco. Probabilidade e impacto são avaliação da redação.

## ADRs

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Evento gravado em outbox no MySQL, na transação do status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Chamada HTTP síncrona no service de pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams ou equivalente | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-DEC-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Função `publishWebhookEvent` recebe o `tx`, sem injetar repository | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-001-DEC-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Chave primária UUID na outbox | TRANSCRICAO | [09:51] Larissa |
| ADR-002 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão | "5 tentativas", lidas como cinco reenvios, com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| ADR-002-DEC-01 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão | DLQ em tabela separada, com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego; [09:48] Larissa |
| ADR-002-ALT-01 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa descartada | Três tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-002-ALT-03 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa descartada | Marcar como falho na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 do corpo, secret por endpoint, rotação com 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-003-ALT-01 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-003-ALT-02 | docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md | Alternativa plausível | Rotação com troca imediata, não levantada na reunião | TRANSCRICAO | [09:21] Sofia |
| ADR-004 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com deduplicação por `X-Event-Id` | TRANSCRICAO | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| ADR-004-ALT-01 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-004-ALT-02 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Alternativa plausível | At-most-once, não levantada na reunião e incompatível com os reenvios | TRANSCRICAO | [09:15] Diego; [09:24] Diego |
| ADR-005 | docs/adrs/ADR-005-worker-separado-em-polling.md | Decisão | Worker em processo separado, polling de 2 s | TRANSCRICAO | [09:09] Diego; [09:10] Larissa; [09:11] Diego |
| ADR-005-DEC-01 | docs/adrs/ADR-005-worker-separado-em-polling.md | Restrição | Worker único, com ordem por pedido | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| ADR-005-ALT-01 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa descartada | Trigger de banco | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-005-ALT-02 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-005-ALT-03 | docs/adrs/ADR-005-worker-separado-em-polling.md | Alternativa adiada | Vários workers em paralelo | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:27] Bruno; [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa plausível | Biblioteca ou stack própria. A reunião só tratou do logger e de infraestrutura de filas | TRANSCRICAO | [09:29] Bruno; [09:07] Diego; [09:30] Larissa |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Injetar o repository no `OrderService` | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-LIM-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | `NotFoundError` fixa o código `NOT_FOUND` | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-LIM-02 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | `validate` converte `ZodError` em `VALIDATION_ERROR` | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-006-LIM-03 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Restrição | Logger não oculta secrets de webhook | CODIGO | src/shared/logger/index.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Payload renderizado na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| ADR-007-DEC-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Filtro de status na inserção | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Guardar só o order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-ALT-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Filtrar no momento do envio | TRANSCRICAO | [09:34] Diego; [09:34] Bruno |

## RFC

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-CTX-01 | docs/RFC.md | Contexto | Três clientes pedem notificação em tempo real e hoje fazem polling | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Contexto | Não há eventos, filas nem processo em segundo plano | CODIGO | src/server.ts |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Chamada HTTP síncrona | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou fila dedicada | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger de banco | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Retry indefinido ou só três tentativas | TRANSCRICAO | [09:15] Diego; [09:16] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Usuário não tem vínculo com cliente, sem isolamento no CRUD | CODIGO | prisma/schema.prisma; src/middlewares/auth.middleware.ts |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Cadastro público aceita role `ADMIN` | CODIGO | src/modules/auth/auth.schemas.ts; src/modules/auth/auth.routes.ts |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Proteção da secret, assinatura do timestamp, URLs internas e segunda rotação em 24 h | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia; [09:44] Diego |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Significado de "5 tentativas" | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| RFC-QA-05 | docs/RFC.md | Questão em aberto | Cliente lento atrasa os demais, com recomendação de envio paralelo entre endpoints | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| RFC-QA-06 | docs/RFC.md | Questão em aberto | Ordem por pedido durante reenvios | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| RFC-QA-07 | docs/RFC.md | Questão em aberto | Sem endpoint para descobrir itens da DLQ | TRANSCRICAO | [09:18] Diego; [09:35] Larissa |
| RFC-QA-08 | docs/RFC.md | Questão em aberto | Rate limiting de envio | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-09 | docs/RFC.md | Questão em aberto | Permissões mais restritas no CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-10 | docs/RFC.md | Questão em aberto | Escala para vários workers | TRANSCRICAO | [09:13] Diego |
| RFC-IMP-01 | docs/RFC.md | Restrição | Três sprints e dois dias úteis de revisão de segurança | TRANSCRICAO | [09:46] Larissa; [09:46] Sofia |
| RFC-IMP-02 | docs/RFC.md | Impacto | `changeStatus` ganha uma leitura e inserções na transação | TRANSCRICAO | [09:40] Bruno; [09:04] Bruno |
| RFC-IMP-03 | docs/RFC.md | Impacto | Segundo processo para implantar e monitorar | TRANSCRICAO | [09:11] Diego |
| RFC-IMP-04 | docs/RFC.md | Impacto | Tabelas novas e consulta de polling a cada 2 s | TRANSCRICAO | [09:09] Diego; [09:18] Diego |
| RFC-RISCO-01 | docs/RFC.md | Risco | Falha em webhooks impede mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-02 | docs/RFC.md | Risco | Endpoints lentos atrasam todos | TRANSCRICAO | [09:42] Diego |
| RFC-RISCO-03 | docs/RFC.md | Risco | Worker parado sem ninguém perceber | TRANSCRICAO | [09:11] Diego |
| RFC-RISCO-04 | docs/RFC.md | Risco | Acesso indevido a webhooks ou ao replay | CODIGO | src/middlewares/auth.middleware.ts; src/modules/auth/auth.schemas.ts |

## FDD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Nenhum status alterado sem evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Primeira tentativa em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Nenhuma chamada HTTP na transação de pedidos | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Nenhum evento perdido por queda | TRANSCRICAO | [09:06] Diego; [09:24] Diego |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | Nenhuma dependência nova | TRANSCRICAO | [09:30] Larissa; [09:07] Diego |
| FDD-ESC-01 | docs/FDD.md | Restrição | Só `changeStatus` publica, e `PENDING` nunca é destino | CODIGO | src/modules/orders/order.status.ts |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Tabela `webhooks`: url, secret, cliente e estado ativo | TRANSCRICAO | [09:21] Bruno; [09:21] Sofia |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Tabela `webhook_outbox`, com índice em status e data de criação | TRANSCRICAO | [09:06] Diego; [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Tabela `webhook_dead_letter` | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | UUID em `Char(36)` e nomes de tabela em snake_case | CODIGO | prisma/schema.prisma |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node >= 20 e bibliotecas já presentes no projeto | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | MySQL 8.0 | CODIGO | docker-compose.yml |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox | TRANSCRICAO | [09:06] Diego; [09:34] Bruno; [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker | TRANSCRICAO | [09:08] Diego; [09:09] Diego; [09:28] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com intervalos fixos: cinco reenvios após o envio inicial (DER-16) | TRANSCRICAO | [09:15] Diego; [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | `POST /webhooks`, com `customerId` no corpo | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | `GET /webhooks` por cliente | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | `PATCH /webhooks/:id` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | `DELETE /webhooks/:id` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotação de secret com 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | `GET /webhooks/:id/deliveries`, últimas 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Replay da DLQ, só `ADMIN` | TRANSCRICAO | [09:35] Diego; [09:36] Sofia |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Payload e headers enviados ao cliente | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Corpo de erro `{ error: { code, message } }` | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Listagens no formato `PaginatedResponse` | CODIGO | src/shared/http/response.ts |
| FDD-ERRO-01 | docs/FDD.md | Erro | `WEBHOOK_NOT_FOUND` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERRO-04 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | TRANSCRICAO | [09:18] Diego; [09:29] Larissa |
| FDD-ERRO-05 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_INACTIVE` | TRANSCRICAO | [09:21] Bruno; [09:29] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_TIMEOUT` | TRANSCRICAO | [09:42] Diego; [09:29] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_DELIVERY_FAILED` | TRANSCRICAO | [09:34] Marcos; [09:29] Larissa |
| FDD-ERRO-08 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_NETWORK_ERROR` | TRANSCRICAO | [09:14] Larissa; [09:29] Larissa |
| FDD-ERRO-09 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_PAYLOAD_TOO_LARGE` | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_SECRET_REQUIRED`: nome citado na reunião, uso como guarda definido por nós | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-11 | docs/FDD.md | Detalhamento derivado | `WEBHOOK_ATTEMPT_INTERRUPTED` | TRANSCRICAO | [09:24] Diego; [09:29] Larissa |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Requisito Não Funcional | Cinco reenvios com backoff (DER-16) | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Requisito Não Funcional | DLQ e replay como fallback, sem e-mail | TRANSCRICAO | [09:18] Diego; [09:37] Larissa |
| FDD-RES-04 | docs/FDD.md | Detalhamento derivado | Envio interrompido conta como tentativa falha e é retomado | TRANSCRICAO | [09:24] Diego |
| FDD-RES-05 | docs/FDD.md | Requisito Não Funcional | Worker isolado da API | TRANSCRICAO | [09:11] Diego |
| FDD-RES-06 | docs/FDD.md | Requisito Não Funcional | Limite de 64 KB verificado antes do envio | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-RES-07 | docs/FDD.md | Detalhamento derivado | Erro em um evento não encerra o loop (DER-04) | TRANSCRICAO | [09:09] Diego |
| FDD-OBS-01 | docs/FDD.md | Detalhamento derivado | Log de entrega com sucesso | TRANSCRICAO | [09:29] Bruno; [09:34] Marcos |
| FDD-OBS-02 | docs/FDD.md | Detalhamento derivado | Log de falha de entrega | TRANSCRICAO | [09:29] Bruno; [09:34] Marcos |
| FDD-OBS-03 | docs/FDD.md | Detalhamento derivado | Log de entrada na DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Log do replay, com autor | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-05 | docs/FDD.md | Detalhamento derivado | Log periódico do ciclo do worker | TRANSCRICAO | [09:09] Diego |
| FDD-OBS-06 | docs/FDD.md | Detalhamento derivado | Atraso até a primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-07 | docs/FDD.md | Detalhamento derivado | Taxa de sucesso por webhook | TRANSCRICAO | [09:34] Marcos |
| FDD-OBS-08 | docs/FDD.md | Detalhamento derivado | Pendentes e idade do mais antigo | TRANSCRICAO | [09:07] Bruno |
| FDD-OBS-09 | docs/FDD.md | Detalhamento derivado | Itens na DLQ sem replay | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-10 | docs/FDD.md | Detalhamento derivado | Envios por minuto por webhook | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| FDD-OBS-11 | docs/FDD.md | Detalhamento derivado | Correlação por `eventId`, `orderId` e `requestId` | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | Publicação do evento em `changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Reuso das classes de erro | CODIGO | src/shared/errors/http-errors.ts; src/shared/errors/app-error.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Validação com Zod | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Middleware de erro sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | `authenticate` e `requireRole` | CODIGO | src/middlewares/auth.middleware.ts; src/modules/users/user.routes.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Montagem em `buildControllers` | CODIGO | src/app.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Registro das rotas | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Ocultar secrets no logger | CODIGO | src/shared/logger/index.ts |
| FDD-INT-09 | docs/FDD.md | Integração | `PrismaClient` próprio no processo do worker | CODIGO | src/config/database.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Worker exige as mesmas variáveis de ambiente | CODIGO | src/config/env.ts |
| FDD-INT-11 | docs/FDD.md | Integração | `src/server.ts` como modelo do entry point do worker | CODIGO | src/server.ts |
| FDD-INT-12 | docs/FDD.md | Integração | Novos models no schema | CODIGO | prisma/schema.prisma |
| FDD-INT-13 | docs/FDD.md | Integração | Script `worker` | CODIGO | package.json; tsconfig.build.json |
| FDD-INT-14 | docs/FDD.md | Integração | Limpeza das tabelas novas nos testes | CODIGO | tests/setup.ts |
| FDD-CA-01 | docs/FDD.md | Critério de aceite | Uma linha pendente por webhook interessado | TRANSCRICAO | [09:06] Diego; [09:33] Marcos |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Rollback total se a outbox falhar | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Sem interessado, sem inserção | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Primeira tentativa em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | Seis chamadas (DER-16) e um item na DLQ | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Timeout gera reenvio | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de aceite | Assinatura verificável | TRANSCRICAO | [09:20] Sofia |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | Duas secrets válidas por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | `X-Event-Id` e corpo estáveis | TRANSCRICAO | [09:25] Diego; [09:52] Diego |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Queda do worker não perde evento | TRANSCRICAO | [09:24] Diego |
| FDD-CA-11 | docs/FDD.md | Critério de aceite | Replay só para `ADMIN`, com registro do autor | TRANSCRICAO | [09:36] Sofia; [09:36] Larissa |
| FDD-CA-12 | docs/FDD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-13 | docs/FDD.md | Critério de aceite | Secret fora de logs e listagens | TRANSCRICAO | [09:22] Diego; [09:31] Marcos |
| FDD-CA-14 | docs/FDD.md | Critério de aceite | Payload não muda com o pedido | TRANSCRICAO | [09:52] Larissa |
| FDD-CA-15 | docs/FDD.md | Critério de aceite | Testes existentes continuam passando | CODIGO | tests/orders.test.ts; tests/auth.test.ts |
| FDD-CA-16 | docs/FDD.md | Critério de aceite | Falha ao gravar o resultado não prende a linha nem passa de seis chamadas | TRANSCRICAO | [09:15] Diego; [09:24] Diego |
| FDD-CA-17 | docs/FDD.md | Critério de aceite | Replays simultâneos: um 202 e um 409 | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-RISCO-01 | docs/FDD.md | Risco | Endpoints lentos atrasam a fila | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISCO-02 | docs/FDD.md | Risco | Dois workers simultâneos em um deploy | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco | Transação de `changeStatus` mais longa | TRANSCRICAO | [09:04] Bruno |
| FDD-RISCO-04 | docs/FDD.md | Risco | Secret exposta em log ou banco | TRANSCRICAO | [09:22] Diego; [09:46] Sofia |
| FDD-RISCO-05 | docs/FDD.md | Risco | Mudanças simultâneas geram eventos duplicados | CODIGO | src/modules/orders/order.service.ts |
| FDD-RISCO-06 | docs/FDD.md | Risco | URL aponta para a rede interna | TRANSCRICAO | [09:19] Sofia; [09:23] Sofia |
| DER-01 | docs/FDD.md | Detalhamento derivado | Uma linha de outbox por endpoint | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| DER-02 | docs/FDD.md | Detalhamento derivado | Tabelas de evento sem FK | CODIGO | src/modules/orders/order.service.ts |
| DER-03 | docs/FDD.md | Detalhamento derivado | Payload em `MediumText` | TRANSCRICAO | [09:24] Larissa; [09:52] Diego |
| DER-04 | docs/FDD.md | Detalhamento derivado | Contar a tentativa na reserva e retomar linhas `PROCESSING` a cada ciclo | TRANSCRICAO | [09:15] Diego; [09:24] Diego |
| DER-05 | docs/FDD.md | Detalhamento derivado | Tamanho do batch como constante | TRANSCRICAO | [09:08] Diego |
| DER-06 | docs/FDD.md | Detalhamento derivado | Falhas que o reenvio automático não resolve vão direto para a DLQ | TRANSCRICAO | [09:23] Sofia |
| DER-07 | docs/FDD.md | Detalhamento derivado | Tabela `webhook_deliveries`, leitura limitada da resposta e sucesso como 2xx | TRANSCRICAO | [09:34] Marcos |
| DER-08 | docs/FDD.md | Detalhamento derivado | Linha da outbox permanece como `FAILED` | TRANSCRICAO | [09:08] Diego |
| DER-09 | docs/FDD.md | Detalhamento derivado | Bloqueio de replay repetido, com autor gravado | TRANSCRICAO | [09:36] Sofia |
| DER-10 | docs/FDD.md | Detalhamento derivado | Geração e exibição da secret | TRANSCRICAO | [09:31] Marcos |
| DER-11 | docs/FDD.md | Detalhamento derivado | Rota de rotação | TRANSCRICAO | [09:21] Sofia |
| DER-12 | docs/FDD.md | Detalhamento derivado | Duas assinaturas durante a rotação | TRANSCRICAO | [09:21] Sofia |
| DER-13 | docs/FDD.md | Detalhamento derivado | Códigos `WEBHOOK_*` adicionais | TRANSCRICAO | [09:29] Larissa |
| DER-14 | docs/FDD.md | Detalhamento derivado | Redirecionamento conta como falha | TRANSCRICAO | [09:23] Sofia |
| DER-15 | docs/FDD.md | Detalhamento derivado | Regra de URL acionada pelo service, com recusa de URL longa ou com credenciais | CODIGO | src/middlewares/validate.middleware.ts |
| DER-16 | docs/FDD.md | Detalhamento derivado | "5 tentativas" lidas como cinco reenvios | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| DER-17 | docs/FDD.md | Detalhamento derivado | Segunda rotação em 24 h descarta a secret mais antiga | TRANSCRICAO | [09:21] Sofia |
| DER-18 | docs/FDD.md | Detalhamento derivado | Conjunto de logs, métricas e correlação, exceto o log do replay | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |

## PRD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Pedido formal de Atlas, MaxDistribuição e Nova Cargo | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Restrição | Atlas espera a feature para o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificar em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Zero mudanças de status sem evento | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Três de três solicitantes atendidos (meta formulada por nós) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Entrega em três sprints | TRANSCRICAO | [09:46] Larissa; [09:47] Larissa |
| PRD-FE-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-02 | docs/PRD.md | Fora de escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio | TRANSCRICAO | [09:39] Diego; [09:39] Larissa |
| PRD-FE-04 | docs/PRD.md | Fora de escopo | Ordem global e vários workers | TRANSCRICAO | [09:13] Diego; [09:14] Marcos |
| PRD-FE-05 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos; [09:03] Sofia |
| PRD-FE-06 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FE-07 | docs/PRD.md | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro por status | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Notificação com os dados da mudança | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Conteúdo fixado no momento da mudança | TRANSCRICAO | [09:52] Larissa |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Identificador do evento e do webhook | TRANSCRICAO | [09:25] Diego; [09:44] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Notificação assinada | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Rotação de secret com 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Reenvio automático: "5 tentativas", lidas como cinco reenvios | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | DLQ com conteúdo, motivo e horário | TRANSCRICAO | [09:18] Diego |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Reprocessamento por administrador, com registro | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência menor que 10 s, polling de 2 s | TRANSCRICAO | [09:02] Marcos; [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre status e evento | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | At-least-once | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Ordem por pedido, sem ordem global | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 com secret por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Só https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | `ADMIN` no replay, qualquer role no restante | TRANSCRICAO | [09:36] Larissa; [09:37] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Limite de 64 KB, com erro | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Envio separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões, sem infraestrutura nova | TRANSCRICAO | [09:07] Diego; [09:30] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Sessão de revisão do design | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-05 | docs/PRD.md | Dependência | Alteração em `changeStatus` | TRANSCRICAO | [09:40] Bruno |
| PRD-DEP-06 | docs/PRD.md | Dependência | Respostas às questões do RFC | TRANSCRICAO | [09:50] Larissa |
| PRD-RISCO-01 | docs/PRD.md | Risco | Perda da Atlas por atraso | TRANSCRICAO | [09:00] Marcos; [09:45] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Cliente não trata duplicatas | TRANSCRICAO | [09:25] Sofia; [09:26] Marcos |
| PRD-RISCO-03 | docs/PRD.md | Risco | Cliente lento atrasa os demais | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | Acesso a webhooks de outro cliente | CODIGO | prisma/schema.prisma; src/middlewares/auth.middleware.ts |
| PRD-RISCO-05 | docs/PRD.md | Risco | Cadastro público aceita role `ADMIN` | CODIGO | src/modules/auth/auth.schemas.ts |
| PRD-RISCO-06 | docs/PRD.md | Risco | Rajada de chamadas a um cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISCO-07 | docs/PRD.md | Risco | Cliente não percebe falhas do webhook | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Webhook recebe só os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Notificação em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Duas horas de indisponibilidade sem perda | TRANSCRICAO | [09:16] Diego |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | DLQ reprocessável só por administrador | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Cliente valida a assinatura | TRANSCRICAO | [09:19] Sofia; [09:20] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | Duas secrets por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de aceite | Histórico completo de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | docs/PRD.md | Critério de aceite | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TESTE-01 | docs/PRD.md | Estratégia de testes | Integração com Vitest e Supertest | CODIGO | tests/orders.test.ts; vitest.config.ts |
