# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:17] Larissa)
- **Decisores:** Larissa, Diego, Bruno, Marcos

## Contexto

Clientes podem ficar indisponíveis, inclusive por manutenção planejada de cerca de duas horas ([09:16] Diego). O sistema precisa reentregar sem deixar eventos pendurados para sempre.

## Decisão

- **5 tentativas** com **backoff exponencial de 1 min, 5 min, 30 min, 2 h e 12 h**, somando quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego, [09:17] Larissa).
- Esgotadas as tentativas, o evento é considerado falha permanente e vai para a **DLQ**, uma tabela separada `webhook_dead_letter` com payload, motivo da falha e timestamp ([09:18] Diego).
- O reprocessamento é **manual**, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego). O endpoint exige a role `ADMIN` e registra quem executou o replay ([09:36] Sofia, [09:36] Larissa).
- O timeout de cada chamada HTTP é de **10 segundos**; estourar o tempo conta como falha e agenda retry ([09:42] Diego).

## Alternativas Consideradas

1. **3 tentativas.** Descartada: uma indisponibilidade de manhã consumiria as três em cerca de 30 minutos e mataria o evento ([09:16] Diego).
2. **Retry indefinido com backoff.** Descartada: o evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego).
3. **Marcar como `falhou` na própria outbox, sem tabela separada.** Descartada: a leitura da outbox principal fica mais limpa com a DLQ à parte, que também serve de evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

**Positivas**
- Eventos de clientes que voltam em até cerca de 15 horas são recuperados sem intervenção.
- A outbox principal fica enxuta e a DLQ preserva a evidência de cada falha.

**Negativas / trade-offs**
- Um cliente fora do ar por mais de cerca de 15 horas só recebe o evento por replay manual ([09:17] Marcos aceitou esse limite).
- O replay manual depende de um operador `ADMIN`; não há reprocessamento automático da DLQ.
