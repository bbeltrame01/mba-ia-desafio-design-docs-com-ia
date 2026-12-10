# ADR-007: Entrega at-least-once com X-Event-Id para deduplicação no cliente

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Larissa, Diego
- **Relacionados:** [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md), [ADR-004](ADR-004-retry-backoff-exponencial-5-tentativas.md)

## Contexto

**ADR-007-CTX-01.** Com retry e worker separado, o mesmo evento pode ser entregue mais de uma vez. Era preciso definir a garantia de entrega e como o cliente distingue duplicatas.

## Decisão

**ADR-007.** Garantir entrega at-least-once, enviando um X-Event-Id com UUID gerado quando o evento entra na outbox, para o cliente deduplicar do lado dele.

Restrições assumidas:

- **ADR-007-REST-01.** O X-Event-Id é um UUID único por evento, gerado na entrada na outbox.

## Alternativas consideradas

### ADR-007-OPC-01: Entrega exactly-once

Garantir entrega única ao cliente. Descartada porque exigiria coordenação dos dois lados e fica muito mais complexo.

## Consequências

**Positivas**
- **ADR-007-CONS-01.** É o padrão de mercado e resolve a grande maioria dos casos.

**Negativas**
- **ADR-007-CONS-02.** O cliente precisa estar preparado para duplicatas e deduplicar por event_id.

**Trade-off:** **ADR-007-CONS-03.** Ganhamos simplicidade sem coordenação entre os lados; aceitamos transferir a deduplicação ao cliente, o que será documentado no portal de desenvolvedor.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-007-COD-01 | `prisma/schema.prisma` | `@default(uuid())` | Os ids do projeto são UUID gerados pelo Prisma; o identificador do evento da outbox segue o mesmo padrão. |
