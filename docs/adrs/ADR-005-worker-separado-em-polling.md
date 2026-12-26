# ADR-005: Worker em processo separado com polling de 2 segundos

## Status

Aceito. Decidido em [09:10] Larissa (polling) e [09:11] Diego (processo separado).

## Contexto

Com os eventos na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa lê-los e enviá-los. Os clientes consideram "tempo real" qualquer atraso abaixo de 10 segundos ([09:02] Marcos). Hoje o projeto tem um único processo, iniciado por `src/server.ts`.

## Decisão

- Rodar o envio em um **processo Node separado**, com entry point `src/worker.ts` e script `npm run worker` ([09:11] Larissa). A lógica fica no módulo, em `src/modules/webhooks/webhook.processor.ts` ([09:28] Bruno). Os dois arquivos ainda não existem e serão criados na implementação.
- Consultar a outbox **a cada 2 segundos**, em batches pequenos, dos eventos mais antigos para os mais novos ([09:08] e [09:09] Diego).
- Usar o mesmo banco e a mesma `DATABASE_URL`, com instância própria de `PrismaClient` ([09:30] Bruno).
- Operar com **uma única instância** do worker. A ordem segue `created_at` e vale por pedido, não globalmente ([09:12] Diego, [09:13] Larissa).

## Alternativas Consideradas

### Trigger de banco para reagir na hora
Evitaria a espera do polling. Descartada: o MySQL não tem equivalente ao `NOTIFY/LISTEN` do Postgres. Uma trigger só executa SQL, e avisar um processo externo exigiria improviso, como escrever em arquivo ou bater em um endpoint ([09:09] Diego).

### Worker dentro do processo da API
Dispensaria um segundo processo no deploy. Descartada porque um reinício da API derrubaria o worker junto ([09:11] Diego).

### Vários workers em paralelo
Aumentaria a vazão. Adiada: perde-se a garantia de ordem. Se for preciso escalar, as opções citadas são particionar por `order_id` ou usar lock pessimista ([09:12] e [09:13] Diego).

## Consequências

**Positivas**
- API e envio falham e reiniciam de forma independente.
- O polling acrescenta no máximo cerca de 2 s, dentro do limite de 10 s.
- Um único worker dispensa coordenação entre consumidores.

**Negativas**
- Mais um processo para implantar e monitorar. Se ele parar, os eventos se acumulam sem erro visível na API.
- Consultas ao banco a cada 2 s mesmo sem eventos.
- Com processamento sequencial e timeout de 10 s ([09:42] Diego), poucos endpoints lentos podem atrasar os demais além de 10 s. A mitigação está em aberto no [RFC](../RFC.md#questões-em-aberto).

**Trade-off:** preferimos previsibilidade e ordem por pedido à vazão e à menor latência possível.
