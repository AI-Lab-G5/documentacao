# Matriz de rastreabilidade planejada

Este documento relaciona as capacidades previstas para o CarbonTrace ao código e aos testes encontrados na aplicação. Use-o para saber até onde o desenvolvimento chegou e quais diferenças ainda precisam de resolução. Os requisitos permanecem no [MoSCoW](MoSCoW.md) e as razões das escolhas estão nos [ADRs](../adr/README.md).

## Referência da inspeção e significado das evidências

É necessário distinguir quatro evidências:

- **Código encontrado:** há uma implementação no arquivo indicado. Isso não demonstra funcionamento em execução.
- **Teste existente:** há um caso automatizado que expressa uma expectativa. Isso não informa se passou nem se cobre o requisito inteiro.
- **Teste executado:** exige resultado, comando, ambiente e versão identificados. Não foi produzido por esta inspeção.
- **Jornada integrada verificada:** exige conferir o percurso da interface até a API e o banco, com retorno ao usuário. Não foi demonstrada por esta inspeção.

Uma capacidade parcial no backend não significa que a jornada esteja disponível ao funcionário pela interface. Também não significa que todas as suas regras de aceite tenham sido atendidas.

## Capacidades encontradas

| Capacidade prevista | Implementação encontrada | Integração com a interface | Evidência e parte restante |
| --- | --- | --- | --- |
| J1: cadastrar e consultar lojas e vincular fontes | Backend cria, lista e consulta unidades. Consulta catálogo global e versões de fatores. | Não há telas de cadastro ou vínculo de fontes. | [Rotas de unidades][unidades] e [catálogo][fontes]. Faltam código de negócio com unicidade, vínculo de fontes por loja, edição e desativação previstos em CT-M01. |
| J2: registrar consumos mensais válidos | API recebe loja, fonte, mês, quantidade e medida. Valida, calcula e grava o consumo. | A calculadora não registra consumos nessa API. | [Registro de consumos][consumos] e [modelos][modelos]. Faltam revisão, autoria, data e operações de correção e cancelamento conforme o backlog. |
| J3: calcular com fator versionado | Converte MWh em kWh, usa Decimal e resolve versão de fator pela vigência. Guarda quantidade, conversão, versão, valor do fator e emissão. | O frontend calcula localmente com números JavaScript e fatores próprios. | [Motor][calculo], [seleção de fatores][fatores] e [persistência][persistencia]. O backend já separa regras de cálculo das rotas. O snapshot completo permanece planejado. |
| J3: reproduzir resultado salvo | Rota de recálculo recupera o consumo salvo e a versão original do fator, refaz a conta e compara o resultado. | Não há consulta de origem ou recálculo pela interface. | [Rota de recálculo][consumos]. A referência ao fator antigo existe, mas não preserva um consumo anterior depois de sobrescrevê-lo. |
| J4: consultar resultados da rede | Backend retorna total, mediana e totais por unidade para uma competência. Ordena as linhas por emissão. | Não há dashboard conectado a essa consulta. | [Consolidação][consolidado]. Faltam snapshot selecionável, configuração de coleta esperada, pendências e alertas com elegibilidade e limites de CT-M12. |
| J5: exportar PDF e CSV | Não foram encontradas rotas de relatórios nos routers incluídos na aplicação. | Não há exportação. | [Montagem da API][main] e [interface][app]. Implementação da jornada permanece pendente. |
| Identidade e autorização | Backend verifica token Firebase e exige `tenant_id` e `papel=funcionario`. Consultas são organizadas por empresa. | Não há fluxo de login na interface inspecionada. | [Autorização][auth] e [acesso ao banco][db]. Validação real de tokens e isolamento em execução ainda exigem evidências. As Rules divergem do bloqueio direto previsto. |
| Ambiente e verificações | Há Compose, seed, emuladores e workflow com lint de API, lint e testes do backend e lint e build do frontend. | A interface consulta `/health`, enquanto o backend registra `/healthz` e `/readyz`. | [Compose][compose], [workflow da aplicação][ci] e [consulta de disponibilidade][status]. Não foi verificada a inicialização integrada nem o resultado das verificações. |

O frontend encontrado em [App.tsx][app] apresenta uma calculadora de energia, combustível e resíduos, além da consulta de disponibilidade da API. Os [fatores locais e o cálculo][front-calculo] usam `parseFloat` e incluem resíduos, fonte excluída do MVP. Essa interface não representa as quatro fontes nem o motor versionado previsto para o produto.

## Divergências entre as regras e o código

As diferenças abaixo precisam de resolução explícita pela equipe. A revisão documental não altera as regras aprovadas nem adapta o código para escondê-las.

| Assunto | Comportamento previsto | Comportamento encontrado |
| --- | --- | --- |
| Duplicidade e correção | Nova entrada duplicada retorna 409. Corrigir cria revisão com motivo, autor e data. | `PUT /v1/consumos` deriva o ID de loja, mês e fonte e grava com `set`. Outro valor substitui o anterior. Há testes que esperam essa sobrescrita. |
| Registro histórico | Manter revisões e snapshots, incluindo autoria, datas, metodologia e configuração de fontes esperadas. | O documento de consumo guarda quantidade, conversão, fator e resultado, mas não contém os registros históricos e metadados completos previstos. |
| Arredondamento | Somar emissões exatas e usar três casas apenas na apresentação. | O motor arredonda a emissão de cada consumo para três casas e soma esses resultados já arredondados. |
| Acesso direto ao Firestore | Negar acesso direto de clientes anônimos e autenticados, com operações pela API. | As [Rules][rules] permitem leitura pública de fatores, leitura dos dados da própria empresa por autenticados e escrita pelo papel `funcionario`. |
| Operações da API | Contrato planejado usa recursos como `/facilities`, `/records` e `/calculations`. | A API usa `/unidades`, `/consumos`, `/fontes` e `/consolidado`, com métodos e formatos diferentes. A versão `0.2.0` comum aos documentos não comprova equivalência. |
| Cadastro da loja | Código e nome, com código único na empresa. | O modelo exige nome, cidade e UF e gera ID. Não há o código de negócio previsto nem sua verificação de unicidade. |
| Paginação | Padrão 20 e máximo 100, com `nextCursor`. | As listas de unidades e consumos usam padrão 50 e máximo 200, com `proximo_cursor`. |
| Competência | Formato `AAAA-MM` com mês válido, sem faixa adicional aprovada no backlog. | O validador aceita a partir de `2025-01` até o mês corrente. É uma restrição adicional de implementação. |
| Quantidades e fatores | Texto decimal no contrato. Fator com status `preliminary` ou `verified`. | Quantidade aceita texto ou inteiro JSON e rejeita float. Fatores usam `preliminar`, `vigente` e `substituido`. |
| Teto de consumo | Valor por fonte e medida a confirmar por TL e Backend, com aceite de negócio. | O catálogo define 1.000.000 kWh, 200.000 L de diesel, 100.000 L de gasolina e 50.000 kg de GLP. São valores do código, não aprovação documental da regra. |
| Imutabilidade dos fatores | Procedimento de carga valida campos e preserva versões existentes. | O [seed][seed] grava as versões com `set`, permitindo substituir um documento com o mesmo ID. A alegação de imutabilidade exige proteção e teste adicionais. |
| Disponibilidade na interface | Consultar a sonda exposta pelo backend. | A interface chama `/api/health`; o backend define `/healthz` e `/readyz`. O proxy configurado remove `/api`, sem mapear `/health` para `/healthz`. |

As evidências principais das diferenças estão em [consumos][consumos], [persistência][persistencia], [cálculo][calculo], [paginação][paginacao], [competência][competencia], [modelos][modelos] e [fatores de exemplo][catalogo]. Os exemplos e chamadas do [guia da API](../api/README.md) se referem ao contrato planejado, não são instruções de compatibilidade com essas rotas implementadas.

## Testes disponíveis e evidências necessárias

| Conjunto de testes encontrado | O que os arquivos exercitam | Limite da evidência |
| --- | --- | --- |
| [Domínio de cálculo][test-calculo] | Conversão, zero, negativo, teto, arredondamento e reprodução com fator original. | Expressa a política do código, inclusive arredondamento por lançamento, que difere do requisito. |
| [Fluxo de consumos][test-consumos] | Registro por HTTP, conversão, fatores por vigência, sobrescrita e consolidação. | Usa banco em memória e autorização substituída. Sobrescrever é a expectativa de alguns casos, não a regra do backlog. |
| [Validação][test-validacao] | Tipos, formatos, competência, medidas e campos obrigatórios. | A aceitação de inteiros e a faixa de datas refletem escolhas do código. |
| [Autorização][test-auth] e [isolamento][test-isolamento] | Negação por identidade e tentativas entre empresas. | A verificação real do token é substituída nos testes. Não comprova Rules ou integração com Firebase Auth. |
| [Paginação][test-paginacao] | Limites e percurso por cursor. | Os limites testados são os da implementação. |

As [fixtures][fixtures] substituem a verificação do token por personas de teste e o Firestore por um dublê em memória nos casos marcados. Isso permite verificar a lógica da aplicação, mas não substitui testes com emuladores de Auth e Firestore para token, Rules, índices e comportamento real do banco.

Para registrar execução, QA deve ligar cada critério a teste, comando, ambiente, versão, resultado esperado e observado, PR e CI. O relatório deve distinguir aprovados, reprovados, pulados e não executados. O PO confere os resultados de negócio, sem substituir a elaboração técnica do QA. O [registro de conferência do CP2](aceite-cp2-po.md) contém o resultado da suíte existente, a consulta a PR e CI e as provas de QA ainda ausentes.

## Continuidade do planejamento e do aceite

A [revisão da S3](revisao-2026-10-25-s2.md) conserva distribuição de responsáveis e consolidação de issues. O recorte do CP2 não elimina os critérios restantes do MVP. Seu aceite histórico exigia interface, API e emuladores integrados, evidências de autorização, testes de fronteira e gasto até US$ 5.

O plano prevê os arquivos `docs/rastreabilidade.md`, `docs/relatorio-testes-v1.md` e registros `docs/bugs/BUG-xxx.md` no repositório da aplicação. Eles não foram encontrados entre os arquivos inspecionados. Esta matriz de capacidades não é um relatório de testes executados. A [revisão S4](revisao-2026-11-01-s2.md) foi registrada em 01/11. A demonstração pessoal completa, a confirmação das regras e a vinculação dos comprovantes de custos continuam identificadas no [registro de aceite](aceite-cp2-po.md). O CA-04 de custos foi preservado como concluído conforme a issue do PO, sem inventar medição nesta inspeção.

Ao atualizar este acompanhamento, registrar a revisão consultada e alterar cada capacidade somente com evidência correspondente. A descrição duradoura do produto permanece na visão e no backlog, evitando repetir um estado de sprint em todos os documentos.

[unidades]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/routers/unidades.py
[fontes]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/routers/fontes.py
[consumos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/routers/consumos.py
[modelos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/models.py
[calculo]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/dominio/calculo.py
[fatores]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/services/fatores.py
[persistencia]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/services/persistencia.py
[consolidado]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/routers/consolidado.py
[main]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/main.py
[app]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/frontend/src/App.tsx
[auth]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/auth.py
[db]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/db.py
[compose]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/docker-compose.yml
[ci]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/.github/workflows/ci.yml
[status]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/frontend/src/components/ApiStatus.tsx
[front-calculo]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/frontend/src/utils/calculo.ts
[rules]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/firebase/firestore.rules
[paginacao]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/services/paginacao.py
[competencia]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/app/dominio/competencia.py
[catalogo]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/docs/dados/fatores-v2.json
[seed]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/scripts/seed.py
[test-calculo]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_dominio_calculo.py
[test-consumos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_api_consumos.py
[test-validacao]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_api_validacao.py
[test-auth]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_autorizacao.py
[test-isolamento]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_isolamento_tenant.py
[test-paginacao]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/test_api_paginacao.py
[fixtures]: https://github.com/AI-Lab-G5/CarbonTrace/blob/e6603a7217f7097c6e3ad03e161c0966aeb15541/backend/tests/conftest.py
