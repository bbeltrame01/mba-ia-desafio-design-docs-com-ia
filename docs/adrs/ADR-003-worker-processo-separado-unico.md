# ADR-003: Worker em processo separado e único, com ordenação por order_id

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Diego, Larissa, Bruno
- **Relacionados:** [ADR-001](ADR-001-outbox-mysql-transacao-atomica.md), [ADR-002](ADR-002-worker-polling-2-segundos.md)

## Contexto

**ADR-003-CTX-01.** O worker que envia os webhooks precisa sobreviver a reinícios da API e usa o mesmo banco da aplicação. Também foi discutido se o cliente recebe PAID, PROCESSING e SHIPPED na ordem certa.

## Decisão

**ADR-003.** O worker roda como processo separado da API, em um segundo entry-point do projeto, com um único worker em execução e ordenação implícita por order_id. Usa o mesmo banco e a mesma stack, mas instancia o próprio PrismaClient.

Restrições assumidas:

- **ADR-003-REST-01.** O worker não pode rodar no mesmo processo da API.
- **ADR-003-REST-02.** Mesmo banco e mesma stack da API.

## Alternativas consideradas

### ADR-003-OPC-01: Worker dentro da instância da API

Rodar o loop de envio no mesmo processo do servidor HTTP. Descartada porque se a API reinicia, o worker se perde.

### ADR-003-OPC-02: Múltiplos workers em paralelo

Escalar o envio com vários workers desde já. Descartada porque perde a garantia de ordem; particionar por order_id ou usar lock pessimista ficou como problema do futuro.

## Consequências

**Positivas**
- **ADR-003-CONS-01.** O worker sobrevive a reinícios da API.
- **ADR-003-CONS-02.** Com um único worker, o envio segue a ordem de created_at da outbox e o cliente recebe em ordem.

**Negativas**
- **ADR-003-CONS-03.** Não há garantia de ordering global, só por order_id e enquanto houver um único worker.
- **ADR-003-CONS-04.** Escalar para vários workers exigirá particionar por order_id ou usar lock pessimista.

**Trade-off:** **ADR-003-CONS-05.** Ganhamos isolamento da API e ordem previsível com pouca complexidade; aceitamos não escalar horizontalmente e não ter ordering global, o que os clientes nunca pediram.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-003-COD-01 | `src/server.ts` | `bootstrap` | Entry-point existente da API; src/worker.ts será um segundo entry-point nesse mesmo desenho. |
| ADR-003-COD-02 | `src/config/database.ts` | `createPrismaClient` | Cada processo cria seu PrismaClient por esta função, usando a mesma DATABASE_URL. |
