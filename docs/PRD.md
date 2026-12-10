### PRD: Order Management System (OMS) Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Data: 2026-11-20
Responsável: Marcos (Product Manager)

---

### Resumo e contexto da feature

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status dos pedidos muda, em vez de consultar o GET /orders de tempos em tempos. A feature envia webhooks de saída com o evento de mudança de status, assinados e com retry, e dá aos clientes a gestão dos seus webhooks pela API.

---

### Contexto, público e problema

#### Público-alvo e cenários de uso

Público-alvo
- **PRD-PUB-01.** Clientes B2B Atlas Comercial, MaxDistribuição e Nova Cargo, que pediram a notificação de mudança de status dos seus pedidos
- **PRD-PUB-02.** Usuários que representam o cliente, autenticados com JWT do sistema, que cadastram e gerenciam os webhooks diretamente pela API
- **PRD-PUB-03.** Usuários com role ADMIN, que reprocessam eventos da DLQ

Cenários de uso chave
- **PRD-CEN-01.** O cliente cadastra um webhook com a URL e a lista de status que quer receber
- **PRD-CEN-02.** O cliente recebe a notificação quando o status de um pedido seu muda, sem precisar consultar o GET /orders
- **PRD-CEN-03.** O cliente consulta o histórico de entregas dos seus webhooks
- **PRD-CEN-04.** O cliente rotaciona a secret do seu webhook pela API
- **PRD-CEN-05.** O ADMIN reprocessa manualmente um evento que foi para a DLQ

Onde essa feature será implantada
- Novo módulo src/modules/webhooks na API existente do OMS, mais um worker em processo separado (src/worker.ts), usando o mesmo banco MySQL e o mesmo stack.

#### Problema e motivação

Problemas priorizados
- **PRD-PROB-01.** Os clientes consultam o GET /orders de tempos em tempos para saber se o status mudou, o que deixa a integração lenta e cara para eles. Impacto: Integração lenta e cara para os clientes B2B, que precisam atualizar manualmente. Prioridade: alta
- **PRD-PROB-02.** A Atlas Comercial pode migrar para o concorrente se a feature não for entregue até o fim do trimestre. Impacto: Risco de perda de cliente (Atlas migrar para o concorrente). Prioridade: alta

---

### Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| -- | -------- | ------- | ---- |
| PRD-OBJ-01 | Entregar o webhook ao cliente em tempo real | Tempo entre a mudança de status do pedido e a entrega do webhook | Menos de 10 segundos |
| PRD-OBJ-02 | Entregar a feature em produção a tempo de atender a Atlas Comercial | Prazo de entrega da feature | Fim de novembro; estimativa de três sprints, incluindo a revisão de segurança da Sofia no fim |

---

### Escopo (incluso e fora de escopo)

Incluso
- **PRD-ESC-01.** Webhooks de saída (outbound) do OMS para os clientes, com o evento de mudança de status do pedido
- **PRD-ESC-02.** Cadastro, edição, remoção e listagem dos webhooks do cliente, com escolha dos status que ele quer receber
- **PRD-ESC-03.** Entrega assinada com HMAC-SHA256, retry com backoff e DLQ
- **PRD-ESC-04.** Rotação da secret pela API, com a anterior válida por 24 horas
- **PRD-ESC-05.** Histórico de entregas por webhook, consultável pelo cliente
- **PRD-ESC-06.** Endpoint de replay manual de DLQ, restrito a ADMIN

Fora de escopo
- **PRD-EXC-01.** **Descartado (escopo só outbound).** Webhooks recebidos de clientes (inbound): a feature é só de saída
- **PRD-EXC-02.** **Adiado.** Aviso por email ao cliente quando o webhook falha (adiado para uma próxima fase)
- **PRD-EXC-03.** **Adiado.** Rate limiting de envio por cliente (adiado: observar e decidir depois)
- **PRD-EXC-04.** **Adiado (projeto separado).** Dashboard visual para o cliente ver os webhooks (projeto separado do time de frontend)
- **PRD-EXC-05.** **Fora desta feature.** Arquivamento das linhas entregues da outbox (fora do escopo da feature)
- **PRD-EXC-06.** **Adiado.** Escala do worker para múltiplas instâncias (problema do futuro)

---

### Requisitos funcionais

#### PRD-FR-01 Cadastrar webhook
O cliente cadastra um webhook pela API, autenticado com JWT, informando a URL e a lista de status que quer receber. A secret é gerada pela plataforma e devolvida na criação.

**Fluxo principal**
- POST de cadastro com url e a lista de status de interesse
- Plataforma gera a secret única do endpoint e a devolve na criação
- A URL precisa ser https; o customer_id vem no body ou no path, não do JWT

**Fluxos alternativos e exceções**
- URL http é recusada com erro de validação

**Erros previstos**
- Códigos de erro com prefixo WEBHOOK_ (ex.: WEBHOOK_INVALID_URL)

**Prioridade:** alta

---

#### PRD-FR-02 Editar, remover e listar webhooks
O cliente edita (PATCH), remove (DELETE) e lista (GET) os webhooks de um customer. Qualquer role autenticada pode usar, por enquanto.

**Fluxo principal**
- PATCH para editar o webhook
- DELETE para remover o webhook
- GET para listar os webhooks de um customer

**Fluxos alternativos e exceções**
- Nenhum identificado

**Erros previstos**
- WEBHOOK_NOT_FOUND quando o webhook não existe

**Prioridade:** alta

---

#### PRD-FR-03 Filtrar eventos por status
Cada webhook escolhe a lista de status que quer ouvir. O filtro é aplicado na inserção da outbox: se nenhum webhook do customer quer aquele status, o evento nem é inserido. Cada webhook interessado gera sua própria linha na outbox, com event_id próprio e retry independente.

**Fluxo principal**
- Webhook guarda a lista de status de interesse
- Na mudança de status, só entra na outbox o evento que algum webhook do customer quer

**Fluxos alternativos e exceções**
- Nenhum identificado

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-04 Registrar o evento de mudança de status na mesma transação
Na mudança de status do pedido (changeStatus), o evento é gravado na outbox dentro da mesma transação que atualiza o pedido e o histórico, com snapshot do payload na inserção.

**Fluxo principal**
- Pedido muda de status
- Uma linha por webhook interessado é inserida na outbox na mesma transação, com o payload já renderizado
- Commit grava status e evento juntos

**Fluxos alternativos e exceções**
- Se a inserção na outbox falhar, a transação inteira sofre rollback

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-05 Entregar o evento assinado ao cliente
Um worker em processo separado lê a outbox e envia ao cliente uma chamada HTTP com payload JSON enxuto, assinada com HMAC-SHA256.

**Fluxo principal**
- Worker busca os eventos pendentes mais antigos a cada 2 segundos
- Envia um JSON enxuto com os dados da mudança de status e os campos básicos do pedido, sem os itens (formato e headers detalhados no [FDD](FDD.md))
- A requisição leva o identificador do evento, a assinatura, o timestamp de envio e o identificador do webhook
- Resposta de sucesso marca o evento como entregue

**Fluxos alternativos e exceções**
- Sem resposta em 10 segundos, o worker trata como falha e marca para retry

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-06 Reenviar com backoff e mover para a DLQ
Falha na entrega gera retry com backoff exponencial: 1 envio inicial mais 5 retries (6 envios). Se o 5º retry falhar, o evento vai para a DLQ, em tabela separada, com payload, motivo da falha e timestamp.

**Fluxo principal**
- Envio inicial falha
- Retries agendados com backoff de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas
- Se o 5º retry (6º envio) falhar, o evento é movido para a DLQ

**Fluxos alternativos e exceções**
- Cliente indisponível por cerca de 15 horas leva o evento à DLQ

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-07 Consultar o histórico de entregas
O cliente consulta as últimas entregas do seu webhook, com sucesso ou falha, payload, resposta e tempo de resposta.

**Fluxo principal**
- GET /webhooks/:id/deliveries lista os últimos 100 envios do webhook
- Cada item traz sucesso/falha, payload, response e tempo de resposta

**Fluxos alternativos e exceções**
- Nenhum identificado

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-08 Reprocessar evento da DLQ (ADMIN)
O ADMIN recoloca um evento da DLQ na outbox como pendente, e a ação fica registrada para auditoria.

**Fluxo principal**
- POST /admin/webhooks/dead-letter/:id/replay com role ADMIN
- Evento volta para a outbox como pendente
- Sistema registra quem fez o replay

**Fluxos alternativos e exceções**
- Usuário sem role ADMIN não pode executar o replay

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

#### PRD-FR-09 Rotacionar a secret do webhook
O cliente pede uma nova secret pela API. A anterior continua válida por 24 horas e depois deixa de valer. Como o resto da configuração de webhook, exige usuário autenticado de qualquer role.

**Fluxo principal**
- Cliente solicita nova secret pela API
- Nova secret passa a assinar as entregas
- A secret antiga segue válida por 24 horas em paralelo e depois expira

**Fluxos alternativos e exceções**
- Nenhum identificado

**Erros previstos**
- Nenhum identificado

**Prioridade:** alta

---

### Requisitos não funcionais

Performance
- **PRD-NFR-01.** Entrega ao cliente em menos de 10 segundos
- **PRD-NFR-02.** Polling do worker a cada 2 segundos, com latência de leitura de até 2 segundos no pior caso, aceita
- **PRD-NFR-03.** Timeout de 10 segundos na chamada HTTP do worker

Disponibilidade
- **PRD-NFR-04.** O worker roda em processo separado da API, para que o reinício da API não derrube o worker

Segurança e autorização
- **PRD-NFR-05.** Assinatura HMAC-SHA256 sobre o corpo do request, enviada em header
- **PRD-NFR-06.** Secret única por endpoint de webhook, não global
- **PRD-NFR-07.** Rotação de secret com período de tolerância de 24 horas
- **PRD-NFR-08.** URL do webhook obrigatoriamente https, com validação no schema Zod
- **PRD-NFR-09.** Replay de DLQ exige role ADMIN (requireRole existente) e registra quem executou

Observabilidade
- **PRD-NFR-10.** Logs com o Pino, já usado no projeto inteiro, sem ferramenta nova

Confiabilidade e integridade de dados
- **PRD-NFR-11.** Entrega at-least-once: o cliente pode receber o mesmo evento duas vezes
- **PRD-NFR-12.** X-Event-Id com UUID único por evento, para o cliente deduplicar do lado dele
- **PRD-NFR-13.** Evento gravado na mesma transação da mudança de status, sem caso de status mudar e evento não sair
- **PRD-NFR-14.** Ordenação por order_id, sem garantia global, enquanto houver um único worker
- **PRD-NFR-15.** Limite de 64KB de payload, com erro se ultrapassar
- **PRD-NFR-16.** Payload gravado como snapshot na inserção da outbox

Compatibilidade e portabilidade
- **PRD-NFR-17.** Códigos de erro com prefixo WEBHOOK_, seguindo AppError e o error middleware existentes
- **PRD-NFR-18.** Ids em UUID, como no resto do projeto

Compliance
- A definir (não levantado na entrevista)

Acessibilidade no frontend consumidor
- A definir (não levantado na entrevista)

---

### Arquitetura e abordagem

Abordagem
- Padrão outbox no MySQL existente, com worker em processo separado que entrega os eventos aos clientes; detalhes em [RFC](RFC.md).

Componentes
- A definir (não levantado na entrevista)

Integrações
- A definir (não levantado na entrevista)

### Decisões e trade-offs

#### PRD-DEC-01: Outbox no MySQL, gravada na mesma transação da mudança de status ([ADR-001](adrs/ADR-001-outbox-mysql-transacao-atomica.md))
- **Justificativa:** Sem infra nova e sem inconsistência entre status e evento.
- **Trade-off:** Falha na outbox derruba a mudança de status.

#### PRD-DEC-02: Worker com polling a cada 2 segundos ([ADR-002](adrs/ADR-002-worker-polling-2-segundos.md))
- **Justificativa:** Atende o requisito de menos de 10 segundos sem mecanismo de notificação adicional, que o MySQL não oferece nativamente.
- **Trade-off:** Até 2 segundos de latência de leitura.

#### PRD-DEC-03: Worker em processo separado e único, ordenação por order_id ([ADR-003](adrs/ADR-003-worker-processo-separado-unico.md))
- **Justificativa:** Isolamento da API e ordem previsível.
- **Trade-off:** Não escala horizontalmente e não há ordenação global.

#### PRD-DEC-04: Retry com backoff exponencial e 5 tentativas ([ADR-004](adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md))
- **Justificativa:** Cobre manutenções sem deixar evento pendurado.
- **Trade-off:** Até quase 15 horas de atraso antes da falha permanente.

#### PRD-DEC-05: DLQ em tabela separada com replay manual por ADMIN ([ADR-005](adrs/ADR-005-dlq-tabela-separada-replay-admin.md))
- **Justificativa:** Outbox limpa e evidência para debug e reprocessamento.
- **Trade-off:** Reprocessamento é manual.

#### PRD-DEC-06: HMAC-SHA256 com secret por endpoint e rotação com 24h de tolerância ([ADR-006](adrs/ADR-006-hmac-sha256-secret-por-endpoint.md))
- **Justificativa:** Isola o vazamento de uma secret a um cadastro e permite migrar sem corte.
- **Trade-off:** Duas secrets válidas por 24 horas e rotação exposta pela API.

#### PRD-DEC-07: Entrega at-least-once com X-Event-Id ([ADR-007](adrs/ADR-007-entrega-at-least-once-x-event-id.md))
- **Justificativa:** Padrão de mercado e mais simples que exactly-once.
- **Trade-off:** O cliente precisa deduplicar do lado dele.

#### PRD-DEC-08: Reuso dos padrões existentes: módulo src/modules/webhooks, AppError, Pino e error middleware ([ADR-008](adrs/ADR-008-reuso-padroes-modulo-webhooks.md))
- **Justificativa:** Consistência com a base e nenhuma dependência nova.
- **Trade-off:** Módulo preso aos padrões atuais; o worker tem Prisma próprio.

---

### Dependências

#### PRD-DEP-01 Organizacional: Revisão de segurança da Sofia
Reservar pelo menos dois dias úteis para a Sofia revisar o código de segurança (HMAC e geração de secret) antes do deploy.

#### PRD-DEP-02 Organizacional: Documentação no portal de desenvolvedor (Marcos)
Marcos documenta no portal como integrar via API e destaca a entrega at-least-once com deduplicação por event_id.

#### PRD-DEP-03 Organizacional: Confirmação do prazo com a Atlas (Marcos)
Marcos confirma o prazo com a Atlas e atualiza os clientes.

#### PRD-DEP-04 Técnica: Alteração no changeStatus do order.service
A transação de mudança de status passa a chamar publishWebhookEvent(tx, order, fromStatus, toStatus) para inserir na outbox.

#### PRD-DEP-05 Técnica: MySQL e Prisma existentes
A outbox e a DLQ usam o MySQL atual; o worker usa o mesmo banco e DATABASE_URL, com PrismaClient próprio.

#### PRD-DEP-06 Organizacional: Usuários que representam o cliente com JWT
Os clientes cadastram os webhooks pela API com JWT de usuários que os representam no sistema.

#### PRD-DEP-07 Externa: Cliente preparado para deduplicar eventos
O cliente precisa tratar o mesmo evento recebido duas vezes, deduplicando pelo X-Event-Id.

---

### Riscos e mitigação

#### PRD-RISCO-01 Falha na gravação da outbox faz a mudança de status sofrer rollback.
- **Probabilidade:** baixa. Justificativa: a outbox fica no mesmo MySQL da transação de status.
- **Impacto:** A indisponibilidade da outbox afeta o fluxo de pedidos.
- **Mitigação:**
  - Aceito de propósito: não pode haver caso de status mudar sem o evento sair.
- **Plano de contingência:** A definir (sem origem na reunião).

#### PRD-RISCO-02 Sem garantia de ordenação global; só por order_id e enquanto houver um único worker.
- **Probabilidade:** baixa. Justificativa: Baixa enquanto houver um único worker; escalar é problema do futuro.
- **Impacto:** Escalar o worker perde a ordem.
- **Mitigação:**
  - Documentar como limitação conhecida; os clientes nunca pediram ordenação global.
- **Plano de contingência:** Particionar por order_id ou usar lock pessimista ao escalar.

#### PRD-RISCO-03 O cliente pode receber o evento com muito atraso: a janela de retry chega a quase 15 horas.
- **Probabilidade:** media. Justificativa: indisponibilidade de cliente já aconteceu.
- **Impacto:** Evento pode ficar até quase 15 horas sem ser entregue antes de ir para a DLQ.
- **Mitigação:**
  - Aceito pelo produto: cliente fora do ar por esse tempo já tem problema sério.
- **Plano de contingência:** Replay manual pelo ADMIN a partir da DLQ.

#### PRD-RISCO-04 Vazamento da secret de um cliente, que já aconteceu em log de aplicação dele.
- **Probabilidade:** media. Justificativa: já aconteceu com cliente.
- **Impacto:** Terceiros poderiam forjar eventos assinados daquele cadastro.
- **Mitigação:**
  - Secret única por endpoint limita o dano a um cadastro.
  - Rotação com grace period de 24 horas permite migrar sem corte.
- **Plano de contingência:** Cliente rotaciona a secret pela API; a antiga vale por 24 horas.

#### PRD-RISCO-05 O cliente recebe o mesmo evento duas vezes (at-least-once).
- **Probabilidade:** alta. Justificativa: é comportamento esperado da garantia at-least-once.
- **Impacto:** Processamento duplicado no lado do cliente se ele não deduplicar.
- **Mitigação:**
  - X-Event-Id único em cada evento para deduplicação.
  - Destacar o comportamento no portal de desenvolvedor.
- **Plano de contingência:** Cliente deduplica pelo event_id do lado dele.

#### PRD-RISCO-06 Cliente com muitos pedidos mudando de status pode receber uma rajada de chamadas, pois não há rate limiting de envio.
- **Probabilidade:** A definir. Justificativa: a reunião decidiu observar em produção antes de classificar.
- **Impacto:** Cliente bombardeado com chamadas (ex.: 50 em um minuto).
- **Mitigação:**
  - Observar o comportamento e decidir depois.
- **Plano de contingência:** Implementar rate limiting se virar problema.

#### PRD-RISCO-07 A Atlas pode migrar para o concorrente se o prazo de fim de trimestre não for cumprido.
- **Probabilidade:** media. Justificativa: ameaça explícita do cliente.
- **Impacto:** Perda de cliente B2B.
- **Mitigação:**
  - Estimativa de três sprints com revisão de segurança incluída, prazo confirmado com a Atlas pelo PM.
- **Plano de contingência:** A definir (sem origem na reunião).

---

### Critérios de aceitação
Checklist objetivo que define se a feature está pronta.

- **PRD-CA-01.** O webhook recebe o evento em menos de 10 segundos após a mudança de status do pedido
- **PRD-CA-02.** O cadastro de webhook com URL http é recusado com erro de validação
- **PRD-CA-03.** Evento com payload acima de 64KB não é enviado e gera erro
- **PRD-CA-04.** Se a inserção na outbox falhar, a mudança de status sofre rollback
- **PRD-CA-05.** Webhook que não escolheu o status da mudança não gera linha na outbox
- **PRD-CA-06.** Sem resposta em 10 segundos, a tentativa conta como falha e vai para retry
- **PRD-CA-07.** Após o envio inicial e 5 retries com backoff 1m/5m/30m/2h/12h sem sucesso (6 envios), o evento vai para a DLQ
- **PRD-CA-08.** Replay de DLQ só funciona com role ADMIN e registra quem o executou
- **PRD-CA-09.** Após a rotação, a secret antiga segue válida por 24 horas e depois deixa de valer
- **PRD-CA-10.** Toda entrega leva o identificador único do evento, a assinatura HMAC, o timestamp de envio e o identificador do webhook (nomes dos headers no [FDD](FDD.md))
- **PRD-CA-11.** Reenvios do mesmo evento mantêm o mesmo X-Event-Id

---

### Estratégia de testes e validação

**PRD-TEST-01.** Tipos de teste obrigatórios
- Testes ponta a ponta da integração com o order.service (vitest + supertest com banco MySQL real, no padrão de tests/orders.test.ts)
- Revisão de segurança do código de HMAC e geração de secret pela Sofia, com pelo menos dois dias úteis antes do deploy
- Revisão do design com Bruno e Diego antes de começar a codar

Estratégia de validação
- Validar os critérios de aceitação deste PRD com testes ponta a ponta no padrão já usado no projeto (supertest contra a API e banco real, tabelas limpas por tests/setup.ts), cobrindo a gravação na outbox dentro do changeStatus, entrega, retry, DLQ e replay; os critérios técnicos detalhados ficam no [FDD](FDD.md). A revisão de segurança da Sofia é etapa obrigatória antes do deploy, incluída nas três sprints.
