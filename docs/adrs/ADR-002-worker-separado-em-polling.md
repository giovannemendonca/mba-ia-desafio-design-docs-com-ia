# ADR-002: Worker em processo separado com polling de 2 segundos

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:10] Larissa e [09:11] Diego)
- **Decisores:** Larissa, Diego, Bruno

## Contexto

Com a outbox definida ([ADR-001](ADR-001-outbox-no-mysql.md)), é preciso decidir como o processo de entrega descobre eventos novos e onde ele roda. O requisito dos clientes é "abaixo de 10 segundos" ([09:02] Marcos).

## Decisão

- O worker faz **polling em loop a cada 2 segundos**, buscando os eventos pendentes mais antigos ([09:09] Diego). A latência mínima no pior caso é de 2 segundos, aceita pelo time ([09:10] Larissa).
- O worker roda como **processo separado da API**, em uma nova entry-point `worker.ts` (a criar, ao lado de `src/server.ts`) com o script `npm run worker`; a lógica fica em `webhook.worker.ts` ou `webhook.processor.ts`, dentro do novo módulo `webhooks` ([09:11] Larissa, [09:28] Bruno).
- O worker usa o mesmo banco e a mesma stack, mas **instancia seu próprio `PrismaClient`**, porque o cliente é por processo ([09:30] Bruno).
- Há **um único worker**. A ordenação é implícita por `created_at` da outbox e vale por `order_id`, não globalmente ([09:12] Diego, [09:13] Larissa).

## Alternativas Consideradas

1. **Trigger de banco para notificar o worker.** Descartada: o MySQL não tem listener nativo como o `LISTEN/NOTIFY` do Postgres, e a trigger só executa SQL, então avisar um processo externo exigiria improviso ([09:09] Diego).
2. **Worker dentro da mesma instância da API.** Descartada: se a API reinicia, o worker é perdido ([09:11] Diego).
3. **Vários workers em paralelo.** Adiada: perde a garantia de ordem; particionar por `order_id` ou usar lock pessimista fica para o futuro ([09:12] Diego, [09:13] Diego).

## Consequências

**Positivas**
- Simples de implementar e de operar; o processo de entrega reinicia de forma independente da API.
- Atende ao requisito de 10 segundos com folga.

**Negativas / trade-offs**
- Latência mínima de até 2 segundos e consultas periódicas ao banco mesmo sem eventos.
- Limitação conhecida: sem garantia de ordem global e sem escala horizontal do worker ([09:13] Larissa).
- É necessário gerenciar um segundo processo (script, deploy e shutdown), a exemplo de `src/server.ts`.
