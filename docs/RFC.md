# RFC: Notificação de mudança de status de pedidos via webhooks outbound

| Campo | Valor |
| ----- | ----- |
| Autor | Bruno Beltrame |
| Status | Em revisão |
| Data | 2026-11-20 |
| Versão | 1.0 |
| Revisores | Larissa, Marcos, Bruno, Sofia, Diego |
| Documentos relacionados | [PRD](PRD.md) · [FDD](FDD.md) · [Tracker](TRACKER.md) |

> Documento submetido à equipe para revisão. Comentários sobre a abordagem, as alternativas e
> as questões em aberto são bem-vindos; detalhes de implementação são discutidos no FDD.

---

## 1. Resumo (TL;DR)

Propomos notificar os clientes B2B por webhooks outbound usando o padrão outbox no MySQL existente, com um worker em processo separado que entrega os eventos, faz retry e move falhas permanentes para uma DLQ com replay manual. O envio síncrono, a fila externa e o gatilho de banco foram descartados na reunião. Há 4 questões em aberto, e 8 decisões já fechadas estão registradas em ADRs.

---

## 2. Contexto e problema

**RFC-CTX-01.** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos pedidos muda. Hoje consultam a listagem de pedidos de tempos em tempos, o que deixa a integração lenta e cara para eles.

**RFC-CTX-02.** Para os clientes, "tempo real" significa entrega em menos de 10 segundos, desde que não precisem ficar atualizando manualmente. O fluxo é só de saída: a plataforma envia e os clientes não enviam nada de volta.

**RFC-CTX-03.** A transação de mudança de status de pedido já é pesada: atualiza o pedido, grava o histórico e debita o estoque. Qualquer dependência de um cliente externo dentro dela travaria mudanças de status de outros pedidos.

O problema de negócio, o público e as métricas de sucesso estão no [PRD](PRD.md).

---

## 3. Proposta técnica

### 3.1 Visão geral

**RFC-PROP-01.** Adotar o padrão outbox no MySQL existente. Quando o status de um pedido muda, o evento é gravado numa tabela de outbox na mesma transação da mudança. Um worker, em processo separado da API, lê essa outbox e dispara as chamadas HTTP assinadas para os clientes. A garantia de entrega é at-least-once.

### 3.2 Componentes e responsabilidades

| ID | Componente | Responsabilidade |
| -- | ---------- | ---------------- |
| RFC-PROP-02 | Módulo webhooks | Novo módulo da API, no mesmo molde dos demais domínios (controller, service, repository, rotas e schemas). Cuida do cadastro e da manutenção dos webhooks de cada cliente, com escolha dos status que ele quer receber, e da consulta ao histórico de entregas. |
| RFC-PROP-03 | Publicação do evento no serviço de pedidos | Ponto de integração dentro da transação de mudança de status. Uma função de publicação recebe o contexto transacional corrente e grava o evento na outbox, sem injetar o repositório do webhook no serviço de pedidos. O evento só é gravado se algum webhook do cliente quer aquele status. |
| RFC-PROP-04 | Outbox | Tabela no MySQL existente que guarda cada evento com o payload já renderizado, como retrato do momento da mudança de status. É a fonte de leitura do worker. |
| RFC-PROP-05 | Worker de entrega | Processo separado da API, com seu próprio entry-point, mesmo banco e mesma stack. Lê periodicamente os eventos pendentes mais antigos, envia a chamada HTTP assinada ao cliente e atualiza o estado do evento. Roda como instância única, o que dá ordenação por pedido. |
| RFC-PROP-06 | Retry e DLQ | Falha de entrega gera novas tentativas com backoff exponencial até um teto. Esgotado o teto, o evento vira falha permanente e vai para uma tabela de dead letter separada da outbox, que guarda payload, motivo da falha e momento. |
| RFC-PROP-07 | Assinatura das requisições | Cada requisição sai assinada por HMAC-SHA256 sobre o corpo, com uma secret única por endpoint de webhook, rotacionável pelo cliente via API. |
| RFC-PROP-08 | Replay administrativo da DLQ | Operação manual restrita à role ADMIN, que recoloca um evento da DLQ na outbox como pendente. Reaproveita o controle de papéis já existente e registra quem executou, para auditoria. |

### 3.3 Fluxo em alto nível

1. **RFC-FLUXO-01.** Quando o status de um pedido muda, a mesma transação atualiza o pedido, grava o histórico e grava o evento na outbox. Se a gravação da outbox falhar, a mudança de status sofre rollback.
2. **RFC-FLUXO-02.** O worker busca em ciclos curtos os eventos pendentes mais antigos, envia cada um ao endpoint do cliente e marca o resultado.
3. **RFC-FLUXO-03.** Se o cliente não responde ou falha, o evento volta para retry com intervalos crescentes. Ao esgotar o teto, vai para a DLQ, de onde um ADMIN pode recolocá-lo na outbox.
4. **RFC-FLUXO-04.** Como a entrega é at-least-once, o mesmo evento pode chegar duas vezes. Cada evento carrega um identificador único, gerado quando entra na outbox, e o cliente faz a deduplicação do lado dele.

Contratos, códigos de erro, parâmetros de resiliência e pontos de integração no código estão
detalhados no [FDD](FDD.md).

---

## 4. Alternativas consideradas

### RFC-ALT-01: Webhook síncrono no serviço de pedidos

- **Descrição:** Disparar a chamada HTTP no próprio serviço quando o status muda.
- **Por que foi descartada:** Cliente lento trava a transação de status de outros pedidos, e cliente fora do ar forçaria rollback da mudança.
- **Trade-off:** Acoplaria a lentidão e a indisponibilidade de qualquer cliente à mudança de status de todos os pedidos.
- **Detalhe:** [ADR-001](adrs/ADR-001-outbox-mysql-transacao-atomica.md)

### RFC-ALT-02: Redis Streams ou fila externa equivalente

- **Descrição:** Publicar os eventos numa fila fora do banco.
- **Por que foi descartada:** Exigiria subir infraestrutura nova, o que é overengineering para um time pequeno.
- **Trade-off:** Teríamos uma fila dedicada, ao custo de subir e operar mais infraestrutura, o que para um time pequeno foi considerado overengineering.
- **Detalhe:** [ADR-001](adrs/ADR-001-outbox-mysql-transacao-atomica.md)

### RFC-ALT-03: Trigger de banco para acionar o worker

- **Descrição:** Usar trigger no MySQL para deixar a leitura mais reativa que o polling.
- **Por que foi descartada:** O MySQL não tem listener nativo e a trigger só executa SQL, sem notificar um processo externo.
- **Trade-off:** Seria mais reativa que o polling, mas exigiria improvisar a notificação do worker (escrever em arquivo ou chamar um endpoint); o polling curto já atende o limite de 10 segundos.
- **Detalhe:** [ADR-002](adrs/ADR-002-worker-polling-2-segundos.md)

### RFC-ALT-04: Retry indefinido com backoff

- **Descrição:** Nunca desistir do evento enquanto o cliente não responder.
- **Por que foi descartada:** O evento ficaria pendurado para sempre se o cliente sumiu.
- **Trade-off:** Evitaria perder eventos, mas deixaria a outbox com pendências sem fim.
- **Detalhe:** [ADR-004](adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md)

### RFC-ALT-05: Marcar o evento falho na própria outbox

- **Descrição:** Em vez de uma tabela separada, manter o evento com estado de falha na outbox principal.
- **Por que foi descartada:** A leitura da outbox principal fica menos limpa e se perde uma trilha de evidência para debug e reprocessamento.
- **Trade-off:** Teria uma tabela a menos, ao custo de misturar eventos vivos e mortos na mesma leitura.
- **Detalhe:** [ADR-005](adrs/ADR-005-dlq-tabela-separada-replay-admin.md)

### RFC-ALT-06: Entrega exactly-once

- **Descrição:** Garantir ao cliente que cada evento chega uma única vez.
- **Por que foi descartada:** Exigiria coordenação dos dois lados e ficaria muito mais complexo.
- **Trade-off:** Evitaria duplicatas, mas a deduplicação por identificador do evento no cliente resolve a maioria dos casos. A responsabilidade passa a ser do cliente.
- **Detalhe:** [ADR-007](adrs/ADR-007-entrega-at-least-once-x-event-id.md)

### RFC-ALT-07: Secret global da plataforma

- **Descrição:** Uma única secret de assinatura compartilhada com todos os clientes.
- **Por que foi descartada:** Se uma secret vaza, vazam todas.
- **Trade-off:** Daria menos configuração, mas amplia o raio de um vazamento. A secret por endpoint restringe o dano a um cadastro.
- **Detalhe:** [ADR-006](adrs/ADR-006-hmac-sha256-secret-por-endpoint.md)

---

## 5. Questões em aberto

| ID | Questão | Situação | Levantada por | Próximo passo |
| -- | ------- | -------- | ------------- | ------------- |
| RFC-QA-01 | Como limitar a taxa de envio para um mesmo cliente quando muitos pedidos mudam de status em pouco tempo? | Adiada | Diego | Observar o comportamento em produção e decidir se vira problema. |
| RFC-QA-02 | Qual será a política de arquivamento das linhas já entregues da outbox? | Adiada | Diego | Definir em trabalho separado, fora do escopo desta feature. |
| RFC-QA-03 | Como escalar o worker para mais de uma instância mantendo a ordenação por pedido? | Adiada | Bruno | Avaliar particionamento por pedido ou lock pessimista quando houver necessidade de escala. |
| RFC-QA-04 | Quando endurecer as permissões do cadastro de webhook, hoje aberto a qualquer papel autenticado? | Adiada | Marcos | Revisitar depois da primeira versão, com a Sofia. |

---

## 6. Impacto e riscos

### 6.1 Impacto

- **RFC-IMP-01** (Serviço de pedidos): A transação de mudança de status passa a gravar também na outbox, por uma função de publicação que recebe o contexto transacional.
- **RFC-IMP-02** (Infraestrutura e deploy): Passa a existir um segundo processo a implantar e operar, o worker, que usa o mesmo banco e a mesma configuração de conexão, mas abre o próprio cliente do Prisma.
- **RFC-IMP-03** (Clientes B2B): Os clientes precisam estar preparados para receber duplicatas e deduplicar pelo identificador do evento. O time de produto documenta isso de forma destacada no portal de desenvolvedor.
- **RFC-IMP-04** (Segurança): O código de assinatura e geração de secret exige revisão de segurança da Sofia antes do deploy, com pelo menos dois dias úteis reservados.
- **RFC-IMP-05** (Prazo): A estimativa do time é de três sprints, incluindo a revisão de segurança, contra o pedido da Atlas para o fim de novembro.

### 6.2 Riscos

| ID | Risco | Mitigação proposta |
| -- | ----- | ------------------ |
| RFC-RISCO-01 | Falha na gravação da outbox faz a mudança de status sofrer rollback, ou seja, a indisponibilidade da outbox afeta o fluxo de pedidos. | Aceito de propósito: não pode haver caso de status mudar sem o evento sair. |
| RFC-RISCO-02 | Não há garantia de ordenação global, só por pedido e enquanto houver um único worker. Escalar o worker perde a ordem. | Documentar como limitação conhecida. Os clientes nunca pediram ordenação global. |
| RFC-RISCO-03 | Um cliente pode receber o evento com muito atraso, pois a janela de retry vai até quase 15 horas entre a primeira falha e a última tentativa. | Aceito pelo produto: um cliente fora do ar por esse tempo já tem um problema sério. |
| RFC-RISCO-04 | A latência de entrega inclui até 2 segundos de espera pelo polling, dentro do limite de 10 segundos que o cliente considera tempo real. | Latência aceita explicitamente pela reunião. |
| RFC-RISCO-05 | Vazamento da secret de um cliente, que já aconteceu em log de aplicação dele. | Secret única por endpoint limita o dano a um cadastro, e a rotação com período de tolerância permite migrar sem corte. |

---

## 7. Decisões relacionadas

| ID | ADR | Decisão | Relação com esta proposta |
| -- | --- | ------- | ------------------------- |
| RFC-DEC-01 | [ADR-001](adrs/ADR-001-outbox-mysql-transacao-atomica.md) | Outbox no MySQL, gravada na mesma transação da mudança de status | Fundamenta a proposta. |
| RFC-DEC-02 | [ADR-002](adrs/ADR-002-worker-polling-2-segundos.md) | Worker lê a outbox por polling | Define como o worker descobre eventos pendentes. |
| RFC-DEC-03 | [ADR-003](adrs/ADR-003-worker-processo-separado-unico.md) | Worker em processo separado e único, com ordenação por order_id | Define o processo do worker e a limitação de ordenação. |
| RFC-DEC-04 | [ADR-004](adrs/ADR-004-retry-backoff-exponencial-5-tentativas.md) | Retry com backoff exponencial e teto de tentativas | Define a política de retry. |
| RFC-DEC-05 | [ADR-005](adrs/ADR-005-dlq-tabela-separada-replay-admin.md) | DLQ em tabela separada com replay manual restrito a ADMIN | Define o destino das falhas permanentes e o replay. |
| RFC-DEC-06 | [ADR-006](adrs/ADR-006-hmac-sha256-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com 24h de tolerância | Define a segurança das requisições. |
| RFC-DEC-07 | [ADR-007](adrs/ADR-007-entrega-at-least-once-x-event-id.md) | Entrega at-least-once com deduplicação no cliente | Define a garantia de entrega. |
| RFC-DEC-08 | [ADR-008](adrs/ADR-008-reuso-padroes-modulo-webhooks.md) | Reuso dos padrões existentes do projeto | Define a estrutura do código novo. |
| RFC-DEC-09 | Sem ADR por decisão do autor, detalhado no [FDD](FDD.md) | Filtro dos status do webhook aplicado na inserção da outbox | Decisão secundária fechada na reunião, sem ADR próprio por escolha do autor; detalhada no FDD. |
| RFC-DEC-10 | Sem ADR por decisão do autor, detalhado no [FDD](FDD.md) | Payload do evento gravado como retrato na inserção da outbox | Decisão secundária fechada na reunião, sem ADR próprio por escolha do autor; detalhada no FDD. |
| RFC-DEC-11 | Sem ADR por decisão do autor, detalhado no [FDD](FDD.md) | Tempo limite da chamada HTTP do worker, com falha enviada a retry | Decisão secundária fechada na reunião, sem ADR próprio por escolha do autor; detalhada no FDD. |
