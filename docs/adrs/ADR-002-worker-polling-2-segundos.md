# ADR-002: Worker lê a outbox em polling a cada 2 segundos

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Larissa, Diego, Marcos
- **Relacionados:** [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md)

## Contexto

**ADR-002-CTX-01.** Com a outbox no MySQL, o worker precisa descobrir os eventos pendentes. Os clientes aceitam qualquer entrega abaixo de 10 segundos como tempo real. Foi perguntado se um trigger do banco tornaria a leitura mais reativa.

## Decisão

**ADR-002.** O worker faz polling em loop a cada 2 segundos, busca os eventos pendentes mais antigos, processa e marca.

Restrições assumidas:

- **ADR-002-REST-01.** A latência total tem de ficar abaixo de 10 segundos, o que o cliente considera tempo real.

## Alternativas consideradas

### ADR-002-OPC-01: Trigger do banco para notificar o worker

Usar trigger no MySQL para acionar o worker. Descartada porque MySQL não tem listener nativo como o NOTIFY/LISTEN do Postgres, e a trigger só executa SQL, sem notificar processo externo.

## Consequências

**Positivas**
- **ADR-002-CONS-01.** O polling de 2 segundos atende com folga o requisito de entrega abaixo de 10 segundos.

**Negativas**
- **ADR-002-CONS-02.** Cada evento espera até 2 segundos pelo worker, no pior caso.

**Trade-off:** **ADR-002-CONS-03.** Ganhamos um mecanismo simples e sem gambiarra de notificação; aceitamos até 2 segundos de latência de leitura.
