# ADR-005: Entrega at-least-once com X-Event-Id para deduplicação

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:26] Larissa)
- **Decisores:** Diego, Larissa, Sofia, Marcos

## Contexto

Com retry ([ADR-003](ADR-003-retry-backoff-e-dlq.md)), o mesmo evento pode chegar ao cliente mais de uma vez, por exemplo quando o cliente processa mas a resposta se perde. É preciso escolher a garantia de entrega.

## Decisão

- Garantir **at-least-once**: o cliente pode receber o mesmo evento duas vezes e deve estar preparado ([09:24] Diego).
- Cada evento carrega um **UUID gerado quando entra na outbox**, enviado no header **`X-Event-Id`**; o cliente deduplica por esse valor ([09:25] Diego).
- A responsabilidade de deduplicar é do cliente e será destacada no portal de desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

1. **Exactly-once.** Descartada: exigiria coordenação entre os dois lados e é muito mais complexa; at-least-once com `event_id` resolve cerca de 99% dos casos, como fazem Stripe e GitHub ([09:25] Diego).

## Consequências

**Positivas**
- Modelo simples, alinhado com o padrão de mercado.
- O `event_id` também serve para rastrear um evento nos logs e na tabela de entregas.

**Negativas / trade-offs**
- Transfere ao cliente a responsabilidade de idempotência ([09:25] Sofia).
- Exige documentação clara no portal de desenvolvedor para não gerar processamento duplicado nos clientes.
