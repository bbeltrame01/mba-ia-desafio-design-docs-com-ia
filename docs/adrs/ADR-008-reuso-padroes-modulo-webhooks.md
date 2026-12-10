# ADR-008: Reuso dos padrões existentes: módulo src/modules/webhooks, AppError, Pino e error middleware

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Larissa, Bruno
- **Relacionados:** [ADR-003](ADR-003-worker-processo-separado-unico.md)

## Contexto

**ADR-008-CTX-01.** A base já tem padrão claro: cada domínio é um módulo com controller, service, repository, routes e schemas, erros via AppError com códigos próprios e logger Pino. A feature de webhook precisava decidir se seguiria isso ou criaria algo novo.

## Decisão

**ADR-008.** Reuso máximo do que existe: módulo src/modules/webhooks igual aos demais, AppError com códigos prefixados WEBHOOK_, Pino, error middleware centralizado e schemas Zod.

Restrições assumidas:

- **ADR-008-REST-01.** Todos os códigos de erro do módulo levam o prefixo WEBHOOK_ (ex.: WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL).

## Alternativas consideradas

### ADR-008-OPC-01: PrismaClient compartilhado com a API

O worker reutilizar a instância da API. Descartada porque PrismaClient é por processo; o worker é outro processo Node e abre instância nova, com a mesma DATABASE_URL.

## Consequências

**Positivas**
- **ADR-008-CONS-01.** O middleware de erro centralizado já trata AppError, Zod e Prisma, então captura os erros do módulo sem alteração.
- **ADR-008-CONS-02.** Nenhuma dependência de logging ou de erro nova entra no projeto.

**Negativas**
- **ADR-008-CONS-03.** O worker mantém uma instância própria do PrismaClient, separada da da API.

**Trade-off:** **ADR-008-CONS-04.** Ganhamos consistência com a base e nenhuma dependência nova; aceitamos que o módulo fique preso aos padrões atuais e que o worker tenha instância Prisma própria.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-008-COD-01 | `src/shared/errors/app-error.ts` | `AppError` | Classe base de erro que os erros do webhook estenderão. |
| ADR-008-COD-02 | `src/shared/errors/http-errors.ts` | `InsufficientStockError` | Exemplo do padrão de erro com código próprio (INSUFFICIENT_STOCK) que os erros WEBHOOK_ seguirão. |
| ADR-008-COD-03 | `src/middlewares/error.middleware.ts` | `errorMiddleware` | Middleware centralizado que já trata AppError, ZodError e erros do Prisma. |
| ADR-008-COD-04 | `src/shared/logger/index.ts` | `logger` | Logger Pino compartilhado que o módulo e o worker reutilizarão. |
