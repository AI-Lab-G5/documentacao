# Visão do Produto e Projeto: CarbonTrace

O CarbonTrace pretende ajudar redes de varejo e franquias a transformar consumos mensais de suas lojas em resultados de emissões que possam ser conferidos e reproduzidos. Este documento explica o problema investigado, o público, as jornadas e os limites da solução. Os requisitos detalhados estão no [backlog](backlog/MoSCoW.md), e as evidências do código estão no [acompanhamento da aplicação](backlog/rastreabilidade.md).

Projeto do Grupo 05, AI Lab Makers, ciclo Maker Foundation. A descrição do produto segue a decisão de escopo registrada no [ADR-008](adr/ADR-008-recorte-crud.md). As funcionalidades abaixo representam o comportamento pretendido, com implementação acompanhada separadamente.

## 1 CENÁRIO ATUAL DO CLIENTE E DO NEGÓCIO

### 1.1 Introdução ao Negócio e Contexto

Uma rede precisa reunir os consumos de várias lojas para compreender as emissões associadas à sua operação. Os dados podem estar em contas de eletricidade, controles de abastecimento e registros de GLP. Quando cada unidade preenche uma planilha diferente, conferir o total da rede exige entender as medidas utilizadas, o mês de referência e a regra de cálculo.

O CarbonTrace propõe um fluxo web de coleta manual por loja. O funcionário organiza as unidades da empresa, registra os consumos e consulta os resultados. Ao corrigir um dado, deve preservar o valor anterior. Ao compartilhar um relatório, deve ser possível identificar quais consumos e fatores produziram seus números.

O segmento inicial pretendido são redes de 20 a 300 unidades, com ESG ou controladoria na matriz e responsáveis pela coleta nas lojas. Supermercados, atacarejos regionais, farmácias, redes de alimentação e lojas de conveniência são setores a investigar. Essa segmentação é uma hipótese comercial. A capacidade para atender toda a faixa depende de testes, e os materiais disponíveis não registram cliente contratado ou entrevistas concluídas.

### 1.2 Identificação da Oportunidade ou Problema

O problema investigado é a dificuldade de explicar e reproduzir os números de um inventário consolidado a partir de registros de várias unidades. Há seis hipóteses de erro ou retrabalho a verificar com quem coleta e confere esses dados:

1. Lojas informam medidas diferentes, como kWh e MWh, sem uma conversão controlada.
2. Um fator de emissão é atualizado e deixa de ser possível recuperar a versão usada em um relatório anterior.
3. Uma correção substitui o consumo original sem guardar quem alterou, quando e por quê.
4. O total da rede diverge da soma das unidades por cópia manual ou arredondamento em momentos diferentes.
5. O processo não distingue quem informou de quem aprovou um dado.
6. Responder a uma solicitação de auditoria exige localizar arquivos e reconstruir contas manualmente.

A oportunidade é conectar o dado informado ao resultado salvo, reunindo coleta, correção, cálculo e consulta. A quinta hipótese investiga o processo do cliente. A aplicação não implementará aprovação por outro usuário neste MVP. A redução de retrabalho deverá ser medida em um piloto, pois ainda não há uma linha de base de horas ou custos.

![Diagrama de Ishikawa com hipóteses sobre dificuldades de conferir os números de emissões de uma rede](assets/Diagrama_Ishikawa.png)

*Figura 1. Hipóteses de causas da baixa confiança nos resultados consolidados, organizadas em método, máquina, mão de obra, materiais, medida e meio ambiente (6M). O diagrama é um diagnóstico inicial, não o resultado de entrevistas.*

Nem todas as causas do diagrama serão tratadas no MVP. Aprovação, fechamento formal e comparação por área foram adiados. Verificações automáticas de plausibilidade histórica são uma melhoria posterior às funcionalidades obrigatórias.

### 1.3 Desafios do Projeto

O principal desafio é preservar o significado de um cálculo ao longo do tempo. Se uma loja corrigir o consumo ou a equipe disponibilizar outro fator, o resultado anteriormente compartilhado deve continuar consultável com os dados utilizados na época.

Para isso, o produto prevê um **snapshot**: registro preservado das revisões dos consumos, das fontes esperadas em cada loja, das conversões, dos fatores, da metodologia, da autoria, das datas e dos resultados. Reproduzir um snapshot significa usar seus próprios dados e fatores. Calcular novamente os consumos atuais é outra operação e pode produzir um novo snapshot.

Outro desafio é a precisão. O domínio utiliza aritmética decimal (`Decimal`), arredonda cada lançamento em três casas decimais com `ROUND_HALF_EVEN` no cálculo e soma os valores já arredondados na consolidação, evitando diferença visual entre parcelas e total. A regra homologada está no [ADR de aritmética decimal](adr/ADR-007-arimetica-decimal.md).

A coleta deve ser simples para o funcionário, sem exigir conhecimento especializado em carbono. Login individual e identificação da empresa continuam necessários para registrar autoria e impedir acesso a outras redes. A operação usa um único perfil, com as mesmas permissões em todas as lojas da empresa.

O ciclo tem prazo até 08/12/2026 e teto de nuvem de US$ 50. A coleta manual reduz dependências de integrações externas. A seleção dos fatores e suas condições de uso precisam ser conferidas antes de homologar resultados ambientais.

### 1.4 Segmentação de Clientes

A investigação prioriza redes com equipe pequena de coleta e presença das fontes cobertas pelo produto: eletricidade, diesel e gasolina de frota própria e GLP estacionário. Um piloto com poucas unidades ajuda a avaliar o fluxo, mas não comprova capacidade para 300 lojas.

| Participante | Relação com o produto | Necessidade considerada |
| --- | --- | --- |
| Funcionário responsável pela coleta | Único perfil da aplicação. Opera as lojas da própria empresa. | Registrar consumos, corrigir erros e consultar os resultados. |
| Gerência de ESG da matriz | Interessada nos resultados e possível participante da compra. | Compreender as emissões da rede e a origem dos números. |
| Controladoria | Interessada na conferência e no uso dos relatórios. | Localizar pendências, acompanhar correções e utilizar PDF e CSV. |
| Auditor ou verificador externo | Possível destinatário dos arquivos produzidos. | Examinar as referências dos consumos e fatores utilizados. |

ESG, controladoria e auditoria não são perfis separados no software. A hipótese comercial considera participação da diretoria financeira ou de sustentabilidade na compra, com influência de consultoria ou franqueadora. Decisor, orçamento e disposição de pagar precisam ser confirmados nas entrevistas.

## 2 SOLUÇÃO PROPOSTA

### 2.1 Objetivos do Produto

Permitir que o funcionário registre os consumos mensais das lojas e obtenha cálculos simplificados dos Escopos 1 e 2, com origem consultável e reprodução pelas versões utilizadas. O produto deve mostrar pendências, preservar correções e cancelamentos e manter a consolidação coerente com os consumos considerados.

As metas abaixo descrevem como avaliar a solução. São critérios previstos, não resultados alcançados. Os checkpoints de cada avaliação permanecem na seção de prazo e entregas.

| Dimensão | Resultado a verificar |
| --- | --- |
| Reprodução do cálculo | Diferença zero ao usar as mesmas entradas e o fator original, mesmo após disponibilizar outro fator. |
| Consistência da rede | Soma exata das unidades igual ao total nos cenários definidos de frações, revisões e cancelamentos. |
| Validação da coleta | Rejeitar entradas inválidas sem gravar consumos, com testes de cada critério aplicável. |
| Usabilidade | Cada um de três participantes registra quatro fontes em até cinco minutos. |
| Rastreabilidade | Meta exploratória de consultar a origem de dez resultados, cada um em até 60 segundos e três cliques. CT-M09 exige inicialmente ao menos cinco resultados. |
| Desempenho | p95 de leitura até 800 ms, escrita até 1,5 s e cálculo de uma unidade com quatro fontes até 1,5 s. p95 é o tempo não ultrapassado por 95% das operações medidas. |
| Qualidade | Cobertura de testes de pelo menos 80% no domínio e 60% global. Nenhuma vulnerabilidade crítica ou alta sem exceção documentada. |
| Interface web | Lighthouse de pelo menos 90, com páginas e categorias avaliadas identificadas no plano de testes. |
| Autorização | Testar todas as rotas protegidas, negando outra empresa e permitindo as unidades da própria empresa. |
| Nuvem | Gasto acumulado até US$ 5 no CP2, US$ 12 no CP3 e US$ 50 no ciclo. |

O protocolo exploratório de desempenho prevê 100 operações após dez de aquecimento, com 100 unidades cadastradas e um usuário simultâneo. Ambiente e protocolo precisam ser confirmados no plano de testes. Esse ensaio não é requisito do CP2 nem comprova atendimento a 300 lojas com acessos concorrentes.

### 2.2 Características da Solução

**Fontes e limites do inventário**

O catálogo inclui eletricidade comprada pela abordagem de localização, que usa fatores associados à rede elétrica, e três fontes de combustão da empresa. Eletricidade compõe o Escopo 2. Diesel e gasolina de frota própria e GLP estacionário compõem o Escopo 1. A cobertura é parcial e não representa um inventário completo homologado.

| Consumo informado | Medidas aceitas | Conversão prevista |
| --- | --- | --- |
| Eletricidade comprada | kWh ou MWh | 1 MWh = 1.000 kWh. |
| Diesel de frota própria | L | Usar litros na aplicação do fator. |
| Gasolina de frota própria | L | Usar litros na aplicação do fator. |
| GLP estacionário | kg | Usar quilogramas na aplicação do fator. |

O fator converte a quantidade em kgCO2e, quilogramas de dióxido de carbono equivalente. A metodologia fixa deve explicar os gases e o potencial de aquecimento global (GWP) já incorporados ao fator agregado. Não há cálculo separado por gás nem escolha entre referências AR5 e AR6. Fatores ainda não conferidos devem ser identificados como preliminares.

As cinco jornadas obrigatórias formam o seguinte percurso, ilustrado com a rede fictícia **Rede Aurora**:

1. **Cadastrar unidades e fontes (J1).** A funcionária cadastra código e nome da Loja Centro e vincula eletricidade e GLP. O sistema deve rejeitar código repetido na mesma empresa. Editar ou desativar a loja não apaga seu histórico. Histórias: CT-M01 e CT-M02.
2. **Registrar dados mensais (J2).** Para outubro, informa 100 kWh de eletricidade. O sistema verifica mês, quantidade, medida e duplicidade, e registra autoria e data. Zero informado é válido. Falta de informação continua sendo uma pendência. Histórias: CT-M03, CT-M07 e CT-M11.
3. **Calcular emissões (J3).** Com fator **sintético** de 0,5 kgCO2e/kWh, os 100 kWh resultam em 50 kgCO2e. O sistema deve guardar o consumo, a conversão e a versão do fator para explicar e reproduzir a conta. Histórias: CT-M04, CT-M05 e CT-M09.
4. **Consolidar o dashboard (J4).** A funcionária consulta a Rede Aurora por mês, unidade e escopo. Vê totais e quais lojas ainda têm fontes sem coleta. Unidades elegíveis participam do ranking e da comparação com a mediana. Histórias: CT-M08 e CT-M12.
5. **Exportar PDF e CSV (J5).** A funcionária escolhe um cálculo salvo e baixa os dois formatos. Ambos devem conter os mesmos consumos e resultados, com referências que permitam conferir os números. Histórias: CT-M09 e CT-M10.

As contas deste exemplo servem para demonstrar o comportamento do sistema. O fator sintético não deve ser usado como referência ambiental real. A implementação de cada jornada está descrita na [rastreabilidade](backlog/rastreabilidade.md).

**Versionamento, fechamento e auditoria**

Se a funcionária descobrir que a Loja Centro consumiu 120 kWh, deverá informar o motivo da correção. O sistema criará uma revisão ligada ao registro anterior. Com o mesmo fator sintético de 0,5, um novo cálculo resultará em 60 kgCO2e. O cálculo antigo de 50 kgCO2e permanecerá consultável.

Corrigir permite alterar quantidade e medida compatível. Empresa, loja, fonte e mês identificam o lançamento e não mudam na correção. Uma identificação errada exige cancelar o lançamento e cadastrar outro na chave correta. O cancelamento é lógico: retira o consumo dos totais atuais e preserva as revisões e os snapshots anteriores. A chave continua reservada e não há reativação no MVP, limitação que a interface deve informar antes da confirmação.

A equipe prepara versões de fatores fora da aplicação. Uma nova versão não altera cálculos salvos com a anterior. PDF e CSV são gerados de forma síncrona a partir do mesmo snapshot. Rastreabilidade permite explicar o número, mas não comprova a veracidade do consumo informado nem constitui certificação.

Quantidade ausente, negativa, não finita, com medida incompatível ou mês inválido deve ser rejeitada antes da gravação. Quantidades, fatores e emissões usam `Decimal` no domínio e texto decimal no JSON e no banco. Cada lançamento é arredondado para três casas decimais com `ROUND_HALF_EVEN`, e o total soma essas parcelas sem rearredondamento intermediário, regra explicada no ADR-007.

**Priorização**

MoSCoW classifica o trabalho pela importância para esta versão. O [backlog](backlog/MoSCoW.md) é a referência dos critérios e das prioridades vigentes. O prefixo histórico de uma história não substitui sua classificação atual.

| Prioridade | Significado e aplicação |
| --- | --- |
| Must | Obrigatório para o MVP: cinco jornadas, autenticação, isolamento por empresa, fatores versionados, histórico, snapshots, ranking, mediana e exportações. |
| Should | Melhoria importante após os Must: verificações automáticas de qualidade e plausibilidade histórica, em CT-S03. |
| Could | Possibilidade se houver capacidade após os Must: importar o cadastro de unidades por CSV, em CT-S04. |
| Won't neste MVP | Funcionalidades excluídas ou adiadas para manter o escopo. A lista está abaixo e no backlog. |

Ficam fora: aprovação, fechamento e reabertura, quatro perfis, auditor temporário, intensidade por área, análise por desvio absoluto mediano (MAD), refrigerantes, escolha de GWP e infraestrutura criptográfica de auditoria. Também são excluídos Escopo 3, OCR, integrações com concessionárias e ERP, certificação, créditos de carbono, Escopo 2 pela abordagem de mercado, anexos, aplicativo nativo e comparação entre clientes.

Área e vínculo entre unidade própria ou franqueada não são obrigatórios. Filtros e abordagem adicionais de CT-C02, inclusive eventual categoria 14 de Escopo 3, ficam adiados. Uma fonte excluída do cálculo não deve aparecer como emissão zero.

O ranking básico de CT-M12 ordena o total em kgCO2e de forma decrescente, com desempate por código da loja. Participam somente unidades ativas, com pelo menos uma fonte esperada e coleta completa no snapshot. Zero explícito conta como coleta. Unidades incompletas permanecem visíveis como pendências, com total identificado como parcial.

Com pelo menos três unidades elegíveis e mediana maior que zero, calcular `desvio = (valor − mediana) / mediana × 100`. O alerta ocorre somente quando `abs(desvio) > 50`, antes do arredondamento visual. Exatamente +50% ou −50% não gera alerta. Com menos de três unidades ou mediana zero, mostrar um aviso sem classificar desvios. Esse indicador compara emissões absolutas e não demonstra eficiência ou significância estatística.

**Dados pessoais e operação do piloto**

A conta individual utiliza nome, e-mail corporativo, papel e vínculo com a empresa. Revisões e snapshots devem usar um identificador opaco de usuário (UID), separado dos dados de identificação. Logs de aplicação não devem conter dados pessoais.

A política proposta prevê manter os dados de identificação durante o contrato e por até 90 dias após seu término, com eliminação ou anonimização posterior. Bases legais, papéis contratuais e atendimento a solicitações dos titulares dependem de validação jurídica antes do uso com dados reais. A demonstração utiliza dados sintéticos. Entrevistas exigem consentimento e registros sem nome, CPF ou telefone. Essas condições planejadas não são uma declaração de conformidade alcançada.

### 2.3 Tecnologias a Serem Utilizadas

A arquitetura separa interface, API e persistência. O navegador apresenta formulários e resultados. A API verifica identidade e empresa, valida o consumo, executa o cálculo e acessa o banco. Os [ADRs](adr/README.md) explicam as escolhas e suas consequências.

| Componente | Tecnologia escolhida | Responsabilidade |
| --- | --- | --- |
| Interface | React, TypeScript e Vite | Apresentar as jornadas e consumir a API. |
| API | Python e FastAPI | Aplicar autorização, validações e operações do produto. |
| Cálculo | `decimal.Decimal` | Calcular sem usar ponto flutuante binário para valores do domínio. |
| Autenticação | Firebase Authentication | Identificar o usuário por token. |
| Banco | Cloud Firestore | Guardar dados separados por empresa, fatores e registros históricos. |
| Desenvolvimento local | Docker Compose e emuladores de Auth e Firestore | Reproduzir os serviços com dados sintéticos. |
| Hospedagem prevista | Render Free para a API e Firebase Hosting no Spark para a interface | Demonstrar J1–J4 com a meta de US$ 0, conforme o [Plano Custo Zero](adr/ADR-009-plano-custo-zero.md). |
| Contrato e entrega | OpenAPI, GitHub Actions e Workload Identity Federation | Especificar operações, executar verificações e autenticar implantações. |

A API deve obter a empresa do token, por `tenant_id`, e aceitar o papel `papel=funcionario`. O navegador não escolhe outra empresa por parâmetro. O acesso direto ao Firestore deve ser bloqueado para clientes anônimos e autenticados. Como o Admin SDK ignora essas regras, a API também precisa autorizar cada operação.

O desenho prevê TLS em trânsito, criptografia gerenciada pelo provedor e consultas filtradas e paginadas. Listas usam padrão de 20 e máximo de 100 itens. Totais e mediana consideram o snapshot inteiro autorizado, e não apenas a página exibida. Reenvios de escrita usam `Idempotency-Key` com janela de 24 horas, e correções verificam a revisão-base para evitar sobrescrita concorrente.

O [guia da API](api/README.md) descreve esse contrato planejado. A [rastreabilidade](backlog/rastreabilidade.md) registra o estado implementado e as diferenças remanescentes no código, incluindo rotas, paginação legada, histórico de revisões e mapeamento regional. A presença de configuração de nuvem não comprova implantação ou custo medido. A biblioteca de geração de PDF permanece uma escolha de implementação.

### 2.4 Pesquisa de Mercado e Análise Competitiva

A pesquisa ainda é preliminar. Os materiais identificam alternativas, mas não registram entrevistas concluídas, preços coletados ou testes comparativos.

| Alternativa a investigar | Pergunta da investigação | Evidência necessária |
| --- | --- | --- |
| Planilhas usadas pelas redes | Como são controladas versões, conversões e correções? | Fluxo anonimizado e tempo gasto na conferência. |
| Ferramenta do Programa Brasileiro GHG Protocol | Quais cálculos e fatores podem servir de referência para as fontes cobertas? | Versão, premissas e dez casos de cálculo comparáveis. |
| Consultorias de inventário | Como organizam coleta mensal e evidências? | Descrição do serviço, frequência e proposta comercial quando disponível. |
| Plataformas como IBM Envizi, Watershed, Persefoni, Sweep e Greenly | Como tratam coleta por unidade, histórico e reprodução de resultados? | Documentação oficial ou demonstração, com data e limites observados. |

A hipótese de diferenciação é oferecer um fluxo restrito e adequado à coleta das unidades, com histórico e reprodução de cálculos. Cálculo e rastreabilidade, sozinhos, não são diferenciais exclusivos comprovados. A investigação prevê pelo menos duas entrevistas, registrando processo atual, erros, esforço para rastrear números, decisão de compra e disposição de testar. Evidência secundária deve ser identificada como tal. O [roteiro de validação](validacao/validacao-problema-e-defensibilidade.md) detalha a pesquisa.

### 2.5 Análise de Viabilidade

**Viabilidade técnica**

A entrada manual concentra o desenvolvimento em formulários, autorização, cálculo e histórico. A viabilidade deve ser demonstrada com jornadas integradas, testes de isolamento e comparação com casos de referência.

A avaliação metodológica proposta considera dez casos compatíveis com o recorte, com tolerância externa de 0,1% a confirmar na ficha metodológica. Se a referência for zero, exige resultado zero. Isso é diferente da reprodução interna de um cálculo salvo, que exige diferença exatamente zero. Antes de chamar um fator de verificado, duas pessoas devem conferir sua referência e condições de redistribuição. Exemplos sintéticos e fatores preliminares devem continuar identificados.

**Prazo e entregas**

Os marcos abaixo preservam o planejamento acadêmico. A situação da aplicação deve ser consultada por capacidade na rastreabilidade.

| Marco | Data em 2026 | Entrega planejada |
| --- | --- | --- |
| Checkpoint 1 | 18/10 | Visão, Ishikawa, backlog, pesquisa ou evidências secundárias identificadas, hipótese de diferenciação, ADRs, OpenAPI v0.1, DoD, ambiente local, CI com lint e build, dados reproduzíveis, `.env.example`, alertas de orçamento, teste de isolamento escrito, ficha metodológica e fatores v1. |
| Checkpoint 2 | 01/11 | Cadastro, coleta e cálculo versionado locais. Evidências de acessibilidade, autorização, bloqueio direto ao Firestore, testes de fronteira, matriz e relatório, CI com testes e custo até US$ 5. |
| Checkpoint 3 | 15/11 | Publicação para conferência de J1–J4, disponibilidade, logs JSON e meta de US$ 0 com as adaptações do [Plano Custo Zero](adr/ADR-009-plano-custo-zero.md). Avaliação de usabilidade prevista nessa etapa. |
| Checkpoint 4 | 29/11 | Metas de cobertura, Lighthouse e desempenho, verificações de segurança e CI, reversão de implantação ensaiada e relatório de custos. |
| Demo Day | 08/12 | Homologação das cinco jornadas e apresentação das evidências de reprodução, histórico e relatórios. |

A revisão de 25/10 concentrou dez issues nas três primeiras jornadas, com uma issue por integrante em cada sprint. Dashboard e exportações permaneceram Must para as semanas 5 a 8. Concorrência de correções, cancelamento com reserva de chave, snapshots completos e idempotência de 24 horas ficaram para a evolução posterior ao aceite mínimo do CP2. O [recorte histórico no backlog](backlog/MoSCoW.md#recorte-de-aceite-do-cp2-01112026) explica essa divisão sem dispensar os critérios restantes do MVP. Exigências do curso continuam sujeitas ao processo com o tutor.

**Viabilidade financeira**

A estimativa inicial de infraestrutura é de US$ 3 a US$ 8, com teto de US$ 50 no ciclo. Falta memória de cálculo por serviço e volume de uso. Esse valor não representa cotação vigente, custo de produção nem custo total do projeto. Trabalho da equipe, suporte e validação especializada não estão quantificados.

Os gastos devem ser acompanhados pelos limites acumulados dos checkpoints. Ao atingir US$ 40, revisar recursos e rotinas para conter o consumo. Consultas e exportações precisam ser observadas para identificar leituras excessivas do Firestore.

**Viabilidade de mercado e riscos**

A viabilidade comercial depende de confirmar a frequência do problema e o interesse na coleta proposta. Ainda não há base para estimar receita, retorno financeiro ou prazo de aquisição de clientes.

| Risco | Tratamento previsto |
| --- | --- |
| Problema pouco frequente ou sem orçamento | Investigar processo, esforço e decisão de compra nas entrevistas. |
| Fator inadequado ou sem permissão de uso | Conferir referência, vigência e condições de uso. |
| Divergência de cálculo ou consolidação | Verificar conversões, precisão e resultados com casos determinísticos. |
| Perda de histórico | Preservar revisões e testar cálculos anteriores às correções. |
| Acesso a outra empresa | Testar autorização da API e bloqueio direto ao Firestore. |
| Prazo ou orçamento excedido | Priorizar Must e acompanhar capacidade e gasto real. |
| Relatório interpretado como certificação | Explicar a metodologia e os limites do documento exportado. |

### 2.6 Impacto da Solução

Para a loja, o benefício esperado é concluir o registro das quatro fontes em até cinco minutos, com mensagens que expliquem os erros de preenchimento. Três participantes deverão testar essa meta sem assistência durante a execução.

Para a controladoria, espera-se facilitar a localização de pendências e a conferência de correções. No exemplo da Rede Aurora, será possível compreender por que o resultado mudou de 50 para 60 kgCO2e e recuperar o cálculo anterior. Uma redução de horas de trabalho só poderá ser estimada depois de comparar o processo atual com um piloto equivalente.

Para ESG e destinatários dos relatórios, o benefício esperado é localizar a origem de um resultado e reproduzi-lo com as mesmas versões. A demonstração deverá incluir correção, cancelamento, reprodução histórica, comparação por mediana e exportação dos mesmos dados em PDF e CSV. Um conjunto vazio deve gerar CSV com cabeçalho e PDF explicativo, sem inventar consumo zero.

A rastreabilidade melhora a explicação dos resultados. A qualidade ambiental continua dependendo da veracidade dos consumos e da adequação dos fatores. A adoção da plataforma, por si só, não comprova redução de emissões, economia financeira, certificação ou conformidade jurídica.
