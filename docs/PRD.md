# PRD: Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto da feature

O Order Management System (OMS) vai avisar clientes B2B, por webhook, sempre que o status de um pedido deles mudar. O cliente cadastra uma URL, escolhe quais status quer acompanhar e passa a receber uma chamada HTTP assinada a cada mudança, sem precisar consultar a API repetidamente.

Os webhooks são só de saída: o cliente recebe, não envia. A abordagem técnica está no [RFC](RFC.md), a especificação no [FDD](FDD.md) e as decisões nos [ADRs](adrs/README.md).

## Problema e motivação

Hoje, para saber se um pedido mudou, o cliente consulta `GET /orders` de tempos em tempos. A integração fica lenta e cara para ele.

Três clientes formalizaram o pedido na semana anterior à reunião: **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**. A Atlas indicou que pode migrar para um concorrente se não houver entrega até o fim do trimestre, e espera a feature para o fim de novembro.

## Público-alvo e cenários de uso

| Público | Necessidade |
| --- | --- |
| Cliente B2B integrado à API | Saber rapidamente que um pedido mudou de status |
| Usuário do OMS que representa o cliente | Cadastrar e manter os webhooks e consultar entregas |
| Administrador do OMS | Reprocessar notificações que falharam em definitivo |

**Cenários**

1. **Acompanhar a expedição.** O cliente cadastra um webhook só para `SHIPPED` e `DELIVERED`, e é avisado quando a mercadoria sai e quando chega.
2. **Investigar uma notificação.** O cliente consulta as últimas entregas e vê que seu endpoint respondeu com erro.
3. **Atravessar uma manutenção.** O sistema do cliente fica duas horas fora do ar. As notificações são reenviadas sem que ninguém precise agir.
4. **Trocar uma secret vazada.** O cliente pede uma nova secret e tem 24 horas para atualizar seus sistemas sem perder notificações.
5. **Recuperar uma falha definitiva.** O cliente ficou fora do ar por mais tempo que a janela de reenvio. Um administrador reprocessa o evento.

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar no que o cliente considera tempo real | Tempo entre a mudança de status e a primeira tentativa de envio, em operação normal (envio no ar e sem fila acumulada) | Menos de 10 segundos |
| PRD-OBJ-02 | Não perder notificações | Mudanças de status com webhook interessado e sem evento registrado | 0 |
| PRD-OBJ-03 | Atender quem pediu | Clientes solicitantes com webhook ativo e recebendo | 3 de 3 |
| PRD-OBJ-04 | Cumprir o prazo | Entrega em produção | 3 sprints, com a revisão de segurança |

A meta de PRD-OBJ-03 é formulação nossa: a reunião registra o pedido dos três clientes, não uma meta de adoção.

Também esperamos menos polling em `GET /orders`. Não definimos meta porque o volume atual não foi apresentado: convém medi-lo antes do lançamento.

## Escopo

### Incluso

- Cadastro, listagem, edição e remoção de webhooks pela API.
- Filtro por status em cada webhook.
- Notificação assinada a cada mudança de status.
- Reenvio automático e fila de falhas definitivas (DLQ), com reprocessamento manual.
- Rotação de secret com 24 horas de transição.
- Histórico das entregas recentes.

### Fora de escopo

| ID | Item | Situação |
| --- | --- | --- |
| PRD-FE-01 | Aviso por e-mail quando o webhook do cliente falha repetidamente | Adiado. Talvez na próxima fase, depois de medir o impacto |
| PRD-FE-02 | Painel visual para o cliente | Descartado nesta fase. É projeto separado do time de frontend |
| PRD-FE-03 | Limite de envios por cliente (rate limiting) | Adiado. Observar e decidir depois |
| PRD-FE-04 | Ordem global entre pedidos e vários workers | Adiado. Os clientes nunca pediram ordem global |
| PRD-FE-05 | Receber webhooks dos clientes | Fora. Os clientes só querem receber |
| PRD-FE-06 | Arquivamento de eventos já entregues | Fora desta feature |
| PRD-FE-07 | Itens do pedido na notificação | Descartado para manter a mensagem enxuta |

## Requisitos funcionais

| ID | Requisito |
| --- | --- |
| PRD-FR-01 | O usuário autenticado cadastra um webhook informando cliente, URL e lista de status de interesse |
| PRD-FR-02 | O sistema gera a secret do webhook e a devolve na criação |
| PRD-FR-03 | O usuário lista os webhooks de um cliente |
| PRD-FR-04 | O usuário edita um webhook |
| PRD-FR-05 | O usuário remove um webhook |
| PRD-FR-06 | Cada webhook recebe apenas os status que escolheu. Sem webhook interessado, nenhum evento é gerado |
| PRD-FR-07 | Toda mudança de status de interesse gera uma notificação com identificação do pedido, status anterior e novo, cliente, valor total e horário |
| PRD-FR-08 | A notificação reflete o pedido no momento da mudança, mesmo que ele mude antes do envio |
| PRD-FR-09 | Cada notificação leva um identificador único do evento, para o cliente descartar repetições, e o identificador do webhook |
| PRD-FR-10 | Cada notificação é assinada, para o cliente confirmar origem e integridade |
| PRD-FR-11 | O usuário solicita uma nova secret, e a anterior continua válida por 24 horas |
| PRD-FR-12 | O sistema reenvia notificações que falharam: cinco reenvios, em 1 min, 5 min, 30 min, 2 h e 12 h. É a nossa leitura das "5 tentativas" da reunião, a confirmar ([RFC, questão 4](RFC.md#questões-em-aberto)) |
| PRD-FR-13 | Esgotados os reenvios, a notificação vai para a DLQ, com conteúdo, motivo e horário |
| PRD-FR-14 | Um administrador reprocessa um item da DLQ, e o sistema registra quem o fez |
| PRD-FR-15 | O usuário consulta as últimas 100 entregas de um webhook, com resultado, conteúdo, resposta e tempo de resposta |

## Requisitos não funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| PRD-NFR-01 | Latência | Primeira tentativa em menos de 10 s. A consulta a cada 2 s consome no máximo cerca de 2 s desse limite |
| PRD-NFR-02 | Consistência | Mudança de status e registro do evento são atômicos |
| PRD-NFR-03 | Entrega | At-least-once: o cliente pode receber o mesmo evento mais de uma vez |
| PRD-NFR-04 | Ordem | Por pedido, enquanto houver um único worker e não houver reenvios. Sem ordem global |
| PRD-NFR-05 | Segurança | HMAC-SHA256 com secret única por webhook |
| PRD-NFR-06 | Segurança | Só URLs https são aceitas |
| PRD-NFR-07 | Segurança | Reprocessamento da DLQ restrito à role `ADMIN`. Demais operações, a qualquer usuário autenticado, por enquanto |
| PRD-NFR-08 | Desempenho | Resposta do cliente em até 10 s. Acima disso conta como falha |
| PRD-NFR-09 | Limite | Notificações acima de 64 KB geram erro e não são enviadas nem truncadas |
| PRD-NFR-10 | Disponibilidade | O envio roda separado da API: um reinício da API não o interrompe |
| PRD-NFR-11 | Manutenção | Reuso dos padrões do projeto, sem infraestrutura nova |

## Decisões e trade-offs principais

| Decisão | O que ganhamos | O que aceitamos | Detalhe |
| --- | --- | --- | --- |
| Outbox no MySQL | Nenhuma mudança de status sem evento | Mais trabalho na transação de pedidos | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Cinco reenvios e DLQ | Cobertura de quase 15 h de indisponibilidade | Depois disso, ação manual | [ADR-002](adrs/ADR-002-retry-com-backoff-e-dlq.md) |
| Secret por webhook | Um vazamento afeta um só endpoint | Mais secrets para administrar | [ADR-003](adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once | Simplicidade e nenhuma perda | O cliente precisa deduplicar | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| Worker único em polling | Ordem por pedido e operação simples | Até 2 s de espera e vazão limitada | [ADR-005](adrs/ADR-005-worker-separado-em-polling.md) |
| Reuso dos padrões | Consistência e menor custo | Sem ferramentas especializadas | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Conteúdo fixado na mudança | Registro fiel do que ocorreu | Mais armazenamento | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) |

## Dependências

| ID | Dependência | Responsável |
| --- | --- | --- |
| PRD-DEP-01 | Revisão de segurança de HMAC e geração de secret, com pelo menos dois dias úteis antes do deploy | Sofia |
| PRD-DEP-02 | Documentação no portal do desenvolvedor, com destaque para duplicatas | Marcos |
| PRD-DEP-03 | Confirmação do prazo com a Atlas | Marcos |
| PRD-DEP-04 | Sessão de revisão do design antes de codar | Larissa, Bruno e Diego |
| PRD-DEP-05 | Alteração no módulo de pedidos, em `changeStatus` | Bruno |
| PRD-DEP-06 | Respostas às [questões em aberto do RFC](RFC.md#questões-em-aberto) | Revisores do RFC |

## Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| PRD-RISCO-01 | Atraso leva a Atlas a migrar para o concorrente | Média | Alto | Estimativa de três sprints já com a revisão. Revisão de segurança agendada desde o início |
| PRD-RISCO-02 | Cliente não trata duplicatas e processa um evento duas vezes | Média | Médio | Destaque no portal e identificador único em todo envio |
| PRD-RISCO-03 | Um cliente com endpoint lento atrasa as notificações dos demais | Alta | Alto | Limite de 10 s por chamada, medição do atraso e decisão sobre paralelismo no RFC |
| PRD-RISCO-04 | Usuário de um cliente acessa webhooks de outro, pois o login não é vinculado a cliente | Média | Alto | Decisão de Sofia e Marcos antes do lançamento |
| PRD-RISCO-05 | Restrição a `ADMIN` contornada, pois o cadastro público de usuários aceita essa role | Média | Alto | Decisão da Sofia antes do lançamento ([RFC, questão 2](RFC.md#questões-em-aberto)). A correção fica no módulo de autenticação, fora desta feature |
| PRD-RISCO-06 | Cliente com muitos pedidos recebe uma rajada de chamadas | Média | Médio | Medir envios por minuto e decidir sobre rate limiting |
| PRD-RISCO-07 | Cliente não percebe que seu webhook está falhando, já que não há aviso | Média | Médio | Histórico de entregas e orientação no portal |

Probabilidade e impacto são avaliação nossa na redação deste documento. A reunião não os classificou.

## Critérios de aceitação

| ID | Critério | Requisitos |
| --- | --- | --- |
| PRD-CA-01 | Um webhook para `SHIPPED` e `DELIVERED` recebe só esses dois status | FR-01, FR-06 |
| PRD-CA-02 | A notificação chega em menos de 10 s, em operação normal e com o endpoint do cliente saudável. Manter isso quando outro cliente está lento depende da [questão 5 do RFC](RFC.md#questões-em-aberto) | NFR-01 |
| PRD-CA-03 | Após duas horas de indisponibilidade do cliente, as notificações do período são entregues sem ação manual | FR-12 |
| PRD-CA-04 | Uma notificação com reenvios esgotados aparece na DLQ e pode ser reprocessada só por administrador | FR-13, FR-14 |
| PRD-CA-05 | O cliente valida a assinatura com a secret recebida no cadastro | FR-02, FR-10 |
| PRD-CA-06 | Após a rotação, as duas secrets funcionam por 24 h, e depois só a nova | FR-11 |
| PRD-CA-07 | Cadastro com URL http é recusado com mensagem clara | NFR-06 |
| PRD-CA-08 | O histórico mostra resultado, conteúdo, resposta e tempo de cada entrega | FR-15 |
| PRD-CA-09 | A revisão de segurança está concluída antes do deploy | DEP-01 |

Os critérios técnicos estão no [FDD](FDD.md#critérios-de-aceite-técnicos).

## Estratégia de testes e validação

- **Automatizados:** testes de integração com Vitest e Supertest, contra MySQL, como em `tests/orders.test.ts`. Cobrem o CRUD, as permissões, a atomicidade com a mudança de status e os efeitos existentes sobre estoque.
- **Ponta a ponta:** um servidor de teste faz o papel do cliente e simula sucesso, erro, lentidão e queda. O tempo é controlado no teste para percorrer os cinco reenvios sem esperar 14 horas.
- **Segurança:** revisão da Sofia sobre assinatura, geração e rotação de secret.
- **Validação com clientes:** acompanhar os três solicitantes nas primeiras integrações, com as métricas de atraso, taxa de sucesso e itens na DLQ.
