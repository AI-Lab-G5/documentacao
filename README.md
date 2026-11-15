# CarbonTrace: documentação do MVP

O CarbonTrace é uma plataforma web em desenvolvimento para redes de varejo e franquias registrarem os consumos mensais de suas lojas e calcularem as emissões de gases de efeito estufa associadas a esses consumos. A proposta é reunir os dados das unidades, acompanhar o resultado da rede e permitir que cada número seja explicado a partir do consumo e do fator de emissão utilizados.

O produto atende um funcionário responsável pela coleta, com conta individual e acesso às lojas da própria empresa. Equipes de ESG e controladoria são interessadas nos resultados e possíveis participantes da compra. O público comercial pretendido são redes de 20 a 300 unidades, uma hipótese que ainda depende de pesquisa e testes de capacidade.

As cinco jornadas descrevem o percurso previsto para esse funcionário:

1. **Organizar as lojas e suas fontes de consumo.** Cadastrar cada unidade e indicar se ela utiliza eletricidade, diesel, gasolina ou GLP.
2. **Informar o consumo de cada mês.** Registrar quantidade e unidade de medida, consultar os lançamentos e corrigir erros preservando o histórico.
3. **Calcular e explicar as emissões.** Aplicar o fator adequado ao mês e guardar os dados necessários para reproduzir o resultado.
4. **Acompanhar a rede.** Consultar totais, pendências de coleta e comparações entre lojas.
5. **Compartilhar os resultados.** Exportar PDF e CSV que representem a mesma versão salva do cálculo.

Este repositório reúne a descrição do produto, seus requisitos e as decisões técnicas. O código está no repositório [CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace). O [acompanhamento por capacidade](docs/backlog/rastreabilidade.md) explica o que foi encontrado na aplicação e as diferenças em relação ao produto previsto.

## Site da documentação

A documentação utiliza MkDocs, com navegação por assunto e busca em português. Para executar localmente, com Python 3.11 ou superior:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Use `python -m mkdocs build --strict` para validar e gerar o site em `site/`. O [guia de contribuição](docs/contribuir.md) explica a organização dos arquivos e a configuração inicial do GitHub Pages. O workflow de documentação valida pull requests e publica pushes para `main` após essa configuração.

## Leitura recomendada

- Comece pela [visão do produto](docs/visao-de-produto.md) para entender o problema, o público e um exemplo do percurso entre coleta e relatório.
- Consulte o [backlog MoSCoW](docs/backlog/MoSCoW.md) para conhecer as prioridades e os comportamentos exigidos em cada funcionalidade.
- Veja a [rastreabilidade e as capacidades da aplicação](docs/backlog/rastreabilidade.md) para distinguir código existente, testes disponíveis e jornadas ainda incompletas.
- Leia a [validação do problema](docs/validacao/validacao-problema-e-defensibilidade.md) para entender o que ainda precisa ser investigado com clientes e como demonstrar o produto.
- Use o [índice de decisões arquiteturais](docs/adr/README.md) para entender as escolhas de tecnologia, autorização, persistência e cálculo.
- Consulte o [guia da API](docs/api/README.md) e a [OpenAPI planejada](docs/api/openapi.yaml) para conhecer operações, dados e respostas do contrato pretendido.
- Use a [Definition of Done](docs/definition-of-done.md) e o [template de PR](.github/pull_request_template.md) para preparar entregas e apresentar suas evidências.
- A [revisão de planejamento da S3](docs/backlog/revisao-2026-10-25-s2.md) e a [revisão da S4](docs/backlog/revisao-2026-11-01-s2.md) conservam prioridades, responsáveis e justificativas.
- O [registro de conferência do PO para o CP2](docs/backlog/aceite-cp2-po.md) reúne roteiro de demo, evidências consultadas, ensaio local e pendências de aceite da issue #15.

## Recorte aprovado

O MVP é a primeira versão com o conjunto essencial de funcionalidades. Ele cobre eletricidade comprada, diesel e gasolina de frota própria e GLP estacionário. Eletricidade pode ser informada em kWh ou MWh, combustíveis líquidos em litros e GLP em quilogramas. É um recorte dos Escopos 1 e 2, explicado na visão do produto, e não um inventário completo de todas as emissões da empresa.

Imagine a rede fictícia **Rede Aurora**, com as lojas Centro, Norte e Sul. A funcionária registra 100 kWh de eletricidade para a Loja Centro. Com um fator **sintético** de 0,5 kgCO2e/kWh, o cálculo resulta em 50 kgCO2e. Se o consumo for corrigido para 120 kWh, o comportamento previsto é criar uma revisão e um novo cálculo de 60 kgCO2e, mantendo os 50 kgCO2e anteriores consultáveis. O exemplo demonstra a regra do sistema e não fornece um fator ambiental para uso real.

A aplicação deve preservar versões dos fatores e dos cálculos. Cancelar um lançamento deve retirá-lo dos totais atuais sem apagar sua origem. Dashboard e relatórios devem usar uma versão salva do cálculo, chamada de **snapshot**, para que os mesmos dados possam ser consultados e exportados posteriormente.

Todos os funcionários têm as mesmas permissões dentro da própria empresa. A equipe prepara contas e fatores fora da interface. Aprovação por outra pessoa, fechamento e reabertura de períodos, perfil de auditor, Escopo 3, refrigerantes, OCR, integrações, certificação e créditos de carbono ficam fora do MVP. A lista completa está no backlog.

## Marcos e evidências

A inspeção do código encontrou cadastro e consulta de unidades, registro de consumos com cálculo, consulta de fatores versionados e uma consolidação de totais e mediana no backend. A interface é uma calculadora local e ainda não oferece o percurso integrado de login, cadastro e coleta. O [quadro de capacidades](docs/backlog/rastreabilidade.md) apresenta evidências e diferenças, inclusive sobrescrita de consumos e regras de arredondamento. O [ensaio do PO](docs/backlog/aceite-cp2-po.md) acrescenta resultados de execução local e as condições ainda necessárias para o aceite de J1 a J3.

O planejamento acadêmico é conservado como histórico. Checkpoint é uma avaliação intermediária do ciclo, não uma descrição do que já foi entregue.

| Marco de planejamento | Compromisso registrado |
| --- | --- |
| [Sprint 2: 19 a 25/10/2026](https://github.com/AI-Lab-G5/CarbonTrace/milestone/2) | Preparar cadastro de unidades e coleta mensal, com ambiente local. |
| [Sprint 3: 26/10 a 01/11/2026](https://github.com/AI-Lab-G5/CarbonTrace/milestone/3) | Desenvolver cálculo versionado e reunir evidências das três primeiras jornadas. |
| Demo Day: 05/12/2026 | Apresentar as cinco jornadas homologadas, incluindo PDF e CSV. |

A revisão de 25/10 distribuiu o trabalho em dez issues, uma por integrante em cada sprint. Dashboard e exportações continuaram obrigatórios para o MVP, com planejamento nas semanas 5 a 8. Os responsáveis, as issues e as condições de avaliação estão na [revisão histórica](docs/backlog/revisao-2026-10-25-s2.md). Alterações nas exigências técnicas do curso dependem do tutor.

A infraestrutura prevista utiliza GCP e Firebase, com teto acumulado de US$ 50 no ciclo. A estimativa inicial de US$ 3 a US$ 8 ainda precisa de memória de cálculo. Os limites registrados são US$ 5 no CP2 e US$ 12 no CP3. Ao atingir US$ 40, a equipe deve revisar o consumo e desligar recursos não críticos para evitar ultrapassar o teto. Gastos exigem registros datados.

O [workflow deste repositório](.github/workflows/ci.yml) contém etapas TODO. Sua existência não comprova execução dos testes do produto. Publicar um documento também não comprova implementação, aceite ou homologação.

## Glossário

- **Unidade da empresa:** loja, filial ou franquia cujos consumos são registrados. Não confundir com unidade de medida, como kWh ou litro.
- **Fonte de consumo:** tipo de atividade informada, como eletricidade ou diesel de frota.
- **Competência:** mês de referência do consumo, no formato `AAAA-MM`.
- **Fator de emissão:** valor usado para converter consumo em emissão. Sua versão, unidade e vigência determinam onde pode ser aplicado.
- **kgCO2e:** quilogramas de dióxido de carbono equivalente, unidade que expressa o efeito agregado dos gases contemplados pelo fator.
- **Tenant:** empresa cujos dados devem ficar isolados dos dados das demais. A API identifica a empresa pelo token do usuário.
- **Revisão:** registro de uma correção ou cancelamento que mantém a versão anterior consultável.
- **Snapshot:** registro preservado das entradas, configurações, fatores e resultados de um cálculo. Sua consulta não depende dos valores atuais da coleta.
- **J1 a J5:** identificadores das cinco jornadas de uso apresentadas acima.
- **CT-Mxx:** identificador histórico de uma história do backlog. A prioridade vigente está no MoSCoW e pode diferir do prefixo original.
- **ADR:** registro de uma decisão arquitetural, com o problema considerado, a escolha e suas consequências.
- **EP/BVA:** técnicas de teste por particionamento de equivalência e análise de valores-limite. Avaliam grupos de entradas e suas fronteiras, como zero e o teto permitido.
- **PO, TL e QA:** responsável pelo produto, liderança técnica e garantia da qualidade, respectivamente.
- **CI:** integração contínua, processo automatizado de verificações do repositório.
