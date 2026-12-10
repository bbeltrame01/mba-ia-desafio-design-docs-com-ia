# ADR-005: DLQ em tabela separada com replay manual restrito a ADMIN

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Diego, Larissa, Sofia
- **Relacionados:** [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md), [ADR-004](ADR-004-retry-backoff-exponencial-5-tentativas.md)

## Contexto

**ADR-005-CTX-01.** Esgotadas as tentativas, é preciso decidir onde guardar o evento falho e quem o reprocessa. A DLQ poderia ser uma tabela separada ou um estado na própria outbox.

## Decisão

**ADR-005.** Eventos que esgotam as tentativas vão para a tabela webhook_dead_letter, separada da outbox, guardando payload, motivo da falha e timestamp. O reprocessamento é manual, por um endpoint administrativo que recoloca o evento na outbox como pendente e exige role ADMIN, reaproveitando o requireRole existente.

Restrições assumidas:

- **ADR-005-REST-01.** O replay exige role ADMIN, pois mexer na fila de entrega não é coisa de operador.
- **ADR-005-REST-02.** O endpoint de replay deve logar quem fez o replay, para auditoria.

## Alternativas consideradas

### ADR-005-OPC-01: Marcar como failed na própria outbox

Manter o evento falho na tabela principal com status de falha. Descartada porque a leitura da outbox principal fica menos limpa e se perde a tabela de evidência para debug.

## Consequências

**Positivas**
- **ADR-005-CONS-01.** A leitura da outbox principal fica mais limpa.
- **ADR-005-CONS-02.** A tabela serve de evidência para debug e reprocessamento.

**Negativas**
- **ADR-005-CONS-03.** O reprocessamento não é automático: depende de um ADMIN acionar o endpoint.

**Trade-off:** **ADR-005-CONS-04.** Ganhamos outbox limpa e trilha de evidência para debug; aceitamos reprocessamento manual por ADMIN.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-005-COD-01 | `src/middlewares/auth.middleware.ts` | `requireRole` | Middleware existente que o endpoint de replay reaproveitará para exigir ADMIN. |
| ADR-005-COD-02 | `src/modules/users/user.routes.ts` | `requireRole('ADMIN')` | Rota existente já protegida por requireRole('ADMIN'), padrão que o replay seguirá. |
