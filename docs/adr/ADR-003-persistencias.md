# ADR-003: Persistência

Este registro explica como guardar os consumos das lojas e preservar o significado de um resultado depois de corrigir dados ou atualizar fatores.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado em 23/10 pelo [ADR-008](ADR-008-recorte-crud.md). O modelo abaixo é o desenho pretendido. A implementação de consumos ainda diverge quanto a histórico, conforme a [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Se a Loja Centro corrigir 100 kWh para 120 kWh, é necessário usar o novo consumo nos próximos cálculos e ainda explicar o relatório feito com 100 kWh. Sobrescrever o documento ou apagá-lo destruiria essa referência.

Ao mesmo tempo, alguns dados podem mudar sem criar uma revisão de consumo, como o nome de uma loja. O modelo precisa distinguir esses metadados dos registros históricos que não devem ser alterados.

## Decisão

Manter Firestore com dados organizados por empresa, também chamada de tenant, e acesso pela API. Guardar quantidades, fatores e emissões como texto decimal, convertido para `Decimal` ao calcular, conforme o [ADR-007](ADR-007-arimetica-decimal.md).

Identificar cada lançamento lógico pela combinação de empresa, loja, fonte e mês. Corrigir ou cancelar cria uma nova revisão com número, motivo, UID, instante e referência à anterior. Uma transação verifica a revisão-base apresentada pelo funcionário e atualiza a referência para a revisão vigente. A revisão antiga não é alterada nem para marcá-la como substituída.

Cancelamento preserva a chave de identificação e o histórico, sem reativação no MVP. Desativar loja ou fonte impede novos consumos, mas não apaga nem cancela os já existentes. Metadados de loja e fonte e a referência à revisão vigente podem ser atualizados.

Guardar fatores publicados, revisões e snapshots como imutáveis. O snapshot captura fontes esperadas, revisões de consumo, conversões, fatores, metodologia, resultados exatos, autoria e datas. Assim, consultar o cálculo antigo não exige reconstruí-lo com os dados vigentes da loja.

Consolidar apenas uma revisão válida por lançamento. Total e mediana devem considerar todo o snapshot autorizado, e não somente a página da interface. Usar consultas filtradas, limitadas e paginadas. Um listener amplo, que acompanhe grande conjunto de dados continuamente, precisa de justificativa.

Gerar PDF e CSV diretamente do mesmo snapshot, de forma síncrona. Não exigir Cloud Storage, materialização periódica ou serviço separado de auditoria.

Alternativas descartadas:

- **Sobrescrever ou apagar consumos:** impede explicar correções e consultar os resultados anteriores.
- **Migrar para PostgreSQL:** NUMERIC e consultas relacionais são opções válidas, mas não há necessidade demonstrada que justifique a migração e sua infraestrutura.
- **Inteiros com escala fixa:** exigem convenções de escala por valor e conversões adicionais. Texto e Decimal preservam o formato adotado.
- **Jobs, arquivos permanentes e eventos separados:** não são necessários para as jornadas deste MVP.

## Consequências

O modelo permite consultar a origem sem depender de planilhas ou arquivos externos. Em contrapartida, o histórico aumenta armazenamento, e a API precisa cuidar de transações, índices e cálculos precisos sobre os valores armazenados como texto.

O Admin SDK pode sobrescrever registros apesar das Rules. As operações da API e a carga de fatores precisam proteger a imutabilidade. Testar histórico, concorrência, cancelamento e isolamento é parte da verificação.

Reavaliar materialização ou banco se medições de leituras, armazenamento e tempo de agregação deixarem de atender aos limites de custo e latência.
