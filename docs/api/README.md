# API CarbonTrace: contrato-alvo 0.2.0

A API planejada recebe consumos mensais das lojas, aplica fatores de emissão e preserva os dados necessários para explicar os resultados. Este guia conecta os conceitos do produto às operações da [OpenAPI](openapi.yaml).

**Este é o contrato planejado do MVP.** A aplicação inspecionada utiliza operações e formatos diferentes. O [quadro de divergências](../backlog/rastreabilidade.md#regras-homologadas-ca-01-e-divergencias-remanescentes) mostra essas diferenças. Exemplos deste guia descrevem o contrato pretendido e não garantem compatibilidade com a API em execução.

## Identidade e jornadas

Uma **unidade** (`facility`) é uma loja, filial ou franquia. Cada unidade possui **fontes** (`sources`) vinculadas ao catálogo. Um **lançamento** (`record`) informa o consumo de uma fonte em um mês. Suas **revisões** preservam alterações. Um **cálculo** (`calculation`) guarda um snapshot, isto é, um conjunto preservado de consumos, fatores e resultados. Dashboard e relatórios consultam esse cálculo salvo.

O prefixo de negócio é `/v1`. As sondas `/healthz` e `/readyz` ficam na raiz e são públicas. As demais operações exigem `Authorization: Bearer <id_token>`. A API verifica o token Firebase e obtém `tenant_id`, a empresa, e `papel=funcionario`, a permissão. O navegador não escolhe outra empresa em parâmetros. `GET /v1/me` devolve `tenantId` e `role` da identidade autenticada.

| Percurso | Operações previstas, relativas a `/v1` |
| --- | --- |
| Conhecer a identidade | `GET /me`. |
| J1: organizar lojas e fontes | Listar e criar em `/facilities`. Consultar, editar e desativar em `/facilities/{facilityId}`. Listar e vincular fontes em `/facilities/{facilityId}/sources`, desativando por ID. Consultar tipos em `/catalogs/source-types`. |
| J2: registrar e corrigir consumos | Listar e criar em `/facilities/{facilityId}/records`. Consultar lançamento e `/revisions`. Corrigir em `/correct` e cancelar em `/cancel`. |
| J3: calcular e conferir | Consultar `/factor-versions`. Criar e consultar `/calculations`. Reproduzir um cálculo em `/calculations/{calculationId}/recalculate`. |
| J4: acompanhar a rede | Consultar `/dashboard/summary` e `/dashboard/outliers`, informando `calculationId`. |
| J5: exportar resultados | Enviar `calculationId` e formato a `POST /reports` e receber o arquivo diretamente. |

O catálogo contém `electricity`, `diesel`, `gasoline` e `lpg`. Eletricidade aceita kWh e MWh e pertence ao Escopo 2. Diesel e gasolina de frota própria aceitam L, e GLP estacionário aceita kg, no Escopo 1. Desativar um vínculo de fonte impede novas coletas, preservando as entradas anteriores.

Há um perfil de funcionário com acesso a todas as unidades da própria empresa. Preparação de contas e publicação de fatores são procedimentos da equipe fora da API. Aprovação, fechamento, auditor temporário e processamento assíncrono de relatórios ficam fora deste contrato.

## Escrita, revisões e cálculo

Um lançamento lógico é identificado por empresa, loja, fonte e competência, o mês no formato `AAAA-MM`. Tentar criar outro para a mesma combinação retorna HTTP 409. Corrigir é uma operação própria e deve preservar a revisão anterior.

As escritas usam o cabeçalho `Idempotency-Key`. Por 24 horas, reenviar a mesma chave com os mesmos dados retorna o recurso anterior, sem nova revisão. A mesma chave com dados diferentes retorna HTTP 409. O escopo da chave inclui empresa, usuário, operação e recurso.

Correção e cancelamento exigem `baseRevision` e `justification`, o motivo. Uma base desatualizada retorna HTTP 409. A consulta da idempotência precede essa validação para reconhecer o reenvio de uma operação já concluída. Corrigir só muda quantidade e medida compatível, mantendo loja, fonte e mês.

Cancelar cria uma revisão `cancelled`, em vez de excluir o registro. O consumo deixa de participar de novos totais, mas as revisões e os cálculos anteriores continuam disponíveis. A identificação permanece reservada e não há reativação no MVP. A interface deve explicar a limitação antes de confirmar.

`POST /calculations` usa os consumos vigentes para criar um snapshot com revisões, fontes esperadas, conversões, fatores, metodologia, resultados, autoria e datas. Ausência de fator compatível com a competência retorna HTTP 422, sem gerar resultado válido.

Reproduzir `/calculations/{calculationId}/recalculate` utiliza os dados daquele snapshot, mesmo depois de um novo fator, correção ou cancelamento. A resposta apresenta o cálculo recomposto e a diferença em relação ao original, que deve ser zero. Atualizar os resultados dos consumos vigentes exige criar outro cálculo.

Quantidades, fatores e emissões trafegam como texto decimal e são calculados com `Decimal`. Não usar `Number` ou `parseFloat` no frontend para calcular esses valores. Conforme a regra homologada no CA-01 do CP4 ([MoSCoW](../backlog/MoSCoW.md#regras-homologadas-do-produto-ca-01-cp4) e [ADR-007](../adr/ADR-007-arimetica-decimal.md)), cada emissão é arredondada para três casas com `ROUND_HALF_EVEN` no cálculo e os totais somam os valores já arredondados sem divergência visual.

## Exemplo sintético

Considere a rede fictícia **Rede Aurora**, com a Loja Centro cadastrada e um vínculo de eletricidade identificado como `src-electricity`. Depois de obter um token da empresa e preparar os fatores de teste, enviar ao contrato planejado:

```http
POST /v1/facilities/{facilityId}/records
Authorization: Bearer <id_token>
Idempotency-Key: aurora-centro-outubro-eletricidade
Content-Type: application/json
```

```json
{
  "sourceId": "src-electricity",
  "period": "2026-10",
  "quantity": "100",
  "unit": "kWh"
}
```

`sourceId` identifica a fonte vinculada à loja. Ele não é um nome arbitrário nem o tipo do catálogo. Com fator **sintético** A de 0,5 kgCO2e/kWh, o cálculo do consumo produz 50 kgCO2e. Para salvar o cálculo da rede, usar `POST /v1/calculations` com `{"period":"2026-10"}` e guardar seu ID.

Se a coleta correta era 120 kWh, enviar ao endpoint de correção do lançamento, com outra chave de idempotência:

```json
{
  "baseRevision": 1,
  "quantity": "120",
  "unit": "kWh",
  "justification": "Conferência da conta de eletricidade"
}
```

Um novo cálculo com o mesmo fator A produz 60 kgCO2e. O snapshot anterior deve continuar em 50. Disponibilizar fator sintético B de 0,6 não muda o cálculo salvo com A. Os fatores deste exemplo servem somente para testar o comportamento.

Cancelar utiliza `baseRevision` e `justification`. A confirmação da interface e a criação da revisão cancelada não apagam snapshots anteriores.

## Leitura, mediana e relatórios

Listas utilizam cursor, padrão de 20 e máximo de 100 itens, com `nextCursor` para continuar a consulta. A empresa do token restringe todas as leituras. Os filtros de mês e unidade não podem ampliar esse acesso.

Total e mediana consideram o snapshot inteiro autorizado. Uma página da tabela não define o total da rede. Consumos ausentes aparecem como pendências, enquanto zero explícito conta como informação coletada.

A comparação inclui somente lojas ativas, com ao menos uma fonte esperada e coleta completa no snapshot. Com três ou mais lojas elegíveis e mediana positiva, calcular `desvio = (valor − mediana) / mediana × 100`. Há alerta quando `abs(desvio) > 50`, antes de arredondar a apresentação. Igualdade a 50% não alerta. Retornar `insufficient_sample` ou `zero_median` quando não for possível classificar. O ranking compara emissões absolutas, sem normalização por área.

Para exportar, enviar a `POST /v1/reports`:

```json
{"calculationId":"calc-A","format":"pdf"}
```

Repetir com `"format":"csv"` deve produzir arquivo dos mesmos dados. A resposta é binária síncrona, com tipo e nome de arquivo coerentes. Não há job ou URL de download obrigatórios. Incluir revisões, fatores, metodologia, autores, datas, pendências e identificação de fatores preliminares. O relatório não exige período fechado e não constitui certificação.

## Erros e verificação

| HTTP | Significado no contrato |
| --- | --- |
| 401 | Token ausente, inválido ou expirado. |
| 403 | Identidade sem empresa ou papel permitido. |
| 404 | Recurso inexistente ou pertencente a outra empresa, sem revelar sua existência. |
| 409 | Duplicidade de lançamento, revisão-base desatualizada ou conflito de chave de idempotência. |
| 422 | Dados inválidos, precisão não suportada, medida incompatível ou fator inadequado ou ausente. |
| 503 | Dependência necessária indisponível na consulta de prontidão. |

Testar zero, ausência, negativo, teto concreto, unidades, mês, reenvio e acesso indevido. A definição de tetos e limites aplicáveis precisa de confirmação de TL e Backend com PO. As Rules devem bloquear acesso direto ao Firestore, conforme o [ADR-002](../adr/ADR-002-autenticacao.md). A API precisa autorizar suas próprias operações, pois o Admin SDK ignora essas regras.

Validar o documento com `npx @redocly/cli lint docs/api/openapi.yaml` na raiz deste repositório. Conferir referências, exemplos e compatibilidade dos schemas. Para demonstrar a API, executar testes contra o contrato efetivamente implementado e identificado. Validar o YAML não demonstra que o backend oferece essas operações.

O planejamento histórico do CP2 exigia o núcleo de cadastro, coleta e cálculo. A janela de 24 horas, revisões completas e snapshots da rede permaneciam para evolução posterior. Esse registro está no [MoSCoW](../backlog/MoSCoW.md#recorte-de-aceite-do-cp2-01112026), sem alterar o contrato completo aqui descrito.
