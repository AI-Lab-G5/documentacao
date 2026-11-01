# ADR-004: Estratégia de testes

Este registro define como demonstrar que o CarbonTrace calcula corretamente, preserva a origem dos resultados e separa os dados das empresas.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado em 23/10 e alinhado ao planejamento de 25/10 pelo [ADR-008](ADR-008-recorte-crud.md). Testes encontrados e limites da inspeção estão na [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Um formulário que aceita um consumo válido não comprova o funcionamento do produto. Também é necessário testar conversão de medidas, valores inválidos, duplicidade, correção, cancelamento e reprodução depois de mudar o fator.

Um teste deve apontar qual critério verifica. Seu resultado precisa identificar a versão testada para que outra pessoa consiga repeti-lo e entender o que foi aprovado.

## Decisão

Manter três conjuntos de testes, complementados por uma verificação essencial da interface:

1. **Domínio e propriedades.** Conferir Decimal, conversão entre MWh e kWh, validações, reenvio de operações e agregações. Usar Hypothesis ou geração determinística equivalente, com semente registrada nos cenários definidos de frações, revisões e cancelamentos. A quantidade de repetições não substitui a cobertura dos critérios.
2. **Contrato.** Verificar operações, dados e erros contra o contrato efetivamente entregue e identificado pela equipe. A OpenAPI deste repositório é o contrato planejado do MVP completo. O lint do YAML verifica o documento, sem comprovar compatibilidade da aplicação.
3. **Resultados conhecidos e integração.** Comparar contas com resultados esperados conferidos independentemente, chamados golden tests. Usar fatores sintéticos A e B e emuladores de Auth e Firestore para verificar persistência, identidade e reprodução com diferença zero.

A verificação essencial de ponta a ponta, ou smoke E2E, percorre interface, API e banco. Deve conferir carregamento, vazio, erro e sucesso, uso por teclado, rótulos e status com texto e ícone além da cor. Recarregar a página deve preservar o dado salvo. O conjunto de jornadas exigido em cada entrega segue o [recorte histórico](../backlog/MoSCoW.md#recorte-de-aceite-do-cp2--01112026), sem antecipar recursos adiados.

Para coleta, testar zero, ausência, negativo, não finito e quantidades abaixo, no e acima do teto concreto. Conferir medida compatível e incompatível, mês válido e inválido, tipos, tamanhos, formatos, duplicidade e paginação aplicáveis. TL e Backend definem o teto, PO confere a regra de negócio e QA prepara as partições e fronteiras, técnica conhecida como EP/BVA.

Para histórico e comparação, testar revisão-base desatualizada, cancelamento, reprodução do cálculo anterior e elegibilidade das lojas. Mediana exige casos de exatamente ±50%, acima desse limite, zero, poucas unidades e coleta incompleta.

Para autorização, cada rota protegida deve ter os quatro casos de negação: sem token, token expirado, papel incorreto e empresa incorreta. Acrescentar token inválido e acesso indevido conforme a rota. Testar acesso permitido entre unidades da mesma empresa e negar acesso direto ao Firestore para anônimos e autenticados.

QA produz a suíte, a matriz e o relatório. PO confere os resultados de negócio. Cada execução deve registrar comando, ambiente, versão, esperado, observado, totais de aprovados, reprovados e pulados, cobertura e referências de PR e CI. Registrar falhas como `docs/bugs/BUG-xxx.md` na aplicação e ligá-las ao relatório e à issue responsável. Não contar testes pulados como aprovados.

Alternativas descartadas:

- **Apenas testes manuais ou de interface:** dificultam isolar e repetir erros numéricos e de histórico.
- **Apenas simulações de identidade e banco:** não verificam token real, Rules, índices e comportamento dos emuladores. Dublês ajudam a testar a lógica, mas precisam ser complementados.
- **E2E amplo de funções adiadas:** cria manutenção sem demonstrar o recorte entregue. Manter o percurso essencial.
- **Testes sem vínculo com critérios:** uma suíte verde não explica quais requisitos foram comprovados.

## Consequências

A estratégia permite detectar regressões e repetir cenários de cálculo e isolamento. Exige preparar dados esperados independentes, identidade de teste, emuladores e evidências de execução.

Separar planejado, não executado, aprovado e reprovado evita tratar exemplos, TODOs ou lint como homologação. Casos metodológicos externos e métricas exploratórias de diferenciação devem ser identificados separadamente.

Revisar a estratégia quando o contrato mudar, uma falha escapar dos testes ou as metas estiverem em risco. Permanecem as metas de cobertura de pelo menos 80% do domínio e 60% global, Lighthouse de pelo menos 90, p95 de leitura até 800 ms e escrita até 1,5 s, segurança e reversão de implantação nos marcos aplicáveis. Mudanças nas exigências do curso dependem do tutor.
