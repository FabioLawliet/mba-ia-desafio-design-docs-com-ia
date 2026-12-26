# ADR-006: Reuso dos padrões existentes do projeto

## Status

Aceito. Decidido em [09:30] Larissa.

## Contexto

A base tem convenções claras: módulos com controller, service, repository, routes e schemas ([09:27] Bruno), erros com código próprio, log estruturado e tratamento de erro centralizado. A feature poderia trazer estrutura e bibliotecas próprias ou seguir o que já existe.

## Decisão

Implementar webhooks como mais um módulo, em `src/modules/webhooks` (pasta a criar), reaproveitando ao máximo o que existe.

| Padrão | Onde está hoje | Uso no módulo de webhooks |
| --- | --- | --- |
| Estrutura de módulo | `src/modules/customers/`, `src/modules/orders/` | Mesmos cinco arquivos, mais publisher e processor |
| Injeção manual | `buildControllers` em `src/app.ts` | Montagem de repository, service e controller |
| Erros | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Subclasses com códigos `WEBHOOK_*` ([09:29] Larissa) |
| Resposta de erro | `src/middlewares/error.middleware.ts` | Sem alteração ([09:29] Bruno) |
| Validação | `src/middlewares/validate.middleware.ts` com Zod | Schemas em `webhook.schemas.ts` |
| Autorização | `authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts` | `requireRole('ADMIN')` no replay ([09:36] Larissa) |
| Log | Pino em `src/shared/logger/index.ts` | Mesmo logger na API e no worker |
| Identificadores | UUID em `prisma/schema.prisma` | UUID em todas as tabelas novas ([09:51] Larissa) |

### Limites do reuso encontrados no código

- `NotFoundError` fixa o código `NOT_FOUND` e não aceita outro. `WEBHOOK_NOT_FOUND` precisa estender `AppError` diretamente.
- `validate` converte todo `ZodError` em `VALIDATION_ERROR`. Para responder `WEBHOOK_INVALID_URL`, a checagem de https continua em um schema Zod, mas é acionada pelo service, que lança o erro do módulo.
- A lista de campos ocultados do logger não inclui secrets de webhook e precisa ser ampliada.

## Alternativas Consideradas

### Biblioteca ou stack própria para o módulo
Novo logger, formato de erro, framework de filas ou stack de métricas. Sobre o logger, a reunião foi explícita: "não vamos botar nada novo" ([09:29] Bruno). Infraestrutura de filas também foi recusada ([09:07] Diego). As demais são alternativas plausíveis, não discutidas, que contrariam o reuso máximo ([09:30] Larissa).

### Injetar o repository de webhooks no OrderService
Seguiria a injeção por construtor usada hoje. Descartada em favor de uma função que recebe o `tx`, suficiente para o caso e com menos acoplamento ([09:41] Bruno e Diego).

## Consequências

**Positivas**
- Quem conhece um módulo do projeto entende o novo.
- Nenhuma dependência nova é necessária em `package.json`: HMAC e HTTP vêm do próprio Node 20.
- Clientes da API recebem erros no formato que já conhecem.

**Negativas**
- O módulo herda as limitações da base: não há biblioteca de métricas nem de tracing, e o usuário autenticado não tem vínculo com um `Customer`.
- `publishWebhookEvent` foge da injeção por construtor usada no resto do projeto.

**Trade-off:** abrimos mão de ferramentas especializadas em troca de consistência e menor custo de manutenção.
