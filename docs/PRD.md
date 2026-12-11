# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Em revisão |
| **Data** | 2026-12-11 |
| **Origem** | Reunião técnica de webhooks (`TRANSCRICAO.md`) e código do Order Management System |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto da feature

O Order Management System (OMS) passa a **notificar clientes B2B por webhook** sempre que o status de um pedido muda. Hoje a plataforma não tem nenhum mecanismo de notificação externa, de eventos, de filas ou de webhooks. A decisão técnica foi tomada em reunião entre Larissa (Tech Lead), Marcos (Product Manager), Bruno, Diego e Sofia, e este PRD consolida o que foi pedido e o que ficou de fora.

## 2. Problema e motivação

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram, em pedido formal, para ser notificados em tempo real quando o status dos pedidos muda ([09:00] Marcos). Hoje eles consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles. A Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre ([09:00] Marcos).

## 3. Público-alvo e cenários de uso

| Público | Necessidade |
|---|---|
| **Clientes B2B integradores** (Atlas, MaxDistribuição, Nova Cargo) | Receber, sem polling, a mudança de status dos próprios pedidos. |
| **Usuários da plataforma que representam o cliente** | Cadastrar, ajustar e remover webhooks pela API ([09:32] Marcos). |
| **Administradores (`ADMIN`)** | Reprocessar eventos que falharam definitivamente ([09:36] Sofia). |
| **Time de segurança** | Garantir autenticidade e proteção dos eventos enviados ([09:19] Sofia). |

**Cenários de uso**
1. Um cliente cadastra a URL do seu sistema e escolhe só `SHIPPED` e `DELIVERED`; ele passa a receber apenas esses eventos ([09:33] Marcos).
2. Um pedido passa de `PROCESSING` para `SHIPPED`; em segundos o sistema do cliente recebe o evento assinado e atualiza o próprio estado.
3. O sistema do cliente está em manutenção; a plataforma reenvia ao longo de cerca de 15 horas e, se não houver resposta, o evento vai para a fila de falhas para reprocessamento por um `ADMIN`.
4. O cliente suspeita que uma secret vazou e pede uma nova pela API; a antiga continua valendo por 24 horas ([09:21] Sofia).
5. O cliente consulta o histórico das últimas entregas para investigar uma divergência ([09:34] Marcos).

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
|---|---|---|---|
| PRD-OBJ-01 | Notificar o cliente em "tempo real" | Tempo entre a confirmação da mudança de status e a chegada do evento ao cliente | **Menos de 10 segundos**, que é o que os clientes consideram tempo real ([09:02] Marcos); o polling do worker consome no máximo 2 s ([09:10] Larissa) |
| PRD-OBJ-02 | Nunca perder evento de mudança confirmada | Mudanças de status confirmadas sem evento registrado na outbox (quando houver webhook interessado) | **Zero**, garantido pela mesma transação ([09:06] Diego, [09:40] Bruno) |
| PRD-OBJ-03 | Absorver indisponibilidades do cliente | Janela coberta pelos reenvios automáticos | **Cerca de 15 horas**, em 5 tentativas ([09:17] Diego) |
| PRD-OBJ-04 | Entregar a tempo de reter o cliente | Prazo | **Fim de novembro** para a Atlas, em **3 sprints** incluindo a revisão de segurança ([09:45] Marcos, [09:47] Larissa) |
| PRD-OBJ-05 | Reduzir o polling dos clientes em `GET /orders` | Volume de chamadas de polling dos três clientes | Sem meta numérica definida na reunião; acompanhar após o lançamento |

## 5. Escopo

### Incluso
- Cadastro, edição, remoção e listagem de webhooks por cliente, com filtro de eventos.
- Registro do evento na mesma transação da mudança de status e entrega assíncrona assinada.
- Retry automático, fila de falhas e replay manual por `ADMIN`.
- Rotação de secret e consulta ao histórico de entregas.
- Documentação para os clientes no portal de desenvolvedor, feita pelo Product Manager ([09:40] Marcos).

### Fora de escopo (descartado ou adiado na reunião)
| ID | Item | Situação |
|---|---|---|
| PRD-OOS-01 | **Email ao cliente quando o webhook falha** (por exemplo, após 3 falhas seguidas) | Fora do escopo desta fase; possível próxima fase ([09:37] Larissa) |
| PRD-OOS-02 | **Dashboard visual** para o cliente ver seus webhooks | Não agora; só endpoints, painel é projeto do time de frontend ([09:40] Larissa) |
| PRD-OOS-03 | **Rate limiting de envio** por cliente | Não faz parte do escopo; observar e decidir depois ([09:39] Larissa) |
| PRD-OOS-04 | **Escala com múltiplos workers e ordenação global** | Adiado; hoje há um único worker e a ordem vale por pedido ([09:13] Larissa) |
| PRD-OOS-05 | **Arquivamento das linhas entregues** da outbox | Fora do escopo desta feature ([09:08] Diego) |
| PRD-OOS-06 | **Garantia exactly-once** | Descartada em favor de at-least-once ([09:25] Diego) |
| PRD-OOS-07 | **Webhooks de entrada** (cliente enviando para a plataforma) | Apenas saída ([09:02] Marcos) |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-FR-01 | O sistema deve permitir cadastrar um webhook com URL, lista de status de interesse e cliente; a secret é gerada pela plataforma e devolvida na criação. | [09:31] Marcos |
| PRD-FR-02 | O sistema deve permitir editar um webhook. | [09:33] Bruno |
| PRD-FR-03 | O sistema deve permitir remover um webhook. | [09:33] Bruno |
| PRD-FR-04 | O sistema deve listar os webhooks de um cliente. | [09:33] Bruno |
| PRD-FR-05 | O cliente escolhe por endpoint quais status quer receber, e o evento só é registrado para quem o quer. | [09:33] Marcos |
| PRD-FR-06 | A mudança de status do pedido deve registrar o evento na outbox dentro da mesma transação; se o registro falhar, a mudança é desfeita. | [09:40] Bruno |
| PRD-FR-07 | O evento é enviado por HTTP ao endpoint do cliente com payload JSON enxuto, sem itens do pedido. | [09:43] Diego |
| PRD-FR-08 | Cada envio é assinado com HMAC-SHA256 e leva os headers de identificação, assinatura e tempo. | [09:44] Diego |
| PRD-FR-09 | Falhas de entrega devem ser reenviadas com backoff exponencial em 5 tentativas. | [09:17] Larissa |
| PRD-FR-10 | Eventos que esgotam as tentativas devem ser guardados em uma fila de falhas (dead letter) com payload, motivo e timestamp. | [09:18] Diego |
| PRD-FR-11 | Um `ADMIN` deve poder reprocessar um evento da fila de falhas por endpoint dedicado. | [09:35] Diego |
| PRD-FR-12 | O replay deve registrar quem o executou, para auditoria. | [09:36] Sofia |
| PRD-FR-13 | O cliente deve poder consultar o histórico de entregas de um webhook (sucesso ou falha, payload, resposta e tempo). | [09:34] Marcos |
| PRD-FR-14 | O cliente deve poder rotacionar a secret pela API; a antiga continua válida por 24 horas. | [09:21] Sofia |
| PRD-FR-15 | URLs de webhook que não usem `https` devem ser recusadas com erro de validação. | [09:23] Sofia |
| PRD-FR-16 | Eventos acima de 64 KB não devem ser enviados e devem resultar em erro. | [09:24] Larissa |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-NFR-01 | **Latência:** entrega em menos de 10 segundos. | [09:02] Marcos |
| PRD-NFR-02 | **Garantia de entrega:** at-least-once, com identificador único por evento para deduplicação no cliente. | [09:26] Larissa |
| PRD-NFR-03 | **Segurança:** secret única por endpoint, nunca global. | [09:21] Sofia |
| PRD-NFR-04 | **Timeout:** 10 segundos por chamada ao cliente, com falha tratada como retry. | [09:42] Diego |
| PRD-NFR-05 | **Isolamento:** o envio roda em processo separado da API. | [09:11] Diego |
| PRD-NFR-06 | **Ordenação:** garantida por pedido enquanto houver um único worker; sem garantia global. | [09:13] Larissa |
| PRD-NFR-07 | **Manutenibilidade:** reaproveitar `AppError`, Pino, o middleware de erro e o padrão de módulos; códigos de erro com prefixo `WEBHOOK_`. | [09:30] Larissa |
| PRD-NFR-08 | **Revisão de segurança:** reservar ao menos dois dias úteis para Sofia revisar HMAC e geração de secret antes do deploy. | [09:46] Sofia |

## 8. Decisões e trade-offs principais

| ID | Decisão | Trade-off aceito | Detalhe |
|---|---|---|---|
| PRD-DEC-01 | Outbox no MySQL, sem fila externa | Mais carga no banco transacional; evita nova infraestrutura | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Worker separado com polling de 2 s | Latência mínima de até 2 s e sem escala horizontal por ora | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | 5 tentativas e DLQ em tabela própria | Cliente fora por mais de cerca de 15 h exige replay manual | [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| PRD-DEC-04 | HMAC-SHA256 com secret por endpoint e rotação | Mais complexidade durante a janela de 24 h | [ADR-004](adrs/ADR-004-hmac-sha256-secret-por-endpoint.md) |
| PRD-DEC-05 | At-least-once com `X-Event-Id` | O cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |
| PRD-DEC-06 | Reuso dos padrões do projeto | Herda limitações atuais, como falta de métricas | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| PRD-DEC-07 | Payload em snapshot | Mais armazenamento; eventos antigos mantêm formato antigo | [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md) |
| PRD-DEC-08 | Evento publicado dentro de `changeStatus` | Transação de status ligeiramente mais pesada | [ADR-008](adrs/ADR-008-publish-webhook-event-na-transacao.md) |

## 9. Dependências

| ID | Dependência | Observação |
|---|---|---|
| PRD-DEP-01 | MySQL 8.0 e Prisma já em uso | Sem infraestrutura nova (`docker-compose.yml`, `package.json`) |
| PRD-DEP-02 | Alteração em `OrderService.changeStatus` | Ponto crítico da integração (`src/modules/orders/order.service.ts`) |
| PRD-DEP-03 | Revisão de segurança por Sofia | Dois dias úteis antes do deploy ([09:46] Sofia) |
| PRD-DEP-04 | Documentação no portal de desenvolvedor | Responsabilidade do Product Manager, incluindo o alerta sobre duplicidade ([09:26] Marcos) |
| PRD-DEP-05 | Sessão de revisão do design | Larissa reúne Bruno e Diego antes de iniciar o código ([09:50] Larissa) |

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| PRD-RISK-01 | Perder o prazo da Atlas (fim de novembro) e o cliente migrar para o concorrente | Média | Alto | Escopo enxuto, itens adiados registrados e estimativa de três sprints com revisão de segurança incluída |
| PRD-RISK-02 | Vazamento de uma secret de cliente | Baixa | Alto | Secret por endpoint, rotação com 24 h, mascaramento em logs e revisão de segurança |
| PRD-RISK-03 | Clientes processarem eventos duplicados | Alta | Médio | `X-Event-Id` e documentação em destaque no portal |
| PRD-RISK-04 | Lentidão na mudança de status por causa da outbox | Média | Médio | Inserção filtrada por interesse do cliente e índices na tabela |
| PRD-RISK-05 | Cliente fica fora do ar por mais tempo que a janela de reenvio | Média | Médio | Fila de falhas com replay manual por `ADMIN` |

## 11. Critérios de aceitação

- **PRD-AC-01.** Ao mudar o status de um pedido de um cliente com webhook ativo para esse status, o evento chega ao endpoint em menos de 10 segundos.
- **PRD-AC-02.** O cliente só recebe os status que escolheu receber.
- **PRD-AC-03.** Se a mudança de status for desfeita, nenhum evento é enviado.
- **PRD-AC-04.** Cada evento enviado tem assinatura HMAC-SHA256 válida e um `X-Event-Id` único.
- **PRD-AC-05.** Um endpoint indisponível é reenviado 5 vezes nos intervalos de 1 min, 5 min, 30 min, 2 h e 12 h e, depois, o evento aparece na fila de falhas.
- **PRD-AC-06.** Somente um `ADMIN` consegue fazer o replay, e a ação fica registrada com o usuário.
- **PRD-AC-07.** URLs `http` são recusadas no cadastro.
- **PRD-AC-08.** Após a rotação, a secret antiga vale por 24 horas e depois deixa de valer.
- **PRD-AC-09.** O histórico de entregas mostra sucesso ou falha, payload, resposta e tempo.

## 12. Estratégia de testes e validação

- **Testes de integração** nos moldes de `tests/orders.test.ts` (Vitest e banco real): a mudança de status gera, ou não, linha na outbox conforme o filtro; o rollback não deixa evento.
- **Testes do worker** com um servidor HTTP falso: sucesso, `2xx`, erro, timeout de 10 s, assinatura verificada com a secret e reenvios nos intervalos esperados (com relógio simulado).
- **Testes de segurança:** `OPERATOR` recebe 403 no replay; URL `http` é recusada; a secret não aparece em log nem em listagem; a rotação respeita a janela de 24 h.
- **Teste ponta a ponta:** cadastro, mudança de status, entrega e consulta de histórico, com a revisão de segurança de Sofia antes do deploy ([09:46] Sofia).
- **Validação de negócio:** acompanhar com Atlas, MaxDistribuição e Nova Cargo se o polling de `GET /orders` diminui após o lançamento.
