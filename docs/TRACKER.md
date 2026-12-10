# Tracker de rastreabilidade

Liga cada item registrado nos documentos da feature à sua origem na transcrição da reunião ou no código fonte. Gerado por `/tracker-build`; não edite à mão.

| Campo | Valor |
| ----- | ----- |
| Gerado em | 2026-11-20 |
| Transcrição | TRANSCRICAO.md |
| Código | . |
| Cobertura | 321 de 326 itens identificáveis (98.5%) |
| Itens sem origem verificada | 5 |
| Linhas com fonte TRANSCRICAO | 290 (90.3%) |
| Linhas com fonte CODIGO | 31 |

Fonte `TRANSCRICAO`: localização `[hh:mm] Falante`, com o timestamp como está na transcrição. Fonte `CODIGO`: caminho do arquivo a partir da raiz do código. Quando um item tem mais de uma origem do mesmo tipo, elas aparecem separadas por `;`.

## Cobertura por documento

| Documento | Itens identificáveis | Com origem verificada | Cobertura |
| --------- | -------------------- | --------------------- | --------- |
| docs/PRD.md | 85 | 85 | 100% |
| docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | 13 | 13 | 100% |
| docs/adrs/ADR-002-worker-polling-2-segundos.md | 7 | 7 | 100% |
| docs/adrs/ADR-003-worker-processo-separado-unico.md | 13 | 13 | 100% |
| docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | 8 | 8 | 100% |
| docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | 11 | 11 | 100% |
| docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | 10 | 10 | 100% |
| docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | 8 | 8 | 100% |
| docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | 12 | 12 | 100% |
| docs/RFC.md | 47 | 47 | 100% |
| docs/FDD.md | 112 | 107 | 96% |

## Itens

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| -- | --------- | ---- | ----------------- | ----- | ----------- |
| PRD-CA-01 | docs/PRD.md | Critério de Aceite | O webhook recebe o evento em menos de 10 segundos após a mudança de status do pedido | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de Aceite | O cadastro de webhook com URL http é recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-03 | docs/PRD.md | Critério de Aceite | Evento com payload acima de 64KB não é enviado e gera erro | TRANSCRICAO | [09:24] Larissa |
| PRD-CA-04 | docs/PRD.md | Critério de Aceite | Se a inserção na outbox falhar, a mudança de status sofre rollback | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-05 | docs/PRD.md | Critério de Aceite | Webhook que não escolheu o status da mudança não gera linha na outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-06 | docs/PRD.md | Critério de Aceite | Sem resposta em 10 segundos, a tentativa conta como falha e vai para retry | TRANSCRICAO | [09:42] Diego |
| PRD-CA-07 | docs/PRD.md | Critério de Aceite | Após o envio inicial e 5 retries com backoff 1m/5m/30m/2h/12h sem sucesso (6 envios), o evento vai para a DLQ | TRANSCRICAO | [09:17] Larissa; [09:17] Diego |
| PRD-CA-08 | docs/PRD.md | Critério de Aceite | Replay de DLQ só funciona com role ADMIN e registra quem o executou | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-09 | docs/PRD.md | Critério de Aceite | Após a rotação, a secret antiga segue válida por 24 horas e depois deixa de valer | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de Aceite | Toda entrega leva o identificador único do evento, a assinatura HMAC, o timestamp de envio e o identificador do webho... | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-CA-11 | docs/PRD.md | Critério de Aceite | Reenvios do mesmo evento mantêm o mesmo X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-CEN-01 | docs/PRD.md | Contexto | O cliente cadastra um webhook com a URL e a lista de status que quer receber | TRANSCRICAO | [09:31] Marcos |
| PRD-CEN-02 | docs/PRD.md | Contexto | O cliente recebe a notificação quando o status de um pedido seu muda, sem precisar consultar o GET /orders | TRANSCRICAO | [09:00] Marcos |
| PRD-CEN-03 | docs/PRD.md | Contexto | O cliente consulta o histórico de entregas dos seus webhooks | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-04 | docs/PRD.md | Contexto | O cliente rotaciona a secret do seu webhook pela API | TRANSCRICAO | [09:21] Sofia |
| PRD-CEN-05 | docs/PRD.md | Contexto | O ADMIN reprocessa manualmente um evento que foi para a DLQ | TRANSCRICAO | [09:18] Diego |
| PRD-DEC-01 | docs/PRD.md | Decisão | Outbox no MySQL, gravada na mesma transação da mudança de status (ADR-001) | TRANSCRICAO | [09:06] Diego |
| PRD-DEC-02 | docs/PRD.md | Decisão | Worker com polling a cada 2 segundos (ADR-002) | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Decisão | Worker em processo separado e único, ordenação por order_id (ADR-003) | TRANSCRICAO | [09:12] Diego |
| PRD-DEC-04 | docs/PRD.md | Decisão | Retry com backoff exponencial e 5 tentativas (ADR-004) | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-05 | docs/PRD.md | Decisão | DLQ em tabela separada com replay manual por ADMIN (ADR-005) | TRANSCRICAO | [09:18] Diego |
| PRD-DEC-06 | docs/PRD.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação com 24h de tolerância (ADR-006) | TRANSCRICAO | [09:21] Sofia |
| PRD-DEC-07 | docs/PRD.md | Decisão | Entrega at-least-once com X-Event-Id (ADR-007) | TRANSCRICAO | [09:25] Diego |
| PRD-DEC-08 | docs/PRD.md | Decisão | Reuso dos padrões existentes: módulo src/modules/webhooks, AppError, Pino e error middleware (ADR-008) | TRANSCRICAO | [09:30] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Organizacional: Revisão de segurança da Sofia | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Organizacional: Documentação no portal de desenvolvedor (Marcos) | TRANSCRICAO | [09:40] Marcos; [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Organizacional: Confirmação do prazo com a Atlas (Marcos) | TRANSCRICAO | [09:47] Marcos; [09:49] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Técnica: Alteração no changeStatus do order.service | TRANSCRICAO | [09:41] Bruno |
| PRD-DEP-05 | docs/PRD.md | Dependência | Técnica: MySQL e Prisma existentes | TRANSCRICAO | [09:07] Diego; [09:30] Bruno |
| PRD-DEP-06 | docs/PRD.md | Dependência | Organizacional: Usuários que representam o cliente com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-DEP-07 | docs/PRD.md | Dependência | Externa: Cliente preparado para deduplicar eventos | TRANSCRICAO | [09:24] Diego |
| PRD-ESC-01 | docs/PRD.md | Escopo | Webhooks de saída (outbound) do OMS para os clientes, com o evento de mudança de status do pedido | TRANSCRICAO | [09:02] Marcos |
| PRD-ESC-02 | docs/PRD.md | Escopo | Cadastro, edição, remoção e listagem dos webhooks do cliente, com escolha dos status que ele quer receber | TRANSCRICAO | [09:33] Bruno |
| PRD-ESC-03 | docs/PRD.md | Escopo | Entrega assinada com HMAC-SHA256, retry com backoff e DLQ | TRANSCRICAO | [09:48] Larissa |
| PRD-ESC-04 | docs/PRD.md | Escopo | Rotação da secret pela API, com a anterior válida por 24 horas | TRANSCRICAO | [09:22] Sofia |
| PRD-ESC-05 | docs/PRD.md | Escopo | Histórico de entregas por webhook, consultável pelo cliente | TRANSCRICAO | [09:34] Marcos |
| PRD-ESC-06 | docs/PRD.md | Escopo | Endpoint de replay manual de DLQ, restrito a ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-EXC-01 | docs/PRD.md | Escopo | Descartado (escopo só outbound). Webhooks recebidos de clientes (inbound): a feature é só de saída | TRANSCRICAO | [09:02] Marcos |
| PRD-EXC-02 | docs/PRD.md | Escopo | Adiado. Aviso por email ao cliente quando o webhook falha (adiado para uma próxima fase) | TRANSCRICAO | [09:37] Larissa |
| PRD-EXC-03 | docs/PRD.md | Escopo | Adiado. Rate limiting de envio por cliente (adiado: observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| PRD-EXC-04 | docs/PRD.md | Escopo | Adiado (projeto separado). Dashboard visual para o cliente ver os webhooks (projeto separado do time de frontend) | TRANSCRICAO | [09:40] Larissa |
| PRD-EXC-05 | docs/PRD.md | Escopo | Fora desta feature. Arquivamento das linhas entregues da outbox (fora do escopo da feature) | TRANSCRICAO | [09:08] Diego |
| PRD-EXC-06 | docs/PRD.md | Escopo | Adiado. Escala do worker para múltiplas instâncias (problema do futuro) | TRANSCRICAO | [09:13] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa; [09:23] Sofia |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar, remover e listar webhooks | TRANSCRICAO | [09:33] Bruno; [09:37] Sofia; [09:28] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Filtrar eventos por status | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno; [09:31] Larissa |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Registrar o evento de mudança de status na mesma transação | TRANSCRICAO | [09:40] Bruno; [09:52] Larissa; [09:31] Larissa |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Entregar o evento assinado ao cliente | TRANSCRICAO | [09:09] Diego; [09:43] Diego; [09:44] Diego |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Reenviar com backoff e mover para a DLQ | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:31] Larissa |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Consultar o histórico de entregas | TRANSCRICAO | [09:34] Marcos; [09:31] Larissa; [09:48] Larissa |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Reprocessar evento da DLQ (ADMIN) | TRANSCRICAO | [09:18] Diego; [09:36] Sofia; [09:36] Larissa |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Rotacionar a secret do webhook | TRANSCRICAO | [09:21] Sofia; [09:31] Larissa; [09:48] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Entrega ao cliente em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Polling do worker a cada 2 segundos, com latência de leitura de até 2 segundos no pior caso, aceita | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos na chamada HTTP do worker | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | O worker roda em processo separado da API, para que o reinício da API não derrube o worker | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Assinatura HMAC-SHA256 sobre o corpo do request, enviada em header | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint de webhook, não global | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Rotação de secret com período de tolerância de 24 horas | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-08 | docs/PRD.md | Restrição | URL do webhook obrigatoriamente https, com validação no schema Zod | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Replay de DLQ exige role ADMIN (requireRole existente) e registra quem executou | TRANSCRICAO | [09:36] Larissa |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Logs com o Pino, já usado no projeto inteiro, sem ferramenta nova | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once: o cliente pode receber o mesmo evento duas vezes | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | X-Event-Id com UUID único por evento, para o cliente deduplicar do lado dele | TRANSCRICAO | [09:25] Diego |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Evento gravado na mesma transação da mudança de status, sem caso de status mudar e evento não sair | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-14 | docs/PRD.md | Requisito Não Funcional | Ordenação por order_id, sem garantia global, enquanto houver um único worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-15 | docs/PRD.md | Restrição | Limite de 64KB de payload, com erro se ultrapassar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-16 | docs/PRD.md | Requisito Não Funcional | Payload gravado como snapshot na inserção da outbox | TRANSCRICAO | [09:52] Diego |
| PRD-NFR-17 | docs/PRD.md | Requisito Não Funcional | Códigos de erro com prefixo WEBHOOK_, seguindo AppError e o error middleware existentes | TRANSCRICAO | [09:29] Larissa |
| PRD-NFR-18 | docs/PRD.md | Requisito Não Funcional | Ids em UUID, como no resto do projeto | TRANSCRICAO | [09:51] Larissa |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Entregar o webhook ao cliente em tempo real | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Entregar a feature em produção a tempo de atender a Atlas Comercial | TRANSCRICAO | [09:45] Marcos; [09:46] Larissa; [09:47] Larissa |
| PRD-PROB-01 | docs/PRD.md | Problema | Os clientes consultam o GET /orders de tempos em tempos para saber se o status mudou, o que deixa a integração lenta... | TRANSCRICAO | [09:00] Marcos; [09:31] Larissa; [09:48] Larissa |
| PRD-PROB-02 | docs/PRD.md | Problema | A Atlas Comercial pode migrar para o concorrente se a feature não for entregue até o fim do trimestre. Impacto: Risco... | TRANSCRICAO | [09:00] Marcos; [09:31] Larissa; [09:48] Larissa |
| PRD-PUB-01 | docs/PRD.md | Contexto | Clientes B2B Atlas Comercial, MaxDistribuição e Nova Cargo, que pediram a notificação de mudança de status dos seus p... | TRANSCRICAO | [09:00] Marcos |
| PRD-PUB-02 | docs/PRD.md | Contexto | Usuários que representam o cliente, autenticados com JWT do sistema, que cadastram e gerenciam os webhooks diretament... | TRANSCRICAO | [09:32] Marcos |
| PRD-PUB-03 | docs/PRD.md | Contexto | Usuários com role ADMIN, que reprocessam eventos da DLQ | TRANSCRICAO | [09:36] Sofia |
| PRD-RISCO-01 | docs/PRD.md | Risco | Falha na gravação da outbox faz a mudança de status sofrer rollback. | TRANSCRICAO | [09:04] Bruno; [09:40] Bruno; [09:07] Diego |
| PRD-RISCO-02 | docs/PRD.md | Risco | Sem garantia de ordenação global; só por order_id e enquanto houver um único worker. | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos; [09:12] Diego |
| PRD-RISCO-03 | docs/PRD.md | Risco | O cliente pode receber o evento com muito atraso: a janela de retry chega a quase 15 horas. | TRANSCRICAO | [09:17] Diego; [09:17] Marcos; [09:16] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | Vazamento da secret de um cliente, que já aconteceu em log de aplicação dele. | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| PRD-RISCO-05 | docs/PRD.md | Risco | O cliente recebe o mesmo evento duas vezes (at-least-once). | TRANSCRICAO | [09:24] Diego; [09:26] Marcos; [09:25] Diego |
| PRD-RISCO-06 | docs/PRD.md | Risco | Cliente com muitos pedidos mudando de status pode receber uma rajada de chamadas, pois não há rate limiting de envio. | TRANSCRICAO | [09:38] Diego; [09:39] Larissa; [09:39] Diego |
| PRD-RISCO-07 | docs/PRD.md | Risco | A Atlas pode migrar para o concorrente se o prazo de fim de trimestre não for cumprido. | TRANSCRICAO | [09:00] Marcos; [09:47] Larissa; [09:47] Marcos |
| PRD-TEST-01 | docs/PRD.md | Teste | Tipos de teste obrigatórios | TRANSCRICAO | [09:46] Larissa; [09:46] Sofia; [09:50] Larissa |
| ADR-001 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Decisão | Adotar outbox no MySQL gravada na mesma transação de changeStatus, com worker separado | TRANSCRICAO | [09:08] Larissa; [09:06] Diego; [09:40] Bruno |
| ADR-001-COD-01 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Integração | src/modules/orders/order.service.ts changeStatus | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-COD-02 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Integração | prisma/schema.prisma OrderStatusHistory | CODIGO | prisma/schema.prisma |
| ADR-001-CONS-01 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Trade-off | Se a transação principal commitou, o evento foi registrado; se deu rollback, o evento some junto, sem inconsistência pos | TRANSCRICAO | [09:06] Diego |
| ADR-001-CONS-02 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Trade-off | Não exige infraestrutura nova: usa o MySQL existente. | TRANSCRICAO | [09:07] Diego |
| ADR-001-CONS-03 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Trade-off | Se a inserção na outbox falhar, a mudança de status sofre rollback. | TRANSCRICAO | [09:40] Bruno |
| ADR-001-CONS-04 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Trade-off | A tabela acumula linhas entregues; o arquivamento (cerca de 30 dias) ficou fora do escopo da feature. | TRANSCRICAO | [09:08] Diego |
| ADR-001-CONS-05 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Trade-off | Ganhamos consistência atômica entre status e evento sem infra nova; aceitamos que a fila viva no MySQL e que uma falha n | TRANSCRICAO | [09:07] Diego; [09:40] Bruno |
| ADR-001-CTX-01 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Contexto | Três clientes B2B querem notificação de status; HTTP na transação travaria e causaria rollback | TRANSCRICAO | [09:00] Marcos; [09:04] Bruno |
| ADR-001-OPC-01 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Alternativa Descartada | Webhook síncrono no service de orders | TRANSCRICAO | [09:03] Larissa; [09:06] Diego |
| ADR-001-OPC-02 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Alternativa Descartada | Redis Streams ou fila equivalente | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-REST-01 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Restrição | Não pode haver caso de status mudar sem o evento sair. | TRANSCRICAO | [09:40] Bruno |
| ADR-001-REST-02 | docs/adrs/ADR-001-outbox-mysql-transacao-atomica.md | Restrição | A inserção entra por uma função publishWebhookEvent que recebe o tx da transação corrente, sem injetar o repository inte | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Decisão | Worker faz polling a cada 2 segundos, busca pendentes mais antigos, processa e marca | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-002-CONS-01 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Trade-off | Polling de 2s atende com folga o requisito de menos de 10s | TRANSCRICAO | [09:09] Diego; [09:10] Marcos |
| ADR-002-CONS-02 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Trade-off | Evento espera até 2 segundos pelo worker no pior caso | TRANSCRICAO | [09:10] Larissa |
| ADR-002-CONS-03 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Trade-off | Ganha mecanismo simples; aceita até 2s de latência de leitura | TRANSCRICAO | [09:09] Diego; [09:10] Larissa |
| ADR-002-CTX-01 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Contexto | Worker precisa descobrir eventos pendentes; clientes aceitam <10s; trigger foi questionado | TRANSCRICAO | [09:02] Marcos; [09:09] Bruno |
| ADR-002-OPC-01 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Alternativa Descartada | Trigger do MySQL para notificar worker, descartada por não notificar processo externo | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-REST-01 | docs/adrs/ADR-002-worker-polling-2-segundos.md | Restrição | Latência total abaixo de 10 segundos (tempo real para o cliente) | TRANSCRICAO | [09:02] Marcos |
| ADR-003 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Decisão | Worker em processo separado e único, entry-point próprio, ordenação implícita por order_id, PrismaClient próprio. | TRANSCRICAO | [09:11] Diego; [09:11] Larissa; [09:12] Diego |
| ADR-003-COD-01 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Integração | src/server.ts bootstrap é o entry-point da API; worker será segundo entry-point. | CODIGO | src/server.ts |
| ADR-003-COD-02 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Integração | createPrismaClient em src/config/database.ts cria o PrismaClient de cada processo. | CODIGO | src/config/database.ts |
| ADR-003-CONS-01 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Trade-off | Worker sobrevive a reinícios da API. | TRANSCRICAO | [09:11] Diego |
| ADR-003-CONS-02 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Trade-off | Com um worker, envio segue created_at da outbox e cliente recebe em ordem. | TRANSCRICAO | [09:12] Diego |
| ADR-003-CONS-03 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Trade-off | Sem ordering global, só por order_id e com worker único. | TRANSCRICAO | [09:13] Larissa |
| ADR-003-CONS-04 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Trade-off | Escalar exigirá particionar por order_id ou lock pessimista. | TRANSCRICAO | [09:13] Diego |
| ADR-003-CONS-05 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Trade-off | Ganha isolamento e ordem previsível; aceita não escalar horizontalmente nem ter ordering global. | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| ADR-003-CTX-01 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Contexto | Worker precisa sobreviver a reinícios da API, usa o mesmo banco; dúvida sobre ordem dos eventos. | TRANSCRICAO | [09:11] Diego; [09:12] Larissa |
| ADR-003-OPC-01 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Alternativa Descartada | Worker dentro da instância da API, descartado: reinício da API perde o worker. | TRANSCRICAO | [09:11] Diego |
| ADR-003-OPC-02 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Alternativa Descartada | Múltiplos workers em paralelo, descartado: perde garantia de ordem. | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-003-REST-01 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Restrição | Worker não pode rodar no mesmo processo da API. | TRANSCRICAO | [09:11] Diego |
| ADR-003-REST-02 | docs/adrs/ADR-003-worker-processo-separado-unico.md | Restrição | Mesmo banco e mesma stack da API. | TRANSCRICAO | [09:11] Diego |
| ADR-004 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Decisão | Backoff exponencial, 5 tentativas 1m/5m/30m/2h/12h, depois DLQ | TRANSCRICAO | [09:17] Larissa; [09:15] Diego |
| ADR-004-CONS-01 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Trade-off | Janela de retry cobre indisponibilidades longas (manutenção de 2h) | TRANSCRICAO | [09:16] Diego |
| ADR-004-CONS-02 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Trade-off | Quase 15h entre primeira falha e última tentativa; atraso ao cliente | TRANSCRICAO | [09:17] Diego |
| ADR-004-CONS-03 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Trade-off | Janela cobre manutenções sem evento pendurado; aceita ~15h de atraso | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| ADR-004-CTX-01 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Contexto | Endpoint do cliente offline: definir como e por quanto tempo retentar | TRANSCRICAO | [09:14] Larissa; [09:15] Diego |
| ADR-004-OPC-01 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Alternativa Descartada | Retry indefinido com backoff: O evento ficaria pendurado para sempre se o cliente sumiu. | TRANSCRICAO | [09:15] Diego |
| ADR-004-OPC-02 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Alternativa Descartada | 3 tentativas: Três tentativas em cerca de 30 minutos matariam o evento numa indisponibilidade comum; já | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-004-REST-01 | docs/adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md | Restrição | Após o teto de tentativas não há retry e o evento vai para a DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-005 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Decisão | DLQ na tabela webhook_dead_letter; replay manual via endpoint ADMIN que recoloca na outbox | TRANSCRICAO | [09:18] Diego; [09:19] Larissa; [09:36] Larissa |
| ADR-005-COD-01 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Integração | requireRole em auth.middleware reaproveitado pelo endpoint de replay | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-005-COD-02 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Integração | Rota de users já protegida por requireRole('ADMIN'), padrão seguido pelo replay | CODIGO | src/modules/users/user.routes.ts |
| ADR-005-CONS-01 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Trade-off | Leitura da outbox principal fica mais limpa | TRANSCRICAO | [09:18] Diego |
| ADR-005-CONS-02 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Trade-off | Tabela serve de evidência para debug e reprocessamento | TRANSCRICAO | [09:18] Diego |
| ADR-005-CONS-03 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Trade-off | Reprocessamento não é automático, depende de ADMIN acionar o endpoint | TRANSCRICAO | [09:18] Diego |
| ADR-005-CONS-04 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Trade-off | Ganha outbox limpa e evidência; aceita reprocessamento manual por ADMIN | TRANSCRICAO | [09:18] Diego |
| ADR-005-CTX-01 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Contexto | Onde guardar o evento falho após esgotar tentativas e quem o reprocessa | TRANSCRICAO | [09:17] Larissa |
| ADR-005-OPC-01 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Alternativa Descartada | Marcar como failed na própria outbox; descartada por leitura menos limpa e perda de evidência | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-005-REST-01 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Restrição | Replay exige role ADMIN | TRANSCRICAO | [09:36] Sofia |
| ADR-005-REST-02 | docs/adrs/ADR-005-dlq-tabela-separada-replay-admin.md | Restrição | Endpoint de replay deve logar quem fez o replay, para auditoria | TRANSCRICAO | [09:36] Sofia |
| ADR-006 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 no corpo, secret por endpoint, rotação com secret antiga válida por 24h | TRANSCRICAO | [09:22] Sofia; [09:20] Sofia |
| ADR-006-COD-01 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Integração | redactPaths do Pino cobre password e token, não a secret de webhook | CODIGO | src/shared/logger/index.ts |
| ADR-006-CONS-01 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Trade-off | Vazamento de uma secret fica restrito a um endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-006-CONS-02 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Trade-off | HMAC-SHA256 é padrão de mercado, verificável com biblioteca comum | TRANSCRICAO | [09:20] Sofia |
| ADR-006-CONS-03 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Trade-off | Na rotação, duas secrets ficam válidas em paralelo por 24h | TRANSCRICAO | [09:21] Sofia |
| ADR-006-CONS-04 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Trade-off | Configuração do webhook armazena a secret junto de url, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-006-CONS-05 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Trade-off | Ganha isolamento e migração sem corte; aceita duas secrets por 24h e rotação via API | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| ADR-006-CTX-01 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Contexto | Eventos saem para endpoints externos; cliente precisa validar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| ADR-006-OPC-01 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Alternativa Descartada | Secret global da plataforma, descartada pois um vazamento expõe tudo | TRANSCRICAO | [09:21] Sofia |
| ADR-006-REST-01 | docs/adrs/ADR-006-hmac-sha256-secret-por-endpoint.md | Restrição | Secret rotacionável por endpoint da API acessível ao cliente | TRANSCRICAO | [09:21] Sofia |
| ADR-007 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Decisão | Entrega at-least-once com X-Event-Id (UUID gerado na outbox) para dedup no cliente | TRANSCRICAO | [09:26] Larissa; [09:25] Diego |
| ADR-007-COD-01 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Integração | Ids UUID do Prisma; identificador do evento da outbox segue o mesmo padrão | CODIGO | prisma/schema.prisma |
| ADR-007-CONS-01 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Trade-off | At-least-once é padrão de mercado e resolve a grande maioria dos casos | TRANSCRICAO | [09:25] Diego |
| ADR-007-CONS-02 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Trade-off | Cliente precisa estar preparado para duplicatas e deduplicar por event_id | TRANSCRICAO | [09:24] Diego; [09:25] Sofia |
| ADR-007-CONS-03 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Trade-off | Ganha simplicidade sem coordenação; dedup transferida ao cliente e documentada no portal | TRANSCRICAO | [09:25] Diego; [09:26] Marcos |
| ADR-007-CTX-01 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Contexto | Com retry e worker separado, o evento pode ser entregue mais de uma vez | TRANSCRICAO | [09:24] Diego; [09:25] Bruno |
| ADR-007-OPC-01 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Alternativa Descartada | Exactly-once descartada: exige coordenação dos dois lados e é mais complexa | TRANSCRICAO | [09:25] Diego |
| ADR-007-REST-01 | docs/adrs/ADR-007-entrega-at-least-once-x-event-id.md | Restrição | X-Event-Id é UUID único por evento, gerado na entrada na outbox | TRANSCRICAO | [09:25] Diego |
| ADR-008 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Decisão | Reuso máximo: módulo webhooks, AppError WEBHOOK_, Pino, error middleware e Zod. | TRANSCRICAO | [09:30] Larissa; [09:29] Larissa |
| ADR-008-COD-01 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Integração | AppError é a classe base dos erros do webhook. | CODIGO | src/shared/errors/app-error.ts |
| ADR-008-COD-02 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Integração | InsufficientStockError exemplifica o padrão de erro com código próprio. | CODIGO | src/shared/errors/http-errors.ts |
| ADR-008-COD-03 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Integração | errorMiddleware centralizado trata AppError, ZodError e Prisma. | CODIGO | src/middlewares/error.middleware.ts |
| ADR-008-COD-04 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Integração | logger Pino compartilhado reutilizado pelo módulo e worker. | CODIGO | src/shared/logger/index.ts |
| ADR-008-CONS-01 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Trade-off | Middleware de erro centralizado captura erros do módulo sem alteração. | TRANSCRICAO | [09:29] Bruno |
| ADR-008-CONS-02 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Trade-off | Nenhuma dependência nova de logging ou erro. | TRANSCRICAO | [09:29] Bruno |
| ADR-008-CONS-03 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Trade-off | Worker mantém instância própria do PrismaClient. | TRANSCRICAO | [09:30] Bruno |
| ADR-008-CONS-04 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Trade-off | Ganha consistência e zero dependência; aceita padrões presos e Prisma próprio no worker. | TRANSCRICAO | [09:30] Larissa; [09:30] Bruno |
| ADR-008-CTX-01 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Contexto | Base já usa módulos com controller, service, repository, routes e schemas, AppError e Pino. | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno |
| ADR-008-OPC-01 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Alternativa Descartada | PrismaClient compartilhado com a API, descartado pois é por processo. | TRANSCRICAO | [09:29] Diego; [09:30] Bruno |
| ADR-008-REST-01 | docs/adrs/ADR-008-reuso-padroes-modulo-webhooks.md | Restrição | Códigos de erro do módulo levam prefixo WEBHOOK_. | TRANSCRICAO | [09:29] Larissa; [09:28] Bruno |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Webhook síncrono no serviço de pedidos, descartado por acoplar lentidão do cliente | TRANSCRICAO | [09:03] Larissa; [09:06] Diego; [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams ou fila externa, descartada por overengineering de infraestrutura | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger de banco para acionar worker, descartada pois só executa SQL | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Retry indefinido, descartado por deixar eventos pendentes para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Marcar falha na própria outbox, descartado por misturar eventos vivos e mortos | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Entrega exactly-once, descartada por complexidade de coordenação | TRANSCRICAO | [09:25] Diego; [09:25] Sofia |
| RFC-ALT-07 | docs/RFC.md | Alternativa Descartada | Secret global da plataforma, descartada pelo raio de vazamento | TRANSCRICAO | [09:21] Sofia |
| RFC-CTX-01 | docs/RFC.md | Contexto | Três clientes B2B pedem notificação de mudança de status e hoje fazem polling na listagem | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Contexto | Tempo real significa entrega em menos de 10s; fluxo só de saída | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | docs/RFC.md | Contexto | Transação de status já é pesada; dependência externa travaria outros pedidos | TRANSCRICAO | [09:04] Bruno |
| RFC-DEC-01 | docs/RFC.md | Decisão | ADR-001: outbox no MySQL na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| RFC-DEC-02 | docs/RFC.md | Decisão | ADR-002: worker lê a outbox por polling | TRANSCRICAO | [09:10] Larissa |
| RFC-DEC-03 | docs/RFC.md | Decisão | ADR-003: worker em processo separado e único, ordenação por order_id | TRANSCRICAO | [09:11] Diego |
| RFC-DEC-04 | docs/RFC.md | Decisão | ADR-004: retry com backoff exponencial e teto de tentativas | TRANSCRICAO | [09:17] Larissa |
| RFC-DEC-05 | docs/RFC.md | Decisão | ADR-005: DLQ em tabela separada com replay restrito a ADMIN | TRANSCRICAO | [09:36] Larissa |
| RFC-DEC-06 | docs/RFC.md | Decisão | ADR-006: HMAC-SHA256, secret por endpoint, rotação com 24h de tolerância | TRANSCRICAO | [09:22] Sofia |
| RFC-DEC-07 | docs/RFC.md | Decisão | ADR-007: entrega at-least-once com deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| RFC-DEC-08 | docs/RFC.md | Decisão | ADR-008: reuso dos padrões existentes do projeto | TRANSCRICAO | [09:30] Larissa |
| RFC-DEC-09 | docs/RFC.md | Decisão | Filtro dos status do webhook aplicado na inserção da outbox, sem ADR | TRANSCRICAO | [09:34] Bruno; [09:34] Diego |
| RFC-DEC-10 | docs/RFC.md | Decisão | Payload do evento gravado como retrato na inserção da outbox, sem ADR | TRANSCRICAO | [09:52] Diego; [09:52] Bruno |
| RFC-DEC-11 | docs/RFC.md | Decisão | Tempo limite da chamada HTTP do worker, falha enviada a retry, sem ADR | TRANSCRICAO | [09:42] Diego; [09:42] Sofia |
| RFC-FLUXO-01 | docs/RFC.md | Fluxo | Mesma transação atualiza pedido, histórico e outbox; falha na outbox causa rollback | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| RFC-FLUXO-02 | docs/RFC.md | Fluxo | Worker busca pendentes mais antigos em ciclos curtos, envia e marca resultado | TRANSCRICAO | [09:09] Diego |
| RFC-FLUXO-03 | docs/RFC.md | Fluxo | Falha vai a retry com intervalos crescentes; esgotado, vai à DLQ e ADMIN pode recolocar | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| RFC-FLUXO-04 | docs/RFC.md | Fluxo | Evento com identificador único; cliente deduplica duplicatas at-least-once | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| RFC-IMP-01 | docs/RFC.md | Impacto | Transação de status passa a gravar na outbox via função de publicação | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Impacto | Segundo processo (worker) a implantar, mesmo banco, próprio cliente Prisma | TRANSCRICAO | [09:11] Diego; [09:30] Bruno |
| RFC-IMP-03 | docs/RFC.md | Impacto | Clientes B2B devem deduplicar pelo identificador do evento; produto documenta no portal | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| RFC-IMP-04 | docs/RFC.md | Impacto | Código de assinatura exige revisão de segurança da Sofia, mínimo dois dias úteis | TRANSCRICAO | [09:46] Sofia |
| RFC-IMP-05 | docs/RFC.md | Impacto | Estimativa de três sprints contra pedido da Atlas para fim de novembro | TRANSCRICAO | [09:46] Larissa; [09:45] Marcos |
| RFC-PROP-01 | docs/RFC.md | Decisão | Padrão outbox no MySQL, worker separado, HTTP assinado, entrega at-least-once | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| RFC-PROP-02 | docs/RFC.md | Decisão | Módulo webhooks da API no molde dos demais domínios, com cadastro e histórico de entregas | TRANSCRICAO | [09:27] Bruno; [09:33] Bruno; [09:34] Marcos |
| RFC-PROP-03 | docs/RFC.md | Decisão | Função de publicação na transação de status grava evento na outbox se o webhook quer o status | TRANSCRICAO | [09:41] Bruno; [09:41] Diego; [09:34] Bruno |
| RFC-PROP-04 | docs/RFC.md | Decisão | Tabela outbox com payload renderizado como retrato, fonte de leitura do worker | TRANSCRICAO | [09:06] Diego; [09:52] Larissa |
| RFC-PROP-05 | docs/RFC.md | Decisão | Worker em processo separado e instância única, polling, envio HTTP assinado, ordenação por pedido | TRANSCRICAO | [09:11] Diego; [09:09] Diego; [09:12] Diego |
| RFC-PROP-06 | docs/RFC.md | Decisão | Retry com backoff exponencial até teto e DLQ em tabela separada | TRANSCRICAO | [09:15] Diego; [09:18] Diego |
| RFC-PROP-07 | docs/RFC.md | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint rotacionável via API | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia |
| RFC-PROP-08 | docs/RFC.md | Decisão | Replay manual da DLQ restrito a ADMIN, com registro de quem executou | TRANSCRICAO | [09:18] Diego; [09:36] Larissa; [09:36] Sofia |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Como limitar a taxa de envio por cliente em rajadas de mudanças | TRANSCRICAO | [09:38] Diego; [09:39] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Política de arquivamento das linhas entregues da outbox | TRANSCRICAO | [09:08] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | Como escalar o worker a várias instâncias mantendo ordenação por pedido | TRANSCRICAO | [09:13] Bruno; [09:13] Diego |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | Quando endurecer permissões do cadastro de webhook, hoje aberto a qualquer papel | TRANSCRICAO | [09:36] Marcos; [09:37] Sofia |
| RFC-RISCO-01 | docs/RFC.md | Risco | Falha na outbox causa rollback do status, aceito de propósito | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-02 | docs/RFC.md | Risco | Sem ordenação global, só por pedido com worker único | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| RFC-RISCO-03 | docs/RFC.md | Risco | Atraso de até quase 15h na janela de retry, aceito pelo produto | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| RFC-RISCO-04 | docs/RFC.md | Risco | Latência inclui até 2s de polling, dentro do limite de 10s | TRANSCRICAO | [09:10] Larissa |
| RFC-RISCO-05 | docs/RFC.md | Risco | Vazamento de secret de cliente, mitigado por secret por endpoint e rotação | TRANSCRICAO | [09:22] Diego; [09:21] Sofia |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite | Ao mudar o status de um pedido para um status presente no filtro de um webhook do customer, existe uma linha PENDING... | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite | Se a inserção na outbox falha, o status do pedido, o history e o estoque permanecem como antes e a API responde 500 (... | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite | Se nenhum webhook do customer lista o status de destino, nenhuma linha é inserida na outbox. | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite | Cada requisição enviada traz X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e Content-Type: application/json, e o... | TRANSCRICAO | [09:44] Diego |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite | Com endpoint respondendo normalmente, o evento é recebido em menos de 10 segundos após o commit da mudança de status. | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite | Resposta do endpoint acima de 10 segundos no envio inicial é tratada como falha: evento FAILED com `nextAttemptAt` =... | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite | Com endpoint sempre falhando, ocorrem 1 envio inicial e 5 retries (6 envios) nos intervalos 1 min, 5 min, 30 min, 2 h... | TRANSCRICAO | [09:17] Larissa; [09:18] Diego; [09:17] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite | Replay por usuário ADMIN recoloca o evento na outbox como PENDING e gera log com o userId; usuário OPERATOR recebe 40... | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite | POST ou PATCH com url `http://` é recusado com 400 e código WEBHOOK_INVALID_URL, e nada é gravado. | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite | O `customerId` do cadastro vem do body e é independente do usuário do JWT. | TRANSCRICAO | [09:32] Larissa |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite | Evento com payload acima de 64KB não gera chamada HTTP e registra WEBHOOK_PAYLOAD_TOO_LARGE. | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite | Após a rotação, a secret anterior é aceita por 24 horas e deixa de valer depois; a nova secret assina os envios. | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-13 | docs/FDD.md | Critério de Aceite | GET /webhooks/:id/deliveries devolve as últimas 100 entregas com sucesso/falha, payload, resposta e tempo de resposta. | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-14 | docs/FDD.md | Critério de Aceite | `npm run worker` inicia `dist/worker.js` como processo independente; reiniciar a API não interrompe o worker; eventos... | TRANSCRICAO | [09:11] Diego; [09:12] Diego |
| FDD-CA-15 | docs/FDD.md | Critério de Aceite | O payload contém event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id e total... | TRANSCRICAO | [09:43] Diego |
| FDD-CA-16 | docs/FDD.md | Critério de Aceite | Depois que o 6º envio falha (5º retry), o evento deixa de ser lido como pendente na `webhook_outbox`, existe uma linh... | TRANSCRICAO | [09:15] Diego; [09:18] Diego; [09:17] Larissa |
| FDD-CA-17 | docs/FDD.md | Critério de Aceite | Uma migration Prisma (pasta `prisma/migrations/`, script `db:migrate` de package.json) cria as novas tabelas do módul... | CODIGO | package.json; tests/setup.ts |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks: Cadastrar webhook de um customer; a secret é gerada pela plataforma e devolvida só aqui. | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa; [09:23] Sofia |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id: Editar url, filtro de status e estado ativo. | TRANSCRICAO | [09:33] Bruno; [09:37] Sofia; [09:23] Sofia |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id: Remover webhook (efeito sobre eventos pendentes dele: A definir (GAP-11, lacuna para rev... | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | GET /api/v1/customers/:customerId/webhooks: Listar webhooks de um customer (path a confirmar, GAP-13: derivado de "cu... | TRANSCRICAO | [09:33] Bruno; [09:32] Larissa |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /api/v1/webhooks/:id/secret/rotate: O cliente pede nova secret; a anterior segue válida por 24h (path a confirma... | TRANSCRICAO | [09:21] Sofia; [09:37] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries: Histórico das últimas 100 entregas do webhook. | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay: Recolocar na outbox, como PENDING, um evento da DLQ. | TRANSCRICAO | [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | POST <url cadastrada no webhook>: Entrega do evento order.status_changed ao endpoint do cliente. Corpo de no máximo 6... | TRANSCRICAO | [09:43] Diego; [09:44] Diego; [09:45] Diego |
| FDD-CTX-01 | docs/FDD.md | Contexto | Este FDD implementa a proposta do RFC (docs/RFC.md) e as decisões dos ADR-001 a ADR-008; aqui só há o nível de código. | TRANSCRICAO | [09:48] Larissa |
| FDD-CTX-02 | docs/FDD.md | Contexto | A mudança de status ocorre dentro de uma única transação Prisma (`$transaction`) em `OrderService.changeStatus`; a va... | CODIGO | src/modules/orders/order.service.ts |
| FDD-CTX-03 | docs/FDD.md | Contexto | `OrderService.create` cria o pedido em PENDING com histórico aninhado e não passa por `changeStatus`; a publicação de... | CODIGO | src/modules/orders/order.service.ts |
| FDD-CTX-04 | docs/FDD.md | Contexto | O projeto não tem fila, scheduler, cliente HTTP externo, biblioteca de métricas nem de tracing; o uso de `fetch` nati... | CODIGO | package.json |
| FDD-CTX-05 | docs/FDD.md | Contexto | O `errorMiddleware` já converte `AppError` em `{ error: { code, message, details? } }`, `ZodError` em 400 `VALIDATION... | CODIGO | src/middlewares/error.middleware.ts |
| FDD-DADOS-01 | docs/FDD.md | Modelo de Dados | Tabela/entidade webhook_endpoints (cadastro de webhook; nome da tabela A confirmar) | TRANSCRICAO | [09:21] Bruno; [09:21] Sofia |
| FDD-DADOS-02 | docs/FDD.md | Modelo de Dados | Tabela/entidade webhook_outbox | TRANSCRICAO | [09:06] Diego; [09:08] Diego; [09:52] Larissa |
| FDD-DADOS-03 | docs/FDD.md | Modelo de Dados | Tabela/entidade webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Modelo de Dados | Tabela/entidade webhook_deliveries (histórico de entregas; nome A confirmar) | TRANSCRICAO | [09:34] Marcos |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node.js >=20: Conforme `engines` de package.json; uso de `fetch` nativo e `node:crypto` para chamada HTTP e HMAC: a c... | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | Prisma / @prisma/client 5.22.0: Novos models e migration via `db:migrate`. | CODIGO | package.json |
| FDD-DEP-03 | docs/FDD.md | Dependência | zod 3.23.8: Schemas dos webhooks e validação https. | CODIGO | package.json |
| FDD-DEP-04 | docs/FDD.md | Dependência | pino 9.5.0: Logs do módulo e do worker. | CODIGO | package.json |
| FDD-DEP-05 | docs/FDD.md | Dependência | uuid 11.0.3: UUID do evento (já dependência). | CODIGO | package.json |
| FDD-DEP-06 | docs/FDD.md | Dependência | MySQL 8.0 (existente) 8.0: Outbox, DLQ e deliveries no mesmo banco; sem infra nova. | TRANSCRICAO | [09:07] Diego |
| FDD-DEP-07 | docs/FDD.md | Dependência | Segundo processo (worker) -: Passa a existir um processo adicional a implantar; não há Dockerfile nem pipeline hoje. | TRANSCRICAO | [09:11] Diego |
| FDD-DEP-08 | docs/FDD.md | Dependência | Revisão de segurança (Sofia) -: Mínimo de dois dias úteis antes do deploy para HMAC e geração de secret. | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-09 | docs/FDD.md | Dependência | Consumidores B2B (clientes) -: Precisam deduplicar por X-Event-Id e validar X-Signature. | TRANSCRICAO | [09:24] Diego |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND: Id de webhook inexistente em PATCH, DELETE, rotação ou deliveries. | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL: URL do webhook não é https. | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE: Payload serializado acima de 64KB (nome derivado). | TRANSCRICAO | [09:24] Larissa; [09:29] Larissa |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT: Endpoint do cliente não responde em 10 segundos (nome derivado). | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED: Erro de rede ou resposta de falha do endpoint do cliente (nome derivado). | TRANSCRICAO | [09:14] Larissa; [09:15] Diego |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_RETRIES_EXHAUSTED: Os 5 retries foram esgotados e o 6º envio falhou (nome derivado). | TRANSCRICAO | [09:15] Diego; [09:17] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND: Id do replay não existe na DLQ (nome derivado). | TRANSCRICAO | [09:18] Diego |
| FDD-ERRO-08 | docs/FDD.md | Erro | WEBHOOK_OUTBOX_WRITE_FAILED: Falha ao inserir na outbox dentro de `changeStatus` (nome derivado). | TRANSCRICAO | [09:40] Bruno; [09:41] Diego |
| FDD-ESC-01 | docs/FDD.md | Escopo | CRUD de configuração de webhook por customer (POST, PATCH, DELETE, GET), com filtro de status e secret gerada pela pl... | TRANSCRICAO | [09:33] Bruno |
| FDD-ESC-02 | docs/FDD.md | Escopo | Rotação de secret pela API, com a anterior válida por 24h. | TRANSCRICAO | [09:21] Sofia |
| FDD-ESC-03 | docs/FDD.md | Escopo | Histórico de entregas por webhook (GET /webhooks/:id/deliveries). | TRANSCRICAO | [09:34] Marcos |
| FDD-ESC-04 | docs/FDD.md | Escopo | Outbox, worker em polling, retry com backoff, DLQ e replay administrativo. | TRANSCRICAO | [09:48] Larissa |
| FDD-ESC-05 | docs/FDD.md | Escopo | Evento único `order.status_changed`, publicado na mudança de status feita por `changeStatus`. | TRANSCRICAO | [09:43] Diego |
| FDD-EXC-01 | docs/FDD.md | Escopo | Webhooks inbound (clientes enviando eventos para a plataforma). | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-02 | docs/FDD.md | Escopo | E-mail ao cliente quando o webhook falha. | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-03 | docs/FDD.md | Escopo | Rate limiting de envio por cliente. | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-04 | docs/FDD.md | Escopo | Dashboard visual para o cliente. | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-05 | docs/FDD.md | Escopo | Arquivamento das linhas entregues da outbox. | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-06 | docs/FDD.md | Escopo | Mais de um worker em paralelo e ordenação global. | TRANSCRICAO | [09:13] Larissa |
| FDD-EXC-07 | docs/FDD.md | Escopo | Evento na criação do pedido (`OrderService.create`, ponto de integração FDD-INT-02, read_only): não é publicado. | TRANSCRICAO | [09:43] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox. Gatilho: PATCH /api/v1/orders/:id/status chama OrderService.changeStatus | TRANSCRICAO | [09:40] Bruno; [09:34] Bruno; [09:52] Diego |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker. Gatilho: Ciclo de polling do worker a cada 2 segundos (src/worker.ts) | TRANSCRICAO | [09:09] Diego; [09:08] Diego; [09:44] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com backoff. Gatilho: Falha de entrega (WEBHOOK_DELIVERY_TIMEOUT ou WEBHOOK_DELIVERY_FAILED) no FDD-FLUXO-02 | TRANSCRICAO | [09:15] Diego; [09:17] Larissa; [09:42] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay administrativo. Gatilho: Esgotamento do teto de tentativas (FDD-FLUXO-03) e, depois, POST /api/v1/admin/... | TRANSCRICAO | [09:18] Diego; [09:36] Sofia; [09:15] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Cadastro de webhook. Gatilho: POST /api/v1/webhooks | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa; [09:23] Sofia |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Rotação de secret. Gatilho: POST /api/v1/webhooks/:id/secret/rotate (path a confirmar, GAP-13) | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| FDD-INT-01 | docs/FDD.md | Integração | src/modules/orders/order.service.ts (changeStatus): extend. Depois de `tx.orderStatusHistory.create` e antes do `tx.o... | TRANSCRICAO | [09:41] Bruno |
| FDD-INT-02 | docs/FDD.md | Integração | src/modules/orders/order.service.ts (create): read_only. Não alterar: criação não gera evento (FDD-EXC-07). | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-03 | docs/FDD.md | Integração | src/modules/orders/order.status.ts (transitions): reuse. Reutilizar o enum `OrderStatus` do Prisma para `from_status`... | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INT-04 | docs/FDD.md | Integração | prisma/schema.prisma (Customer): extend. Adicionar models de endpoint de webhook, outbox, deliveries e DLQ (ids `Stri... | TRANSCRICAO | [09:51] Larissa; [09:08] Diego |
| FDD-INT-05 | docs/FDD.md | Integração | prisma/migrations/migration_lock.toml (provider): new_alongside. Nova pasta de migration gerada pelo Prisma (`db:migr... | CODIGO | prisma/migrations/migration_lock.toml |
| FDD-INT-06 | docs/FDD.md | Integração | src/routes/index.ts (buildApiRouter): register. Registrar `router.use('/webhooks', buildWebhookRouter(controllers.web... | CODIGO | src/routes/index.ts |
| FDD-INT-07 | docs/FDD.md | Integração | src/app.ts (buildControllers): register. Compor WebhookRepository -> WebhookService -> WebhookController manualmente,... | CODIGO | src/app.ts |
| FDD-INT-08 | docs/FDD.md | Integração | src/server.ts (bootstrap): new_alongside. Criar `src/worker.ts` como segundo entry-point nos moldes de `bootstrap` (l... | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-09 | docs/FDD.md | Integração | src/config/database.ts (createPrismaClient): reuse. `src/worker.ts` importa `prisma` deste módulo, que instancia um P... | TRANSCRICAO | [09:30] Bruno |
| FDD-INT-10 | docs/FDD.md | Integração | package.json (scripts): extend. Adicionar script `worker` (por exemplo `node --env-file=.env dist/worker.js`, no mold... | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-11 | docs/FDD.md | Integração | src/config/env.ts (envSchema): extend. Se o intervalo de polling e o timeout forem configuráveis, expor no padrão `z.... | TRANSCRICAO | [09:09] Diego; [09:42] Diego |
| FDD-INT-12 | docs/FDD.md | Integração | src/middlewares/auth.middleware.ts (requireRole): reuse. `authenticate` em todo o router de webhooks (qualquer role);... | TRANSCRICAO | [09:36] Larissa |
| FDD-INT-13 | docs/FDD.md | Integração | src/shared/errors/app-error.ts (AppError): reuse. Classes de erro do módulo estendem `AppError(message, statusCode, e... | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-14 | docs/FDD.md | Integração | src/shared/logger/index.ts (logger): reuse. Usar `logger` (Pino) no módulo e no worker, com mensagem de evento em sna... | TRANSCRICAO | [09:29] Bruno |
| FDD-INT-15 | docs/FDD.md | Integração | src/middlewares/validate.middleware.ts (validate): reuse. `validate({ params, body, query })` com schemas Zod em `web... | TRANSCRICAO | [09:23] Sofia |
| FDD-INT-16 | docs/FDD.md | Integração | src/shared/http/response.ts (paginated): reuse. Listagens devolvem `{ data, pagination }` via `paginated`; recurso ún... | CODIGO | src/shared/http/response.ts |
| FDD-INT-17 | docs/FDD.md | Integração | tests/setup.ts (orderStatusHistory): extend. Incluir `deleteMany` das novas tabelas em ordem de FK antes de `order` e... | TRANSCRICAO | [09:46] Larissa |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Mudança de status e evento na outbox são atômicos: se a gravação na outbox falha, a mudança de status sofre rollback. | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Cliente com endpoint responsivo recebe o evento em menos de 10 segundos após o commit da mudança de status. | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | Entrega at-least-once com X-Event-Id único por evento para deduplicação no cliente. | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | O cliente consegue validar origem e integridade de cada requisição por HMAC-SHA256 do corpo, com secret única por end... | TRANSCRICAO | [09:22] Sofia |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | O worker roda como processo separado da API (src/worker.ts, npm run worker), com PrismaClient próprio. | TRANSCRICAO | [09:11] Diego; [09:11] Larissa |
| FDD-OBJ-06 | docs/FDD.md | Objetivo | O módulo src/modules/webhooks segue o molde dos demais (controller, service, repository, routes, schemas) e reaprovei... | TRANSCRICAO | [09:30] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | webhook_dead_letter_replayed | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | webhook_delivery_attempted | TRANSCRICAO | [09:34] Marcos; [09:18] Diego |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | http_request (existente) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | X-Event-Id como id de correlação entre outbox, worker e chamada ao cliente; X-Request-Id existente nas chamadas da AP... | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | timeout: 10 segundos. Chamada HTTP do worker; sem resposta em 10s é falha e vai para retry. | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | retry: 1 envio inicial + 5 retries (6 envios no total). O teto de 5 conta retries depois da falha inicial, nos interv... | TRANSCRICAO | [09:17] Larissa; [09:17] Diego; [09:16] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | backoff: 1 min, 5 min, 30 min, 2 h, 12 h. Backoff exponencial; cerca de 15 horas entre a primeira falha e a última te... | TRANSCRICAO | [09:17] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | fallback: DLQ com replay manual. Sem e-mail ao cliente (fora de escopo); a falha permanente vira linha em `webhook_de... | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-05 | docs/FDD.md | Resiliência | dlq: Tabela webhook_dead_letter. Guarda payload, motivo da falha e timestamp; replay manual por ADMIN. | TRANSCRICAO | [09:18] Diego |
| FDD-RES-06 | docs/FDD.md | Resiliência | idempotency: X-Event-Id (UUID). UUID por linha da outbox (um por endpoint interessado), gerado quando o evento entra... | TRANSCRICAO | [09:25] Diego |
| FDD-RES-07 | docs/FDD.md | Resiliência | ordering: Um único worker, ordem de createdAt. Ordenação implícita por order_id enquanto houver um único worker; sem... | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-01 | docs/FDD.md | Risco | Indisponibilidade da outbox derruba a mudança de status. | TRANSCRICAO | [09:41] Diego |
| FDD-RISCO-02 | docs/FDD.md | Risco | Worker cai entre marcar PROCESSING e registrar o resultado, deixando evento preso, ou reenvia (at-least-once). | TRANSCRICAO | [09:24] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco | O log de aplicação do próprio cliente já vazou secret antes; o armazenamento da secret é A definir (GAP-04). | TRANSCRICAO | [09:22] Diego; [09:46] Sofia |
| FDD-RISCO-04 | docs/FDD.md | Risco | Usar `order.status` em vez de `to` no payload gera evento com status antigo, pois `order` foi carregado antes do update. | CODIGO | src/modules/orders/order.service.ts |

## Itens sem origem verificada

Estes itens estão nos documentos, mas a origem não foi encontrada ou não confere. Corrija a fonte ou retire o item do documento.

| ID | Documento | Conteúdo (resumo) | Motivo |
| -- | --------- | ----------------- | ------ |
| FDD-OBS-05 | docs/FDD.md | webhook_deliveries_total | nao_sustenta [09:34] Marcos |
| FDD-OBS-06 | docs/FDD.md | webhook_delivery_duration_ms | nao_sustenta [09:34] Marcos |
| FDD-OBS-07 | docs/FDD.md | webhook_outbox_pending_age_seconds | nao_sustenta [09:02] Marcos |
| FDD-OBS-08 | docs/FDD.md | webhook_dead_letter_total | nao_sustenta [09:18] Diego |
| FDD-OBS-09 | docs/FDD.md | webhook_dead_letter_replays_total | nao_sustenta [09:36] Sofia |
