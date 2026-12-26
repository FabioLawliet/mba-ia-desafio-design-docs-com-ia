# Architectural Decision Records

Decisões arquiteturais do Sistema de Webhooks de Notificação de Pedidos, uma por arquivo, no formato `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL | Aceito |
| [ADR-002](ADR-002-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial e DLQ | Aceito |
| [ADR-003](ADR-003-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint | Aceito |
| [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` | Aceito |
| [ADR-005](ADR-005-worker-separado-em-polling.md) | Worker separado em polling | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões do projeto | Aceito |
| [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload e filtro na inserção | Aceito |
