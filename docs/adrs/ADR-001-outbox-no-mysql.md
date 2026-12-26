# ADR-001: Padrão Outbox no MySQL para captura de eventos

## Status

Aceito. Decidido na reunião técnica de webhooks, [09:08] Larissa.

## Contexto

Três clientes B2B precisam ser avisados quando o status de um pedido muda. A mudança acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação que já atualiza `orders`, grava `order_status_history` e, conforme a transição, movimenta o estoque ([09:04] Bruno).

Duas perguntas precisavam de resposta: onde registrar que há algo a notificar, e como garantir que o registro nunca divirja do status do pedido. O projeto não tem fila, broker nem mecanismo de eventos, e o time é pequeno ([09:07] Diego).

## Decisão

Registrar o evento em uma tabela `webhook_outbox`, no MySQL existente, **dentro da mesma transação** que muda o status.

- Se a transação commita, o evento existe. Se sofre rollback, o evento some junto ([09:06] Diego).
- Se a inserção na outbox falhar, a mudança de status também é revertida ([09:40] Bruno).
- O envio HTTP nunca ocorre na transação: é feito depois, por um worker ([ADR-005](ADR-005-worker-separado-em-polling.md)).
- A inserção é feita por `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação corrente. O repository de webhooks não é injetado no `OrderService` ([09:41] Bruno e Diego).
- A chave primária é UUID, como nas demais entidades de `prisma/schema.prisma` ([09:51] Larissa).

## Alternativas Consideradas

### Chamada HTTP síncrona no service de pedidos
Não exigiria tabela nem processo novo. Descartada porque um cliente lento travaria mudanças de status de outros pedidos, e um cliente fora do ar deixaria a pergunta sem boa resposta: reverter a mudança de status por causa de uma notificação? ([09:04] Bruno)

### Redis Streams ou equivalente
Daria uma fila dedicada. Descartada porque exige subir e operar mais infraestrutura, o que foi considerado overengineering para o tamanho do time ([09:07] Larissa e Diego).

## Consequências

**Positivas**
- Atomicidade entre status e evento, sem coordenação entre sistemas distintos.
- Nenhuma infraestrutura nova.
- O histórico de eventos fica consultável por SQL.

**Negativas**
- A transação de `changeStatus`, já considerada pesada, ganha uma leitura (webhooks interessados) e uma ou mais inserções.
- Um defeito no módulo de webhooks passa a poder impedir uma mudança de status.
- A tabela cresce continuamente. O arquivamento de linhas entregues (cerca de 30 dias) ficou fora desta feature ([09:08] Diego).

**Trade-off:** aceitamos acoplar a escrita do evento à transação de pedidos, e a carga extra no MySQL, em troca de nunca haver status alterado sem evento registrado.
