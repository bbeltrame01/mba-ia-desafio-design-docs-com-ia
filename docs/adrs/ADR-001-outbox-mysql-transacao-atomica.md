# ADR-001: Outbox no MySQL, gravada na mesma transação da mudança de status

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Larissa, Diego, Bruno

## Contexto

**ADR-001-CTX-01.** Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status de um pedido muda e hoje fazem polling no GET /orders. A transação de mudança de status já atualiza orders, grava order_status_history e debita estoque. Um HTTP call dentro dela deixaria um cliente lento travar mudanças de status de outros pedidos, e um cliente fora do ar não pode causar rollback da mudança.

## Decisão

**ADR-001.** Adotar o padrão outbox no MySQL existente: na mesma transação de changeStatus que atualiza orders e order_status_history, insere-se uma linha em webhook_outbox com o evento, e um worker separado dispara as chamadas HTTP depois.

Restrições assumidas:

- **ADR-001-REST-01.** Não pode haver caso de status mudar sem o evento sair.
- **ADR-001-REST-02.** A inserção entra por uma função publishWebhookEvent que recebe o tx da transação corrente, sem injetar o repository inteiro no OrderService.

## Alternativas consideradas

### ADR-001-OPC-01: Webhook síncrono no service de orders

Disparar o HTTP call no próprio service quando o status muda. Descartada porque cliente lento trava a transação e cliente fora do ar forçaria rollback da mudança de status.

### ADR-001-OPC-02: Redis Streams ou fila equivalente

Publicar os eventos em uma fila externa. Descartada porque exigiria subir mais infra, e para um time pequeno foi considerado overengineering.

## Consequências

**Positivas**
- **ADR-001-CONS-01.** Se a transação principal commitou, o evento foi registrado; se deu rollback, o evento some junto, sem inconsistência possível.
- **ADR-001-CONS-02.** Não exige infraestrutura nova: usa o MySQL existente.

**Negativas**
- **ADR-001-CONS-03.** Se a inserção na outbox falhar, a mudança de status sofre rollback.
- **ADR-001-CONS-04.** A tabela acumula linhas entregues; o arquivamento (cerca de 30 dias) ficou fora do escopo da feature.

**Trade-off:** **ADR-001-CONS-05.** Ganhamos consistência atômica entre status e evento sem infra nova; aceitamos que a fila viva no MySQL e que uma falha na outbox derrube a mudança de status.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-001-COD-01 | `src/modules/orders/order.service.ts` | `changeStatus` | É a transação que passará a inserir também na webhook_outbox. |
| ADR-001-COD-02 | `prisma/schema.prisma` | `OrderStatusHistory` | Histórico gravado na mesma transação; a nova tabela webhook_outbox seguirá o mesmo modelo Prisma. |
