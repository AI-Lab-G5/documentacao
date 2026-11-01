# ADR-007: Aritmética decimal e política de arredondamento

Este registro explica como calcular emissões e totais sem perder precisão e como apresentar números com três casas decimais.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado em 23/10, de acordo com o [ADR-008](ADR-008-recorte-crud.md). A regra substitui a proposta anterior de `ROUND_HALF_UP`. O arredondamento por lançamento encontrado no código diverge da regra abaixo, conforme a [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Consumos e fatores precisam ser convertidos, multiplicados e somados. Ponto flutuante binário pode representar valores decimais de forma aproximada. Mesmo usando Decimal, arredondar cada emissão antes da soma pode modificar o total da rede.

O resultado exato utilizado no cálculo e o número exibido com poucas casas têm finalidades diferentes. A mesma política deve ser aplicada pela API, pela interface e pelas exportações para explicar eventuais diferenças de apresentação.

## Decisão

Usar `decimal.Decimal` no domínio, construído a partir de texto decimal. JSON e banco também utilizam texto decimal, sem notação científica. A interface não usa `Number` ou `parseFloat` para normalizar ou calcular quantidades, fatores e emissões. Contadores e posições podem continuar como números comuns.

Dimensionar a precisão para os operandos e o volume de soma, com pelo menos 28 dígitos significativos. Rejeitar valores além da precisão suportada, sem arredondamento intermediário silencioso. Consumo negativo, NaN e infinito são inválidos. Zero explicitamente informado é válido.

Para eletricidade, converter MWh para kWh multiplicando por 1.000. As demais medidas são L para diesel e gasolina e kg para GLP. Primeiro converter a quantidade, depois multiplicar pelo fator e somar os resultados exatos. Arredondar somente a apresentação, em três casas decimais com `ROUND_HALF_EVEN`.

Essa regra escolhe o vizinho com último dígito par quando há empate exato: `1.2345` apresenta `1.234`, enquanto `1.2355` apresenta `1.236`. A regra não escolhe sempre o mesmo lado nos empates. A política e a metodologia devem estar identificadas no snapshot para preservar a interpretação histórica.

Um exemplo sintético mostra por que a apresentação exige explicação. Duas lojas têm emissões exatas de `0.1234` e `0.2344` kgCO2e. O total exato é `0.3578`. Com três casas, as parcelas aparecem como `0.123` e `0.234`, cuja soma visual é `0.357`. O total aparece como `0.358`. Informar a diferença de arredondamento de `0.001` sem alterar os valores exatos.

Comparar desvios maiores que 50% da mediana antes do arredondamento visual, para não mudar a classificação de uma unidade por efeito de exibição.

Alternativas descartadas:

- **Float ou double para valores do domínio:** podem introduzir aproximações binárias incompatíveis com os critérios de igualdade exata.
- **Arredondar cada emissão antes de somar:** perde o valor exato e pode mudar o total em relação à soma prevista.
- **Políticas diferentes entre documentos ou formatos:** fazem o mesmo cálculo ter apresentações incompatíveis. A escolha é HALF_EVEN, sem afirmar que HALF_UP é sempre incorreto em qualquer aplicação.
- **Inteiros com escala fixa em todos os campos:** exigem convencionar escalas adicionais para fatores e conversões.

## Consequências

A política permite conferir cálculos e explicar diferenças visuais sem alterar dados. Exige validar as strings, configurar precisão suficiente e impedir conversões acidentais em clientes e scripts.

Testar conversão, frações, empates e soma de valores exatos. Os tetos de quantidade por fonte precisam de confirmação da regra de negócio antes dos testes de fronteira, mesmo quando já existam valores no código.

Revisar a política se uma entrada ou metodologia exigir precisão ou apresentação diferente. A mudança deve ser versionada e preservar a interpretação dos snapshots anteriores.
