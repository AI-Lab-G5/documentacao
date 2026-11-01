# ADR-002: Autenticação e autorização

Este registro define como identificar o funcionário e impedir que ele acesse os consumos de outra empresa.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado pelo [ADR-008](ADR-008-recorte-crud.md) em 23/10, substituindo a proposta de quatro perfis. A diferença entre as regras abaixo e a implementação das Rules está na [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Na Rede Aurora, é necessário saber quem informou ou corrigiu o consumo da Loja Centro. Uma conta compartilhada impediria atribuir essa autoria. Também é necessário impedir que outra rede consulte ou altere os registros da Aurora, mesmo conhecendo o ID de uma loja ou consumo.

A proposta anterior separava gestor ESG, controladoria, operador e auditor. Isso exigia permissões e fluxos de aprovação além da coleta pretendida. O MVP utiliza um funcionário com as mesmas permissões em todas as unidades de sua empresa.

## Decisão

Usar contas individuais no Firebase Authentication, preparadas pela equipe. O token deve conter as informações de identidade chamadas custom claims: `tenant_id`, que identifica a empresa, e `papel=funcionario`, que identifica a permissão admitida.

A API verifica o token em cada rota protegida e obtém a empresa a partir dele. Não aceita que o navegador escolha a empresa por caminho, consulta ou corpo da requisição. No contrato planejado, `/me` apresenta essa identidade como `tenantId` e `role`.

Token ausente, inválido ou expirado retorna HTTP 401. Falta de empresa ou de papel permitido retorna HTTP 403. Ao consultar um recurso de outra empresa, retornar HTTP 404, da mesma forma que para um ID inexistente, evitando revelar sua existência. Funcionários da mesma empresa podem acessar todas as suas unidades.

Bloquear acesso direto ao Firestore para clientes anônimos e autenticados, política chamada **deny-all**. A API utiliza Admin SDK, que ignora as Rules do Firestore. Por isso, a autorização precisa ser aplicada em cada operação da API, inclusive consultas históricas, cálculos e relatórios. As Rules não corrigem uma falha de autorização do Admin SDK.

No ambiente local, verificar tokens do Auth Emulator. Fora dele, verificar os tokens Firebase apropriados. Cabeçalhos de debug não substituem autenticação. As sondas `/healthz` e `/readyz`, na raiz, são as exceções públicas planejadas para disponibilidade do serviço.

Revisões e snapshots devem usar UID opaco. Manter a correspondência com nome e e-mail separada, sem dados pessoais nos logs. Políticas de retenção e uso de dados reais exigem validação própria.

Alternativas descartadas:

- **Quatro perfis e restrição por loja:** adiados junto com aprovação e auditoria, para reduzir combinações de acesso e teste.
- **Conta compartilhada ou empresa enviada pelo navegador:** comprometem autoria e isolamento.
- **SSO empresarial ou multi-tenancy nativo:** avaliar somente com necessidade demonstrada, considerando complexidade e custo.

## Consequências

Um conjunto único de permissões simplifica o uso e os testes, mas o provisionamento continua administrativo. Alterar claims exige renovar e validar o token.

Testar negações por token ausente, expirado, papel incorreto e empresa incorreta, além de casos positivos entre lojas da mesma empresa. Também verificar acesso direto ao Firestore. O código de autorização encontrado não substitui essas evidências em execução.

Revisar esta decisão quando houver necessidade comprovada de aprovação segregada, permissão individual por unidade, gestão de contas na interface ou SSO.
