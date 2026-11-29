# ADR-007: Aritmética decimal e política de arredondamento

Este registro explica como calcular emissões e totais sem perder precisão e como apresentar números com três casas decimais.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05, e revisado em 23/10 de acordo com o [ADR-008](ADR-008-recorte-crud.md). **Homologado no CA-01 do CP4 (29/11/2026):** a política vigente adotada e validada no código (ver `ADR-009` do CarbonTrace e [MoSCoW](../backlog/MoSCoW.md#regras-homologadas-do-produto-ca-01-cp4)) arredonda cada lançamento para três casas decimais com `ROUND_HALF_EVEN` no cálculo e soma os valores já arredondados na consolidação, eliminando a divergência anterior registrada na [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Consumos e fatores precisam ser convertidos, multiplicados e somados. Ponto flutuante binário pode representar valores decimais de forma aproximada. Mesmo usando Decimal, arredondar cada emissão antes da soma pode modificar o total da rede.

O resultado exato utilizado no cálculo e o número exibido com poucas casas têm finalidades diferentes. A mesma política deve ser aplicada pela API, pela interface e pelas exportações para explicar eventuais diferenças de apresentação.

## Decisão

Usar `decimal.Decimal` no domínio, construído a partir de texto decimal. JSON e banco também utilizam texto decimal, sem notação científica. A interface não usa `Number` ou `parseFloat` para normalizar ou calcular quantidades, fatores e emissões. Contadores e posições podem continuar como números comuns.

Dimensionar a precisão para os operandos e o volume de soma, com pelo menos 28 dígitos significativos. Rejeitar valores além da precisão suportada, sem arredondamento intermediário silencioso. Consumo negativo, NaN e infinito são inválidos. Zero explicitamente informado é válido.

Para eletricidade, converter MWh para kWh multiplicando por 1.000. As demais medidas são L para diesel e gasolina e kg para GLP. Primeiro converter a quantidade, validar o teto homologado na unidade-base, multiplicar pelo fator e arredondar a emissão do lançamento em três casas decimais com `ROUND_HALF_EVEN`. Na consolidação, somar as emissões já arredondadas (escala fixa de três casas) sem rearredondar na agregação, garantindo que o total da rede seja exatamente igual à soma por unidade, por região e por escopo, sem diferença visual entre parcelas e total.

Essa regra escolhe o vizinho com último dígito par quando há empate exato: `1.2345` apresenta `1.234`, enquanto `1.2355` apresenta `1.236`. Na prática, com o fator `0.0385`, `1 kWh` resulta em `0.038` e `3 kWh` resulta em `0.116`. A política e a metodologia devem estar identificadas no snapshot para preservar a interpretação histórica.

Comparar desvios maiores que 50% da mediana (`abs(desvio) > 50%`) antes do arredondamento visual de duas casas do percentual (`±50%` exato não gera alerta; desvios acima de 50%, como `±50,001%`, geram alerta), evitando que o arredondamento de leitura altere a classificação de uma unidade.

Alternativas descartadas:

- **Float ou double para valores do domínio:** podem introduzir aproximações binárias incompatíveis com os critérios de igualdade exata.
- **Somar produtos sem arredondar por lançamento:** adotada inicialmente na revisão de 23/10, mas superada na homologação do CP4 (CA-01) por introduzir diferença visual entre a soma das linhas exibidas e o total consolidado.
- **Políticas diferentes entre documentos ou formatos:** fazem o mesmo cálculo ter apresentações incompatíveis. A escolha é HALF_EVEN, sem afirmar que HALF_UP é sempre incorreto em qualquer aplicação.
- **Inteiros com escala fixa em todos os campos:** exigem convencionar escalas adicionais para fatores e conversões.

## Consequências

A política permite conferir cálculos e explicar diferenças visuais sem alterar dados. Exige validar as strings, configurar precisão suficiente e impedir conversões acidentais em clientes e scripts.

Testar conversão, frações, empates e igualdade exata entre total e recortes. Os tetos de quantidade por fonte (`1.000.000 kWh`, `200.000 L` diesel, `100.000 L` gasolina e `50.000 kg` GLP) e a competência `2025-01..atual` foram homologados no CA-01 do CP4 ([MoSCoW](../backlog/MoSCoW.md#regras-homologadas-do-produto-ca-01-cp4)).

Revisar a política se uma entrada ou metodologia exigir precisão ou apresentação diferente. A mudança deve ser versionada e preservar a interpretação dos snapshots anteriores.
