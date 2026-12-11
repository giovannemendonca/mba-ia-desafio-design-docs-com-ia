# ADR-001: Padrão Outbox no MySQL existente

- **Status:** Aceito
- **Data da decisão:** reunião técnica de webhooks (decidido em [09:08] Larissa)
- **Decisores:** Larissa, Diego, Bruno

## Contexto

Clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) precisam ser notificados quando o status de um pedido muda ([09:00] Marcos). Hoje a mudança acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126-178`), dentro de uma `prisma.$transaction` que atualiza `orders`, insere em `order_status_history` e movimenta o estoque de `products` ([09:04] Bruno).

Uma chamada HTTP dentro dessa transação travaria a mudança de status de outros pedidos quando um cliente fosse lento, e não há como desfazer a mudança se o cliente estiver fora do ar ([09:04] Bruno).

## Decisão

Adotar o **padrão Outbox no MySQL já existente**. Dentro da mesma transação que atualiza `orders` e `order_status_history`, o sistema insere o evento em uma tabela `webhook_outbox` ([09:06] Diego). Um worker separado lê a tabela e faz as chamadas HTTP (ver [ADR-002](ADR-002-worker-separado-em-polling.md)).

A tabela tem índice no campo de status (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at`; o worker lê só os pendentes, em lote pequeno ([09:08] Diego). A chave primária é UUID, como no resto do projeto ([09:51] Larissa).

## Alternativas Consideradas

1. **Disparo síncrono dentro do `OrderService`.** Descartada: o cliente lento bloqueia a transação e a queda do cliente obrigaria a escolher entre perder o evento e dar rollback na mudança de status ([09:04] Bruno, [09:06] Diego).
2. **Redis Streams ou fila equivalente.** Descartada: exige subir infraestrutura nova, e o time é pequeno, então Redis Cluster para isso seria superdimensionado ([09:07] Larissa, [09:07] Diego).

## Consequências

**Positivas**
- Atomicidade: se a transação principal confirma, o evento foi registrado; se faz rollback, o evento some junto ([09:06] Diego).
- Nenhuma infraestrutura nova: usa o MySQL e o `PrismaClient` já presentes (`src/config/database.ts`).

**Negativas / trade-offs**
- A tabela cresce e depende de índices e de arquivamento. O arquivamento de linhas entregues (cerca de 30 dias) fica **fora do escopo** desta feature ([09:08] Diego).
- O MySQL passa a servir também de fila, o que acopla a carga de entrega ao banco transacional.
