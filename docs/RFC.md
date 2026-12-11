# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Giovanne Mendonça (a partir da reunião técnica e do código do OMS) |
| **Status** | Em revisão |
| **Data** | 2026-12-11 |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B por **webhooks de saída** sempre que o status de um pedido mudar. O evento é gravado em uma tabela **outbox no MySQL existente, dentro da mesma transação** da mudança de status. Um **worker em processo separado** lê a outbox por polling a cada 2 segundos e envia o evento por HTTPS assinado com **HMAC-SHA256** (uma secret por endpoint). Falhas são reenviadas com **backoff exponencial em 5 tentativas** e, esgotadas, vão para uma **DLQ** reprocessável por um administrador. A garantia é **at-least-once**, com `X-Event-Id` para o cliente deduplicar. A solução reaproveita os padrões do projeto e não adiciona infraestrutura nova. Estimativa: três sprints, incluindo a revisão de segurança.

## 2. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser avisados quando o status dos pedidos muda. Hoje consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara para eles, e a Atlas sinalizou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre. Para os clientes, "tempo real" significa menos de 10 segundos.

A aplicação atual (Node.js, TypeScript, Express e Prisma sobre MySQL) não tem eventos, filas nem webhooks. A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), numa única transação que atualiza o pedido, grava o histórico e ajusta o estoque. O fluxo é só de saída: os clientes não enviam webhooks para a plataforma.

## 3. Proposta técnica

Visão geral (detalhes de implementação ficam no [FDD](FDD.md)):

```
changeStatus ──(mesma transação)──► orders + order_status_history + webhook_outbox
                                                         │
                       worker (processo separado, polling 2 s)
                                                         │  HTTPS + HMAC-SHA256
                                                         ▼
                                                 endpoint do cliente
                       falha ► retry 1m/5m/30m/2h/12h ► DLQ ► replay manual (ADMIN)
```

Pontos centrais da proposta:

1. **Outbox transacional no MySQL** ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)) e **publicação dentro da transação de `changeStatus`**, com filtro por status na inserção ([ADR-008](adrs/ADR-008-publish-webhook-event-na-transacao.md)).
2. **Worker separado em polling de 2 s**, com um único worker e ordem garantida apenas por pedido ([ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).
3. **Retry com backoff e DLQ** em tabela própria, com replay manual restrito a `ADMIN` ([ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md)).
4. **Autenticação por HMAC-SHA256**, secret por endpoint e rotação com 24 h de convivência ([ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md)).
5. **Entrega at-least-once** com `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)) e **payload em snapshot** ([ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)).
6. **Novo módulo `webhooks`** (a criar em `modules/`, ao lado de `orders`) seguindo os padrões existentes, com erros `WEBHOOK_*` ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)).

## 4. Alternativas consideradas

| ID | Alternativa | Por que foi descartada |
|---|---|---|
| RFC-ALT-01 | Disparo HTTP síncrono dentro do `OrderService` | Cliente lento trava a transação de status; se o cliente cai, não há como desfazer a mudança de status ([09:04] Bruno). |
| RFC-ALT-02 | Redis Streams ou fila equivalente | Exige infraestrutura nova; para um time pequeno seria superdimensionado ([09:07] Larissa, [09:07] Diego). |
| RFC-ALT-03 | Trigger de banco para acordar o worker | O MySQL não tem listener nativo; a trigger não notifica processo externo ([09:09] Diego). |
| RFC-ALT-04 | Retry indefinido com backoff | O evento ficaria pendurado para sempre se o cliente sumisse ([09:15] Diego). |
| RFC-ALT-05 | Apenas 3 tentativas | Uma indisponibilidade de manhã esgotaria as tentativas em cerca de 30 minutos ([09:16] Diego). |
| RFC-ALT-06 | Exactly-once | Exige coordenação dos dois lados e é muito mais complexo ([09:25] Diego). |

## 5. Questões em aberto

| ID | Questão | Situação na reunião |
|---|---|---|
| RFC-OPEN-01 | **Rate limiting de envio por cliente** (por exemplo, 50 pedidos mudando em um minuto geram 50 chamadas). | Fora do escopo; "observar e decidir depois" ([09:38] Diego, [09:39] Larissa). |
| RFC-OPEN-02 | **Escala horizontal do worker** e garantia de ordem com vários workers (particionar por `order_id` ou lock pessimista). | Adiado como "problema do futuro" ([09:13] Diego). |
| RFC-OPEN-03 | **Aviso ao cliente quando o webhook falha repetidamente** (email). | Fora de escopo desta fase; talvez na próxima, após medir o impacto ([09:37] Larissa). |
| RFC-OPEN-04 | **Endurecer as permissões do CRUD** de configuração de webhook (hoje qualquer role autenticada). | "Por enquanto sim; mais pra frente a gente pode endurecer" ([09:37] Sofia). |
| RFC-OPEN-05 | **Arquivamento das linhas entregues** da outbox (cerca de 30 dias). | Fora do escopo desta feature ([09:08] Diego). |

Pontos de detalhe que a reunião não fechou e que o FDD resolve provisoriamente, para validação na revisão (marcados no FDD como *proposta*): o formato de `X-Signature` durante o período de convivência das duas secrets e a leitura de "5 tentativas" (envio inicial mais 5 retentativas, seguindo os cinco intervalos citados em [09:17] Diego).

## 6. Impacto e riscos

**Impacto no código existente:** uma alteração em `OrderService.changeStatus`, um novo módulo, uma nova entry-point `worker.ts` (a criar, ao lado de `src/server.ts`), novas tabelas Prisma e uma pequena extensão do logger. Nenhuma mudança de contrato nos endpoints atuais.

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| A transação de `changeStatus`, já pesada, fica mais lenta | Média | Médio | Gravar o snapshot em uma linha por endpoint interessado e filtrar antes de inserir ([ADR-008](adrs/ADR-008-publish-webhook-event-na-transacao.md)). |
| Crescimento da outbox degrada o polling | Média | Médio | Índices em status e `created_at`; arquivamento planejado como trabalho futuro. |
| Vazamento de secret de webhook | Baixa | Alto | Secret por endpoint, rotação com 24 h e mascaramento em logs; revisão de segurança de 2 dias antes do deploy ([09:46] Sofia). |
| Cliente processa evento duplicado | Alta | Médio | Garantia at-least-once documentada no portal e `X-Event-Id` ([ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md)). |
| Worker único é ponto único de falha | Média | Médio | Processo separado, reiniciável de forma independente; escala fica como questão em aberto. |

## 7. Decisões relacionadas

[ADR-001](adrs/ADR-001-outbox-no-mysql.md) · [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) · [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) · [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) · [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) · [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) · [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) · [ADR-008](adrs/ADR-008-publish-webhook-event-na-transacao.md)
