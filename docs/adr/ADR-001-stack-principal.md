# ADR-001: Stack principal

Este registro explica como as tecnologias escolhidas sustentam a coleta de consumos, o cálculo e a consulta de resultados do CarbonTrace.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. A escolha foi mantida na revisão de escopo de 23/10, conforme o [ADR-008](ADR-008-recorte-crud.md). O [acompanhamento da aplicação](../backlog/rastreabilidade.md) distingue os componentes encontrados no código dos serviços ainda sem evidência de operação.

## Contexto

O projeto precisa conectar cinco jornadas, preservar cálculos anteriores e operar com orçamento limitado. A base utiliza Python, FastAPI, React, TypeScript e Firebase. Migrar essa base exigiria repetir integração e testes, enquanto a maior complexidade de produto estava nos perfis e fluxos de aprovação.

O teto de infraestrutura é US$ 50 no ciclo. A estimativa inicial de US$ 3 a US$ 8 precisa de memória de cálculo e não representa gasto medido. Desenvolvimento local reproduzível permite verificar as jornadas sem depender de uma implantação de nuvem a cada alteração.

## Decisão

Manter Python com FastAPI na API e React com TypeScript e Vite na interface. A API recebe os consumos, verifica o acesso e aplica as regras. O módulo de domínio utiliza `decimal.Decimal` para os valores de consumo, fatores e emissões.

Usar Firebase Authentication para identificar contas individuais e Firestore para persistir os dados. O ambiente local utiliza Docker Compose e os emuladores de Authentication e Firestore. GitHub Actions executa as verificações automatizadas.

O desenho original previa Cloud Run para a API, Firebase Hosting para a interface e Workload Identity Federation para autenticar a implantação. A hospedagem e a credencial propostas para a demonstração do CP3 seguem a decisão do [Plano Custo Zero](ADR-009-plano-custo-zero.md).

Os arquivos PDF e CSV serão gerados de forma síncrona a partir de um cálculo preservado. A biblioteca de PDF precisa ser validada pela equipe. Não é necessário introduzir filas, jobs ou armazenamento permanente de arquivos para atender esse fluxo.

Alternativas avaliadas:

- **Node.js com TypeScript:** pode trabalhar com precisão por meio de biblioteca decimal, mas exigiria migrar a API e repetir testes.
- **Java com BigDecimal ou C# com decimal:** são opções viáveis, sem benchmark do projeto que justifique o trabalho de migração.
- **Serviços adicionais para processamento e arquivos:** adiados porque a geração síncrona atende ao recorte planejado.

O cronograma de desenvolvimento local e publicação permanece no [registro de planejamento](../backlog/revisao-2026-10-25-s2.md) e na visão do produto.

## Consequências

Reaproveitar a base concentra o trabalho nas jornadas e no histórico. Em contrapartida, é necessário manter os contratos entre Python e TypeScript e evitar que a interface converta valores decimais em ponto flutuante binário para calcular.

Latência de inicialização da API, leituras do Firestore e dependências precisam ser medidas. Consultas limitadas e verificações de imagens e bibliotecas ajudam a controlar custo e operação. Cold start no p95 acima de três segundos é um sinal previsto para investigação, não um resultado medido.

Revisar a escolha se requisitos novos, gastos ou medições demonstrarem que a arquitetura não atende ao produto.
