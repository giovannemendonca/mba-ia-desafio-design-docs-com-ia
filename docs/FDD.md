# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Em revisão |
| **Data** | 2026-12-11 |
| **Documentos relacionados** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

> **Convenção de origem.** Itens com ID (`FDD-...`) estão no [Tracker](TRACKER.md). Quando a reunião não fechou um detalhe e o FDD precisa defini-lo para ser implementável, o item aparece marcado como **(proposta)**: é uma sugestão do autor, para validação na revisão, e não uma decisão da reunião.

## 1. Contexto e motivação técnica

Clientes B2B precisam receber, em menos de 10 segundos, a notificação de que o status de um pedido mudou ([09:00] Marcos, [09:02] Marcos). A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126-178`), dentro de uma transação que atualiza `orders`, grava `order_status_history` e ajusta `products.stockQuantity`. Fazer a chamada HTTP nessa transação é inviável ([09:04] Bruno); por isso o evento é gravado em uma outbox na mesma transação e entregue por um worker separado ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).

## 2. Objetivos técnicos

- **FDD-OBJ-01.** Nunca haver mudança de status sem evento registrado, nem evento sem mudança de status confirmada (atomicidade) ([09:40] Bruno).
- **FDD-OBJ-02.** Entregar o evento em menos de 10 segundos no caminho feliz; o polling de 2 s adiciona no máximo 2 s ([09:10] Larissa).
- **FDD-OBJ-03.** Garantir at-least-once, com `X-Event-Id` para deduplicação ([09:26] Larissa).
- **FDD-OBJ-04.** Autenticar cada entrega com HMAC-SHA256 por endpoint ([09:22] Sofia).
- **FDD-OBJ-05.** Reaproveitar os padrões e as classes existentes, sem dependências novas ([09:30] Larissa).

## 3. Escopo e exclusões

**Dentro do escopo:** tabelas de configuração, outbox, DLQ e histórico de entregas; publicação do evento em `changeStatus`; worker com retry; CRUD de webhooks; rotação de secret; consulta de entregas; replay de DLQ por `ADMIN`.

**Fora do escopo (descartado ou adiado na reunião):**
- Email ao cliente quando o webhook falha ([09:37] Larissa).
- Rate limiting de saída por cliente: observar e decidir depois ([09:39] Larissa).
- Dashboard visual para o cliente: só endpoints ([09:40] Larissa).
- Múltiplos workers e ordenação global ([09:13] Larissa).
- Arquivamento das linhas entregues da outbox ([09:08] Diego).
- Webhooks de entrada (os clientes só recebem) ([09:02] Marcos).
- Exactly-once ([09:25] Diego).

## 4. Modelo de dados

Novos modelos no `prisma/schema.prisma`, todos com `id` UUID (`@db.Char(36)`), como as demais tabelas ([09:51] Larissa). A migration é parte da implementação; este documento não altera o schema.

| Tabela | Finalidade | Campos principais |
|---|---|---|
| `webhook_endpoints` (**FDD-DATA-01**) | Configuração por endpoint ([09:21] Bruno) | `id`, `customerId`, `url`, `events` (lista de status, JSON), `active`, `secret`, `previousSecret`, `previousSecretExpiresAt`, `createdAt`, `updatedAt` |
| `webhook_outbox` (**FDD-DATA-02**) | Eventos a entregar ([09:06] Diego) | `id`, `eventId` (UUID), `webhookId`, `orderId`, `payload` (JSON, snapshot), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), `attempts`, `nextAttemptAt`, `createdAt`. Índices em `status` e `createdAt` ([09:08] Diego). |
| `webhook_dead_letter` (**FDD-DATA-03**) | DLQ ([09:18] Diego) | `id`, `outboxId`, `webhookId`, `payload`, `reason`, `failedAt`, `replayedAt`, `replayedById` |
| `webhook_deliveries` (**FDD-DATA-04**) | Histórico de entregas por tentativa ([09:34] Marcos) | `id`, `webhookId`, `eventId`, `attempt`, `success`, `responseStatus`, `responseBody` (truncado), `durationMs`, `createdAt` |

**Detalhes (proposta):**
- Uma linha de outbox é criada **por endpoint interessado** no evento, cada uma com seu próprio `eventId`. É a leitura que mantém `X-Event-Id` único por evento e `X-Webhook-Id` coerente.
- A tabela `webhook_deliveries` guarda o que o endpoint de histórico precisa devolver (sucesso ou falha, payload, resposta e tempo); a transcrição pede esses dados, mas não descreve a tabela.
- `PROCESSING` precisa de um prazo de recuperação (se o worker cair com a linha marcada), ver seção 12.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox (FDD-FLOW-01)

1. `PATCH /api/v1/orders/:id/status` chama `OrderService.changeStatus` (`src/modules/orders/order.service.ts:126`).
2. Dentro da transação, depois de `tx.orderStatusHistory.create` (linhas 159-167), o serviço chama `publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno) ([ADR-008](adrs/ADR-008-publish-webhook-event-na-transacao.md)).
3. A função consulta, com o mesmo `tx`, os webhooks **ativos** do `customerId` do pedido cujo `events` contém `to`.
4. Para cada webhook encontrado, monta o payload (snapshot, [ADR-007](adrs/ADR-007-payload-snapshot-na-insercao.md)) e insere uma linha em `webhook_outbox` com `status = PENDING`, `eventId` novo e `nextAttemptAt = now`.
5. Se nenhum webhook quer aquele status, nada é inserido ([09:34] Bruno).
6. Se qualquer inserção falhar, a transação inteira sofre rollback e a mudança de status não acontece ([09:40] Bruno).

### 5.2 Processamento pelo worker (FDD-FLOW-02)

1. O novo `worker.ts` (a criar, ao lado de `src/server.ts`) inicia um `PrismaClient` próprio ([09:30] Bruno) e um loop a cada **2 segundos** ([09:09] Diego).
2. A cada ciclo busca, em **lote pequeno**, as linhas `PENDING` com `nextAttemptAt <= now`, ordenadas por `createdAt` ([09:08] Diego, [09:12] Diego). Tamanho inicial do lote: **10, configurável (proposta)**.
3. Marca a linha como `PROCESSING`, carrega o endpoint e verifica o tamanho do payload: acima de **64 KB** a entrega **não é feita** e a linha vai direto para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` ([09:23] Sofia, [09:24] Larissa).
4. Assina o corpo com HMAC-SHA256 e envia `POST` para a URL do endpoint com timeout de **10 s** ([09:42] Diego).
5. Resposta `2xx`: marca `DELIVERED` e registra a tentativa em `webhook_deliveries`.
6. Falha (timeout, erro de rede ou resposta fora de `2xx`): registra a tentativa e segue o fluxo de retry.
7. O desligamento (`SIGTERM`/`SIGINT`) termina o ciclo corrente e fecha o Prisma, como em `src/server.ts:13-21`.

### 5.3 Retry com backoff (FDD-FLOW-03)

| Tentativa de reenvio | Espera após a falha anterior |
|---|---|
| 1ª | 1 minuto |
| 2ª | 5 minutos |
| 3ª | 30 minutos |
| 4ª | 2 horas |
| 5ª | 12 horas |

Os intervalos são os decididos em [09:17] Larissa e somam cerca de 14h36 desde a primeira falha. A cada falha o worker incrementa `attempts`, volta a linha para `PENDING` e define `nextAttemptAt = now + intervalo`. **(Proposta:)** "5 tentativas" é lida como o envio inicial mais 5 reenvios, uma vez que a reunião cita cinco intervalos; a leitura alternativa (5 envios no total) deve ser confirmada na revisão.

### 5.4 Dead letter e replay (FDD-FLOW-04)

1. Esgotados os reenvios, ou diante de uma falha permanente (payload maior que 64 KB), o worker, **na mesma transação**, grava a linha em `webhook_dead_letter` com payload, motivo e timestamp e remove ou marca a linha da outbox ([09:18] Diego).
2. `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (role `ADMIN`) recoloca o evento na outbox como `PENDING`, zera `attempts` e registra `replayedAt` e `replayedById` ([09:18] Diego, [09:36] Sofia).
3. O replay gera um log de auditoria com o `userId` de quem executou ([09:36] Sofia).

### 5.5 Rotação de secret (FDD-FLOW-05)

1. `POST /api/v1/webhooks/:id/rotate-secret` gera uma nova secret, move a atual para `previousSecret` e define `previousSecretExpiresAt = now + 24 h` ([09:21] Sofia).
2. **(Proposta)** Durante a janela de 24 h o worker envia em `X-Signature` as duas assinaturas, `t=<timestamp>,v1=<nova>,v1=<antiga>`; o cliente valida com qualquer uma. Depois do prazo, só a nova. O formato do header deve ser validado por Sofia na revisão de segurança ([09:46] Sofia).

## 6. Contratos públicos

Prefixo de todas as rotas: `/api/v1` (`src/app.ts:67`). Todas exigem JWT (`authenticate`); a de replay exige também `requireRole('ADMIN')`. As respostas de erro seguem o formato atual `{ "error": { "code", "message", "details" } }` (`src/middlewares/error.middleware.ts:16-22`). Listas usam `{ "data": [], "pagination": {} }` (`src/shared/http/response.ts`).

O `customerId` vem no body ou na query, e **não** do JWT, porque o usuário do token é um operador do sistema, não o cliente ([09:32] Larissa).

### FDD-API-01 · Cadastrar webhook

`POST /api/v1/webhooks` · qualquer role autenticada ([09:36] Marcos, [09:37] Sofia)

```http
POST /api/v1/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
  "url": "https://api.atlascomercial.example/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

```http
HTTP/1.1 201 Created

{
  "id": "b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60",
  "customerId": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
  "url": "https://api.atlascomercial.example/webhooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9f8e7d6c5b4a39281716f5e4d3c2b1a0",
  "createdAt": "2026-12-11T12:00:00.000Z"
}
```

A secret é gerada pela plataforma e **devolvida apenas na criação** ([09:31] Marcos, [09:21] Sofia); o prefixo `whsec_` é **proposta**. Status: `201`, `400` (`VALIDATION_ERROR`, `WEBHOOK_INVALID_URL`), `401`, `404` (`NOT_FOUND` quando o cliente não existe).

### FDD-API-02 · Listar webhooks de um cliente

`GET /api/v1/webhooks?customerId=<uuid>&page=1&pageSize=20`

```http
HTTP/1.1 200 OK

{
  "data": [
    {
      "id": "b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60",
      "customerId": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
      "url": "https://api.atlascomercial.example/webhooks/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-11T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

A secret nunca é devolvida na listagem. Status: `200`, `400`, `401`.

### FDD-API-03 · Editar webhook

`PATCH /api/v1/webhooks/:id`

```http
PATCH /api/v1/webhooks/b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

```http
HTTP/1.1 200 OK

{
  "id": "b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60",
  "customerId": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
  "url": "https://api.atlascomercial.example/webhooks/oms",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-12-11T12:30:00.000Z"
}
```

Campos editáveis: `url`, `events`, `active`. Status: `200`, `400`, `401`, `404` (`WEBHOOK_NOT_FOUND`).

### FDD-API-04 · Remover webhook

`DELETE /api/v1/webhooks/:id` → `204 No Content`, como em `src/modules/customers/customer.controller.ts:45-52`. Status: `204`, `401`, `404` (`WEBHOOK_NOT_FOUND`). Eventos já enfileirados deste endpoint **(proposta)** ficam registrados no histórico, mas deixam de ser enviados.

### FDD-API-05 · Rotacionar secret

`POST /api/v1/webhooks/:id/rotate-secret` (o caminho é **proposta**; a reunião só exige "endpoint para pedir nova secret pela API", [09:21] Sofia)

```http
HTTP/1.1 200 OK

{
  "id": "b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60",
  "secret": "whsec_1a2b3c4d5e6f708192a3b4c5d6e7f809",
  "previousSecretExpiresAt": "2026-12-12T12:45:00.000Z"
}
```

Status: `200`, `401`, `404` (`WEBHOOK_NOT_FOUND`).

### FDD-API-06 · Histórico de entregas

`GET /api/v1/webhooks/:id/deliveries?page=1&pageSize=100` ([09:34] Marcos). `pageSize` máximo de 100, igual ao padrão de listagem dos demais módulos, cobrindo "os últimos 100 webhooks".

```http
HTTP/1.1 200 OK

{
  "data": [
    {
      "eventId": "0d9c8b7a-6f5e-4d3c-2b1a-0f9e8d7c6b5a",
      "attempt": 1,
      "success": true,
      "payload": {
        "event_id": "0d9c8b7a-6f5e-4d3c-2b1a-0f9e8d7c6b5a",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-11T12:10:00.000Z",
        "order_id": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
        "order_number": "ORD-000123",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
        "total_cents": 15990
      },
      "responseStatus": 200,
      "responseBody": "ok",
      "durationMs": 184,
      "createdAt": "2026-12-11T12:10:02.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

Status: `200`, `400`, `401`, `404` (`WEBHOOK_NOT_FOUND`).

### FDD-API-07 · Replay de dead letter (admin)

`POST /api/v1/admin/webhooks/dead-letter/:id/replay` · **role `ADMIN`** ([09:35] Diego, [09:36] Larissa)

```http
POST /api/v1/admin/webhooks/dead-letter/e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b/replay
Authorization: Bearer <jwt-admin>
```

```http
HTTP/1.1 202 Accepted

{
  "deadLetterId": "e1f2a3b4-c5d6-4e7f-8a9b-0c1d2e3f4a5b",
  "outboxId": "7c6b5a49-3827-4f16-95e4-d3c2b1a09f8e",
  "status": "PENDING",
  "replayedAt": "2026-12-11T13:00:00.000Z"
}
```

Status: `202`, `401`, `403` (`ForbiddenError` para `OPERATOR`), `404` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`), `409` (`WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, proposta).

### FDD-API-08 · Requisição enviada ao endpoint do cliente

Headers decididos em [09:44] Diego, [09:44] Sofia e [09:45] Diego:

| Header | Conteúdo |
|---|---|
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento (deduplicação) |
| `X-Signature` | HMAC-SHA256 do corpo, calculado com a secret do endpoint (formato exato: proposta, seção 5.5) |
| `X-Timestamp` | Momento do envio, para o cliente detectar replay |
| `X-Webhook-Id` | Id do cadastro de webhook que originou o envio |

```http
POST /webhooks/oms HTTP/1.1
Host: api.atlascomercial.example
Content-Type: application/json
X-Event-Id: 0d9c8b7a-6f5e-4d3c-2b1a-0f9e8d7c6b5a
X-Webhook-Id: b3d2c7e0-4f1a-4c85-9b7e-1a2d3c4e5f60
X-Timestamp: 2026-12-11T12:10:02.000Z
X-Signature: t=1796991002,v1=3f6c...e91a

{
  "event_id": "0d9c8b7a-6f5e-4d3c-2b1a-0f9e8d7c6b5a",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-11T12:10:00.000Z",
  "order_id": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c3a52-9d6e-4a0b-8c1d-2f4b7a9e0c11",
  "total_cents": 15990
}
```

O payload não inclui itens; o cliente consulta `GET /orders/:id` ([09:43] Diego). Qualquer resposta `2xx` conta como sucesso **(proposta)**.

## 7. Matriz de erros

Os erros seguem o padrão de `AppError` com código em maiúsculas e o prefixo `WEBHOOK_` ([09:28] Bruno, [09:29] Larissa). Classes novas ficam em `src/shared/errors/http-errors.ts`, como `InsufficientStockError`, e são exportadas por `src/shared/errors/index.ts`; o `errorMiddleware` as trata sem alteração.

| ID | Código | HTTP | Onde ocorre | Mensagem / observação |
|---|---|---|---|---|
| FDD-ERR-01 | `WEBHOOK_NOT_FOUND` | 404 | API (`:id` inexistente) | Exemplo citado em [09:28] Bruno |
| FDD-ERR-02 | `WEBHOOK_INVALID_URL` | 400 | API (URL fora de `https`) | Validação Zod; `http` é recusado ([09:23] Sofia) |
| FDD-ERR-03 | `WEBHOOK_SECRET_REQUIRED` | 500 interno | Worker (endpoint sem secret ao assinar) | Exemplo citado em [09:28] Bruno; não deve ocorrer em dados válidos |
| FDD-ERR-04 | `WEBHOOK_PAYLOAD_TOO_LARGE` | n/a (worker) | Worker (payload > 64 KB) | Não envia; vai para a DLQ sem retry ([09:23] Sofia, [09:24] Larissa) |
| FDD-ERR-05 | `WEBHOOK_DELIVERY_TIMEOUT` | n/a (worker) | Worker (sem resposta em 10 s) | Falha com retry ([09:42] Diego) |
| FDD-ERR-06 | `WEBHOOK_DELIVERY_FAILED` | n/a (worker) | Worker (erro de rede ou resposta fora de `2xx`) | Falha com retry |
| FDD-ERR-07 | `WEBHOOK_RETRIES_EXHAUSTED` | n/a (worker) | Worker (reenvios esgotados) | Motivo gravado na DLQ ([09:18] Diego) |
| FDD-ERR-08 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay | Id inexistente |
| FDD-ERR-09 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Replay | Proposta, evita duplicar o replay |

Erros já existentes que continuam valendo: `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401), `FORBIDDEN` (403) e `NOT_FOUND` (404) para cliente inexistente.

## 8. Estratégias de resiliência

- **FDD-RES-01 · Timeout:** 10 s por chamada HTTP; estouro conta como falha com retry ([09:42] Diego).
- **FDD-RES-02 · Retry com backoff exponencial:** 1 min, 5 min, 30 min, 2 h e 12 h ([09:17] Larissa).
- **FDD-RES-03 · Fallback para DLQ:** reenvios esgotados ou falha permanente vão para `webhook_dead_letter` ([09:18] Diego).
- **FDD-RES-04 · Atomicidade:** outbox na transação de `changeStatus`; rollback conjunto ([09:40] Bruno).
- **FDD-RES-05 · Isolamento:** worker em processo separado; a API não depende dele para operar ([09:11] Diego).
- **FDD-RES-06 · Idempotência no cliente:** at-least-once com `X-Event-Id` ([09:26] Larissa).
- **FDD-RES-07 · Limite de payload:** 64 KB, erro em vez de truncar ([09:23] Sofia).
- **Recuperação de `PROCESSING` (proposta):** linhas em `PROCESSING` há mais que um prazo configurável voltam para `PENDING` na inicialização do worker, para que uma queda não deixe eventos presos.

## 9. Observabilidade

A reunião só trata de logs, ao reaproveitar o Pino ([09:29] Bruno) e ao exigir o registro de quem fez o replay ([09:36] Sofia). Métricas e tracing **não foram discutidos**; o que está abaixo é **proposta do autor**, limitada ao que o projeto já tem.

**Logs (FDD-OBS-01).** Usar `logger` de `src/shared/logger/index.ts`, com mensagens em `snake_case` como `http_request` e `server_started`. Eventos propostos: `webhook_outbox_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_dead_lettered`, `webhook_replayed`. Campos: `eventId`, `webhookId`, `orderId`, `attempt`, `durationMs`, `statusCode` e, no replay, `userId`. O nível de log segue `LOG_LEVEL` (`src/config/env.ts`).

**Mascaramento (FDD-OBS-02).** Adicionar `*.secret` e `*.previousSecret` ao `redactPaths` do logger (`src/shared/logger/index.ts:4-11`), já que a lista atual não as cobre e há histórico de vazamento de secret em log de cliente ([09:22] Diego). A secret nunca entra no log nem no `responseBody` do histórico.

**Métricas (FDD-OBS-03, proposta).** O projeto não possui biblioteca de métricas (`package.json`). Sem adicionar dependência, o estado fica consultável por SQL e pode ser exposto por logs periódicos do worker: eventos `PENDING`, idade do evento pendente mais antigo, quantidade de linhas na DLQ, taxa de sucesso e latência de entrega por ciclo. Adotar um sistema de métricas é uma decisão que precisa de revisão de Plataforma.

**Tracing (FDD-OBS-04, proposta).** Não há tracing distribuído no projeto. A correlação é feita por identificadores: `eventId` (e `X-Event-Id`) liga outbox, entrega e logs; `X-Request-Id` (`src/middlewares/request-logger.middleware.ts`) identifica a requisição HTTP que mudou o status; gravar esse id junto do evento na outbox permitiria ligar a requisição à entrega nos logs.

## 10. Integração com o sistema existente

Esta seção nomeia os arquivos reais do repositório e o que muda em cada um.

| ID | Arquivo | Como o módulo de webhooks se integra |
|---|---|---|
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` (linha 126) passa a chamar `publishWebhookEvent(tx, order, from, to)` logo após `tx.orderStatusHistory.create` (linhas 159-167), antes do `findUnique` final (linha 169), dentro da mesma `$transaction`. O constructor e o restante do serviço não mudam. |
| FDD-INT-02 | `src/modules/orders/order.status.ts` | `OrderStatus` e `canTransition` definem os valores válidos de `events`; o schema Zod de `events` usa `z.nativeEnum(OrderStatus)`, como em `updateOrderStatusSchema` (`src/modules/orders/order.schemas.ts:18-21`). |
| FDD-INT-03 | `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Os erros `WEBHOOK_*` estendem `AppError` (ou `NotFoundError`/`ConflictError`/`BadRequestError` com código próprio), no mesmo padrão de `InvalidStatusTransitionError` e `InsufficientStockError`. `src/shared/errors/index.ts` exporta as classes novas. |
| FDD-INT-04 | `src/middlewares/error.middleware.ts` | Sem alteração: ele já converte `AppError`, `ZodError` e erros do Prisma em respostas. |
| FDD-INT-05 | `src/middlewares/auth.middleware.ts` | Todas as rotas usam `authenticate`; a de replay usa `requireRole('ADMIN')` (linha 49), como em `src/modules/users/user.routes.ts`. |
| FDD-INT-06 | `src/middlewares/validate.middleware.ts` | Os schemas Zod do módulo (`webhook.schemas.ts`) são aplicados com `validate({ body, params, query })`; a regra `https` da URL vive no schema. |
| FDD-INT-07 | `src/routes/index.ts` | `buildApiRouter` registra `/webhooks` e `/admin/webhooks` e o tipo `Controllers` ganha `webhooks`. |
| FDD-INT-08 | `src/app.ts` | `buildControllers` (linha 26) instancia `WebhookRepository`, `WebhookService` e `WebhookController`, como nos demais módulos. |
| FDD-INT-09 | `src/server.ts` | Modelo para o novo `worker.ts`, a criar: bootstrap, `shutdown` com `SIGINT`/`SIGTERM` e `prisma.$disconnect()`. |
| FDD-INT-10 | `src/config/database.ts` e `src/config/env.ts` | O worker usa `createPrismaClient()` para criar a própria instância ([09:30] Bruno) e as mesmas variáveis de ambiente; novas variáveis (por exemplo `WEBHOOK_POLL_INTERVAL_MS`) entram no `envSchema`. |
| FDD-INT-11 | `src/shared/logger/index.ts` | `redactPaths` é estendido para mascarar a secret (seção 9). |
| FDD-INT-12 | `prisma/schema.prisma` | Novos modelos de webhooks (seção 4), com relação a `Customer` e `Order`. |
| FDD-INT-13 | `tests/setup.ts` | O `beforeEach` limpa as tabelas em ordem de dependência; as novas tabelas entram nessa limpeza. |
| FDD-INT-14 | `package.json` | Novo script `"worker"`, ao lado de `dev` e `start` ([09:11] Larissa). |
| FDD-INT-15 | `src/modules/orders/` (modelo) | O novo módulo `webhooks`, a criar em `modules/`, segue a estrutura de `orders`, com `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts` e `webhook.worker.ts` (ou `webhook.processor.ts`) ([09:27] Bruno, [09:28] Bruno). |

## 11. Dependências e compatibilidade

- **Nenhuma dependência npm nova** é necessária: HMAC usa o módulo `node:crypto`, UUID usa o pacote `uuid` (já presente) e o envio HTTP usa o `fetch` do Node 20 (`engines` em `package.json`: `>=20`).
- **Banco:** MySQL 8.0 (`docker-compose.yml`) e Prisma 5.22.0 (`package.json`); uma migration nova cria as tabelas, sem alterar as existentes.
- **Compatibilidade:** os endpoints atuais não mudam de contrato; `changeStatus` continua devolvendo o mesmo objeto.
- **Variáveis de ambiente novas (proposta):** intervalo do polling (padrão 2000 ms), tamanho do lote, timeout (padrão 10000 ms) e prazo de recuperação de `PROCESSING`.

## 12. Critérios de aceite técnicos

- **FDD-AC-01.** Uma mudança de status com webhook interessado gera exatamente uma linha em `webhook_outbox` por endpoint, na mesma transação; com rollback, nenhuma linha.
- **FDD-AC-02.** Sem webhook interessado no status, nenhuma linha é inserida.
- **FDD-AC-03.** Com o endpoint do cliente saudável, o evento é entregue em menos de 10 s após o commit.
- **FDD-AC-04.** Cada entrega carrega `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, e a assinatura é verificável com a secret do endpoint.
- **FDD-AC-05.** Falha provoca reenvios nos intervalos de 1 min, 5 min, 30 min, 2 h e 12 h; esgotados, o evento aparece em `webhook_dead_letter`.
- **FDD-AC-06.** Após a rotação, entregas são aceitas com a secret antiga por 24 h e deixam de ser depois disso.
- **FDD-AC-07.** URL `http` é rejeitada com `WEBHOOK_INVALID_URL`; payload acima de 64 KB não é enviado.
- **FDD-AC-08.** O replay exige `ADMIN`; `OPERATOR` recebe 403; o replay gera log com o usuário.
- **FDD-AC-09.** O worker roda por `npm run worker`, sem depender do processo da API, e reinicia sem perder eventos.
- **FDD-AC-10.** A secret não aparece em logs nem em respostas de listagem.

## 13. Riscos e mitigação

| ID | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| FDD-RISK-01 | Transação de `changeStatus` mais lenta pela leitura de webhooks e escrita na outbox | Média | Médio | Consulta indexada por `customerId`; inserir apenas para quem quer o status. |
| FDD-RISK-02 | Worker cai com linhas em `PROCESSING` | Média | Médio | Recuperação na inicialização (seção 8). |
| FDD-RISK-03 | Crescimento da outbox degrada o polling | Média | Médio | Índices em `status` e `createdAt`; arquivamento planejado fora do escopo ([09:08] Diego). |
| FDD-RISK-04 | Secret armazenada de forma recuperável fica exposta em dump ou log | Baixa | Alto | Mascarar em logs, restringir acesso ao banco e revisão de segurança de 2 dias úteis antes do deploy ([09:46] Sofia). |
| FDD-RISK-05 | Evento duplicado no cliente | Alta | Médio | at-least-once documentado e `X-Event-Id` ([09:26] Marcos). |
| FDD-RISK-06 | Ordem de entrega violada com mais de um worker | Baixa | Médio | Manter worker único; limitação documentada ([09:13] Larissa). |
