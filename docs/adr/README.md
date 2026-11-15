# Índice de Registos de Decisão de Arquitetura (ADR)

Os ADRs explicam por que o CarbonTrace adota certas regras e tecnologias. Cada registro apresenta o problema considerado, a decisão, as alternativas e as consequências. Use-os para entender a arquitetura e avaliar uma mudança sem depender do histórico das sprints.

| Registro | Pergunta respondida |
| --- | --- |
| [ADR-001: stack principal](ADR-001-stack-principal.md) | Como a interface, a API e os serviços sustentam as jornadas? |
| [ADR-002: autenticação e autorização](ADR-002-autenticacao.md) | Como identificar o funcionário e separar os dados das empresas? |
| [ADR-003: persistência](ADR-003-persistencias.md) | Como manter o consumo atual e preservar os registros anteriores? |
| [ADR-004: estratégia de testes](ADR-004-estrategia-testes.md) | Quais verificações demonstram cálculo, histórico e isolamento? |
| [ADR-005: fatores e metodologia](ADR-005-fatores-imutaveis.md) | Como um fator novo pode coexistir com um cálculo antigo? |
| [ADR-006: idempotência](ADR-006-idempotencia.md) | Como reenviar uma operação e tratar edições simultâneas sem perder dados? |
| [ADR-007: precisão e arredondamento](ADR-007-arimetica-decimal.md) | Quais valores são somados e como os resultados são apresentados? |
| [ADR-008: recorte do produto](ADR-008-recorte-crud.md) | O que foi simplificado no MVP e quais jornadas foram preservadas? |
| [ADR-009: Plano Custo Zero no CP3](ADR-009-plano-custo-zero.md) | Quais serviços e adaptações sustentam a publicação com meta de US$ 0? |

Os registros 001 a 007 foram originalmente propostos em 16/10/2026 pelo Tech Lead do Grupo 05. A revisão de escopo de 23/10 foi consolidada pelo ADR-008, com planejamento de entregas registrado em 25/10. Cada arquivo conserva a atribuição e o status da decisão. A reescrita textual não aprova novas regras nem comprova implementação.

Para conhecer o progresso, consulte a [rastreabilidade](../backlog/rastreabilidade.md). A numeração dos ADRs no repositório de código é local e não corresponde automaticamente à numeração daqui. Compare os assuntos e o conteúdo antes de associar dois registros pelo número.
