# Backlog MoSCoW: CarbonTrace

Este backlog descreve o que o CarbonTrace deve permitir ao funcionário responsável pelos consumos das lojas. Cada história apresenta um objetivo e critérios verificáveis. São requisitos do produto, e o [acompanhamento da aplicação](rastreabilidade.md) mostra quais partes foram encontradas no código.

MoSCoW organiza as prioridades: **Must** é obrigatório para o MVP, **Should** é uma melhoria importante após os obrigatórios, **Could** pode entrar se houver capacidade e **Won't neste MVP** fica fora desta versão. O MVP completo inclui as cinco jornadas: organizar unidades, registrar consumos, calcular emissões, acompanhar a rede e exportar resultados.

O funcionário usa uma conta individual e pode operar todas as unidades da própria empresa. Neste documento, **unidade** significa loja, filial ou franquia. **Unidade de medida** significa kWh, MWh, litro ou quilograma. **Competência** é o mês de referência do consumo. **Snapshot** é o registro preservado dos dados e resultados de um cálculo.

As prioridades seguem o [ADR-008](../adr/ADR-008-recorte-crud.md). O planejamento de entregas de 25/10/2026 permanece abaixo como histórico e não determina o estado de implementação das histórias. A [revisão da S4](revisao-2026-11-01-s2.md) registra a continuidade das prioridades. O [acompanhamento do PO](aceite-cp2-po.md) apresenta a conferência da issue #15 e as pendências de aceite.

No CP3, J1–J3 e J4 são **Must**. Os critérios semanais, a decisão de custo zero e as pendências retomadas constam nas [revisões da S5](revisao-2026-11-09-s3.md) e [da S6](revisao-2026-11-15-s3.md). No CP4 (29/11/2026), as regras de negócio abaixo foram homologadas e o escopo **Must** do MVP foi **congelado** conforme o [aceite do CP4](aceite-cp4-po.md).

## Recorte de aceite do CP2 — 01/11/2026

**Recorte de planejamento histórico.** A revisão de 25/10 definiu uma primeira entrega local de cadastro, coleta e cálculo versionado. A tabela explica o comportamento esperado naquele recorte. As funcionalidades das colunas seguintes continuaram obrigatórias no MVP, conforme cada história. Ela não é uma lista de funcionalidades já entregues.

Referências: [issue de refinamento #5](https://github.com/AI-Lab-G5/CarbonTrace/issues/5) e [registro de planejamento da S3](revisao-2026-10-25-s2.md).

| História | Comportamento previsto para o CP2 | Continuidade no MVP | Issues relacionadas |
| --- | --- | --- | --- |
| [CT-M01: unidades e fontes](#ct-m01-unidades-e-fontes-j1) | Cadastrar e consultar lojas, rejeitar código repetido na empresa e vincular as fontes do catálogo. Mostrar carregamento, lista vazia, erro e sucesso. Impedir coleta em loja ou fonte inativa quando a desativação estiver disponível. | Completar edição e desativação de lojas e fontes, preservando os consumos existentes. | [#9](https://github.com/AI-Lab-G5/CarbonTrace/issues/9), [#11](https://github.com/AI-Lab-G5/CarbonTrace/issues/11) |
| [CT-M02: acesso à própria empresa](#ct-m02-login-e-isolamento) | Identificar cada funcionário, validar o token e o vínculo com a empresa, permitir suas lojas e negar acesso a outra empresa. Bloquear o acesso direto ao Firestore. | Manter o mesmo perfil e isolamento. Não acrescentar gestão de usuários ou quatro perfis. | [#11](https://github.com/AI-Lab-G5/CarbonTrace/issues/11), [#13](https://github.com/AI-Lab-G5/CarbonTrace/issues/13), [#24](https://github.com/AI-Lab-G5/CarbonTrace/issues/24) |
| [CT-M03: consumo mensal validado](#ct-m03-coleta-validada-j2) | Validar mês, quantidade e medida. Guardar o consumo original com autoria e data, prevenir lançamentos duplicados e testar entradas válidas e inválidas. | Completar a reserva de chave após cancelamento e os reenvios com chave de idempotência de 24 horas. Avaliar a meta de usabilidade. | [#7](https://github.com/AI-Lab-G5/CarbonTrace/issues/7), [#9](https://github.com/AI-Lab-G5/CarbonTrace/issues/9), [#11](https://github.com/AI-Lab-G5/CarbonTrace/issues/11) |
| [CT-M04: fatores versionados](#ct-m04-fatores-imutaveis-j3) | Preparar versões de fatores com vigência, selecionar a versão compatível com o mês e permitir sua consulta. Identificar fatores sintéticos ou preliminares. | Apresentar essas referências também nos relatórios quando a exportação estiver disponível. A preparação continua fora da aplicação. | [#21](https://github.com/AI-Lab-G5/CarbonTrace/issues/21), [#19](https://github.com/AI-Lab-G5/CarbonTrace/issues/19) |
| [CT-M05: cálculo reproduzível](#ct-m05-calculo-e-reproducao-j3) | Converter MWh para kWh e calcular com precisão decimal. Guardar consumo original, conversão, autoria, data, resultado e valor e versão do fator. Reproduzir o resultado com esses dados mesmo após disponibilizar outro fator. | Completar o snapshot da rede e a reprodução de cálculos anteriores a correções e cancelamentos. | [#21](https://github.com/AI-Lab-G5/CarbonTrace/issues/21), [#19](https://github.com/AI-Lab-G5/CarbonTrace/issues/19) |

Nesse planejamento, CT-M09 participava pela consulta da origem básica do cálculo salvo. A avaliação de pelo menos cinco resultados, inclusive anteriores a correções, permaneceu para depois. Dashboard, PDF e CSV, correção concorrente, cancelamento, snapshots completos e a janela de idempotência de 24 horas não bloqueavam o aceite mínimo das três primeiras jornadas.

O aceite parcial de uma história deve identificar os comportamentos testados e manter os restantes pendentes. As issues de produto #5 e #15 foram destinadas a conferir essa distinção, sem encerrar silenciosamente o restante do MVP.

## Correspondência dos IDs

Os identificadores são preservados para manter vínculos com issues e decisões anteriores. O prefixo indica a origem da história, mas a prioridade válida é a coluna abaixo. Por exemplo, CT-M06 foi originalmente Must e ficou fora deste MVP.

| ID | Prioridade vigente | Funcionalidade |
| --- | --- | --- |
| CT-M01 | Must | Cadastrar, editar e desativar lojas e suas fontes de consumo. |
| CT-M02 | Must | Login individual e acesso apenas à própria empresa. |
| CT-M03 | Must | Registrar consumo mensal com validação e prevenção de duplicatas. |
| CT-M04 | Must | Consultar fatores versionados preparados pela equipe. |
| CT-M05 | Must | Calcular emissões e reproduzir resultados anteriores. |
| CT-M06 | Fora deste MVP | Aprovação, fechamento e reabertura. ID reservado. |
| CT-M07 | Must | Corrigir consumo criando uma revisão com histórico. |
| CT-M08 | Must | Consolidar a rede a partir dos consumos e do snapshot selecionado. |
| CT-M09 | Must | Consultar os dados que explicam cada resultado. |
| CT-M10 | Must | Exportar PDF e CSV do mesmo cálculo salvo. |
| CT-M11 | Must | Cancelar lançamento sem apagar sua origem. |
| CT-M12 | Must | Ordenar emissões das lojas e comparar com a mediana. |
| CT-S01 | Fora deste MVP | Ponte de variação, análise das causas de mudança entre resultados. |
| CT-S02 | Fora deste MVP | Intensidade por área e análise por desvio absoluto mediano (MAD). A comparação básica está em CT-M12. |
| CT-S03 | Should | Verificações automáticas de qualidade e plausibilidade histórica. |
| CT-S04 | Could | Importar o cadastro de unidades por CSV. |
| CT-C01 | Fora deste MVP | Acesso temporário de auditor. |
| CT-C02 | Fora deste MVP | Vínculo própria ou franqueada, abordagem e filtros adicionais. |
| CT-C03 | Fora deste MVP | Escolha entre referências de potencial de aquecimento global AR5 e AR6. |
| CT-W01 a CT-W10 | Fora deste MVP | Exclusões detalhadas na seção de Should, Could e exclusões. |

## Must: critérios de aceite

Os critérios numerados são preservados para rastreabilidade. As referências a histórias ou critérios devem sempre acompanhar o nome do comportamento. Os exemplos usam a rede fictícia **Rede Aurora** e fatores sintéticos, destinados somente a testes.

### CT-M01: Unidades e fontes (J1)

Como funcionário, quero organizar as lojas da minha empresa e indicar as fontes de consumo de cada uma para saber o que precisa ser coletado.

1. **Cadastro e identificação da loja.** Permitir cadastrar e editar código e nome, rejeitando campos vazios ou só com espaços. Código repetido na mesma empresa retorna HTTP 409 e não cria duplicata. O mesmo código pode existir em outra empresa. Desativar a loja deve preservar seu histórico.
2. **Fontes esperadas em cada loja.** Permitir vincular e desativar uma fonte de cada tipo: eletricidade, diesel de frota própria, gasolina de frota própria e GLP estacionário. Rejeitar outros tipos. Área e vínculo própria ou franqueada não são obrigatórios.
3. **Consulta e estados da interface.** Listar as lojas com paginação padrão de 20 e máximo de 100 itens. Mostrar carregamento, lista vazia, erro e sucesso de forma compreensível.
4. **Efeito da desativação.** Bloquear novas coletas em loja ou fonte desativada. Manter os consumos anteriores consultáveis, sem apagá-los ou retirá-los silenciosamente dos totais.

### CT-M02: Login e isolamento

Como funcionário, quero usar minha conta para acessar as lojas da minha empresa, com proteção contra acesso aos dados de outras redes.

1. **Identidade e permissão.** Exigir token em toda rota protegida. Token ausente, inválido ou expirado retorna HTTP 401. Ausência de empresa ou do papel permitido retorna HTTP 403. O único papel é `funcionario`, com as mesmas permissões dentro da empresa.
2. **Negação entre empresas.** Preparar testes com duas empresas e duas contas por empresa. Tentativas de acessar ou alterar dados da outra empresa, inclusive trocando IDs, devem retornar HTTP 403 ou 404, sem revelar dados nem efetuar alterações. O contrato especifica HTTP 404 para recurso de outra empresa, evitando revelar sua existência.
3. **Acesso às lojas da própria rede.** Permitir que os funcionários de uma empresa acessem todas as unidades dela. Não há restrição individual por loja.
4. **Acesso ao banco e preparação das contas.** Negar acesso direto ao Firestore a clientes anônimos e autenticados. A API usa Admin SDK, que ignora essas regras e, por isso, deve realizar sua própria autorização. A equipe prepara as contas, sem tela de gestão de usuários.

### CT-M03: Coleta validada (J2)

Como funcionário, quero informar o consumo de uma fonte em uma loja e um mês para obter um registro válido e identificável.

1. **Validação antes de gravar.** Exigir competência no formato `AAAA-MM`, com mês entre 01 e 12, na faixa homologada de **`2025-01` até o mês corrente (`atual`)**. `2026-10` é válido, enquanto `2024-12`, `2026-00`, `2026-13`, `2026-1` e meses futuros são inválidos. A fonte deve estar ativa. A quantidade deve ser decimal finita, maior ou igual a zero e até o teto homologado após conversão para a unidade-base (`1.000.000 kWh` para eletricidade, `200.000 L` para diesel, `100.000 L` para gasolina e `50.000 kg` para GLP). Eletricidade aceita kWh ou MWh, diesel e gasolina aceitam L e GLP aceita kg. Ausência, negativo, valor não finito, medida incompatível ou mês inválido retornam HTTP 422 sem gravação. Zero explícito é aceito e não se confunde com informação ausente.
2. **Identificação e prevenção de duplicatas.** Guardar empresa, loja, fonte, mês, quantidade e medida originais, identificador do autor (UID), instante e revisão 1. Deve existir um lançamento lógico por loja, fonte e mês. Uma nova entrada para essa combinação retorna HTTP 409, inclusive após cancelamento.
3. **Reenvio da mesma operação.** Durante 24 horas, a mesma `Idempotency-Key` com os mesmos dados retorna o recurso anterior, sem nova revisão ou evento. Reutilizar a chave com outros dados retorna HTTP 409. Não é obrigatório usar hash criptográfico.
4. **Testes e facilidade de coleta.** QA prepara e executa testes de zero, negativo, teto, medida e mês, verificando que entradas inválidas não são gravadas. O PO confere os exemplos e a cobertura por critério. Uma quantidade digitada errada, mas válida, não precisa ser detectada automaticamente. A avaliação posterior de usabilidade exige que cada um de três participantes registre quatro fontes em até cinco minutos.

Os tetos acima e a faixa de competência `2025-01..atual` foram homologados no CA-01 do CP4 como filtros anti-erro de digitação e janela do catálogo, conforme descrito na seção [Regras homologadas do produto](#regras-homologadas-do-produto-ca-01-cp4) e na [rastreabilidade](rastreabilidade.md). Não presumir limite ambiental adicional nem aceitar meses fora da faixa `2025-01..atual`.

### CT-M04: Fatores imutáveis (J3)

Como funcionário, quero saber qual fator transforma o consumo em emissão e qual versão foi utilizada, sem precisar administrar o catálogo.

1. **Preparação dos fatores.** A equipe prepara versões, chamadas A e B nos testes. Cada fator registra ID, vigência em `AAAA-MM`, fonte, valor decimal, unidade, escopo, referência e status `preliminary` ou `verified`. A metodologia fixa explica as premissas ambientais.
2. **Preservação das versões.** A aplicação apenas consulta fatores. Não publica, edita ou exclui versões. Corrigir um fator exige outra versão. Disponibilizar B não modifica um cálculo salvo com A.
3. **Seleção para o mês informado.** Um novo cálculo escolhe a versão compatível mais recente cuja vigência atenda à competência. Sem fator compatível, retornar HTTP 422 e não gerar resultado válido. A carga do catálogo deve rejeitar conjuntos sem campos obrigatórios.
4. **Identificação dos limites.** Exibir quando o fator for sintético ou preliminar, também nos relatórios quando a exportação estiver disponível. Conferir referência e condições de uso antes de apresentá-lo como verificado.

### CT-M05: Cálculo e reprodução (J3)

Como funcionário, quero transformar os consumos em emissões e repetir um cálculo anterior com os dados que produziram aquele resultado.

1. **Conversão e resultado esperado.** Com fator sintético de 0,5 kgCO2e/kWh, calcular separadamente 1 MWh e 1.000 kWh deve produzir exatamente 500 kgCO2e em ambos os casos. As outras fontes usam suas medidas fixas. Rejeitar medidas incompatíveis.
2. **Registro preservado do cálculo.** Salvar um snapshot imutável com consumos e revisões, fontes esperadas, conversões, fatores e versões, metodologia fixa, UID, datas e resultados.
3. **Reprodução histórica.** Recalcular um resultado salvo depois de disponibilizar outro fator ou corrigir um consumo deve produzir diferença zero, usando as entradas e os fatores originais. Referências explícitas são suficientes. Não há quantidade fixa de repetições nem hash obrigatório.
4. **Precisão e apresentação.** Usar `Decimal` no domínio e texto decimal no JSON e no banco (recusando `float`). Na regra homologada no CA-01 do CP4, cada lançamento é convertido, multiplicado pelo fator e arredondado para três casas decimais com `ROUND_HALF_EVEN`; a consolidação soma as emissões já arredondadas em escala fixa de três casas, sem rearredondamento intermediário, garantindo igualdade exata entre parcelas e total.
5. **Significado do resultado.** Explicar que a estimativa cobre apenas as fontes previstas e não equivale a inventário completo homologado. Casos sintéticos demonstram comportamento técnico. Referências ambientais reais exigem conferência específica.
6. **Registro mínimo do recorte histórico do CP2.** Salvar e permitir consultar consumo original, quantidade, medida, conversão, autoria, data, resultado e valor e versão do fator utilizado. Disponibilizar B não altera o cálculo feito com A. Esse recorte inicial não exige o snapshot completo da rede descrito acima.

### CT-M07: Correção retroativa (J2/J3)

Como funcionário, quero corrigir um consumo incorreto sem perder o valor anterior nem a explicação da mudança.

1. **Nova revisão com motivo.** Corrigir 100 para 120 exige motivo que não seja vazio ou só espaços. Criar revisão 2 ligada à revisão 1, com autor e data. A revisão 1 continua consultável com o valor 100.
2. **Identificação preservada.** Permitir alterar quantidade e medida compatível. Não trocar a loja, a fonte ou o mês do lançamento. Uma identificação errada exige cancelar e cadastrar na combinação correta.
3. **Concorrência e reenvio.** Uma revisão-base desatualizada retorna HTTP 409. Reenviar uma correção já concluída não cria outra revisão. Um novo cálculo utiliza o consumo vigente, enquanto o cálculo antigo conserva a entrada original.
4. **Totais sem duplicação.** A correção dispensa aprovação, fechamento e reabertura. Com fator sintético igual a 1, os resultados 100 e 120 continuam consultáveis nas respectivas versões, mas o total atual considera apenas a revisão válida mais recente.

### CT-M08: Consolidação (J4)

Como funcionário, quero consultar os resultados da rede por mês, unidade e escopo, identificando também o que falta coletar.

1. **Composição dos totais.** Considerar uma única revisão vigente, válida e não cancelada por lançamento. Identificar resultados parciais e indicar loja e fonte pendentes. Ausência de consumo não deve ser convertida em zero.
2. **Consulta de uma versão salva.** Quando um snapshot for selecionado, utilizar apenas seus dados preservados. Um novo cálculo não altera snapshots anteriores.
3. **Consistência numérica.** Nos cenários determinísticos de frações, revisões e cancelamentos, registrar a semente dos dados e verificar que a soma exata das unidades é igual ao total. Explicar eventual diferença entre a soma das parcelas exibidas e o total exibido.
4. **Consulta completa e paginação.** Exibir linhas com padrão de 20 e máximo de 100 itens por página. Total e mediana devem considerar todo o snapshot autorizado, não apenas a página. Usar consultas filtradas e limitadas. Um listener que acompanhe muitos dados exige justificativa.
5. **Consolidação por competência e região no CP3/CP4.** Apresentar o total da rede, os totais por região (regra homologada: **Macrorregião IBGE via UF**) e a mediana das unidades elegíveis usando somente os dados da competência selecionada. Conferir a consolidação com o [cenário de aceite de J4](#regras-e-cenario-de-aceite-de-j4).

### CT-M09: Origem do resultado (J3/J5)

Como funcionário, quero abrir um resultado e entender de qual consumo e regra de cálculo ele veio.

1. **Informações para conferir a conta.** Exibir snapshot, revisão original do consumo, valor, medida, conversão, fórmula, fator, versão, referência, status, metodologia, resultado, UID e datas.
2. **Consulta de exemplos conhecidos.** Permitir conferir a origem de pelo menos cinco resultados sintéticos, incluindo cálculos anteriores a correções e cancelamentos.
3. **Trilha de referências.** Ligar revisões e snapshots para explicar a origem. Não exigir SHA-256, assinatura, manifesto ou infraestrutura separada de auditoria.

### CT-M10: PDF/CSV (J5)

Como funcionário, quero compartilhar um cálculo salvo em PDF e CSV, mantendo os mesmos dados nos dois formatos.

1. **Mesmo cálculo nos dois formatos.** Receber um `calculationId` salvo e identificar empresa, competência, snapshot, loja, fonte, consumos e revisões, conversões, fatores, metodologia, UID e datas.
2. **Reexportação histórica.** Após corrigir ou cancelar um consumo ou disponibilizar outro fator, exportar novamente o snapshot A deve preservar seus dados. A data de geração do arquivo pode mudar.
3. **Geração e limites.** Gerar o arquivo de forma síncrona, sem aprovação, fechamento, jobs ou Cloud Storage obrigatório. Indicar pendências e fatores preliminares. O PDF não certifica os dados. Sem registros, produzir CSV com cabeçalho e PDF explicativo.
4. **Compromisso de entrega.** A exportação continua Must até 08/12/2026. No planejamento histórico, sua implementação ficou fora das dez issues do CP2 e deveria receber planejamento posterior explícito.

### CT-M11: Cancelamento lógico (novo, J2)

Como funcionário, quero retirar um lançamento errado dos totais atuais sem apagar sua origem.

1. **Confirmação e registro.** Antes de cancelar, a interface pede confirmação e avisa que não haverá reativação. A API exige motivo e revisão-base e cria uma revisão `cancelled`, ligada à anterior, com autor e data.
2. **Efeito nos resultados.** Excluir o cancelado dos novos totais. Mostrar o cancelamento e suas revisões nas consultas. Preservar snapshots anteriores. Reenvio da mesma operação não cria revisão adicional.
3. **Reserva da identificação.** Não disponibilizar exclusão física ou reativação. A combinação de loja, fonte e mês permanece reservada após o cancelamento.

### CT-M12: Ranking e mediana (novo, J4)

Como funcionário, quero comparar as emissões das lojas da minha empresa para identificar valores que merecem conferência.

1. **Lojas elegíveis e ordenação.** Considerar apenas unidades ativas, com pelo menos uma fonte esperada e coleta completa no snapshot. Zero explícito é coleta válida. Ordenar emissões em kgCO2e de forma decrescente, com desempate pelo código da unidade. Não normalizar por área.
2. **Regra do alerta.** Com pelo menos três unidades elegíveis e mediana maior que zero, calcular `desvio = (valor − mediana) / mediana × 100`. Alertar somente quando `abs(desvio) > 50`, usando o valor anterior ao arredondamento visual. Exatamente +50% e −50% não geram alerta.
3. **Comparação indisponível.** Com menos de três unidades elegíveis ou mediana zero, mostrar aviso sem classificar desvios. Unidades incompletas permanecem visíveis como pendências.
4. **Interpretação e exemplo.** O alerta é operacional, não uma medida estatística ou de eficiência. Usar o [cenário de aceite de J4](#regras-e-cenario-de-aceite-de-j4) como exemplo. Testar limites de 50%, zeros e insuficiência de unidades.

#### Regras e cenário de aceite de J4

| Unidade | Região sintética | Emissões em 2026-10 (kgCO2e) | Emissões em 2026-11 (kgCO2e) |
| --- | --- | ---: | ---: |
| Loja A | Sudeste | 100 | 10 |
| Loja B | Sudeste | 100 | 20 |
| Loja C | Sul | 200 | 30 |

As três lojas pertencem à mesma empresa, estão ativas e têm coleta completa de pelo menos uma fonte esperada em cada competência. Com os dados dos dois meses disponíveis, consultar o dashboard para a rede inteira e alternar a competência de `2026-10` para `2026-11` e de volta para `2026-10`.

| Competência consultada | Total da rede (kgCO2e) | Mediana (kgCO2e) | Sudeste (kgCO2e) | Sul (kgCO2e) |
| --- | ---: | ---: | ---: | ---: |
| `2026-10` | **400** | **100** | **200** | **200** |
| `2026-11` | **60** | **20** | **30** | **30** |

Em cada consulta, a soma das unidades e a soma dos totais regionais devem ser iguais ao total da rede. Ao voltar a `2026-10`, os valores devem permanecer em 400, 100 e 200/200 kgCO2e, respectivamente. Na comparação de outubro para a rede inteira, somente a Loja C gera alerta. Os valores do cenário têm finalidade exclusiva de aceite e não constituem limites ambientais do guia.

### Regras homologadas do produto (CA-01 / CP4)

| Regra | Definição homologada | Base técnica e situação na aplicação |
| --- | --- | --- |
| **Tetos de consumo** | `1.000.000 kWh` (eletricidade), `200.000 L` (diesel), `100.000 L` (gasolina) e `50.000 kg` (GLP), aplicados **após conversão** para a unidade-base como filtro contra erro de digitação (alteráveis apenas via nova versão do catálogo). | Homologado conforme catálogo `v1`/`v2` e `backend/app/dominio/calculo.py`. |
| **Faixa de competência** | Formato `AAAA-MM`, mês `01` a `12`, intervalo válido de **`2025-01` até o mês corrente (`atual`)**. Meses anteriores a `2025-01` (início do catálogo `v1`) ou futuros são rejeitados com HTTP 422. | Homologado conforme `backend/app/dominio/competencia.py`. |
| **Arredondamento e soma** | `Decimal` no domínio e texto decimal no JSON/Firestore (recusa `float`). Cada lançamento é arredondado para **3 casas decimais** com `ROUND_HALF_EVEN`; a consolidação soma as emissões já arredondadas sem rearredondar no agregado, garantindo igualdade exata `total_kg_co2e == soma(por_unidade) == soma(por_regiao) == soma(por_escopo)`. Desvios da mediana (`abs(desvio) > 50%`) são avaliados **antes** do arredondamento visual de 2 casas do percentual (`±50%` exato não alerta; `±50,001%` alerta). | Homologado e alinhado ao `ADR-009` do CarbonTrace, `calculo.py`, `agregacao.py` (incluindo correção de alerta no commit `59b150d`) e [ADR-007](../adr/ADR-007-arimetica-decimal.md). |
| **Regra de região** | **Macrorregião IBGE via UF** (`Norte`, `Nordeste`, `Centro-Oeste`, `Sudeste`, `Sul`), derivada da UF cadastrada na unidade (com marcador explícito `--` quando UF ausente). | Homologado no CA-01. Na revisão `211ab60` do CarbonTrace, `snapshots.py` ainda agrupa diretamente por `uf` enquanto a conversão UF → Macrorregião IBGE é concluída em `#34`/`#35` ([rastreabilidade](rastreabilidade.md)). |

### Congelamento do escopo Must do MVP (CP4)

Fica **congelado a partir do CP4 (29/11/2026)** o escopo **Must** do MVP (CT-M01 a CT-M05 e CT-M07 a CT-M12): **nenhuma nova feature entra após o CP4**. O trabalho até o Demo Day (`08/12/2026`) restringe-se a:

- concluir as entregas Must já planejadas e em curso (integração do dashboard J4 na interface `#36`, exportação PDF/CSV `CT-M10` de J5 e alinhamento da regra de Macrorregião IBGE via UF e lacunas contratuais Must aplicáveis);
- corrigir eventuais defeitos mantendo zero bugs críticos abertos (CA-03);
- consolidar testes, evidências FinOps, runbook de rollback e documentação de aceite.

## Should, Could e exclusões

**CT-S03, Should:** verificar automaticamente a qualidade e a plausibilidade histórica dos consumos, além da validação obrigatória de preenchimento. Só assumir esse trabalho após os Must.

**CT-S04, Could:** importar unidades por CSV, após concluir os Must e avaliar a capacidade disponível. É importação de cadastro, diferente da exportação de resultados em CSV, que é obrigatória em CT-M10.

As histórias adiadas são CT-M06 (aprovação e fechamento), CT-S01 (ponte de variação), CT-S02 (intensidade por área e MAD), CT-C01 (auditor temporário), CT-C02 (vínculo, abordagem e filtros adicionais) e CT-C03 (escolha de GWP).

| ID de exclusão | Fora deste MVP |
| --- | --- |
| CT-W01 | Emissões de Escopo 3. |
| CT-W02 | Leitura automática de documentos por OCR. |
| CT-W03 | Integração com concessionárias. |
| CT-W04 | Certificação do inventário. |
| CT-W05 | Créditos de carbono. |
| CT-W06 | Escopo 2 pela abordagem de mercado. |
| CT-W07 | Integração com ERP. |
| CT-W08 | Anexos de documentos. |
| CT-W09 | Aplicativo nativo. |
| CT-W10 | Comparação entre clientes. |

Também ficam fora refrigerantes, gestão de usuários pela aplicação, publicação de fatores pela interface ou API e infraestrutura criptográfica de auditoria.

Os limites devem ser verificáveis: rejeitar fonte não suportada sem gravar, não oferecer operações excluídas no contrato e não apresentar relatórios como certificação ou cobertura de fontes ausentes. Nenhum agregado pode incluir dados de outra empresa.

## Marcos, qualidade e dependências

O percurso funcional é cadastrar lojas e fontes, registrar consumos, calcular e consolidar resultados. A exportação depende dos cálculos preservados e da consulta de origem de CT-M09. Ela não depende de implementar aprovação ou fechamento. Corrigir ou cancelar pode gerar novos resultados atuais, mas não altera os anteriores.

Cada conclusão deve ligar requisito, critério de aceite, teste, resultado, versão e evidência de revisão e CI. QA prepara testes, matriz e relatório. PO refina e confere o aceite. Backend e liderança técnica confirmam limites concretos antes dos testes de fronteira. Falhas podem ser registradas em `docs/bugs/BUG-xxx.md` no repositório da aplicação e vinculadas à issue responsável.

Para o CP2, o compromisso histórico incluiu as três primeiras jornadas locais, interface acessível, bloqueio direto ao Firestore e quatro casos de autorização por rota: sem token, expirado, papel incorreto e empresa incorreta. Os testes de coleta deveriam cobrir zero, negativo, teto, medida e mês, além dos tipos e formatos aplicáveis. CI deveria executar lint, build e testes e bloquear merge com falha. QA produziria `docs/rastreabilidade.md` e `docs/relatorio-testes-v1.md` na aplicação, com totais, cobertura e falhas identificadas. DevOps prepararia calculadora e faturamento, e PO conferiria custo acumulado até US$ 5.

O guia previa publicação e operação com custo de até US$ 12 no CP3. A [revisão da S6](revisao-2026-11-15-s3.md#decisao-de-custo-zero) e o [ADR-009](../adr/ADR-009-plano-custo-zero.md) registram a meta adotada de US$ 0 no Plano Custo Zero. Para as etapas posteriores, seguem as metas de cobertura de pelo menos 80% do domínio e 60% global, Lighthouse de pelo menos 90, p95 de leitura até 800 ms e escrita até 1,5 s, segurança, classificação de bugs (zero críticos) e reversão de implantação no CP4 ([aceite do CP4](aceite-cp4-po.md)). Modificar as exigências do caderno depende do tutor.

A [revisão histórica](revisao-2026-10-25-s2.md) conserva as dez issues e suas responsabilidades. Essas condições de planejamento não comprovam execução. A [rastreabilidade](rastreabilidade.md) apresenta o código consultado e as diferenças restantes.
