# ADR-004: Garantia at-least-once com X-Event-Id

## Status

Aceito. Decidido em [09:26] Larissa.

## Contexto

O worker faz uma chamada HTTP e depois registra o resultado no banco. Se o cliente processar a requisição e a resposta se perder, ou se o worker cair antes de gravar o sucesso, não há como distinguir "não chegou" de "chegou e não soubemos". Era preciso definir qual garantia oferecer.

## Decisão

Garantir entrega **at-least-once**. O mesmo evento pode chegar mais de uma vez ([09:24] Diego).

- Cada evento recebe um UUID ao entrar na outbox, enviado no header `X-Event-Id` ([09:25] Diego).
- O identificador não muda entre reenvios nem no replay a partir da DLQ. Sem isso, o cliente não conseguiria deduplicar.
- A deduplicação é responsabilidade do cliente, e isso será destacado no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

### Exactly-once
Livraria o cliente de deduplicar. Descartada por exigir coordenação dos dois lados, com complexidade muito maior. At-least-once com identificador "resolve 99% dos casos" e é o que Stripe e GitHub fazem ([09:25] Diego).

### At-most-once (enviar uma vez, sem reenvio)
Eliminaria duplicatas. É uma alternativa plausível, não levantada na reunião, e incompatível com a política de reenvio do [ADR-002](ADR-002-retry-com-backoff-e-dlq.md), pois perderia eventos a cada indisponibilidade.

## Consequências

**Positivas**
- Nenhum evento é descartado por dúvida sobre a entrega.
- O worker pode ser reiniciado a qualquer momento: basta reenviar o que ficou sem confirmação.

**Negativas**
- O cliente que não deduplicar pode processar o mesmo evento duas vezes. Sofia apontou essa transferência de responsabilidade ([09:25] Sofia).
- A integração passa a depender de documentação clara.

**Trade-off:** transferimos a deduplicação ao cliente em troca de um protocolo simples e sem perda.
