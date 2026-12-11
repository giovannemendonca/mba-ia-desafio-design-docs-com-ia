# ADR-007: Payload renderizado como snapshot na inserção da outbox

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:52] Bruno)
- **Decisores:** Larissa, Diego, Bruno

## Contexto

O evento precisa descrever o pedido. É possível guardar só o `order_id` e montar o payload na hora do envio, ou guardar o payload já montado.

## Decisão

Guardar o **payload renderizado na inserção** (snapshot), de modo que o evento reflita o estado do pedido no momento da mudança de status ([09:52] Larissa, [09:52] Diego).

O payload é um JSON enxuto com `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`. **Não inclui itens**; quem precisar de detalhes consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno). O limite é de **64 KB**; acima disso o envio falha com erro, sem truncar ([09:23] Sofia, [09:24] Diego, [09:24] Larissa).

## Alternativas Consideradas

1. **Guardar só o `order_id` e renderizar no envio.** Descartada: se o pedido mudar entre a inserção e o envio, o evento reflete um estado posterior ao da mudança, o que gera "caso esquisito" ([09:52] Larissa).

## Consequências

**Positivas**
- O evento é imutável e reproduzível no retry e no replay da DLQ.
- O worker não precisa consultar `orders`, o que reduz carga no banco transacional.

**Negativas / trade-offs**
- A tabela guarda uma cópia dos dados do pedido (mais armazenamento).
- Mudanças futuras no formato do payload não afetam eventos já enfileirados, que seguem no formato antigo.
