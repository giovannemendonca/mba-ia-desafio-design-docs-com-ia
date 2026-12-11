# Tracker de rastreabilidade

Cada item registrado nos documentos do pacote (PRD, RFC, FDD e ADRs) está ligado à sua origem na transcrição (`TRANSCRICAO.md`) ou no código. Fonte `TRANSCRICAO` usa `[hh:mm] Nome` do falante; fonte `CODIGO` usa o caminho do arquivo no repositório. Itens marcados como "proposta" no FDD não foram decididos na reunião e apontam para o arquivo do código que sustenta a proposta.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificar o cliente em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Zero evento perdido: outbox na mesma transação | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Cobrir cerca de 15 h de indisponibilidade do cliente | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Entregar até o fim de novembro em 3 sprints | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Reduzir o polling dos clientes em GET /orders | TRANSCRICAO | [09:00] Marcos |
| PRD-OOS-01 | docs/PRD.md | Fora de escopo | Email ao cliente quando o webhook falha | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | docs/PRD.md | Fora de escopo | Dashboard visual para o cliente | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-04 | docs/PRD.md | Fora de escopo | Múltiplos workers e ordenação global | TRANSCRICAO | [09:13] Larissa |
| PRD-OOS-05 | docs/PRD.md | Fora de escopo | Arquivamento das linhas entregues da outbox | TRANSCRICAO | [09:08] Diego |
| PRD-OOS-06 | docs/PRD.md | Fora de escopo | Garantia exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-OOS-07 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL, status e secret gerada | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro de eventos por status, aplicado na inserção | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Registrar o evento na mesma transação da mudança de status | TRANSCRICAO | [09:40] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Enviar payload JSON enxuto, sem itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Assinar com HMAC-SHA256 e enviar headers de identificação | TRANSCRICAO | [09:44] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Retry com backoff exponencial em 5 tentativas | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Fila de falhas (DLQ) com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Replay de DLQ por ADMIN | TRANSCRICAO | [09:35] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Registrar quem executou o replay | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Consultar histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Rotacionar secret com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Recusar URL que não seja https | TRANSCRICAO | [09:23] Sofia |
| PRD-FR-16 | docs/PRD.md | Requisito Funcional | Não enviar evento acima de 64 KB | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | At-least-once com identificador único por evento | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por chamada | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Ordem por pedido com worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Reusar AppError, Pino, middleware de erro e padrão de módulos | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEC-01 | docs/PRD.md | Decisão | Outbox no MySQL, sem fila externa | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Decisão | Worker separado com polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Decisão | 5 tentativas e DLQ em tabela própria | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | docs/PRD.md | Decisão | HMAC-SHA256, secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | docs/PRD.md | Decisão | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Decisão | Payload em snapshot na inserção | TRANSCRICAO | [09:52] Bruno |
| PRD-DEC-08 | docs/PRD.md | Decisão | Publicação do evento dentro de changeStatus | TRANSCRICAO | [09:41] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | MySQL 8.0 e Prisma já em uso | CODIGO | docker-compose.yml |
| PRD-DEP-02 | docs/PRD.md | Dependência | Alteração em OrderService.changeStatus | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-03 | docs/PRD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-04 | docs/PRD.md | Dependência | Documentação no portal de desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-05 | docs/PRD.md | Dependência | Sessão de revisão do design antes do código | TRANSCRICAO | [09:50] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Perder o prazo da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Vazamento de secret de cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Cliente processar evento duplicado | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | docs/PRD.md | Risco | Lentidão na mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-RISK-05 | docs/PRD.md | Risco | Cliente fora do ar além da janela de reenvio | TRANSCRICAO | [09:17] Marcos |
| PRD-AC-01 | docs/PRD.md | Critério de Aceite | Evento chega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-AC-02 | docs/PRD.md | Critério de Aceite | Cliente só recebe os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-AC-03 | docs/PRD.md | Critério de Aceite | Rollback da mudança não envia evento | TRANSCRICAO | [09:40] Bruno |
| PRD-AC-04 | docs/PRD.md | Critério de Aceite | Assinatura válida e X-Event-Id único | TRANSCRICAO | [09:44] Diego |
| PRD-AC-05 | docs/PRD.md | Critério de Aceite | Reenvios nos 5 intervalos e DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-AC-06 | docs/PRD.md | Critério de Aceite | Replay só para ADMIN, com registro do usuário | TRANSCRICAO | [09:36] Larissa |
| PRD-AC-07 | docs/PRD.md | Critério de Aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-08 | docs/PRD.md | Critério de Aceite | Secret antiga vale 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-AC-09 | docs/PRD.md | Critério de Aceite | Histórico mostra sucesso, payload, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo HTTP síncrono no OrderService | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou fila equivalente | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger de banco para acordar o worker | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Apenas 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio por cliente | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Escala horizontal do worker e ordem | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Aviso por email ao cliente | TRANSCRICAO | [09:37] Larissa |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Endurecer permissões do CRUD de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-OPEN-05 | docs/RFC.md | Questão em aberto | Arquivamento das linhas entregues | TRANSCRICAO | [09:08] Diego |
| FDD-OBJ-01 | docs/FDD.md | Objetivo técnico | Atomicidade entre status e evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo técnico | Entrega em menos de 10 s | TRANSCRICAO | [09:10] Larissa |
| FDD-OBJ-03 | docs/FDD.md | Objetivo técnico | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| FDD-OBJ-04 | docs/FDD.md | Objetivo técnico | HMAC-SHA256 por endpoint | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-05 | docs/FDD.md | Objetivo técnico | Reaproveitar padrões e classes existentes | TRANSCRICAO | [09:30] Larissa |
| FDD-DATA-01 | docs/FDD.md | Modelo de dados | Tabela de configuração do webhook (url, secret, customer, ativo) | TRANSCRICAO | [09:21] Bruno |
| FDD-DATA-02 | docs/FDD.md | Modelo de dados | Tabela webhook_outbox com índices em status e created_at | TRANSCRICAO | [09:06] Diego |
| FDD-DATA-03 | docs/FDD.md | Modelo de dados | Tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-DATA-04 | docs/FDD.md | Modelo de dados | Tabela de histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-FLOW-01 | docs/FDD.md | Fluxo | Criação do evento na outbox dentro da transação | TRANSCRICAO | [09:41] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo | Worker em polling de 2 s processa e marca entregue | TRANSCRICAO | [09:09] Diego |
| FDD-FLOW-03 | docs/FDD.md | Fluxo | Retry com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-FLOW-04 | docs/FDD.md | Fluxo | DLQ e replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-FLOW-05 | docs/FDD.md | Fluxo | Rotação de secret com 24 h de convivência | TRANSCRICAO | [09:21] Sofia |
| FDD-API-01 | docs/FDD.md | Contrato | POST /webhooks cadastra webhook | TRANSCRICAO | [09:31] Marcos |
| FDD-API-02 | docs/FDD.md | Contrato | GET /webhooks lista por cliente | TRANSCRICAO | [09:33] Bruno |
| FDD-API-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id edita | TRANSCRICAO | [09:33] Bruno |
| FDD-API-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id remove | TRANSCRICAO | [09:33] Bruno |
| FDD-API-05 | docs/FDD.md | Contrato | Rotação de secret pela API | TRANSCRICAO | [09:21] Sofia |
| FDD-API-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-API-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-API-08 | docs/FDD.md | Contrato | Headers e payload enviados ao cliente | TRANSCRICAO | [09:44] Diego |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL (400) | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED | TRANSCRICAO | [09:15] Diego |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_RETRIES_EXHAUSTED | TRANSCRICAO | [09:18] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND (404) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-09 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409, proposta) | CODIGO | src/shared/errors/http-errors.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff exponencial | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | Fallback para DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | Atomicidade na transação | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-05 | docs/FDD.md | Resiliência | Worker em processo separado | TRANSCRICAO | [09:11] Diego |
| FDD-RES-06 | docs/FDD.md | Resiliência | Idempotência no cliente por X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| FDD-RES-07 | docs/FDD.md | Resiliência | Limite de payload de 64 KB | TRANSCRICAO | [09:23] Sofia |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs com Pino e registro do replay | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Mascarar secret em logs (histórico de vazamento) | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Métricas (proposta): o projeto não tem biblioteca de métricas | CODIGO | package.json |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Correlação por X-Event-Id e X-Request-Id (proposta) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent dentro da transação | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Status válidos de events vêm de OrderStatus | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Erros WEBHOOK_* estendem AppError como InsufficientStockError | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | errorMiddleware trata os erros novos sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | Replay usa requireRole("ADMIN") | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Schemas Zod aplicados por validate() | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | buildApiRouter registra as rotas de webhooks | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | buildControllers instancia o módulo de webhooks | CODIGO | src/app.ts |
| FDD-INT-09 | docs/FDD.md | Integração | server.ts é o modelo do novo worker.ts | CODIGO | src/server.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Worker cria PrismaClient próprio com createPrismaClient() | CODIGO | src/config/database.ts |
| FDD-INT-11 | docs/FDD.md | Integração | redactPaths estendido para mascarar a secret | CODIGO | src/shared/logger/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração | Novos modelos no schema Prisma | CODIGO | prisma/schema.prisma |
| FDD-INT-13 | docs/FDD.md | Integração | Limpeza de tabelas dos testes inclui as tabelas novas | CODIGO | tests/setup.ts |
| FDD-INT-14 | docs/FDD.md | Integração | Novo script npm "worker" | CODIGO | package.json |
| FDD-INT-15 | docs/FDD.md | Integração | Módulo novo (a criar) segue a estrutura do módulo orders | CODIGO | src/modules/orders/order.controller.ts |
| FDD-AC-01 | docs/FDD.md | Critério de Aceite | Uma linha de outbox por endpoint, com rollback conjunto | TRANSCRICAO | [09:40] Bruno |
| FDD-AC-02 | docs/FDD.md | Critério de Aceite | Sem webhook interessado, sem linha | TRANSCRICAO | [09:34] Bruno |
| FDD-AC-03 | docs/FDD.md | Critério de Aceite | Entrega em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-AC-04 | docs/FDD.md | Critério de Aceite | Headers e assinatura verificável | TRANSCRICAO | [09:44] Diego |
| FDD-AC-05 | docs/FDD.md | Critério de Aceite | Reenvios e DLQ nos intervalos definidos | TRANSCRICAO | [09:17] Larissa |
| FDD-AC-06 | docs/FDD.md | Critério de Aceite | Secret antiga vale 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-AC-07 | docs/FDD.md | Critério de Aceite | http rejeitado e 64 KB respeitado | TRANSCRICAO | [09:23] Sofia |
| FDD-AC-08 | docs/FDD.md | Critério de Aceite | Replay exige ADMIN e gera log | TRANSCRICAO | [09:36] Sofia |
| FDD-AC-09 | docs/FDD.md | Critério de Aceite | Worker roda por npm run worker | TRANSCRICAO | [09:11] Diego |
| FDD-AC-10 | docs/FDD.md | Critério de Aceite | Secret fora de logs e listagens | TRANSCRICAO | [09:22] Diego |
| FDD-RISK-01 | docs/FDD.md | Risco | Transação de changeStatus mais lenta | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-02 | docs/FDD.md | Risco | Worker cai com linhas em PROCESSING | TRANSCRICAO | [09:11] Diego |
| FDD-RISK-03 | docs/FDD.md | Risco | Crescimento da outbox degrada o polling | TRANSCRICAO | [09:08] Diego |
| FDD-RISK-04 | docs/FDD.md | Risco | Secret recuperável exposta | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-05 | docs/FDD.md | Risco | Evento duplicado no cliente | TRANSCRICAO | [09:26] Marcos |
| FDD-RISK-06 | docs/FDD.md | Risco | Ordem violada com mais de um worker | TRANSCRICAO | [09:13] Larissa |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL | TRANSCRICAO | [09:08] Larissa |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker separado em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Decisão | Retry com backoff e DLQ | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-na-insercao.md | Decisão | Payload renderizado como snapshot | TRANSCRICAO | [09:52] Bruno |
| ADR-008 | docs/adrs/ADR-008-publish-webhook-event-na-transacao.md | Decisão | Publicação do evento na transação e filtro na inserção | TRANSCRICAO | [09:41] Diego |
| ADR-001-X1 | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Arquivamento fica fora do escopo | TRANSCRICAO | [09:08] Diego |
| ADR-006-X1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso de requireRole, authenticate e validate | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-008-X1 | docs/adrs/ADR-008-publish-webhook-event-na-transacao.md | Restrição | Ponto de integração: transação de changeStatus | CODIGO | src/modules/orders/order.service.ts |
| ADR-002-X1 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Latência mínima de 2 s aceita pelo time | TRANSCRICAO | [09:10] Larissa |
| ADR-003-X1 | docs/adrs/ADR-003-retry-backoff-e-dlq.md | Trade-off | Cliente fora por mais de ~15 h exige replay | TRANSCRICAO | [09:17] Marcos |
