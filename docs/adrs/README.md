# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) da feature de Webhooks de
Notificação de Pedidos, no formato MADR. Cada decisão fechada na reunião técnica tem um
arquivo próprio, nomeado como `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão |
| --- | ------- |
| [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md) | Outbox no MySQL, gravada na mesma transação da mudança de status |
| [ADR-002](ADR-002-worker-polling-2-segundos.md) | Worker lê a outbox em polling a cada 2 segundos |
| [ADR-003](ADR-003-worker-processo-separado-unico.md) | Worker em processo separado e único, com ordenação por order_id |
| [ADR-004](ADR-004-retry-backoff-exponencial-5-tentativas.md) | Retry com backoff exponencial e teto de 5 tentativas |
| [ADR-005](ADR-005-dlq-tabela-separada-replay-admin.md) | DLQ em tabela separada com replay manual restrito a ADMIN |
| [ADR-006](ADR-006-hmac-sha256-secret-por-endpoint.md) | Assinatura HMAC-SHA256 com secret por endpoint e rotação com 24h de tolerância |
| [ADR-007](ADR-007-entrega-at-least-once-x-event-id.md) | Entrega at-least-once com X-Event-Id para deduplicação no cliente |
| [ADR-008](ADR-008-reuso-padroes-modulo-webhooks.md) | Reuso dos padrões existentes do projeto |

A proposta completa está no [RFC](../RFC.md) e o detalhe de implementação no [FDD](../FDD.md).
