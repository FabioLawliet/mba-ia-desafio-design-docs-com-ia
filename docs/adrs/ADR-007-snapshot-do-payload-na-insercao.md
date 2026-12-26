# ADR-007: Snapshot do payload e filtro de eventos na inserção

## Status

Aceito. Filtro decidido em [09:34] Bruno e Diego. Snapshot decidido em [09:52] Larissa, Diego e Bruno.

## Contexto

Entre a mudança de status e o envio podem se passar de 2 segundos a mais de 14 horas ([ADR-002](ADR-002-retry-com-backoff-e-dlq.md)). Nesse intervalo o pedido pode mudar de novo. Além disso, cada endpoint escolhe quais status quer ouvir ([09:33] Marcos). Era preciso decidir em que momento montar o payload e aplicar o filtro.

## Decisão

Resolver as duas coisas **na inserção na outbox**, dentro da transação de `changeStatus`:

- O payload é gravado já renderizado, com o estado do pedido naquele instante ([09:52] Larissa).
- Se nenhum webhook do cliente quer o status de destino, nada é inserido ([09:34] Bruno).
- O payload é enxuto e não inclui os itens do pedido. Quem precisar de detalhes consulta `GET /orders/:id` ([09:43] Diego).

## Alternativas Consideradas

### Guardar só o order_id e renderizar no envio
Ocuparia menos espaço e refletiria os dados mais recentes. Descartada porque um evento "virou PAID" poderia sair com dados de um pedido já alterado ([09:51] Bruno, [09:52] Larissa).

### Filtrar no momento do envio
Respeitaria mudanças de configuração feitas depois do evento. Descartada para economizar linhas na tabela ([09:34] Diego e Bruno).

## Consequências

**Positivas**
- Todo reenvio leva o mesmo conteúdo, coerente com o mesmo `X-Event-Id`.
- O worker não consulta a tabela de pedidos.
- A outbox só contém o que precisa ser enviado.

**Negativas**
- Mais espaço por linha, com cópia de dados do pedido.
- Mudar o filtro não afeta eventos já gravados, e um webhook novo não recebe eventos anteriores.
- Uma correção no formato do payload não alcança eventos já gravados.

**Trade-off:** gastamos armazenamento e flexibilidade para que o evento seja um registro fiel do que aconteceu.
