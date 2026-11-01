# ADR-008: CRUD com requisitos originais preservados

Este registro explica a escolha do MVP do CarbonTrace: simplificar perfis e fluxos, mantendo coleta por loja, cálculos reproduzíveis, comparação da rede e relatórios.

## Status

Decisão de produto aprovada pelo responsável em 23/10/2026. O planejamento de entregas foi revisto em 25/10. Este ADR revisa parcialmente os ADRs 001 a 007 e mantém as tecnologias escolhidas. Aprovação do escopo, implementação e aceite técnico são evidências diferentes. O [acompanhamento da aplicação](../backlog/rastreabilidade.md) apresenta o código e as diferenças restantes.

## Contexto

A proposta original pede registrar consumos por unidade, aplicar fatores versionados, consolidar a rede e exportar resultados rastreáveis. A evolução para quatro perfis, aprovação, fechamento e reabertura aumentou telas, permissões e combinações de teste para uma equipe com prazo curto.

A coleta inclui operações de CRUD: criar, consultar, atualizar e retirar registros. Entretanto, atualizar um consumo precisa preservar o valor anterior, e retirar significa cancelar sem apagar a origem. Reduzir o projeto a um formulário com sobrescrita impediria demonstrar a reprodução do cálculo antigo.

O usuário operacional é o funcionário responsável pela coleta. ESG e controladoria continuam interessados nos resultados e possíveis compradores, sem exigir perfis separados na aplicação.

## Decisão

Manter cinco jornadas obrigatórias:

1. Cadastrar as lojas e suas fontes de consumo.
2. Registrar consumos mensais e corrigir ou cancelar com histórico.
3. Calcular emissões com fatores versionados e reproduzir resultados salvos.
4. Consultar dashboard, ranking e comparação com a mediana.
5. Exportar PDF e CSV com a origem dos resultados.

Utilizar um perfil `funcionario`, com login individual e acesso a todas as unidades da própria empresa. A equipe prepara as contas e fatores fora da interface.

Cobrir eletricidade, diesel e gasolina de frota própria e GLP estacionário. Eletricidade aceita kWh e MWh, combustíveis líquidos aceitam L e GLP aceita kg. Calcular com Decimal e texto decimal no transporte e no banco. Apresentar três casas com `ROUND_HALF_EVEN`, preservando valores exatos para a soma.

Correção cria revisão com motivo, autor e data. Cancelamento preserva a origem e retira o consumo dos totais atuais. Cada snapshot deve guardar revisões, fontes esperadas, conversões, fatores, metodologia, autoria, datas e resultados. Disponibilizar outro fator ou corrigir o consumo não altera o cálculo anterior.

Comparar emissões absolutas em kgCO2e. Unidades ativas, com pelo menos uma fonte esperada e coleta completa, participam da comparação. Com pelo menos três unidades elegíveis e mediana maior que zero, alertar quando o desvio absoluto superar 50%. Caso contrário, explicar por que a classificação não está disponível. O indicador não mede eficiência nem significância estatística.

PDF e CSV são gerados de forma síncrona a partir do mesmo snapshot, sem exigir fechamento, jobs ou Cloud Storage. Referências de origem não são assinatura ou certificação. Fatores não conferidos permanecem preliminares, com metodologia fixa e limites explícitos.

Alternativas descartadas:

- **Manter quatro perfis e fechamento:** amplia fluxos de autorização e estados além da coleta essencial.
- **Oferecer somente cadastro sem histórico, comparação ou relatórios:** retira jornadas que dão sentido à proposta.
- **Apagar registros para simplificar:** impede explicar correções e reproduzir o anterior.
- **Exigir infraestrutura criptográfica:** amplia a solução além da trilha mínima de referências.
- **Trocar as tecnologias:** consome capacidade sem resolver a complexidade de produto.

## Consequências

A redução de perfis e estados diminui o esforço de interface e autorização, mas histórico, comparação e relatórios continuam exigindo implementação e testes. O recorte não garante prazo sem avaliação de capacidade.

Um risco é reintroduzir funções adiadas ou tratar a descrição planejada como entrega. Manter critérios no backlog e evidências na rastreabilidade permite explicar o que foi decidido e o que foi construído.

Revisar o escopo quando surgir necessidade de novo perfil, fonte ou metodologia, demanda de cliente incompatível ou evidência de capacidade ou custo insuficientes. Uma divergência no código não altera automaticamente esta decisão.

## Cortes e correspondência

Ficam fora quatro perfis e gestão de permissões, aprovação, fechamento e reabertura, auditor convidado, refrigerantes, intensidade por área, MAD, escolha de GWP e infraestrutura de hashes e assinaturas. Também são excluídos Escopo 3, OCR, integrações com concessionárias e ERP, anexos, certificação, créditos, aplicativo nativo e comparação entre clientes.

O ID CT-M06 continua reservado para aprovação e fechamento adiados. A comparação básica passou da proposta avançada CT-S02 para CT-M12. Cancelamento lógico é CT-M11. Os demais IDs são preservados, e sua prioridade vigente está no [MoSCoW](../backlog/MoSCoW.md).

O Ishikawa permanece um diagnóstico de hipóteses, sem obrigar tratar todas as causas neste MVP. Perguntas sobre aprovação e fechamento na pesquisa investigam o processo do cliente. Não restabelecem esses recursos na aplicação. Os textos anteriores continuam no histórico Git.

## Entregas e verificação

A [revisão histórica de 25/10](../backlog/revisao-2026-10-25-s3.md) distribuiu dez issues, uma por integrante em cada uma de duas sprints. O recorte do CP2 ficou em cadastro, coleta e cálculo locais. Dashboard e exportações continuaram obrigatórios no MVP, planejados nas semanas 5 a 8. Correção concorrente, cancelamento com reserva de chave, snapshots completos e a janela de idempotência de 24 horas ficaram para a evolução posterior ao recorte inicial.

Cada critério entregue precisa de teste correspondente. Contagens fixas de 100 recálculos, 1.000 agregações ou 19 de 20 erros não substituem essa cobertura. QA prepara testes, matriz e relatório. PO refina e confere o aceite. Backend implementa, liderança técnica revisa, e DevOps prepara ambiente, CI e evidências de custos. O histórico conserva os responsáveis e as issues sem declarar sua conclusão.

A [OpenAPI deste repositório](../api/openapi.yaml) especifica o contrato planejado. A aplicação tem contrato gerado e comportamentos próprios, cujas diferenças devem ser resolvidas explicitamente. Reescrever a documentação não altera o produto implementado.

Manter as exigências do curso sobre autorização, bloqueio direto ao Firestore, testes de fronteira e contrato, evidências, operação e reversão de implantação. A revisão de escopo deve ser apresentada ao tutor e não dispensa seus critérios de avaliação. As métricas exploratórias de pesquisa e diferenciação permanecem propostas a avaliar.

O teto de nuvem é US$ 50 no ciclo, com limites acumulados de US$ 5 no CP2 e US$ 12 no CP3. Ao atingir US$ 40, revisar e desligar recursos não críticos para conter o gasto. A estimativa de US$ 3 a US$ 8 não é gasto medido. Workflow e CODEOWNERS deste repositório não são alterados por esta decisão.
