# Validação do problema e hipótese de defensibilidade

Este documento explica como investigar se o CarbonTrace resolve um problema relevante para redes de varejo. Também propõe uma avaliação técnica de aprendizado: verificar se a equipe consegue transformar novos problemas de coleta e cálculo em testes reutilizáveis.

**A hipótese de mercado ainda não foi validada.** Os materiais disponíveis contêm fontes públicas e um roteiro de pesquisa, sem entrevistas concluídas registradas. Os cenários de demonstração são propostas de verificação, não resultados de testes. O [acompanhamento da aplicação](../backlog/rastreabilidade.md) apresenta as evidências do código.

## 1. Objetivo e aplicação

Investigar se a coleta e a conferência dos consumos e resultados dos Escopos 1 e 2 realmente geram retrabalho recorrente, quanto esse retrabalho custa e se existe orçamento para resolvê-lo. Priorizar responsáveis por ESG/controladoria de redes com 20 a 300 unidades e funcionários que coletam dados. Estes últimos são o único perfil da aplicação e podem operar as unidades da própria empresa. Realizar inicialmente pelo menos 2 entrevistas, preferencialmente em organizações distintas, como investigação exploratória. Essa amostra não permite generalizar para todo o mercado.

As perguntas sobre aprovação e fechamento investigam como o cliente trabalha hoje. Esses fluxos não fazem parte da aplicação. A demonstração utiliza eletricidade, diesel e gasolina de frota própria e GLP estacionário, conforme o [escopo do produto](../visao-de-produto.md). Um piloto com poucas unidades não comprova atendimento a toda a faixa de 20 a 300 lojas.

## 2. Roteiro de entrevista: 10 perguntas

As perguntas buscam experiências concretas, frequência do problema, esforço e condições de adoção. Registrar respostas ausentes ou negativas também é útil. Não apresentar uma possibilidade imaginada pelo entrevistado como um problema que ele já enfrentou.

### P01. Frequência do fechamento

Nos últimos 12 meses, quantos fechamentos de inventário de emissões vocês fizeram e quantos tiveram atraso, correção ou dificuldade para conferir a origem de um número?

**Registrar:** número de fechamentos e de fechamentos afetados, inclusive zero. Distinguir fechamento mensal, anual e ausência de inventário. Se a pessoa acompanhou menos de 12 meses, registrar a janela efetivamente conhecida.

### P02. Frequência e gravidade do problema

Qual foi o último caso de dado incorreto ou não rastreável, quantas unidades foram afetadas e quantas vezes um caso parecido ocorreu nos últimos três fechamentos?

**Registrar:** tipo de erro, unidades afetadas, ocorrências e consequência concreta, como dias de atraso ou reenvio de relatório. Se não houver caso, registrar ausência de ocorrência, sem pedir que a pessoa imagine um.

### P03. Solução atual

Como o dado sai da unidade e chega ao relatório aprovado hoje, quais ferramentas são usadas e como vocês guardam o valor anterior quando há uma correção?

**Registrar:** etapas, ferramentas, papéis de quem informa e aprova e existência de histórico. Não pedir nomes, credenciais ou documentos internos.

### P04. Esforço para resolver

No último fechamento concluído, quantas pessoas participaram e quantas horas de trabalho foram gastas na coleta, conferência e correção dos dados?

**Registrar:** horas-pessoa por etapa, com estimativa mínima e máxima quando não houver medição. Separar o trabalho normal do retrabalho. Não somar horas de pessoas já incluídas no total informado.

### P05. Custo atual

Quanto a organização gastou no último mês ou ano com ferramentas, consultoria e retrabalho desse processo, em reais, e qual parte desse valor você consegue informar como custo agregado?

**Registrar:** valores ou faixas, período, componentes incluídos e base da estimativa. Aceitar “não informado”. Não pedir remuneração pessoal e não converter horas em reais sem um custo agregado fornecido pela pessoa.

### P06. Pressão e consequência

Nos últimos 12 meses, quantas solicitações de clientes, bancos, franqueadora ou auditoria exigiram explicar um número de emissões e qual foi o tempo de resposta ou a consequência de não responder?

**Registrar:** quantidade, categoria de solicitante, tempo e consequência observada. Não registrar nomes de instituições. Separar exigência contratual, solicitação voluntária e percepção de obrigação legal.

### P07. Tentativas anteriores

O que vocês já tentaram mudar ou contratar para resolver esse problema, quanto custou essa tentativa e por que continuaram ou deixaram de usar a solução?

**Registrar:** alternativa usada, custo quando conhecido, resultado e motivo de adoção ou abandono. “Nunca tentamos” é uma resposta válida. Distinguir experiência direta de opinião sobre uma ferramenta nunca utilizada.

### P08. Decisão e orçamento

Quais funções avaliam, aprovam o orçamento e autorizam a compra de uma ferramenta desse tipo, de qual orçamento sairia o pagamento e quanto tempo levou uma contratação semelhante?

**Registrar:** funções, área orçamentária e prazo em dias ou meses. Não registrar nomes. Identificar se a pessoa responde como usuária, influenciadora ou aprovadora e se conhece o processo ou está estimando.

### P09. Critério de adoção

Que resultado mensurável e quais condições mínimas fariam vocês testar uma nova ferramenta, considerando horas de retrabalho, tempo para rastrear um número e esforço para começar a usar?

**Registrar:** limiar esperado, duração aceitável do teste e impedimentos concretos. Se a adoção depender de OCR, ERP, anexos ou outro item Won't, registrar a incompatibilidade com o MVP, sem prometer sua implementação.

### P10. Disposição de pagar

Considerando somente uma aplicação web com um perfil de funcionário, coleta manual por unidade, correção e cancelamento com histórico, cálculo versionado de eletricidade, diesel, gasolina e GLP, dashboard, ranking e mediana e exportação em PDF e CSV, sem aprovação ou fechamento, qual valor total mensal em reais vocês considerariam pagar, para qual faixa de unidades, e acima de qual valor a contratação deixaria de fazer sentido?

**Registrar:** valor mensal total, teto, faixa de unidades e eventual custo de implantação aceito. Zero e “não sei” são respostas válidas. Registrar se existe orçamento disponível e autoridade para confirmar o valor. A resposta é uma declaração hipotética, não receita, compromisso ou preço validado.

## 3. Evidências públicas e hipóteses a investigar

As fontes abaixo foram registradas na pesquisa documental do projeto. Elas ajudam a formular perguntas, mas não comprovam demanda pelo CarbonTrace. As afirmações são conservadas como registro dessa pesquisa, sem nova verificação de vigência normativa ou oferta comercial nesta revisão textual. Conferir fonte e data antes de utilizá-las como fundamento atual. Todas as hipóteses da tabela permanecem não validadas com usuários.

| ID e fonte | Evidência secundária | Hipótese e limite da inferência | Perguntas relacionadas |
| --- | --- | --- | --- |
| F01. [GHG Protocol, Corporate Standard](https://ghgprotocol.org/corporate-standard) | O padrão orienta a preparação de inventários corporativos e busca melhorar consistência e transparência do relato. | **Hipótese não validada:** responsáveis pelo fechamento precisam de versões e referências para reproduzir os números. A orientação metodológica não mede frequência de erros, custo ou intenção de compra. | P01, P02, P03, P06 |
| F02. [CDP, Charting the Change: Disclosure Data Dashboard, 14/01/2025](https://www.cdp.net/en/insights/disclosure-data-dashboard-2024) | O relatório sobre 2024 situa varejo entre os setores com maior aumento de divulgação e informa mais de 12.500 empresas respondentes ao questionário para pequenas e médias empresas. | **Hipótese não validada:** solicitações de informação ambiental podem gerar trabalho recorrente no segmento. A amostra é internacional e não representa especificamente redes brasileiras de 20 a 300 unidades. Não revela custo nem disposição de pagar pela CarbonTrace. | P01, P04, P05, P06 |
| F03. [Resolução CVM 244, de 29/05/2026](https://conteudo.cvm.gov.br/export/sites/cvm/legislacao/resolucoes/anexos/200/resol244.pdf) e [explicação oficial da CVM](https://www.gov.br/cvm/pt-br/assuntos/noticias/2026/cvm-altera-resolucao-193-para-revogar-obrigatoriedade-da-divulgacao-de-informacoes-financeiras-relacionadas-a-sustentabilidade) | A CVM revogou a obrigatoriedade de divulgação antes prevista na Resolução 193 e alterou o regime de adoção voluntária. | **Hipótese não validada:** a demanda comercial pode depender mais de pedidos de clientes, bancos e franqueadoras do que daquela obrigatoriedade. A norma não estabelece obrigação universal de inventário mensal para varejistas. A pesquisa não presume que todos os entrevistados estejam sujeitos à CVM. | P06, P08 |
| F04. [IBM Envizi, Emissions Management](https://www.ibm.com/products/envizi/emissions-management) | A oferta pública inclui cálculos de Escopos 1, 2 e 3, biblioteca de fatores, API, opção em Excel e cálculos transparentes para apoiar auditoria. | **Hipótese não validada:** pode haver espaço para um fluxo mais restrito e adequado à coleta nas unidades. A descrição é do fornecedor, não uma avaliação independente nem prova de preço, facilidade de uso ou deficiência do concorrente. | P03, P07, P09, P10 |

A análise competitiva acima avalia a oferta pública, sem fabricar reclamações, depoimentos ou alegações de superioridade. F04 é evidência contrária à ideia de que cálculo e auditabilidade, isoladamente, sejam diferenciais exclusivos.

## 4. Hipótese de defensibilidade

**Defensibilidade** é a capacidade de sustentar uma vantagem que outra solução não reproduza facilmente. Aqui, a hipótese é acumular conhecimento dos erros de coleta das redes e transformá-lo em verificações reutilizáveis. Essa vantagem ainda não foi demonstrada.

Na rede fictícia Rede Aurora, uma loja pode informar MWh e outra kWh. Outra situação é corrigir o consumo de um mês já calculado. Também pode surgir um fator novo quando o relatório anterior ainda precisa ser reproduzido. O snapshot, registro preservado dos dados e resultados do cálculo, deve conservar essa origem. Para cada situação, registrar a regra, preparar um exemplo sintético com resultado esperado e automatizar a verificação. Ampliar o catálogo a partir de entrevistas e pilotos, sem guardar dados pessoais ou documentos internos dos clientes.

A interface e as fórmulas podem ser copiadas. A hipótese de vantagem está no tempo necessário para reunir e validar casos de erro das redes de varejo. Um catálogo útil poderia reduzir o retrabalho para atender outra rede, mas essa redução precisa ser medida e comparada com uma alternativa.

Os casos do backlog são o ponto de partida. Para sustentar a hipótese, é preciso transformar um problema observado em uma verificação reutilizável e demonstrar redução de esforço. Se outra solução atender aos mesmos casos com esforço equivalente, não haverá evidência de vantagem nessa dimensão.

### 4.1 O que construir

Criar um catálogo de casos de coleta, correção e cálculo, inicialmente limitado às funcionalidades Must do recorte aprovado. Cada caso deve conter:

| Campo | Conteúdo obrigatório |
| --- | --- |
| ID | Código único, como VAL-01 |
| Origem | Pergunta e código da entrevista consentida, ou referência pública e seção. Não registrar a identidade da pessoa |
| Problema | Descrição objetiva do erro e da etapa em que ocorre |
| Entrada sintética | Valores, unidades, competência e versões necessárias para reproduzir a situação |
| Resultado esperado | Número exato ou rejeição esperada, incluindo o que deve permanecer inalterado |
| Teste automatizado | Referência ao teste e à história Must correspondente |
| Revisão | Registro de conferência do resultado esperado por alguém diferente de quem implementou o teste |

Um problema relatado em entrevista só entra no catálogo após consentimento e sem dados identificáveis. Quando a origem for documental, marcar o caso como **hipótese não validada com usuários**. Não contar mudanças de valores de um mesmo exemplo como novos tipos de problema.

### 4.2 Métrica da hipótese

**Métrica: tempo para incorporar um novo caso de coleta, correção ou cálculo.** Contar as horas úteis entre a entrega de um caso completo à equipe, com entradas e resultado esperado revisado, e a inclusão de um teste automatizado aprovado, com eventual correção da aplicação e execução dos testes existentes sem novas falhas.

**Meta proposta para o Demo Day:** incorporar dois casos adicionais, cada um com até oito horas úteis de esforço da equipe e conclusão em no máximo dois dias úteis após o recebimento. Somar as horas de todas as pessoas envolvidas. Duas pessoas trabalhando quatro horas representam oito horas de esforço, mesmo quando trabalham ao mesmo tempo. Registrar horários, esforço, versão e resultado da execução. Um caso que já funcione também exige teste que demonstre seu comportamento.

Os dois casos devem tratar condições novas do catálogo, dentro das funcionalidades Must. DevOps e QA preparam os casos, e o Tech Lead confere os resultados esperados antes da entrega a Backend e Frontend. Quem preparar ou revisar o caso não deve ter implementado a funcionalidade avaliada. Havendo conflito, o Tech Lead escolhe outro revisor tecnicamente apto e registra a escolha.

Um caso já conhecido pelos implementadores ou que apenas troque números de um teste existente não atende ao exercício. Se exigir uma funcionalidade excluída do MVP, o PO registra a incompatibilidade e solicita outro caso antes da medição.

A meta é exploratória e não acrescenta um requisito ao CP2. Sua execução depende de confirmar capacidade e registrar o resultado real. Atingi-la demonstra capacidade inicial de incorporar problemas, sem comprovar vantagem sobre concorrentes. Depois do MVP, essa comparação exige uma alternativa capaz de executar os mesmos casos e observação do esforço em novos pilotos.

### 4.3 Protocolo de demonstração

No Demo Day, vale mostrar uma correção que preserva o relatório antigo, um recálculo que produz o mesmo resultado e a evidência de que 2 casos novos foram incorporados dentro da meta. A incorporação dos casos acontece antes do evento. A apresentação deve mostrar as evidências já produzidas.

#### Antes do Demo Day

As responsabilidades abaixo cobrem a validação do MVP completo. A equipe deve preparar os casos antes do evento e manter separadas a demonstração das jornadas, a pesquisa com usuários e a métrica exploratória de esforço. Os vínculos históricos com as issues estão na [revisão da S3](../backlog/revisao-2026-10-25-s3.md).

| Função | Integrante |
| --- | --- |
| Product Owner (PO) | [Thomas Augusto Amorim de Araujo](https://github.com/Thomas4ugust0) |
| Tech Lead | [Luis Davi Pontes da Silva](https://github.com/pontesluis) |
| Frontend | [Heitor Gomes Monteiro](https://github.com/heitormontt) |
| Backend | [Felipe Couto Duque](https://github.com/felipecduque7) |
| DevOps + QA | [Felipe Moreira da Silva Vieira](https://github.com/Bipelipe) |

| Responsável | Ação | Entrega verificável |
| --- | --- | --- |
| Product Owner (PO) | Realizar as 2 entrevistas previstas, obter consentimento, selecionar problemas e confirmar que estão no Must | Síntese sem identificação pessoal e origem dos problemas. Se não houver entrevistas, declarar zero e usar apenas hipóteses documentais |
| Tech Lead | Conferir as regras de cálculo e os resultados esperados de D01 a D07. Revisar as alterações de Backend e Frontend e resolver dúvidas técnicas | Casos revisados, decisões técnicas registradas e revisão das alterações, respeitando a separação entre autor e revisor |
| Backend | Implementar domínio e API, com testes unitários e de integração de sua camada. Fornecer dados e resultados ao QA e corrigir o comportamento quando necessário. D04-D07 entram nas respectivas entregas posteriores | Testes automatizados e massas sintéticas com versão do código identificada |
| Frontend | Preparar formulários, mensagens, correção e cancelamento, consulta de snapshots e origem dos cálculos | Fluxo D04 navegável, versões anterior e atual visíveis. Medir a meta exploratória de origem em 60 segundos e 3 cliques |
| DevOps + QA | Preparar os 2 casos adicionais e obter a revisão do Tech Lead antes de entregá-los aos implementadores, reservando os 2 dias úteis de execução até 04/12/2026 | Entradas, resultados esperados, origem, revisão e momento de entrega de cada caso |
| Backend e Frontend | Incorporar os casos adicionais nas respectivas camadas. Registrar o esforço individual e executar os testes aplicáveis | Correções e testes necessários, horas-pessoa e prazo decorrido por caso |
| DevOps + QA | Preparar ambiente e CI. QA elabora testes de partições e fronteiras, matriz e relatório e executa os testes e fluxos da etapa entregue. DevOps produz prints de calculadora e faturamento e QA guarda resultados e falhas | Ambiente reproduzível, versão implantada, relatório de testes e evidências dos tempos e cliques |
| Product Owner (PO), com DevOps + QA | Consolidar o esforço de todos os envolvidos e comparar os resultados com os critérios definidos | Quadro de aprovação ou reprovação dos casos e da meta de esforço e prazo |

Os cenários abaixo usam fatores sintéticos e dados isolados, destinados somente a testar o sistema. Um funcionário opera as unidades da própria empresa. Usar outra empresa nas verificações de isolamento. A equipe prepara os fatores fora da aplicação. Não incluir aprovação, fechamento ou reabertura.

| Teste | Procedimento | Resultado esperado |
| --- | --- | --- |
| D01. Conversão | Calcular separadamente 1 MWh e 1.000 kWh, com fator sintético de 0,5 kgCO2e/kWh. | Cada cálculo retorna exatamente 500 kgCO2e. |
| D02. Entrada inválida | Enviar consumo de eletricidade em litros. | Rejeitar a entrada, explicar a medida incompatível e não gravar lançamento válido. |
| D03. Fator novo | Salvar 100 kWh com fator A de 0,5. Preparar B de 0,6 e reproduzir o cálculo salvo com A. | O cálculo antigo continua em 50 kgCO2e. Sua reprodução usa os dados originais e tem diferença zero. |
| D04. Correção retroativa | Salvar 100 kWh com A de 0,5. Corrigir com motivo para 120 kWh e calcular com A. Cancelar e calcular os dados atuais. | O cálculo antigo permanece em 50 kgCO2e e o novo apresenta 60. O cálculo após cancelamento exclui o consumo. Preservar revisões, autoria, datas, motivo e fator. |
| D05. Consolidação | Consolidar duas unidades com resultados exatos de 0,1234 e 0,2344 kgCO2e. | Total exato de 0,3578. Apresentar total de 0,358 e soma das parcelas exibidas de 0,357, explicando a diferença de 0,001. |
| D06. Ranking e mediana | Comparar lojas ativas e completas com totais 100, 100 e 200. Testar limites de 50%, mediana zero, menos de três lojas e pendências. | Mediana 100 e alerta somente em 200. Exatamente ±50% não alerta. Mediana zero e poucas lojas impedem classificação. Incompletas ficam fora da comparação. |
| D07. PDF/CSV | Exportar o mesmo snapshot A depois de disponibilizar B e de corrigir ou cancelar o consumo. | Os formatos preservam origem e valores de A, com revisões, fatores, metodologia, UID, datas, fatores preliminares e pendências. |

D01 a D07 verificam comportamentos técnicos. Sua execução não substitui cobertura por critério, testes de partições e fronteiras, contrato e segurança. As antigas contagens de 100 recálculos, 1.000 agregações e 19 de 20 erros não são critérios obrigatórios de aprovação no planejamento revisado.

A avaliação metodológica proposta de dez casos de referência, com tolerância de 0,1%, permanece adicional e precisa de confirmação para fontes compatíveis. Ela não comprova inventário completo homologado nem altera a exigência de diferença zero na reprodução de um mesmo cálculo.

No planejamento histórico do CP2, D01 a D03 apoiavam cadastro, coleta e cálculo, junto com os demais testes de teto, mês e medida. D04 a D07 continuavam no MVP, para as entregas posteriores. O roteiro menor de cinco a dez linhas deveria ser preparado e testado pessoalmente pelo PO, incluindo login, cadastro, coleta válida, cálculo versionado, recarga e um erro. Isso não antecipa dashboard ou exportação para aquele checkpoint.

#### Durante o Demo Day

1. **Product Owner (PO) apresenta o catálogo:** mostrar os 7 cenários técnicos e, se executados, os 2 casos adicionais da métrica, distinguindo origem documental de problema relatado em entrevista. Não apresentar casos sintéticos como relatos reais.
2. **Frontend demonstra D04, com apoio de Backend:** abrir o snapshot antigo, corrigir com motivo e mostrar 50 e 60 kgCO2e nas respectivas versões. Cancelar e conferir os novos totais, preservando os anteriores. Abrir a origem pelo dashboard e medir a meta exploratória de 60 segundos e três cliques. Demonstrar D06 e exportar A em PDF e CSV, conforme D07.
3. **DevOps + QA executa os testes:** exibir o resultado de D01 a D07 e, se executados, dos 2 casos adicionais na versão identificada. Mostrar também as evidências de reprodução e consistência dos cenários definidos, sem presumir contagem fixa como aprovação. Backend explica os resultados de cálculo e o Tech Lead esclarece as decisões técnicas.
4. **Product Owner (PO) apresenta a métrica, conferida por DevOps + QA:** informar, para cada caso adicional, origem, esforço em horas-pessoa, prazo decorrido, teste criado e resultado. Comparar os valores obtidos aos limites de 8 horas úteis de esforço e 2 dias úteis de prazo.
5. **DevOps + QA disponibiliza as evidências:** reunir massas sintéticas, testes, instruções de execução, versão do código e relatório de resultados para reprodução por outra pessoa. O Tech Lead confere as instruções técnicas e o PO verifica que o catálogo não identifica os entrevistados.

#### Como interpretar o resultado

| Resultado observado | Conclusão permitida |
| --- | --- |
| Os 7 cenários técnicos passam | O comportamento técnico demonstrado funciona nesses cenários. Isso não comprova defensibilidade |
| Os 2 casos adicionais passam, dentro dos limites de esforço e prazo, sem novas falhas na suíte | A equipe demonstrou a capacidade de incorporar casos dentro da meta proposta |
| Algum caso adicional excede o limite ou introduz uma falha | A meta não foi atingida. Registrar a causa e o resultado real antes de corrigir e repetir |
| Todos os casos têm origem apenas documental | A demonstração é técnica. A relevância dos problemas para os usuários continua não validada |
| Não há comparação equivalente com outra solução | Não afirmar que a CarbonTrace é mais rápida de adaptar ou difícil de copiar |

## 5. Conclusão

A pesquisa deve informar se o problema de coleta e conferência é recorrente e se há interesse em testar ou comprar a solução. As duas entrevistas previstas são o início dessa investigação, sem permitir generalizar o resultado para todo o mercado.

A demonstração técnica deve apresentar as cinco jornadas e seus sete cenários. O exercício exploratório avalia dois casos adicionais, cada um com até oito horas de esforço e dois dias úteis de prazo. Registrar separadamente o que foi executado, o que ficou pendente e quais resultados foram obtidos.

Demanda, disposição de pagar e vantagem sobre concorrentes continuam hipóteses enquanto não houver evidência específica. Um sistema que passa nos cenários técnicos demonstra esses comportamentos, mas não comprova sozinho a relevância comercial ou a dificuldade de copiá-lo.
