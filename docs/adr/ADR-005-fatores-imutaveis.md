# ADR-005: Versionamento imutável de fatores e metodologia

Este registro explica por que um fator novo não pode mudar o significado de um cálculo que o CarbonTrace já salvou.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado em 23/10 pelo [ADR-008](ADR-008-recorte-crud.md). O versionamento foi mantido, sem publicação pela aplicação ou infraestrutura criptográfica obrigatória. As evidências e diferenças da carga de fatores estão na [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

No exemplo da Rede Aurora, 100 kWh com fator sintético A de 0,5 kgCO2e/kWh resultam em 50 kgCO2e. Se a equipe disponibilizar B de 0,6, não é correto explicar o relatório antigo como se ele tivesse usado B. O cálculo salvo precisa continuar ligado a A.

A aplicação precisa reproduzir o resultado antigo, mas não precisa oferecer telas e permissões para administrar a publicação dos fatores neste MVP.

## Decisão

Manter versões imutáveis de fatores, preparadas pela equipe fora da aplicação. Cada fator deve registrar fonte de consumo, escopo, unidade-base, valor decimal, referência, vigência e status `preliminary` ou `verified`.

Uma metodologia fixa identifica as premissas ambientais, inclusive gases e potencial de aquecimento global (GWP) incorporados ao fator agregado. Não há cálculo por gás nem escolha de GWP pelo funcionário. O catálogo cobre eletricidade, diesel, gasolina e GLP.

A aplicação consulta versões, sem publicar, editar ou excluir fatores. Corrigir um fator significa inserir outra versão. O procedimento de carga deve validar os campos obrigatórios e preservar a versão já publicada.

Um novo cálculo escolhe a versão compatível mais recente vigente no mês do consumo. Ausência de fator compatível retorna HTTP 422, sem produzir emissão zero válida. O snapshot guarda referências e valores utilizados, revisões de consumo, conversões e metodologia.

Reproduzir o cálculo antigo usa os dados e fatores daquele snapshot, mesmo depois de correção, cancelamento ou disponibilização de outro fator. Atualizar o resultado dos consumos vigentes exige novo snapshot.

Fatores sintéticos ou preliminares devem ser identificados nas consultas e relatórios. Ter uma referência preenchida não comprova que ela foi conferida ou que sua redistribuição está permitida. Não é obrigatório usar hash ou assinatura para a trilha mínima de referências. Essa trilha não constitui certificação ou proteção criptográfica contra adulteração.

Alternativas descartadas:

- **Editar o mesmo fator ou usar sempre o mais novo:** altera a interpretação da referência histórica e pode mudar relatórios antigos.
- **Tela de publicação com perfil administrativo:** a carga pela equipe atende o fluxo pretendido com menos interfaces.
- **Hash e assinatura obrigatórios:** ampliam a infraestrutura além do necessário para demonstrar reprodução do cálculo.

## Consequências

Preservar fatores permite distinguir mudança de consumo de mudança da regra aplicada. Exige manter versões antigas e um procedimento de carga que não as sobrescreva.

O Admin SDK pode substituir documentos. Por isso, a imutabilidade depende de validações de carga e testes, além da decisão registrada. Conferir referências e condições de uso antes de chamar fatores de verificados.

Revisar esta decisão se houver necessidade de novas fontes, seleção metodológica, gestão de fatores por usuários ou custo e volume de versões fora do esperado. Isso exige revisão de escopo, preservando a interpretação dos cálculos anteriores em vez de alterar silenciosamente o fator.
