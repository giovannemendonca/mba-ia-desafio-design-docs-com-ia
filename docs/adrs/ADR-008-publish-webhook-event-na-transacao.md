# ADR-008: Publicação do evento dentro da transação de `changeStatus` e filtro na inserção

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:41] Diego e [09:34] Bruno)
- **Decisores:** Bruno, Diego, Larissa

## Contexto

A garantia da outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) só vale se a inserção do evento acontecer **dentro** da mesma transação que muda o status. O ponto de integração é `OrderService.changeStatus` em `src/modules/orders/order.service.ts`, cuja transação hoje atualiza a ordem (linha 158), grava o histórico (linhas 159-167) e ajusta o estoque.

## Decisão

- Criar a função **`publishWebhookEvent(tx, order, fromStatus, toStatus)`**, que recebe o `tx` (`Prisma.TransactionClient`) da transação corrente, e chamá-la em `changeStatus` logo depois do registro no histórico ([09:41] Bruno, [09:41] Diego). Não se injeta o repository inteiro de webhooks no `OrderService`.
- Se a inserção na outbox falhar, a transação inteira sofre rollback: não pode haver mudança de status sem evento ([09:40] Bruno, [09:41] Diego).
- O **filtro por eventos** acontece na inserção: se nenhum webhook ativo do cliente quer aquele status, nenhuma linha é inserida ([09:33] Marcos, [09:34] Bruno, [09:34] Diego).

## Alternativas Consideradas

1. **Injetar o `WebhookRepository` no `OrderService`.** Descartada: acopla o módulo de pedidos a um repository inteiro quando basta uma função pura que recebe o `tx` ([09:41] Diego).
2. **Filtrar no momento do envio.** Descartada: grava linhas inúteis na outbox ([09:34] Bruno).
3. **Inserir a outbox fora da transação.** Descartada: perde a garantia de atomicidade ([09:41] Diego).

## Consequências

**Positivas**
- Atomicidade preservada com mudança mínima em `order.service.ts`.
- A outbox só recebe eventos que alguém quer receber.

**Negativas / trade-offs**
- A transação de `changeStatus`, já considerada pesada ([09:04] Bruno), ganha uma leitura de webhooks e uma ou mais escritas na outbox.
- Os testes de pedidos (`tests/orders.test.ts`) passam a exercitar também o caminho da outbox.
