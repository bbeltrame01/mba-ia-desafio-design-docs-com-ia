# ADR-006: Assinatura HMAC-SHA256 com secret por endpoint e rotação com 24h de tolerância

- **Status:** Aceita
- **Data:** 2026-11-20
- **Decisores:** Sofia, Larissa

## Contexto

**ADR-006-CTX-01.** Os eventos com dados de pedidos saem para endpoints fora da infra da empresa. O cliente precisa validar que a requisição veio da plataforma e que o payload não foi adulterado.

## Decisão

**ADR-006.** Assinar o corpo do request com HMAC-SHA256, enviando a assinatura em header, com uma secret única por endpoint de webhook e suporte a rotação, mantendo a secret antiga válida por 24 horas.

Restrições assumidas:

- **ADR-006-REST-01.** A secret precisa ser rotacionável por um endpoint da API que o cliente consiga chamar.

## Alternativas consideradas

### ADR-006-OPC-01: Secret global da plataforma

Uma única secret compartilhada com todos os clientes. Descartada porque se vaza uma, vaza tudo.

## Consequências

**Positivas**
- **ADR-006-CONS-01.** O vazamento de uma secret fica restrito a um endpoint.
- **ADR-006-CONS-02.** HMAC-SHA256 é padrão de mercado e o cliente verifica com biblioteca comum.

**Negativas**
- **ADR-006-CONS-03.** Durante a rotação, duas secrets ficam válidas em paralelo por 24 horas.
- **ADR-006-CONS-04.** A configuração do webhook passa a armazenar a secret junto de url, customer_id e estado ativo.

**Trade-off:** **ADR-006-CONS-05.** Ganhamos isolamento de vazamento e migração de secret sem corte; aceitamos manter duas secrets válidas por 24 horas e expor rotação pela API.

## Relação com o código existente

| ID | Arquivo | Símbolo | Relação |
| -- | ------- | ------- | ------- |
| ADR-006-COD-01 | `src/shared/logger/index.ts` | `redactPaths` | A lista de redact do Pino cobre password e token, não a secret de webhook; relevante porque a reunião citou vazamento de secret em log. |
