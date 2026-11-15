# Conferência do PO: cadastro, coleta e cálculo no CP2

Este registro reúne a conferência da [issue #15](https://github.com/AI-Lab-G5/CarbonTrace/issues/15): o que o funcionário precisa conseguir fazer, quais provas estão disponíveis e o que ainda impede o aceite. Ele complementa o backlog existente e não cria uma nova exigência de documentação de produto.

**Responsável pelo produto:** @Thomas4ugust0. **Referência temporal:** 01/11/2026, America/Sao_Paulo. **Sprint:** 3 da equipe, equivalente à S4 do guia. As consultas e o ensaio técnico abaixo foram realizados pelo agente a pedido do PO. Não representam declaração de que Thomas ou a equipe já executaram pessoalmente a demonstração.

## Base da conferência

O [Guia para os POs](../assets/checkpoint-2-guia-pos.pdf) foi fornecido pelo responsável pelo produto e preservado em sua versão de seis páginas. A página 3 descreve o checklist do PO e as entregas de Backend e Frontend. A página 4 contém as provas de QA, CI, custos e a linha de Pegada Rede. As páginas 5 e 6 delimitam o trabalho posterior e o ensaio de preparação para o tutor.

O recorte é **J1: cadastrar unidades e fontes; J2: registrar consumo mensal validado; J3: calcular com fatores versionados**, localmente, com segurança, testes e custos comprovados. Manter login individual, um perfil `funcionario` e acesso às unidades da própria empresa. A indicação genérica de testar cada papel no guia será aplicada ao único perfil do produto. Esse recorte ainda deve ser apresentado ao tutor.

Dashboard, ranking, alertas por mediana, PDF e CSV não são condição deste aceite. Também ficam para a evolução do MVP revisões e cancelamento avançados, snapshots completos e infraestrutura de idempotência de 24 horas. Publicação, WIF, logs e alertas de nuvem, retenção de imagens, rollback e pipeline completo de produção seguem os marcos posteriores do guia. O CI básico com testes e a prova de bloqueio de merge com falha já são exigidos.

## Situação dos critérios da issue #15

| Critério | Situação nesta entrega | Evidência e parte restante |
| --- | --- | --- |
| **CA-01: revisão da S4 e critérios numerados** | Registro realizado. | Há [revisão S3](revisao-2026-10-25-s2.md) e [revisão S4](revisao-2026-11-01-s2.md), com data, prioridades e motivos. CT-M01 a CT-M05 continuam Must, com numeração preservada no MoSCoW. As regras que divergem do código continuam aguardando confirmação técnica e de negócio. |
| **CA-02: execução pessoal de J1 a J3** | Parcial, sem aceite da jornada. | Foi executado um ensaio assistido em cópia limpa. Os serviços sobem, mas a interface não oferece login nem cadastro e coleta integrados. Recarga do resultado da calculadora não demonstra persistência de consumo. Falta corrigir os bloqueios, QA registrar as falhas e PO executar as jornadas com a equipe. |
| **CA-03: conferir matriz, relatório, bugs e PR/CI** | Parcial. | PR e CI foram consultados, e a suíte existente foi executada. Matriz e relatório do QA não foram encontrados na revisão da aplicação. Falta conferir critério por critério, resultados, cobertura, Bug Reports, revisão por outra pessoa e bloqueio de merge. |
| **CA-04: conferir custos de DevOps** | Concluído conforme o registro do PO na issue. | A issue #15 recebida e consultada marca o critério como concluído. Os prints de calculadora e faturamento não estavam nos arquivos ou comentários consultados. Falta vinculá-los ao acompanhamento para que a conferência seja reproduzível. Não se infere gasto zero nem se inventa um valor medido. |
| **CA-05: roteiro e ensaio em checkout limpo** | Roteiro escrito e ensaio técnico parcial realizado. | O roteiro abaixo tem oito passos. Foi criada uma cópia limpa e executado o Compose, mas o fluxo integrado ficou bloqueado. Falta corrigir as jornadas e ensaiar com PO e equipe. |
| **CA-06: registrar aceite e fechar histórias satisfeitas** | Aceite não concedido. | Faltam jornada integrada, provas do QA e revisão técnica verificável. Issues de Backend fechadas não encerram automaticamente os critérios do produto. Nenhuma história ou issue foi fechada por esta entrega documental. |
| **CA-07: continuidade do MVP e comunicação** | Trabalho posterior registrado. Comunicação pendente. | A revisão S4 mantém J4 e J5 nas semanas 5 a 8, sem bloquear J1 a J3. A nota ao tutor está preparada ao final deste registro, com perfil único e pendências remanescentes. Falta apresentação ou envio pelo PO e confirmação de recebimento. |

## Ensaio local e resultados disponíveis

A revisão inspecionada da aplicação é `e6603a7217f7097c6e3ad03e161c0966aeb15541`, também encontrada na branch principal do GitHub durante a consulta. Foi criada uma cópia limpa em `/tmp/carbontrace-po-20261101`, sem alterar o código de origem. O ambiente utiliza dados sintéticos e o projeto Docker `carbontrace-po-20261101`.

Comandos principais do ensaio, após clonar e entrar na cópia:

```bash
git status --short
git rev-parse HEAD
docker compose -p carbontrace-po-20261101 up --build -d
docker compose -p carbontrace-po-20261101 ps
docker compose -p carbontrace-po-20261101 exec -T backend pytest -q
```

O checkout estava limpo antes da execução. O build concluiu e os três serviços iniciaram. O container do emulador ficou saudável. A interface respondeu em `http://localhost:3000`, embora seu healthcheck de container estivesse marcado como não saudável. As [observações de execução](evidencias/2026-11-01-execucao-local.md) detalham o que foi verificado e os limites do resultado.

A suíte existente do backend apresentou **182 testes aprovados, zero reprovados e zero pulados**, com um aviso de depreciação. A execução não mediu cobertura. As fixtures substituem o verificador de tokens e usam um dublê de Firestore. Por isso, esse resultado não comprova autenticação real, Rules, índices ou as jornadas pela interface.

No navegador, a página apresentou uma calculadora didática de energia, combustível e resíduos. Não havia telas de login, unidades, vínculo de fontes ou registro mensal. O cálculo local funcionou com os valores iniciais, mas o resultado deixou de aparecer após recarregar. A mensagem de disponibilidade exibiu `HTTP 404 Not Found`, causada pela chamada a `/api/health`, enquanto o backend expõe `/healthz` e `/readyz`.

![Calculadora local observada no ensaio, com erro na consulta de disponibilidade da API](../assets/cp2-po-interface-2026-11-01.png)

*Evidência da interface disponível no ensaio. A calculadora não constitui a demonstração autenticada de J1 a J3.*

A [captura da mensagem HTTP 404](../assets/cp2-po-api-404-2026-11-01.png) mostra a falha na consulta de disponibilidade.

Os dados para a demo também não são preparados automaticamente pelo Compose: o ambiente limpo começou sem fatores e sem contas de autenticação. Uma preparação manual foi usada apenas no diagnóstico complementar. Ela não transforma o ensaio inicial em uma execução sem ajustes manuais.

## Insumos e provas a conferir com cada responsável

O arquivo `evidencias/2026-11-01-github.json`, citado como registro dos estados consultados no GitHub sem alterar issues, não está versionado neste repositório. As dependências são insumos para integração e aceite, não uma exigência de concluir todo o MVP antes de começar a conferência.

| Responsável e insumo | Resultado encontrado | O que falta para o PO conferir |
| --- | --- | --- |
| PO, [#5](https://github.com/AI-Lab-G5/CarbonTrace/issues/5) | Revisão S3 disponível. Há critérios ainda pendentes na issue. | Confirmar tetos e regras com TL e Backend e conferir exemplos e cobertura com QA. Preservar as pendências de CP1 e Sprint 2 sem retroagir conclusão. A issue #4 apenas declara a Sprint 1 concluída, sem detalhar evidências do marco. |
| Frontend, [#9](https://github.com/AI-Lab-G5/CarbonTrace/issues/9) e [#19](https://github.com/AI-Lab-G5/CarbonTrace/issues/19) | Calculadora disponível, sem percurso autenticado de J1 a J3. | Login e logout, cadastro e consulta de unidades e fontes, coleta e consulta de cálculo pela API, recarga com persistência, estados de carregamento, vazio e erro e acessibilidade por teclado, rótulos, texto e ícone. |
| Backend, [#11](https://github.com/AI-Lab-G5/CarbonTrace/issues/11) e [#21](https://github.com/AI-Lab-G5/CarbonTrace/issues/21) | Código integrado, testes existentes aprovados e issues fechadas. | Comprovar o uso com Auth e Firestore reais no emulador e resolver ou submeter à decisão as diferenças de cadastro, autoria, limites e precisão do núcleo. Fornecer dados e contrato compatíveis ao Frontend e QA. |
| DevOps, [#13](https://github.com/AI-Lab-G5/CarbonTrace/issues/13) | Compose e emuladores disponíveis. Custos concluídos no registro de CA-04 do PO. | Ambiente com projeto coerente, seed e contas automáticos, Rules fechadas e respectivos testes. Vincular prints datados de calculadora e faturamento, premissas e contenções quando aplicáveis. |
| Liderança técnica, [#18](https://github.com/AI-Lab-G5/CarbonTrace/issues/18) | CI consultado está verde. | Confirmar regras e contrato, indicar revisão por outra pessoa e provar que uma falha controlada impede merge. |
| QA, [#24](https://github.com/AI-Lab-G5/CarbonTrace/issues/24) | Testes de implementação disponíveis. Matriz, relatório e Bug Reports formais não encontrados na revisão consultada. | Entregar a suíte EP/BVA, a matriz com critérios individuais e resultados, o primeiro relatório, cobertura, falhas BUG-xxx e provas de autorização e Rules nos emuladores. |

A matriz esperada é `docs/rastreabilidade.md` no repositório CarbonTrace. Cada critério entregue deve apontar para um teste executável e resultado real, com versão, PR e CI. A matriz deste repositório de documentação descreve capacidades, mas não substitui esse artefato de QA. Conferir também `docs/relatorio-testes-v1.md` e os registros de bugs em `docs/bugs/BUG-xxx.md`, conforme a issue #24.

Para cada rota protegida, conferir sem token, token expirado, papel incorreto e empresa incorreta. As quatro negações não são substituídas por testes de outra rota. Confirmar acesso permitido entre unidades da mesma empresa. Rules precisam negar leitura e escrita diretas tanto para anônimos quanto para autenticados. Na coleta, conferir zero, negativo, ausente e não finito, teto abaixo/no/acima, medida e mês válidos e inválidos, além de tipos, tamanhos e formatos aplicáveis.

No [CI consultado](https://github.com/AI-Lab-G5/CarbonTrace/actions/runs/40743477505), os quatro jobs de lint, teste do backend e build do frontend terminaram com sucesso. Não foram encontrados reviews formais nem comentários inline no [PR #25](https://github.com/AI-Lab-G5/CarbonTrace/pull/25). Isso não permite afirmar revisão independente concluída. O ruleset retornado estava desativado, e a integração não pôde ler a proteção clássica da branch. Falta comprovar o bloqueio efetivo, sem deduzir sua ausência apenas pelo erro de permissão.

## Observações para triagem do QA

Estas são observações do PO e do ensaio assistido, ainda sem número de Bug Report do QA. Registrar o vínculo `BUG-xxx` depois da triagem, sem criar novas issues só para cada evidência. O encaminhamento está preparado neste registro, com comunicação à equipe ainda pendente.

| Observação | Como reproduzir ou conferir | Esperado e observado | Responsável pela resolução e prova |
| --- | --- | --- | --- |
| **OBS-01: jornada indisponível na interface** | Abrir a página após o Compose da cópia limpa. Procurar login, cadastro de loja, fontes e consumo mensal. | Esperado: executar J1 a J3 como funcionário. Observado: há somente calculadora didática e consulta de disponibilidade. A recarga remove o resultado local. | Frontend #9/#19, integração com Backend e validação de QA #24. |
| **OBS-02: indicação incorreta de API indisponível** | Abrir a interface e comparar `GET /api/health` pela porta 3000 com `GET /healthz` pela porta 8000. | Esperado: consultar a sonda exposta. Observado: interface recebe 404, enquanto `/healthz` retorna 200. | Frontend e TL revisam rota e proxy. QA registra a regressão de integração. |
| **OBS-03: demonstração exige preparação adicional** | Iniciar em checkout limpo e conferir catálogo e contas antes de carregar dados manualmente. | Esperado: ambiente pronto conforme o ensaio do guia e #13. Observado: zero fatores e zero contas no início. | DevOps #13 e QA #24, com contrato de dados acordado com Backend. |
| **OBS-04: configuração de projeto inconsistente** | Conferir o início do emulador e tentar login com a conta sintética provisionada para `demo-carbontrace`. | Esperado: um projeto local coerente. Observado: emulador inicia como `demo-no-project`, Backend usa `demo-carbontrace` e o login complementar retornou `EMAIL_NOT_FOUND`. | DevOps #13 e TL #18 alinham projeto e provisionamento. QA repete autenticação real. |
| **OBS-05: bloqueio direto ao banco não comprovado** | Inspecionar `firebase/firestore.rules` e repetir testes diretos em ambiente com projeto alinhado. | Esperado: negar leitura e escrita diretas. Observado: o código permite leituras de fatores e acesso autenticado à própria empresa. A leitura anônima complementar de um fator retornou 200. | DevOps e QA #13/#24, sem transferir a autorização da API para as Rules. |

Diferenças completas de correção, cancelamento, snapshot e idempotência continuam na [rastreabilidade do produto](rastreabilidade.md). A ausência desses mecanismos avançados não é adicionada como bloqueio deste checkpoint. As diferenças do núcleo, como cadastro, autoria, competência, tetos e arredondamento, precisam de decisão e provas compatíveis com os critérios aplicáveis.

## Roteiro da demo de 01/11

Este é o percurso esperado para o tutor, com oito passos. O roteiro está escrito, mas ainda não foi concluído com PO e equipe devido aos bloqueios acima. Utiliza a Rede Aurora fictícia e os fatores preliminares do catálogo da aplicação, sem alegar validação ambiental.

1. Em checkout limpo, executar o Compose e abrir a interface, com emuladores, catálogo e contas de demonstração preparados automaticamente.
2. Entrar com a conta individual de um funcionário da empresa A e verificar que o acesso se limita às unidades dessa empresa.
3. Cadastrar a Loja Centro e vincular eletricidade como fonte, conferindo a consulta do cadastro pela interface.
4. Registrar 1 MWh de eletricidade para `2025-10`, verificando a quantidade original e a conversão para 1.000 kWh.
5. Consultar o cálculo: fator preliminar v1 de `0.0385 kgCO2e/kWh` e resultado esperado de **38,500 kgCO2e**, com a versão do fator identificada.
6. Recarregar a página e consultar novamente o consumo e o cálculo, reproduzindo o mesmo resultado com v1 mesmo com v2 disponível no catálogo.
7. Tentar registrar consumo negativo ou eletricidade em litros e mostrar a mensagem de erro, conferindo que nenhum lançamento inválido foi gravado.
8. Com um funcionário da empresa B, tentar abrir pelo ID um registro da empresa A e mostrar a recusa, sem revelar os dados.

O ensaio final de aproximadamente 15 minutos deve incluir a conferência do último PR, CI, matriz e relatório, conforme as páginas 5 e 6 do guia. Registrar quem participou, revisão utilizada, resultados e falhas. No momento, a execução assistida não concluiu o percurso autenticado nem substitui a execução pessoal pedida ao PO.

## Decisão de aceite

**Aceite de J1 a J3 pendente.** Há avanço de implementação e testes aprovados do backend, mas faltam a jornada integrada, provas do QA e revisão verificável. Não há base para declarar o checkpoint aprovado ou encerrar histórias de produto nesta entrega.

Para revisar essa decisão, PO e equipe devem concluir o roteiro, QA entregar os resultados ligados a cada critério, TL confirmar as regras e a revisão independente, e DevOps fornecer as evidências de ambiente, segurança e custos. Teste pulado, TODO, documentação ou consolidação administrativa de issue não contam como aprovação.

O fechamento já observado de #11 e #21 é registrado como estado do GitHub. Ele não foi desfeito nem usado como substituto para homologar CT-M01 a CT-M05. Nenhum aceite depende da conclusão de dashboard, ranking, relatórios ou deploy.

