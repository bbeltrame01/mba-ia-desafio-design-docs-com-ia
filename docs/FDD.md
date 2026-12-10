# FDD: Notificação de mudança de status de pedidos via webhooks outbound

| Campo | Valor |
| ----- | ----- |
| Autor | Bruno Beltrame |
| Status | Rascunho |
| Data | 2026-11-20 |
| Versão | 1.0 |
| Proposta | [RFC](RFC.md) |
| Decisões | [ADR-001](adrs/ADR-001-outbox-mysql-transacao-atomica.md), [ADR-002](adrs/ADR-002-worker-polling-2-segundos.md), [ADR-003](adrs/ADR-003-worker-processo-separado-unico.md), [ADR-004](adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md), [ADR-005](adrs/ADR-005-dlq-tabela-separada-replay-admin.md), [ADR-006](adrs/ADR-006-hmac-sha256-secret-por-endpoint.md), [ADR-007](adrs/ADR-007-entrega-at-least-once-x-event-id.md), [ADR-008](adrs/ADR-008-reuso-padroes-modulo-webhooks.md) |
| Requisitos | [PRD](PRD.md) |

---

## 1. Contexto e motivação técnica

Este documento detalha a implementação da proposta do [RFC](RFC.md).

**FDD-CTX-01.** Este FDD implementa a proposta do RFC (docs/RFC.md) e as decisões dos ADR-001 a ADR-008; aqui só há o nível de código.

**FDD-CTX-02.** A mudança de status ocorre dentro de uma única transação Prisma (`$transaction`) em `OrderService.changeStatus`; a variável `order` carregada no início ainda tem o status anterior, então o evento deve usar `from` e `to`, não `order.status`.

**FDD-CTX-03.** `OrderService.create` cria o pedido em PENDING com histórico aninhado e não passa por `changeStatus`; a publicação de evento em `changeStatus` não cobre a criação.

**FDD-CTX-04.** O projeto não tem fila, scheduler, cliente HTTP externo, biblioteca de métricas nem de tracing; o uso de `fetch` nativo do Node 20 e de `node:crypto` para HMAC é a confirmar.

**FDD-CTX-05.** O `errorMiddleware` já converte `AppError` em `{ error: { code, message, details? } }`, `ZodError` em 400 `VALIDATION_ERROR` e Prisma P2002/P2025 em 409/404, então os erros `WEBHOOK_*` não exigem mudança nele.

## 2. Objetivos técnicos

- **FDD-OBJ-01.** Mudança de status e evento na outbox são atômicos: se a gravação na outbox falha, a mudança de status sofre rollback. (FDD-CA-01 e FDD-CA-02)
- **FDD-OBJ-02.** Cliente com endpoint responsivo recebe o evento em menos de 10 segundos após o commit da mudança de status. (FDD-CA-05)
- **FDD-OBJ-03.** Entrega at-least-once com X-Event-Id único por evento para deduplicação no cliente. (FDD-CA-04)
- **FDD-OBJ-04.** O cliente consegue validar origem e integridade de cada requisição por HMAC-SHA256 do corpo, com secret única por endpoint e rotação com tolerância de 24h. (FDD-CA-04 e FDD-CA-12)
- **FDD-OBJ-05.** O worker roda como processo separado da API (src/worker.ts, npm run worker), com PrismaClient próprio. (FDD-CA-14)
- **FDD-OBJ-06.** O módulo src/modules/webhooks segue o molde dos demais (controller, service, repository, routes, schemas) e reaproveita AppError, Pino, errorMiddleware e Zod. (Revisão de código: nenhuma dependência nova em package.json)

## 3. Escopo e exclusões

**Incluso**
- **FDD-ESC-01.** CRUD de configuração de webhook por customer (POST, PATCH, DELETE, GET), com filtro de status e secret gerada pela plataforma.
- **FDD-ESC-02.** Rotação de secret pela API, com a anterior válida por 24h.
- **FDD-ESC-03.** Histórico de entregas por webhook (GET /webhooks/:id/deliveries).
- **FDD-ESC-04.** Outbox, worker em polling, retry com backoff, DLQ e replay administrativo.
- **FDD-ESC-05.** Evento único `order.status_changed`, publicado na mudança de status feita por `changeStatus`.

**Fora do escopo**
- **FDD-EXC-01.** Webhooks inbound (clientes enviando eventos para a plataforma). (Fluxo só de saída.)
- **FDD-EXC-02.** E-mail ao cliente quando o webhook falha. (Fora de escopo desta fase.)
- **FDD-EXC-03.** Rate limiting de envio por cliente. (Observar e decidir depois (RFC-QA-01).)
- **FDD-EXC-04.** Dashboard visual para o cliente. (Projeto separado do time de frontend; só endpoints.)
- **FDD-EXC-05.** Arquivamento das linhas entregues da outbox. (Fora do escopo da feature (RFC-QA-02).)
- **FDD-EXC-06.** Mais de um worker em paralelo e ordenação global. (Limitação conhecida (RFC-QA-03, RFC-RISCO-02).)
- **FDD-EXC-07.** Evento na criação do pedido (`OrderService.create`, ponto de integração FDD-INT-02, read_only): não é publicado. (Não foi discutido; o único event_type definido é order.status_changed, e `create` não passa por `changeStatus`.)

## 4. Integração com o sistema existente

| ID | Arquivo | Símbolo | Mudança | Como |
| -- | ------- | ------- | ------- | ---- |
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` | Estender | Depois de `tx.orderStatusHistory.create` e antes do `tx.order.findUnique` de `refreshed`, chamar `publishWebhookEvent(tx, order, from, to)` com o `tx` da transação corrente; erro propaga e causa rollback. |
| FDD-INT-02 | `src/modules/orders/order.service.ts` | `create` | Só leitura | Não alterar: criação não gera evento (FDD-EXC-07). |
| FDD-INT-03 | `src/modules/orders/order.status.ts` | `transitions` | Reutilizar | Reutilizar o enum `OrderStatus` do Prisma para `from_status`/`to_status` e validar o filtro de status com `z.nativeEnum(OrderStatus)`, como em `updateOrderStatusSchema`. |
| FDD-INT-04 | `prisma/schema.prisma` | `Customer` | Estender | Adicionar models de endpoint de webhook, outbox, deliveries e DLQ (ids `String @id @default(uuid()) @db.Char(36)`, `@@map` snake_case plural, `createdAt`/`updatedAt`), com relação em `Customer` e índices em status e created_at da outbox. |
| FDD-INT-05 | `prisma/migrations/migration_lock.toml` | `provider` | Novo arquivo ao lado | Nova pasta de migration gerada pelo Prisma (`db:migrate`) ao lado de `20260519182739_init`. |
| FDD-INT-06 | `src/routes/index.ts` | `buildApiRouter` | Registrar | Registrar `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))`, incluir `webhooks` em `Controllers` e montar a rota administrativa de replay. |
| FDD-INT-07 | `src/app.ts` | `buildControllers` | Registrar | Compor WebhookRepository -> WebhookService -> WebhookController manualmente, como `orderService`, e devolver em `buildControllers`. |
| FDD-INT-08 | `src/server.ts` | `bootstrap` | Novo arquivo ao lado | Criar `src/worker.ts` como segundo entry-point nos moldes de `bootstrap` (loop de polling, shutdown em SIGINT/SIGTERM com `prisma.$disconnect()`, `logger.fatal(... 'bootstrap_failed')`); a lógica fica em `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts`. |
| FDD-INT-09 | `src/config/database.ts` | `createPrismaClient` | Reutilizar | `src/worker.ts` importa `prisma` deste módulo, que instancia um PrismaClient novo no processo do worker, com a mesma DATABASE_URL. |
| FDD-INT-10 | `package.json` | `scripts` | Estender | Adicionar script `worker` (por exemplo `node --env-file=.env dist/worker.js`, no molde de `start`); `tsconfig.build.json` já compila `src/**/*.ts`. |
| FDD-INT-11 | `src/config/env.ts` | `envSchema` | Estender | Se o intervalo de polling e o timeout forem configuráveis, expor no padrão `z.coerce.number().int().positive().default(...)` com defaults 2000 ms e 10000 ms; atualizar `.env.example`. Nomes das variáveis: A definir (GAP-17, lacuna para revisão do RFC). |
| FDD-INT-12 | `src/middlewares/auth.middleware.ts` | `requireRole` | Reutilizar | `authenticate` em todo o router de webhooks (qualquer role); `requireRole('ADMIN')` só no replay da DLQ, como em `user.routes.ts`. |
| FDD-INT-13 | `src/shared/errors/app-error.ts` | `AppError` | Reutilizar | Classes de erro do módulo estendem `AppError(message, statusCode, errorCode, details?)` no molde de `InsufficientStockError`, com código `WEBHOOK_*`. |
| FDD-INT-14 | `src/shared/logger/index.ts` | `logger` | Reutilizar | Usar `logger` (Pino) no módulo e no worker, com mensagem de evento em snake_case e contexto no objeto. |
| FDD-INT-15 | `src/middlewares/validate.middleware.ts` | `validate` | Reutilizar | `validate({ params, body, query })` com schemas Zod em `webhook.schemas.ts`; o `refine` de URL https é convertido em WEBHOOK_INVALID_URL (AppError, 400). |
| FDD-INT-16 | `src/shared/http/response.ts` | `paginated` | Reutilizar | Listagens devolvem `{ data, pagination }` via `paginated`; recurso único devolve o objeto direto. |
| FDD-INT-17 | `tests/setup.ts` | `orderStatusHistory` | Estender | Incluir `deleteMany` das novas tabelas em ordem de FK antes de `order` e `customer` no `beforeEach`; testes ponta a ponta com vitest + supertest e banco real. |

## 5. Modelo de dados

### FDD-DADOS-01: webhook_endpoints (cadastro de webhook; nome da tabela A confirmar)

| Campo | Tipo | Observação |
| ----- | ---- | ---------- |
| id | String UUID (Char(36)) | PK |
| customerId | String UUID | FK para customers; vem do body, não do JWT |
| url | String | https obrigatório |
| secret | String | gerada pela plataforma, devolvida na criação e na rotação; forma de armazenamento: A definir (GAP-04, lacuna para revisão do RFC) |
| previousSecret | String? | secret anterior, válida por 24h após rotação (campo derivado) |
| previousSecretExpiresAt | DateTime? | rotação + 24h (campo derivado) |
| events | Json (lista de OrderStatus) | filtro de status; lista vazia: A definir (GAP-12, lacuna para revisão do RFC) |
| active | Boolean | estado ativo |
| createdAt/updatedAt | DateTime | padrão do projeto |

### FDD-DADOS-02: webhook_outbox

| Campo | Tipo | Observação |
| ----- | ---- | ---------- |
| id | String UUID | PK; é o event_id e o valor de X-Event-Id, gerado na inserção |
| webhookId | String UUID | endpoint de destino; uma linha por endpoint interessado, com retry, DLQ e histórico independentes |
| orderId | String UUID | chave de ordenação implícita |
| payload | Json | snapshot renderizado na inserção |
| status | enum PENDING\|PROCESSING\|FAILED\|DELIVERED | pendente, processando, falhou, entregue; FAILED = retry agendado (A confirmar) |
| attemptCount | Int | conta retries agendados (0 a 5), por linha da outbox |
| nextAttemptAt | DateTime? | derivado do backoff |
| createdAt | DateTime | índice; ordem de leitura |

### FDD-DADOS-03: webhook_dead_letter

| Campo | Tipo | Observação |
| ----- | ---- | ---------- |
| id | String UUID | PK |
| payload | Json | payload do evento |
| reason | String | motivo da falha |
| failedAt | DateTime | timestamp |
| webhookId / eventId | String UUID | referências para replay (derivado) |

### FDD-DADOS-04: webhook_deliveries (histórico de entregas; nome A confirmar)

| Campo | Tipo | Observação |
| ----- | ---- | ---------- |
| id | String UUID | PK |
| webhookId | String UUID | FK |
| eventId | String UUID | evento tentado |
| success | Boolean | sucesso/falha |
| payload | Json | payload enviado |
| response | Text? | resposta recebida (status e corpo; truncamento: A definir (GAP-18, lacuna para revisão do RFC)) |
| durationMs | Int | tempo de resposta |
| createdAt | DateTime | ordenação das últimas 100 |

## 6. Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

**Gatilho:** PATCH /api/v1/orders/:id/status chama OrderService.changeStatus

1. A API recebe a mudança de status; `changeStatus` abre `$transaction`, valida a transição, ajusta estoque, atualiza `orders` e insere `order_status_history` (código existente).
2. `changeStatus` (FDD-INT-01) chama `publishWebhookEvent(tx, order, from, to)` com o `tx` da transação corrente, sem injetar o repository do webhook no OrderService.
3. `publishWebhookEvent` busca os webhooks ativos do `customerId` do pedido cujo filtro de status contém `to`.
4. Se nenhum webhook quer o status, retorna sem inserir nada na outbox.
5. Para cada webhook elegível, monta o payload (FDD-CONTRATO-08) como snapshot do estado no momento da mudança, gera um UUID próprio (o event_id, usado em X-Event-Id) e insere uma linha em `webhook_outbox` com status PENDING; um pedido com 2 webhooks interessados gera 2 linhas, com event_ids distintos.
6. A transação faz commit com orders, history e outbox juntos.

**Ramos de erro**
- Falha ao inserir na outbox: WEBHOOK_OUTBOX_WRITE_FAILED, rollback de toda a transação, a mudança de status não ocorre e o PATCH /api/v1/orders/:id/status responde 500 com esse código (FDD-ERRO-08).

### FDD-FLUXO-02: Processamento pelo worker

**Gatilho:** Ciclo de polling do worker a cada 2 segundos (src/worker.ts)

1. O worker busca na `webhook_outbox` os eventos pendentes mais antigos (ordem de `createdAt`), em batch pequeno (tamanho: A definir (GAP-07, lacuna para revisão do RFC)), incluindo os FAILED cujo `nextAttemptAt` venceu (derivado).
2. Para cada evento, marca como PROCESSING e carrega o endpoint (url, secret).
3. Se o payload serializado passa de 64KB, não envia: WEBHOOK_PAYLOAD_TOO_LARGE.
4. Calcula HMAC-SHA256 do corpo com a secret do endpoint e monta os headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e Content-Type: application/json.
5. Faz POST na url do endpoint com timeout de 10 segundos (FDD-CONTRATO-08).
6. Resposta de sucesso (critério: A definir (GAP-03, lacuna para revisão do RFC)): marca DELIVERED e grava em `webhook_deliveries` sucesso, payload, resposta e tempo de resposta.
7. Qualquer outro resultado segue o fluxo de retry (FDD-FLUXO-03).
8. Com um único worker, a leitura por `createdAt` mantém a ordem por `order_id`.

**Ramos de erro**
- Payload acima de 64KB: WEBHOOK_PAYLOAD_TOO_LARGE, sem chamada HTTP; destino do evento: A definir (GAP-10, lacuna para revisão do RFC).
- Resposta em mais de 10s: WEBHOOK_DELIVERY_TIMEOUT, segue FDD-FLUXO-03.
- Erro de rede ou resposta de falha: WEBHOOK_DELIVERY_FAILED, segue FDD-FLUXO-03.

### FDD-FLUXO-03: Retry com backoff

**Gatilho:** Falha de entrega (WEBHOOK_DELIVERY_TIMEOUT ou WEBHOOK_DELIVERY_FAILED) no FDD-FLUXO-02

1. O worker grava a tentativa falha em `webhook_deliveries` (success=false, resposta, tempo), por endpoint.
2. Incrementa `attemptCount` do evento, que conta os retries já agendados (o envio inicial não conta).
3. Se `attemptCount` < 5, marca o evento FAILED e define `nextAttemptAt` = agora + intervalo da progressão 1 min, 5 min, 30 min, 2 h, 12 h, na posição do retry (FDD-RES-02 e FDD-RES-03).
4. Quando `nextAttemptAt` vence, o polling volta a pegar o evento (FDD-FLUXO-02, passo 1).
5. Se o 5º retry (o 6º envio, depois de 12 h) também falha, registra WEBHOOK_RETRIES_EXHAUSTED e segue para o FDD-FLUXO-04.
6. Retry, DLQ e histórico de entregas são independentes por linha da outbox: a falha de um endpoint não altera o envio ao outro.

**Ramos de erro**
- WEBHOOK_RETRIES_EXHAUSTED: falha permanente, o evento vai para a DLQ (FDD-FLUXO-04).

### FDD-FLUXO-04: DLQ e replay administrativo

**Gatilho:** Esgotamento do teto de tentativas (FDD-FLUXO-03) e, depois, POST /api/v1/admin/webhooks/dead-letter/:id/replay

1. O worker move o evento para `webhook_dead_letter` com payload, motivo da falha e timestamp, e o tira da leitura da outbox principal.
2. Um usuário com role ADMIN chama o replay (FDD-CONTRATO-07); sem role ADMIN a API responde 403 FORBIDDEN (`requireRole`).
3. A API localiza a linha da DLQ; se não existe, WEBHOOK_DEAD_LETTER_NOT_FOUND.
4. Recoloca o evento na `webhook_outbox` como PENDING e registra em log quem executou (`userId`).
5. O worker o processa no próximo ciclo (FDD-FLUXO-02).

**Ramos de erro**
- WEBHOOK_DEAD_LETTER_NOT_FOUND: 404, nada é recolocado na outbox.
- Usuário sem role ADMIN: 403 FORBIDDEN existente, sem log de replay.

### FDD-FLUXO-05: Cadastro de webhook

**Gatilho:** POST /api/v1/webhooks

1. `authenticate` valida o JWT (qualquer role); `validate` aplica o schema Zod (customerId no body, url https, lista de status).
2. O `refine` do schema Zod rejeita URL não https e a falha é emitida como WEBHOOK_INVALID_URL (AppError, 400).
3. O service confirma que o customer existe (NotFoundError existente caso contrário).
4. Gera a secret única do endpoint, grava o cadastro ativo e devolve a secret na resposta de criação (FDD-CONTRATO-01).

**Ramos de erro**
- WEBHOOK_INVALID_URL: 400, nada é gravado.

### FDD-FLUXO-06: Rotação de secret

**Gatilho:** POST /api/v1/webhooks/:id/secret/rotate (path a confirmar, GAP-13)

1. O usuário autenticado pede nova secret para o webhook; se o id não existe, WEBHOOK_NOT_FOUND.
2. O service gera nova secret, guarda a anterior em `previousSecret` com `previousSecretExpiresAt` = agora + 24h e devolve a nova secret (FDD-CONTRATO-05).
3. Passadas 24h, a anterior deixa de ser válida.

**Ramos de erro**
- WEBHOOK_NOT_FOUND: 404.

## 7. Contratos públicos

### FDD-CONTRATO-01: POST /api/v1/webhooks

Cadastrar webhook de um customer; a secret é gerada pela plataforma e devolvida só aqui. **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer (`authenticate`), qualquer role. **Idempotência:** Sem chave de idempotência definida; cada chamada cria um cadastro (A confirmar se URL duplicada por customer é aceita). Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |
| Content-Type | Sim | application/json |

Requisição (valores ilustrativos):

```http
POST /api/v1/webhooks
```

```json
{ "customerId": "c1b2c3d4-0000-4000-8000-000000000001", "url": "https://cliente.exemplo.com/hooks/pedidos", "events": ["SHIPPED", "DELIVERED"] }
```

| Status | Semântica |
| ------ | --------- |
| 201 | Webhook criado, com a secret em claro. |
| 400 | URL não https: o `refine` do schema Zod rejeita e a resposta é WEBHOOK_INVALID_URL (AppError, 400); demais falhas de corpo: VALIDATION_ERROR existente. |
| 401 | JWT ausente ou inválido (UNAUTHORIZED existente). |
| 404 | Customer inexistente: reutiliza `NotFoundError('Customer')` (src/shared/errors/http-errors.ts, 404 NOT_FOUND), como em customer.service.ts. |

Resposta 201 (valores ilustrativos):

```json
{ "id": "a1b2c3d4-0000-4000-8000-000000000010", "customerId": "c1b2c3d4-0000-4000-8000-000000000001", "url": "https://cliente.exemplo.com/hooks/pedidos", "events": ["SHIPPED","DELIVERED"], "active": true, "secret": "<secret gerada>" }
```

Resposta 400 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_INVALID_URL", "message": "Webhook URL must use https" } }
```

Resposta 401 (valores ilustrativos):

```json
{ "error": { "code": "UNAUTHORIZED", "message": "Missing bearer token" } }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "NOT_FOUND", "message": "Customer not found" } }
```

### FDD-CONTRATO-02: PATCH /api/v1/webhooks/:id

Editar url, filtro de status e estado ativo. **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer, qualquer role. **Idempotência:** Natural: repetir o mesmo PATCH leva ao mesmo estado. Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |
| Content-Type | Sim | application/json |

Requisição (valores ilustrativos):

```http
PATCH /api/v1/webhooks/a1b2c3d4-0000-4000-8000-000000000010
```

```json
{ "events": ["SHIPPED"], "active": true }
```

| Status | Semântica |
| ------ | --------- |
| 200 | Webhook atualizado (sem a secret). |
| 400 | URL não https: o `refine` do schema Zod rejeita e a resposta é WEBHOOK_INVALID_URL (AppError, 400); demais falhas de corpo: VALIDATION_ERROR existente. |
| 404 | WEBHOOK_NOT_FOUND. |

Resposta 200 (valores ilustrativos):

```json
{ "id": "a1b2c3d4-0000-4000-8000-000000000010", "events": ["SHIPPED"], "active": true }
```

Resposta 400 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_INVALID_URL", "message": "Webhook URL must use https" } }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

### FDD-CONTRATO-03: DELETE /api/v1/webhooks/:id

Remover webhook (efeito sobre eventos pendentes dele: A definir (GAP-11, lacuna para revisão do RFC)). **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer, qualquer role. **Idempotência:** Segunda chamada devolve 404 WEBHOOK_NOT_FOUND. Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |

Requisição (valores ilustrativos):

```http
DELETE /api/v1/webhooks/a1b2c3d4-0000-4000-8000-000000000010
```

| Status | Semântica |
| ------ | --------- |
| 204 | Removido, sem corpo (convenção dos DELETE existentes). |
| 404 | WEBHOOK_NOT_FOUND. |

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

### FDD-CONTRATO-04: GET /api/v1/customers/:customerId/webhooks

Listar webhooks de um customer (path a confirmar, GAP-13: derivado de "customer_id no path"). **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer, qualquer role. **Idempotência:** Leitura, idempotente. Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |

Requisição (valores ilustrativos):

```http
GET /api/v1/customers/c1b2c3d4-0000-4000-8000-000000000001/webhooks?page=1&pageSize=20
```

| Status | Semântica |
| ------ | --------- |
| 200 | Lista paginada no formato do projeto, sem secret. |
| 404 | Customer inexistente: reutiliza `NotFoundError('Customer')` (src/shared/errors/http-errors.ts, 404 NOT_FOUND), como em customer.service.ts. |

Resposta 200 (valores ilustrativos):

```json
{ "data": [ { "id": "a1b2c3d4-0000-4000-8000-000000000010", "url": "https://cliente.exemplo.com/hooks/pedidos", "events": ["SHIPPED"], "active": true } ], "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 } }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "NOT_FOUND", "message": "Customer not found" } }
```

### FDD-CONTRATO-05: POST /api/v1/webhooks/:id/secret/rotate

O cliente pede nova secret; a anterior segue válida por 24h (path a confirmar, GAP-13: a reunião não definiu). **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer, qualquer role (a rotação é chamada pelo próprio cliente). **Idempotência:** Não idempotente: cada chamada gera uma nova secret (rotação repetida dentro de 24h: A definir (GAP-09, lacuna para revisão do RFC)). Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |

Requisição (valores ilustrativos):

```http
POST /api/v1/webhooks/a1b2c3d4-0000-4000-8000-000000000010/secret/rotate
```

| Status | Semântica |
| ------ | --------- |
| 200 | Nova secret em claro e o fim da tolerância da anterior. |
| 404 | WEBHOOK_NOT_FOUND. |

Resposta 200 (valores ilustrativos):

```json
{ "id": "a1b2c3d4-0000-4000-8000-000000000010", "secret": "<nova secret>", "previousSecretExpiresAt": "2026-11-21T14:32:10.000Z" }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

### FDD-CONTRATO-06: GET /api/v1/webhooks/:id/deliveries

Histórico das últimas 100 entregas do webhook. **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer, qualquer role. **Idempotência:** Leitura, idempotente. Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |

Requisição (valores ilustrativos):

```http
GET /api/v1/webhooks/a1b2c3d4-0000-4000-8000-000000000010/deliveries
```

| Status | Semântica |
| ------ | --------- |
| 200 | Entregas mais recentes com sucesso/falha, payload, resposta e tempo de resposta. |
| 404 | WEBHOOK_NOT_FOUND. |

Resposta 200 (valores ilustrativos):

```json
{ "data": [ { "eventId": "7c9e6679-0000-4000-8000-000000000020", "success": false, "payload": { "event_type": "order.status_changed" }, "response": "HTTP 500", "durationMs": 10000 } ], "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 } }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

### FDD-CONTRATO-07: POST /api/v1/admin/webhooks/dead-letter/:id/replay

Recolocar na outbox, como PENDING, um evento da DLQ. **Tipo:** Endpoint exposto. **Autenticação:** JWT Bearer com role ADMIN (`authenticate` + `requireRole('ADMIN')`). **Idempotência:** A definir (GAP-08, lacuna para revisão do RFC): reaproveitar ou não o event_id no replay e o efeito de um segundo replay do mesmo item (lacuna). Exemplos ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| Authorization | Sim | Bearer JWT do sistema |

Requisição (valores ilustrativos):

```http
POST /api/v1/admin/webhooks/dead-letter/d1d2d3d4-0000-4000-8000-000000000030/replay
```

| Status | Semântica |
| ------ | --------- |
| 200 | Evento recolocado na outbox como PENDING. |
| 403 | Role diferente de ADMIN (FORBIDDEN existente). |
| 404 | WEBHOOK_DEAD_LETTER_NOT_FOUND. |

Resposta 200 (valores ilustrativos):

```json
{ "id": "d1d2d3d4-0000-4000-8000-000000000030", "status": "PENDING" }
```

Resposta 403 (valores ilustrativos):

```json
{ "error": { "code": "FORBIDDEN", "message": "Insufficient permissions" } }
```

Resposta 404 (valores ilustrativos):

```json
{ "error": { "code": "WEBHOOK_DEAD_LETTER_NOT_FOUND", "message": "Dead letter not found" } }
```

### FDD-CONTRATO-08: POST <url cadastrada no webhook>

Entrega do evento order.status_changed ao endpoint do cliente. Corpo de no máximo 64KB (acima disso, WEBHOOK_PAYLOAD_TOO_LARGE); timeout de 10s. **Tipo:** Chamada de saída. **Autenticação:** Assinatura HMAC-SHA256 do corpo com a secret do endpoint, no header X-Signature. **Idempotência:** At-least-once: o cliente deduplica por X-Event-Id. Todos os valores do exemplo são ilustrativos.

| Header | Obrigatório | Descrição |
| ------ | ----------- | --------- |
| X-Event-Id | Sim | UUID do evento, para deduplicação no cliente |
| X-Signature | Sim | HMAC-SHA256 do corpo (codificação e prefixo: A definir (GAP-09, lacuna para revisão do RFC)) |
| X-Timestamp | Sim | Timestamp do envio, para detecção de replay attack |
| X-Webhook-Id | Sim | Id do endpoint de webhook |
| Content-Type | Sim | application/json |

Requisição (valores ilustrativos):

```http
POST https://cliente.exemplo.com/hooks/pedidos
X-Event-Id: 7c9e6679-0000-4000-8000-000000000020
X-Signature: <hmac-sha256 do corpo>
X-Timestamp: 2026-11-20T14:32:10.000Z
X-Webhook-Id: a1b2c3d4-0000-4000-8000-000000000010
Content-Type: application/json
```

```json
{ "event_id": "7c9e6679-0000-4000-8000-000000000020", "event_type": "order.status_changed", "timestamp": "2026-11-20T14:32:09.000Z", "order_id": "b1b2b3b4-0000-4000-8000-000000000040", "order_number": "ORD-0001", "from_status": "PAID", "to_status": "PROCESSING", "customer_id": "c1b2c3d4-0000-4000-8000-000000000001", "total_cents": 15990 }
```

| Status | Semântica |
| ------ | --------- |
| 2xx (critério de sucesso: A definir (GAP-03, lacuna para revisão do RFC)) | Entrega bem-sucedida; evento marcado DELIVERED. |
| outro status, erro de rede ou mais de 10s | Falha: WEBHOOK_DELIVERY_FAILED ou WEBHOOK_DELIVERY_TIMEOUT, segue para retry (FDD-FLUXO-03). |

## 8. Matriz de erros

| ID | Código | Quando ocorre | Status HTTP | Retentável | Ação do sistema |
| -- | ------ | ------------- | ----------- | ---------- | --------------- |
| FDD-ERRO-01 | WEBHOOK_NOT_FOUND | Id de webhook inexistente em PATCH, DELETE, rotação ou deliveries. | 404 | Não | Responder 404 no formato `{ error: { code, message } }`. |
| FDD-ERRO-02 | WEBHOOK_INVALID_URL | URL do webhook não é https. | 400 | Não | O `refine` do schema Zod rejeita URL não https e a falha é emitida como subclasse de AppError com código WEBHOOK_INVALID_URL; resposta 400. |
| FDD-ERRO-03 | WEBHOOK_PAYLOAD_TOO_LARGE | Payload serializado acima de 64KB (nome derivado). | interno | Não | Não enviar a requisição e registrar erro; destino do evento: A definir (GAP-10, lacuna para revisão do RFC). |
| FDD-ERRO-04 | WEBHOOK_DELIVERY_TIMEOUT | Endpoint do cliente não responde em 10 segundos (nome derivado). | interno | Sim | Tratar como falha, marcar para retry (FDD-FLUXO-03). |
| FDD-ERRO-05 | WEBHOOK_DELIVERY_FAILED | Erro de rede ou resposta de falha do endpoint do cliente (nome derivado). | interno | Sim | Marcar para retry (FDD-FLUXO-03); critério de resposta de falha: A definir (GAP-03, lacuna para revisão do RFC). |
| FDD-ERRO-06 | WEBHOOK_RETRIES_EXHAUSTED | Os 5 retries foram esgotados e o 6º envio falhou (nome derivado). | interno | Não | Falha permanente: mover para a DLQ (FDD-FLUXO-04). |
| FDD-ERRO-07 | WEBHOOK_DEAD_LETTER_NOT_FOUND | Id do replay não existe na DLQ (nome derivado). | 404 | Não | Responder 404, nada é recolocado na outbox. |
| FDD-ERRO-08 | WEBHOOK_OUTBOX_WRITE_FAILED | Falha ao inserir na outbox dentro de `changeStatus` (nome derivado). | 500 | Não | Onde aparece: no endpoint existente PATCH /api/v1/orders/:id/status (`router.patch('/:id/status'` em src/modules/orders/order.routes.ts, montado em /orders); o `errorMiddleware` renderiza o AppError como 500 com code WEBHOOK_OUTBOX_WRITE_FAILED e a transação sofre rollback, sem mudança de status (RFC-RISCO-01). O contrato existente de mudança de status ganha essa resposta 500 possível; nenhum endpoint novo. |

Classe base reutilizada: `AppError (404), no molde de NotFoundError`

Classe base reutilizada: `Subclasse de AppError (400), no molde de ValidationError em src/shared/errors/http-errors.ts`

Classe base reutilizada: `AppError (nome derivado, padrão `WEBHOOK_*`)`

Classe base reutilizada: `AppError (nome derivado)`

Classe base reutilizada: `AppError (nome derivado)`

Classe base reutilizada: `AppError (nome derivado)`

Classe base reutilizada: `AppError (404), no molde de NotFoundError`

Classe base reutilizada: `AppError (500, nome derivado)`

## 9. Estratégias de resiliência

| ID | Aspecto | Valor | Regra |
| -- | ------- | ----- | ----- |
| FDD-RES-01 | timeout | 10 segundos | Chamada HTTP do worker; sem resposta em 10s é falha e vai para retry. |
| FDD-RES-02 | retry | 1 envio inicial + 5 retries (6 envios no total) | O teto de 5 conta retries depois da falha inicial, nos intervalos de FDD-RES-03; esgotados os 5 retries, falha permanente e DLQ. |
| FDD-RES-03 | backoff | 1 min, 5 min, 30 min, 2 h, 12 h | Backoff exponencial; cerca de 15 horas entre a primeira falha e a última tentativa. |
| FDD-RES-04 | fallback | DLQ com replay manual | Sem e-mail ao cliente (fora de escopo); a falha permanente vira linha em `webhook_dead_letter`. |
| FDD-RES-05 | dlq | Tabela webhook_dead_letter | Guarda payload, motivo da falha e timestamp; replay manual por ADMIN. |
| FDD-RES-06 | idempotency | X-Event-Id (UUID) | UUID por linha da outbox (um por endpoint interessado), gerado quando o evento entra na outbox; at-least-once, cliente deduplica. |
| FDD-RES-07 | ordering | Um único worker, ordem de createdAt | Ordenação implícita por order_id enquanto houver um único worker; sem garantia global. |
| FDD-RES-08 (lacuna) | circuit_breaker | A definir, não discutido na reunião | Não discutido na reunião; [RFC-QA-01](RFC.md#5-questões-em-aberto) (limitação de taxa por cliente) é a questão aberta relacionada. |

## 10. Observabilidade

**Métricas**

| ID | Nome | Tipo | Labels | Para quê |
| -- | ---- | ---- | ------ | -------- |
| FDD-OBS-05 | webhook_deliveries_total | counter | result, customer_id | Contagem de entregas por resultado (sucesso/falha) e por customer; permite observar o volume por cliente que sustenta a decisão adiada de rate limiting (RFC-QA-01). Ferramenta de coleta: A definir (GAP-15, lacuna para revisão do RFC; sem biblioteca de métricas em package.json); até lá o valor sai como campo estruturado nos logs Pino. Proposta do autor derivada da necessidade citada na fonte; a reunião não discutiu métricas. |
| FDD-OBS-06 | webhook_delivery_duration_ms | histogram | A definir (GAP-15, lacuna para revisão do RFC) | Tempo de resposta do endpoint do cliente por envio, contra o timeout de 10 s. Ferramenta de coleta: A definir (GAP-15, lacuna para revisão do RFC) (sem biblioteca de métricas em package.json); até lá o valor sai como campo estruturado nos logs Pino. Proposta do autor derivada da necessidade citada na fonte; a reunião não discutiu métricas. |
| FDD-OBS-07 | webhook_outbox_pending_age_seconds | gauge | A definir (GAP-15, lacuna para revisão do RFC) | Idade do evento pendente mais antigo, para acompanhar a meta de menos de 10 s com polling de 2 s. Ferramenta de coleta: A definir (GAP-15, lacuna para revisão do RFC) (sem biblioteca de métricas em package.json); até lá o valor sai como campo estruturado nos logs Pino. Proposta do autor derivada da necessidade citada na fonte; a reunião não discutiu métricas. |
| FDD-OBS-08 | webhook_dead_letter_total | counter | A definir (GAP-15, lacuna para revisão do RFC) | Eventos movidos para a DLQ. Ferramenta de coleta: A definir (GAP-15, lacuna para revisão do RFC) (sem biblioteca de métricas em package.json); até lá o valor sai como campo estruturado nos logs Pino. Proposta do autor derivada da necessidade citada na fonte; a reunião não discutiu métricas. |
| FDD-OBS-09 | webhook_dead_letter_replays_total | counter | A definir (GAP-15, lacuna para revisão do RFC) | Replays administrativos executados, em linha com o log de auditoria. Ferramenta de coleta: A definir (GAP-15, lacuna para revisão do RFC) (sem biblioteca de métricas em package.json); até lá o valor sai como campo estruturado nos logs Pino. Proposta do autor derivada da necessidade citada na fonte; a reunião não discutiu métricas. |

**Logs**

| ID | Evento | Nível | Campos |
| -- | ------ | ----- | ------ |
| FDD-OBS-01 | webhook_dead_letter_replayed | info (convenção de http_request) | userId (req.user.id), requestId, deadLetterId, eventId; observa FDD-FLUXO-04 (replay) |
| FDD-OBS-02 | webhook_delivery_attempted | A definir (GAP-15, lacuna para revisão do RFC) | webhookId, eventId, attempt, statusCode, durationMs, success, result, customerId (valores das métricas FDD-OBS-05 a FDD-OBS-09 como campos estruturados), errorCode (ex.: WEBHOOK_RETRIES_EXHAUSTED); observa FDD-FLUXO-02, FDD-FLUXO-03 e a transição da FDD-FLUXO-04 |
| FDD-OBS-03 | http_request (existente) | info | requestId, method, path, statusCode, durationMs, userId; cobre as novas rotas sem alteração; é a cobertura honesta de FDD-FLUXO-01 (PATCH de pedido), FDD-FLUXO-05 (cadastro) e FDD-FLUXO-06 (rotação), que não têm log próprio |

**Tracing**

| ID | Span | Propagação |
| -- | ---- | ---------- |
| FDD-OBS-04 | X-Event-Id como id de correlação entre outbox, worker e chamada ao cliente; X-Request-Id existente nas chamadas da API. Biblioteca de tracing: A definir (GAP-15, lacuna para revisão do RFC) | X-Event-Id vai no header de cada envio do worker ao cliente e deve constar nos logs do worker; X-Request-Id é gerado/lido em `requestLogger` na API. |

## 11. Dependências e compatibilidade

| ID | Tipo | Nome | Versão | Compatibilidade |
| -- | ---- | ---- | ------ | --------------- |
| FDD-DEP-01 | Biblioteca | Node.js | >=20 | Conforme `engines` de package.json; uso de `fetch` nativo e `node:crypto` para chamada HTTP e HMAC: a confirmar. |
| FDD-DEP-02 | Biblioteca | Prisma / @prisma/client | 5.22.0 | Novos models e migration via `db:migrate`. |
| FDD-DEP-03 | Biblioteca | zod | 3.23.8 | Schemas dos webhooks e validação https. |
| FDD-DEP-04 | Biblioteca | pino | 9.5.0 | Logs do módulo e do worker. |
| FDD-DEP-05 | Biblioteca | uuid | 11.0.3 | UUID do evento (já dependência). |
| FDD-DEP-06 | Infraestrutura | MySQL 8.0 (existente) | 8.0 | Outbox, DLQ e deliveries no mesmo banco; sem infra nova. |
| FDD-DEP-07 | Infraestrutura | Segundo processo (worker) | - | Passa a existir um processo adicional a implantar; não há Dockerfile nem pipeline hoje. |
| FDD-DEP-08 | Time | Revisão de segurança (Sofia) | - | Mínimo de dois dias úteis antes do deploy para HMAC e geração de secret. |
| FDD-DEP-09 | Serviço | Consumidores B2B (clientes) | - | Precisam deduplicar por X-Event-Id e validar X-Signature. |

## 12. Critérios de aceite técnicos

- [ ] **FDD-CA-01.** Ao mudar o status de um pedido para um status presente no filtro de um webhook do customer, existe uma linha PENDING na `webhook_outbox` criada na mesma transação, com `to_status` correto (FDD-FLUXO-01). (verificação: Teste supertest + banco real: PATCH /orders/:id/status e consulta da outbox. Cobre FDD-FLUXO-01.)
- [ ] **FDD-CA-02.** Se a inserção na outbox falha, o status do pedido, o history e o estoque permanecem como antes e a API responde 500 (WEBHOOK_OUTBOX_WRITE_FAILED). (verificação: Teste forçando erro na inserção e comparando o pedido antes e depois. Cobre FDD-FLUXO-01.)
- [ ] **FDD-CA-03.** Se nenhum webhook do customer lista o status de destino, nenhuma linha é inserida na outbox. (verificação: Teste com filtro [SHIPPED] e mudança para PAID; outbox vazia. Cobre FDD-FLUXO-01.)
- [ ] **FDD-CA-04.** Cada requisição enviada traz X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e Content-Type: application/json, e o X-Signature é o HMAC-SHA256 do corpo com a secret do endpoint (FDD-FLUXO-02). (verificação: Teste do worker contra servidor HTTP local que recalcula o HMAC e compara. Cobre FDD-FLUXO-02.)
- [ ] **FDD-CA-05.** Com endpoint respondendo normalmente, o evento é recebido em menos de 10 segundos após o commit da mudança de status. (verificação: Teste ponta a ponta com servidor local, medindo commit até recebimento. Cobre FDD-FLUXO-02.)
- [ ] **FDD-CA-06.** Resposta do endpoint acima de 10 segundos no envio inicial é tratada como falha: evento FAILED com `nextAttemptAt` = agora + 1 min (FDD-FLUXO-03). (verificação: Teste com endpoint que demora mais de 10s e relógio controlado. Cobre FDD-FLUXO-02 e FDD-FLUXO-03.)
- [ ] **FDD-CA-07.** Com endpoint sempre falhando, ocorrem 1 envio inicial e 5 retries (6 envios) nos intervalos 1 min, 5 min, 30 min, 2 h, 12 h; o resultado final está em FDD-CA-16 (FDD-FLUXO-03). (verificação: Teste com endpoint sempre falhando e relógio controlado. Cobre FDD-FLUXO-03.)
- [ ] **FDD-CA-08.** Replay por usuário ADMIN recoloca o evento na outbox como PENDING e gera log com o userId; usuário OPERATOR recebe 403 FORBIDDEN. (verificação: Teste supertest com `bootstrapAuthenticatedUser('ADMIN')` e um usuário OPERATOR. Cobre FDD-FLUXO-04.)
- [ ] **FDD-CA-09.** POST ou PATCH com url `http://` é recusado com 400 e código WEBHOOK_INVALID_URL, e nada é gravado. (verificação: Teste supertest. Cobre FDD-FLUXO-05.)
- [ ] **FDD-CA-10.** O `customerId` do cadastro vem do body e é independente do usuário do JWT. (verificação: Teste cadastrando com um JWT cujo usuário não é o customer informado. Cobre FDD-FLUXO-05.)
- [ ] **FDD-CA-11.** Evento com payload acima de 64KB não gera chamada HTTP e registra WEBHOOK_PAYLOAD_TOO_LARGE. (verificação: Teste com payload artificial de 65KB e servidor local sem requisições recebidas. Cobre FDD-FLUXO-02.)
- [ ] **FDD-CA-12.** Após a rotação, a secret anterior é aceita por 24 horas e deixa de valer depois; a nova secret assina os envios. (verificação: Teste com relógio controlado, antes e depois de 24h. Cobre FDD-FLUXO-06.)
- [ ] **FDD-CA-13.** GET /webhooks/:id/deliveries devolve as últimas 100 entregas com sucesso/falha, payload, resposta e tempo de resposta. (verificação: Teste com 101 entregas gravadas. Cobre FDD-FLUXO-02.)
- [ ] **FDD-CA-14.** `npm run worker` inicia `dist/worker.js` como processo independente; reiniciar a API não interrompe o worker; eventos do mesmo `order_id` são enviados na ordem de `createdAt`. (verificação: Execução manual dos dois processos e teste de ordem com três mudanças seguidas. Cobre FDD-FLUXO-02.)
- [ ] **FDD-CA-15.** O payload contém event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id e total_cents, e não contém items. (verificação: Teste de snapshot do JSON gravado na outbox. Cobre FDD-FLUXO-01.)
- [ ] **FDD-CA-16.** Depois que o 6º envio falha (5º retry), o evento deixa de ser lido como pendente na `webhook_outbox`, existe uma linha em `webhook_dead_letter` com payload, motivo da falha e timestamp, e WEBHOOK_RETRIES_EXHAUSTED é registrado em log (FDD-FLUXO-04). (verificação: Teste com endpoint sempre falhando e relógio controlado; consulta da outbox, da DLQ e do log. Cobre FDD-FLUXO-04 e FDD-FLUXO-03.)
- [ ] **FDD-CA-17.** Uma migration Prisma (pasta `prisma/migrations/`, script `db:migrate` de package.json) cria as novas tabelas do módulo (FDD-INT-04, FDD-INT-05), e `tests/setup.ts` (FDD-INT-17) as limpa no `beforeEach` antes das tabelas das quais dependem por FK (`orders`, `customers`). (verificação: `npm run db:migrate` em banco limpo e execução da suíte vitest com banco real. Cobre FDD-FLUXO-01.)

## 13. Riscos e mitigação

| ID | Risco | Mitigação |
| -- | ----- | --------- |
| FDD-RISCO-01 | Indisponibilidade da outbox derruba a mudança de status. | Ver RFC-RISCO-01; cobertura técnica em FDD-CA-02. |
| FDD-RISCO-02 | Worker cai entre marcar PROCESSING e registrar o resultado, deixando evento preso, ou reenvia (at-least-once). | A definir (GAP-06, lacuna para revisão do RFC): recuperação de eventos PROCESSING; a duplicidade é tratada por X-Event-Id no cliente. |
| FDD-RISCO-03 | O log de aplicação do próprio cliente já vazou secret antes; o armazenamento da secret é A definir (GAP-04). | Revisão de segurança da Sofia sobre a geração de secret e o HMAC (RFC-IMP-04, RFC-RISCO-05); armazenamento e redact em log: A definir (GAP-04 e GAP-05, lacuna para revisão do RFC). |
| FDD-RISCO-04 | Usar `order.status` em vez de `to` no payload gera evento com status antigo, pois `order` foi carregado antes do update. | `publishWebhookEvent` recebe `from` e `to` explícitos (FDD-INT-01) e FDD-CA-01 confere `to_status`. |

## 14. Pendências

| Item | Depende de |
| ---- | ---------- |
| FDD-RES-08 (lacuna) | [RFC-QA-01](RFC.md#5-questões-em-aberto) |

| Lacuna | Pergunta | Origem | Nota |
| ------ | -------- | ------ | ---- |
| GAP-03 | Qual critério de sucesso da resposta (2xx?) e quais respostas contam como falha retentável ou permanente? | [09:42] Diego: "Cliente lento que não responde em 10s a gente trata como falha e marca pra retry." | Lacuna para revisão, não é requisito. |
| GAP-04 | A secret fica armazenada em claro, cifrada ou com hash? (HMAC exige o valor) | [09:46] Sofia: "HMAC e geração de secret eu quero olhar com calma." | Lacuna para revisão, não é requisito. |
| GAP-05 | Redact de secret e X-Signature nos logs do Pino não tem fala; o mapa de integração sugeriu, mas não é requisito. | sem fala | Lacuna para revisão, não é requisito. |
| GAP-06 | Como recuperar eventos presos em PROCESSING se o worker cair? | sem fala | Lacuna para revisão, não é requisito. |
| GAP-07 | Tamanho do batch do worker ('batch pequeno' sem número). | [09:08] Diego: "Worker lê só os pendentes em batch pequeno" | Lacuna para revisão, não é requisito. |
| GAP-08 | Em replay, o evento mantém o event_id e zera attemptCount? Um segundo replay do mesmo item é permitido? | [09:18] Diego: "Recoloca na outbox como pendente." | Lacuna para revisão, não é requisito. |
| GAP-09 | Durante a rotação, qual secret assina os envios nas 24h de tolerância (só a nova ou ambas)? Formato do X-Signature (hex, prefixo sha256=). Rotação repetida dentro de 24h. | [09:21] Sofia: "a antiga fica válida por 24 horas em paralelo" | Lacuna para revisão, não é requisito. |
| GAP-10 | Onde o limite de 64KB é checado (inserção ou envio) e qual o destino do evento (DLQ, FAILED)? | [09:23] Sofia: "a gente não envia" | Lacuna para revisão, não é requisito. |
| GAP-11 | O que fazer com eventos pendentes ao DELETE ou desativar um webhook? | sem fala | Lacuna para revisão, não é requisito. |
| GAP-12 | Lista vazia de status no filtro significa 'todos'? O filtro aceita PENDING, que só ocorre na criação do pedido (sem evento)? | [09:33] Marcos: "Filtro de eventos é uma lista dos status que o webhook quer ouvir." | Lacuna para revisão, não é requisito. |
| GAP-13 | Paths não definidos na reunião: rotação de secret, listagem por customer, prefixo /api/v1 nos paths do replay e deliveries. | [09:32] Larissa: "o customer_id é passado no body ou no path" | Lacuna para revisão, não é requisito. |
| GAP-14 | Campos 'básicos da order' do payload além de total_cents (ex.: subtotal, desconto). | [09:43] Diego: "e os campos básicos da order tipo total_cents" | Lacuna para revisão, não é requisito. |
| GAP-15 | Ferramenta de coleta de métricas e de tracing: A definir (sem biblioteca no código); nível de log dos eventos do worker; labels das métricas além de result e customer_id; limiares de alerta sem fonte. | sem fala | Lacuna para revisão, não é requisito. |
| GAP-16 | Código WEBHOOK_SECRET_REQUIRED citado por Bruno [09:28] como exemplo sem cenário definido (a secret é gerada pela plataforma); não entrou na matriz. | [09:28] Bruno: "WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED" | Lacuna para revisão, não é requisito. |
| GAP-17 | Nomes das tabelas deliveries/endpoints e das variáveis de ambiente do worker. | sem fala | Lacuna para revisão, não é requisito. |
| GAP-18 | Truncamento do corpo de resposta gravado em webhook_deliveries (sem fala). | sem fala | Lacuna para revisão, não é requisito. |
