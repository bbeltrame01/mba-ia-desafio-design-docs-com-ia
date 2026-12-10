# ADR-004: Retry com backoff exponencial e teto de 5 tentativas

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Larissa, Diego, Marcos
- **Relacionados:** [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md)

## Contexto

**ADR-004-CTX-01.** Quando o endpoint do cliente está offline, o worker precisa decidir como e por quanto tempo retentar antes de desistir. Havia a opção de retry indefinido e a de poucas tentativas.

## Decisão

**ADR-004.** Retry com backoff exponencial, 5 tentativas nos intervalos 1m/5m/30m/2h/12h. Esgotado o teto, o evento é falha permanente e vai para a DLQ.

Restrições assumidas:

- **ADR-004-REST-01.** Depois do teto de tentativas, o evento não é retentado e segue para a DLQ.

## Alternativas consideradas

### ADR-004-OPC-01: Retry indefinido com backoff

Nunca desistir do evento. Descartada porque o evento ficaria pendurado para sempre se o cliente sumiu.

### ADR-004-OPC-02: 3 tentativas

Teto menor e mais agressivo. Descartada porque três tentativas em cerca de 30 minutos matariam o evento numa indisponibilidade comum; já houve cliente com duas horas de manutenção planejada.

## Consequências

**Positivas**
- **ADR-004-CONS-01.** A janela de retry cobre indisponibilidades longas, como manutenção planejada de duas horas.

**Negativas**
- **ADR-004-CONS-02.** Entre a primeira falha e a última tentativa passam quase 15 horas, então o cliente pode receber o evento com muito atraso.

**Trade-off:** **ADR-004-CONS-03.** Ganhamos uma janela que cobre manutenções sem deixar evento pendurado; aceitamos até quase 15 horas de atraso antes de virar falha permanente.
