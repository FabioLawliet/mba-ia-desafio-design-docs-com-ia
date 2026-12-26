# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos**, produzido a partir da transcrição de uma reunião técnica e do código de um Order Management System (OMS).

Enunciado original: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa com um OMS em produção decidiu, em uma call de 55 minutos, como vai avisar clientes B2B sobre mudanças de status de pedidos. A única memória da decisão é a transcrição. O trabalho foi transformá-la em documentação que permita ao time começar a implementar: PRD, RFC, FDD, ADRs e um tracker que liga cada item à sua origem.

A dificuldade não está em resumir a conversa. Está em separar o que foi decidido do que foi descartado ou adiado, em confrontar as falas com o que o código realmente faz e em não preencher lacunas com invenções. Nenhum arquivo da aplicação foi alterado.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (app desktop, modelo Claude Opus 5.6) | Leitura da transcrição e do código, redação dos documentos e revisão cruzada |
| **Dois agentes revisores** (subagentes do Claude Code) | Um avaliou arquitetura e código, o outro fidelidade à transcrição e critérios de aceite. Depois, cada um contestou os achados do outro |
| **Script Python de verificação**, escrito pelo Claude Code | Conferência automática de citações, caminhos, links, seções e cobertura do tracker. Não faz parte da entrega |

## Workflow adotado

1. **Leitura integral** da transcrição e do código relevante: pedidos, erros, middlewares, configuração, schema do Prisma e testes.
2. **Triagem das falas** em decisões, requisitos, descartes, adiamentos e lacunas.
3. **Confronto com o código**, para achar onde uma fala não funcionaria como dita.
4. **ADRs**, que fixaram as decisões e as alternativas descartadas.
5. **RFC**, com a proposta e as questões em aberto.
6. **FDD**, com o detalhamento sobre as decisões já fechadas.
7. **PRD**, consolidado em linguagem de produto.
8. **Tracker**, a partir dos documentos prontos.
9. **Verificação** automática e pela checklist do enunciado.
10. **Revisão por dois agentes**, com debate entre eles, seguida das correções.

Dois princípios guiaram a redação. Cada documento responde a uma pergunta e aponta para os outros em vez de repeti-los. E o que a reunião não definiu, mas a implementação exige, aparece rotulado como detalhamento derivado (`DER-nn` no FDD), nunca como decisão da reunião.

## Prompts customizados

O ponto de partida foi o enunciado completo do desafio, entregue ao Claude Code com o endereço do fork.

Os três primeiros prompts abaixo foram redigidos pelo Claude Code e resumem o roteiro que ele seguiu em cada etapa. Não foram enviados como mensagens separadas, mas podem ser reutilizados assim. O quarto partiu de um pedido meu e foi de fato enviado aos agentes revisores.

**Triagem da transcrição**

```text
Leia TRANSCRICAO.md inteira e classifique cada ponto técnico ou de produto em
uma única categoria:

- DECISÃO: alguém propôs e o grupo confirmou
- REQUISITO: comportamento pedido explicitamente
- DESCARTADO: alternativa rejeitada, com o motivo dito na reunião
- ADIADO: deixado para outra fase ou para "observar"
- LACUNA: necessário para implementar, mas ninguém definiu

Para cada item, informe [hh:mm] Nome. Se um ponto muda durante a conversa,
vale a última posição confirmada (exemplo: a origem do customer_id).
Não complete lacunas com boas práticas: apenas liste-as.
```

**Confronto entre reunião e código**

```text
Para cada decisão que cita ou afeta o código existente, abra o arquivo
correspondente e responda:

1. O código se comporta como a pessoa afirmou?
2. A classe, função ou middleware citado aceita o uso proposto sem alteração?
3. Que comportamento atual quebraria ou enfraqueceria a decisão?

Verifique em especial: classes de erro e seus códigos, conversão de erros de
validação, campos ocultados no log, relação entre User e Customer, quem pode
obter a role ADMIN e operações que apagam pedidos.
Cite arquivo e trecho. Não proponha mudanças em src/.
```

**Auditoria contra alucinações**

```text
Revise PRD, RFC, FDD e ADRs como um revisor cético. Para cada item com ID:

- Aponte a fala ou o arquivo que o sustenta.
- Se a origem apenas motiva o item, sem defini-lo, marque-o como
  "Detalhamento derivado".
- Se não há origem, remova-o.

Depois confira se algo descartado ou adiado aparece como requisito, se dois
documentos se contradizem e se algum repete o conteúdo de outro.
```

**Revisão por dois agentes**

Meu pedido:

```text
Criar 2 agentes especialistas nesse tipo de tarefa e pedir para ambos discutirem
o que foi implementado e validar se há algo errado ou algo que poderia ter sido
feito de forma melhor.
```

Trecho do que o Claude Code enviou ao revisor técnico:

```text
- O desenho funciona? Procure condições de corrida, perda ou duplicação de
  eventos, estados presos, falhas na máquina de estados da outbox, no retry
  (contagem e intervalos), na DLQ, no replay, na rotação de secret, nos índices,
  tipos e transações Prisma/MySQL.
- As afirmações sobre o código existente e sobre o comportamento de Prisma,
  MySQL, Node e Pino são verdadeiras? Verifique em vez de supor.

Seja cético, mas não fabrique problemas: se algo está certo, não force um achado.
```

## Iterações e ajustes

Foram quatro ciclos principais: confronto da transcrição com o código, redação com correções, verificação automática, e revisão por dois agentes com nova rodada de correções.

### Descobertas ao confrontar a reunião com o código

1. **"Cinco tentativas" não fechava a conta.** Com cinco chamadas ao todo, o intervalo de 12 horas nunca seria usado e a janela cairia de quase 15 horas para 2 h 36 min. Os documentos adotam cinco **reenvios** após o envio inicial, e o RFC pede confirmação.
2. **Reuso de erros "sem mudar nada" não era bem assim.** `NotFoundError` fixa o código `NOT_FOUND`, e o middleware de validação transforma tudo em `VALIDATION_ERROR`. Os códigos pedidos na reunião exigiram um desenho específico no FDD.
3. **A exigência de `ADMIN` no replay podia ser contornada.** O cadastro de usuários é público e aceita `role: "ADMIN"`. Virou questão em aberto no RFC e risco no PRD.
4. **O limite de 64 KB podia bloquear pedidos.** Verificado na inserção, um payload grande reverteria a mudança de status. A verificação foi para o worker, e a coluna é `MediumText`.

### Erros da IA corrigidos

1. **Evento preso ou reenviado sem fim.** O FDD só recuperava envios interrompidos quando o worker reiniciava, e sem contar a tentativa. A primeira correção sugerida por um dos agentes criaria um reenvio a cada 2 segundos, sem limite, o que os dois perceberam no debate. Agora a tentativa é contada antes do envio, e a recuperação ocorre a cada ciclo.
2. **Interpretação apresentada como decisão.** PRD e FDD tratavam os cinco reenvios como algo dito na reunião. A frase "não vamos botar nada novo", sobre o logger, foi usada como se valesse para qualquer dependência. Os textos ganharam ressalvas, e o tracker, os tipos corretos.
3. **Secret exposta em log.** A regra de ocultação proposta não cobria o campo na raiz do objeto, o que um teste com o Pino confirmou.
4. **Métrica de atraso errada, duas vezes.** Primeiro, por usar a tentativa de número 1, contagem que o replay reinicia. Depois, por gravar o horário do fim do envio em vez do início.
5. **Prazo de validade da secret.** Uma segunda rotação encurtava as 24 horas decididas, sem que o FDD avisasse. O caso foi sinalizado e levado ao RFC.
6. **Arquivos futuros pareciam existentes.** A verificação de caminhos apontou `src/worker.ts` e arquivos do módulo novo. Os textos agora dizem que eles serão criados.

Nem toda sugestão foi aceita. O envio em paralelo entre clientes ficou como recomendação no RFC, e não como definição do FDD, porque o time não tomou essa decisão.

## Como navegar a entrega

| Ordem | Documento | Pergunta que responde |
| --- | --- | --- |
| 1 | [docs/PRD.md](docs/PRD.md) | Por que e o quê? |
| 2 | [docs/RFC.md](docs/RFC.md) | Como pretendemos resolver, e o que está em aberto? |
| 3 | [docs/adrs/](docs/adrs/README.md) | Por que decidimos exatamente assim? |
| 4 | [docs/FDD.md](docs/FDD.md) | Como construir, em detalhe? |
| 5 | [docs/TRACKER.md](docs/TRACKER.md) | De onde veio cada coisa? |

A fonte de tudo é a [TRANSCRICAO.md](TRANSCRICAO.md). Com pouco tempo, leia o resumo do RFC e suas questões em aberto.

**ADRs**

- [ADR-001: Padrão Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Retry com backoff exponencial e DLQ](docs/adrs/ADR-002-retry-com-backoff-e-dlq.md)
- [ADR-003: HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-003-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-004: At-least-once com X-Event-Id](docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
- [ADR-005: Worker separado em polling](docs/adrs/ADR-005-worker-separado-em-polling.md)
- [ADR-006: Reuso dos padrões do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload e filtro na inserção](docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md)
