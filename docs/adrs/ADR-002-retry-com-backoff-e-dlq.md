# ADR-002: Retry com backoff exponencial e Dead Letter Queue

## Status

Aceito. Política decidida em [09:17] Larissa. DLQ proposta em [09:18] Diego e confirmada no resumo de [09:48] Larissa.

## Contexto

Os endpoints dos clientes vão ficar indisponíveis em algum momento. Já houve cliente com duas horas de manutenção planejada ([09:16] Diego). Precisamos insistir o bastante para atravessar esse tipo de janela, sem manter eventos pendurados para sempre quando o cliente desapareceu.

## Decisão

Reenviar com intervalos crescentes e fixos. Esgotados os reenvios, mover o evento para uma tabela separada, `webhook_dead_letter`.

| Reenvio | Espera após a falha anterior | Tempo acumulado desde a 1ª falha |
| --- | --- | --- |
| 1 | 1 min | 1 min |
| 2 | 5 min | 6 min |
| 3 | 30 min | 36 min |
| 4 | 2 h | 2 h 36 min |
| 5 | 12 h | 14 h 36 min |

- A DLQ guarda payload, motivo da falha e timestamp ([09:18] Diego).
- O reprocessamento é manual, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego). Exige role `ADMIN` e registra em log quem executou ([09:36] Sofia).

### Interpretação de "5 tentativas"

A reunião fala em "5 tentativas" e lista cinco intervalos. Lemos como **cinco reenvios após o envio inicial**, ou seja, até seis chamadas HTTP. É a única leitura que usa os cinco intervalos e fecha com as "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Com cinco chamadas no total, o intervalo de 12 h nunca seria usado e a janela cairia para 2 h 36 min. O ponto está no [RFC](../RFC.md#questões-em-aberto) para confirmação.

## Alternativas Consideradas

### Três tentativas
Falharia mais cedo e liberaria a outbox antes. Descartada: três tentativas se esgotariam em cerca de 30 minutos, menos que uma manutenção planejada já observada ([09:16] Bruno e Diego).

### Retry indefinido com backoff
Nunca desistiria de um evento. Descartada porque um evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego).

### Marcar como falho na própria outbox, sem tabela de DLQ
Uma tabela a menos. Descartada em favor da separação, que mantém limpa a leitura da outbox e preserva evidência para debug e reprocessamento ([09:17] Larissa, [09:18] Diego).

## Consequências

**Positivas**
- Atravessa indisponibilidades de até 14 h 36 min sem intervenção.
- Toda falha definitiva fica registrada e pode ser reprocessada.

**Negativas**
- Um evento pode chegar muitas horas depois da mudança de status.
- Enquanto um evento aguarda reenvio, eventos posteriores do mesmo pedido podem ser entregues antes dele. A ordem por pedido ([ADR-005](ADR-005-worker-separado-em-polling.md)) só vale quando não há falhas.
- O replay depende de ação humana, e a reunião não definiu alerta nem consulta à DLQ.

**Trade-off:** trocamos entrega garantida a qualquer prazo por um ciclo de vida finito e previsível para cada evento.
