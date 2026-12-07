# Guia da API CarbonTrace (v0.4.0)

Este guia documenta a API REST efetivamente implementada e publicada no MVP do CarbonTrace (`AI-Lab-G5/CarbonTrace`, revisão [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9)). A especificação OpenAPI completa do serviço em execução encontra-se em [`docs/api/openapi.yaml`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/api/openapi.yaml) no repositório da aplicação.

- **Base URL de produção:** `https://carbontrace-api-tyn2.onrender.com`
- **Prefixo de negócio:** `/v1`
- **Sondas públicas:** `GET /healthz` (saúde do processo e SHA publicado) e `GET /readyz` (prontidão com Firestore)

---

## 1. Autenticação e isolamento multi-tenant

Todas as rotas sob `/v1` exigem o cabeçalho `Authorization: Bearer <firebase_id_token>`. A API valida o token via Firebase Admin SDK e extrai as claims `tenant_id` (empresa) e `papel=funcionario`.

- A empresa nunca é aceita por parâmetro de URL ou corpo: todas as leituras e escritas ficam restritas ao `tenant_id` do token em `/tenants/{tenant_id}/...`.
- As Firestore Security Rules aplicam `deny-all` puro; apenas a API acessa o banco via Admin SDK ([ADR-002](../adr/ADR-002-autenticacao.md)).

---

## 2. Mapa de endpoints por jornada

| Jornada / Domínio | Método e rota | Finalidade |
| --- | --- | --- |
| **Saúde** | `GET /healthz`, `GET /readyz` | Monitoramento de disponibilidade e prontidão da API. |
| **Onboarding e Empresas** | `POST /v1/empresas`, `GET /v1/empresas/{codigo}` | Cadastro de empresa com código único (`409` em duplicidade) e consulta. |
| **Onboarding e Acesso** | `POST /v1/onboarding/resgate`, `GET /v1/onboarding/acesso` | Resgate de convite para vínculo à empresa e verificação do perfil autenticado. |
| **J1 — Unidades** | `GET /v1/unidades`, `POST /v1/unidades` | Listagem paginada e cadastro de loja com código único, UF e `fontes_esperadas`. |
| **J1 — Unidades** | `GET /v1/unidades/{unidade_id}`, `PATCH /v1/unidades/{unidade_id}` | Consulta, edição cadastral, atualização de fontes esperadas e desativação lógica (`ativa=false`). |
| **J1/J3 — Catálogo** | `GET /v1/fontes`, `GET /v1/fontes/versoes`, `GET /v1/fontes/versoes/{versao}` | Consulta das fontes suportadas (`eletricidade`, `diesel`, `gasolina`, `glp`), tetos e versões de fatores (`v1`, `v2`). |
| **J2 — Coleta** | `GET /v1/consumos`, `POST /v1/consumos`, `GET /v1/consumos/{consumo_id}` | Registro de consumo mensal (cria revisão `1`, retorna `409` se duplicado) e consulta com autoria. |
| **J2/J3 — Revisões** | `GET /v1/consumos/{consumo_id}/revisoes` | Histórico completo de revisões (`criacao`, `correcao`, `cancelamento`) com autoria, datas e motivos. |
| **J2/J3 — Revisões** | `POST /v1/consumos/{consumo_id}/corrigir` | Correção retroativa exigindo `motivo` e `revisao_base` (controle otimista `409`), preservando o fator original. |
| **J2 — Cancelamento** | `POST /v1/consumos/{consumo_id}/cancelar` | Cancelamento lógico com `motivo` e `revisao_base`, excluindo de novos totais sem apagar histórico. |
| **J3 — Reprodução** | `POST /v1/consumos/{consumo_id}/recalculo` | Reprodução do cálculo com a versão original do fator, confirmando diferença `0.000`. |
| **J4 — Consolidação** | `POST /v1/snapshots`, `GET /v1/snapshots`, `GET /v1/snapshots/{snapshot_id}` | Geração (com SHA-256 anti-duplicação) e consulta de snapshots imutáveis por competência. |
| **J4 — Dashboard** | `GET /v1/snapshots/{snapshot_id}/unidades`, `/comparacao`, `GET /v1/agregados`, `GET /v1/consolidado` | Ranking paginado (`20/100`), filtros por Macrorregião IBGE/unidade, mediana e alertas de outlier (`abs(desvio) > 50%`). |
| **J5 — Exportação** | `GET /v1/snapshots/{snapshot_id}/exportar.csv`, `GET /v1/snapshots/{snapshot_id}/exportar.pdf` | Download síncrono em CSV e PDF a partir do mesmo snapshot preservado. |

---

## 3. Regras de contrato e precisão

- **Decimais como texto:** quantidades, fatores e emissões trafegam como `string` decimal (ex.: `"1500.5"`). Números `float` JSON são rejeitados com HTTP `422`.
- **Arredondamento e soma:** `Decimal` no domínio com `ROUND_HALF_EVEN` em **3 casas decimais** por lançamento; agregados somam as parcelas já arredondadas sem novo arredondamento ([ADR-007](../adr/ADR-007-arimetica-decimal.md)).
- **Competência e tetos:** competência `AAAA-MM` válida de `2025-01` até o mês corrente; tetos mensais aplicados **após conversão** para a unidade-base (`1.000.000 kWh`, `200.000 L` diesel, `100.000 L` gasolina, `50.000 kg` GLP). Zero (`"0"`) é aceito como coleta explícita.
- **Idempotência:** operações de escrita aceitam o cabeçalho `Idempotency-Key` (janela de 24 h) para evitar duplicidade em reenvios de rede.
- **Região:** a consolidação agrupa automaticamente as 27 UFs nas 5 **Macrorregiões IBGE** (`Norte`, `Nordeste`, `Centro-Oeste`, `Sudeste`, `Sul`), usando `--` quando ausente.

---

## 4. Exemplo rápido de fluxo (J2 → J4 → J5)

### Registrar consumo (`POST /v1/consumos`)

```http
POST /v1/consumos
Authorization: Bearer <id_token>
Idempotency-Key: loja-centro-2026-06-eletricidade
Content-Type: application/json
```

```json
{
  "unidade_id": "unidade-centro",
  "competencia": "2026-06",
  "fonte_id": "eletricidade",
  "quantidade": "1500",
  "unidade_medida": "kWh"
}
```

### Corrigir lançamento preservando histórico (`POST /v1/consumos/{consumo_id}/corrigir`)

```json
{
  "quantidade": "1000",
  "unidade_medida": "kWh",
  "motivo": "Conferência da fatura de energia",
  "revisao_base": 1
}
```

### Consolidar snapshot e exportar (`J4` / `J5`)

```http
POST /v1/snapshots
Authorization: Bearer <id_token>
Content-Type: application/json

{"competencia": "2026-06"}
```

```http
GET /v1/snapshots/{snapshot_id}/exportar.pdf
GET /v1/snapshots/{snapshot_id}/exportar.csv
```

---

## 5. Códigos de resposta HTTP

| Código | Significado |
| --- | --- |
| `200` / `201` | Operação concluída ou recurso criado com sucesso. |
| `401` | Token ausente, inválido ou expirado. |
| `403` | Identidade sem `tenant_id` ou `papel` permitido. |
| `404` | Recurso inexistente ou pertencente a outra empresa (isolamento multi-tenant). |
| `409` | Duplicidade de código/lançamento, `revisao_base` desatualizada ou conflito de `Idempotency-Key`. |
| `422` | Erro de validação (competência fora da faixa, `float` JSON, negativo, unidade incompatível ou acima do teto). |
| `503` | Dependência indisponível em `/readyz`. |

> O arquivo histórico [openapi.yaml](openapi.yaml) neste repositório de documentação é preservado como referência da especificação inicial; para validação e integração com o serviço publicado, utilize a OpenAPI sincronizada v0.4.0 no repositório [CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/api/openapi.yaml).
