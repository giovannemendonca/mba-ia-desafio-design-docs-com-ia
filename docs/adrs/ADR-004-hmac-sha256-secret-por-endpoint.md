# ADR-004: Autenticação por HMAC-SHA256 com secret por endpoint e rotação

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:22] Sofia)
- **Decisores:** Sofia, Diego, Bruno, Larissa

## Contexto

Os eventos carregam dados de pedidos para um endpoint fora da infraestrutura da empresa. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado ([09:19] Sofia). Já houve cliente que vazou uma secret em log da própria aplicação ([09:22] Diego).

## Decisão

- Assinar o **corpo da requisição com HMAC-SHA256**, enviando a assinatura no header `X-Signature` ([09:20] Sofia).
- Cada endpoint de webhook tem **uma secret única**, gerada pela plataforma e devolvida na criação; não existe secret global ([09:21] Sofia, [09:31] Marcos).
- A secret é **rotacionável pela API**. Ao rotacionar, a secret antiga continua válida por **24 horas** em paralelo e depois deixa de valer ([09:21] Sofia).
- A URL cadastrada deve ser **`https`**; `http` é recusado com erro de validação no schema Zod. Isso é uma validação, não uma decisão arquitetural ([09:23] Sofia).
- Headers adicionais enviados em cada entrega: `X-Event-Id`, `X-Timestamp` (para o cliente detectar replay attack) e `X-Webhook-Id` ([09:44] Diego, [09:44] Sofia, [09:45] Diego).

## Alternativas Consideradas

1. **Secret global da plataforma.** Descartada: o vazamento de uma secret comprometeria todos os clientes ([09:21] Sofia).
2. **Sem assinatura, apenas HTTPS.** Não escolhida: HTTPS protege o transporte, mas não permite ao cliente comprovar a origem do payload (requisito de [09:19] Sofia).

## Consequências

**Positivas**
- Vazamento limitado a um endpoint e janela de migração de 24 horas na rotação.
- HMAC-SHA256 é padrão de mercado e todo cliente sério tem biblioteca para verificar ([09:20] Sofia).

**Negativas / trade-offs**
- A plataforma precisa guardar a secret de forma recuperável (não dá para guardar só um hash, pois ela assina cada envio), o que exige cuidado com logs e acesso ao banco.
- Durante o período de graça existem duas secrets válidas por endpoint, o que aumenta a complexidade do envio e da validação. Sofia revisa o código de segurança antes do deploy ([09:46] Sofia).
