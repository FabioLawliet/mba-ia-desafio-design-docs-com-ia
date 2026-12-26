# ADR-003: Autenticação HMAC-SHA256 com secret por endpoint

## Status

Aceito. Decidido em [09:22] Sofia. A implementação passa por revisão de segurança antes do deploy ([09:46] Sofia).

## Contexto

Os webhooks levam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa confirmar que a requisição partiu de nós e que o conteúdo não foi adulterado ([09:19] Sofia). Também já houve cliente que vazou secret em log de aplicação ([09:22] Diego), portanto o vazamento de uma secret precisa ter alcance limitado e correção simples.

## Decisão

- Assinar o **corpo** da requisição com HMAC-SHA256 e enviar a assinatura no header `X-Signature` ([09:20] e [09:22] Sofia).
- Gerar **uma secret por endpoint** de webhook, do nosso lado, devolvida na criação ([09:21] Sofia, [09:31] Marcos).
- Permitir rotação pela API. A secret anterior continua válida por **24 horas** em paralelo e depois expira ([09:21] Sofia).

Durante a janela de 24 h, o worker não sabe se o cliente já migrou. Para que as duas secrets sejam de fato válidas, `X-Signature` leva as duas assinaturas nesse período. O formato está no [FDD](../FDD.md#assinatura) e é um detalhamento nosso, sujeito à revisão da Sofia.

## Alternativas Consideradas

### Secret global da plataforma
Bastaria guardar e distribuir um valor. Descartada: "se vaza uma, vaza tudo" ([09:21] Sofia).

### Rotação com troca imediata
Alternativa plausível, não levantada na reunião. Encerraria na hora a validade de uma secret vazada, mas não atende ao requisito de dar tempo para o cliente migrar seus sistemas ([09:21] Sofia): toda entrega seria rejeitada até que ele atualizasse a configuração.

## Consequências

**Positivas**
- Autenticidade e integridade verificáveis com bibliotecas comuns em qualquer linguagem.
- Um vazamento afeta um único endpoint.
- Rotação sem interromper a integração.

**Negativas**
- A secret precisa ser recuperável para assinar, então não pode ser guardada como hash, ao contrário de `passwordHash` em `prisma/schema.prisma`. A forma de proteção em repouso não foi discutida e está em aberto no [RFC](../RFC.md#questões-em-aberto).
- Uma secret vazada continua aceita por até 24 h após a rotação.
- A assinatura cobre só o corpo. `X-Timestamp` não é protegido, o que limita seu uso contra replay attack.

**Trade-off:** aceitamos administrar várias secrets e uma janela de validade dupla em troca de isolamento entre endpoints e rotação sem parada.
