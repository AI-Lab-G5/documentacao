# Catálogo de defensibilidade e medição de esforço (CA-05)

**Data de referência:** 07/12/2026 (America/Sao_Paulo)  
**Issue de referência:** [AI-Lab-G5/CarbonTrace#46](https://github.com/AI-Lab-G5/CarbonTrace/issues/46) — **CA-05 (CP4)**  
**Base de código vinculada:** [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9) (`main` de `AI-Lab-G5/CarbonTrace`) e relatório de QA [`56d2efa`](https://github.com/AI-Lab-G5/CarbonTrace/blob/dev/docs/testes/relatorio-56d2efa.md) (`593` testes backend aprovados).

Este documento concretiza o **catálogo inicial de casos de coleta, correção e cálculo** (`VAL-01` e `VAL-02`) e a **planilha de registro de esforço (horas-equipe)** previstos na [validação do problema e hipótese de defensibilidade](validacao-problema-e-defensibilidade.md#4-hipotese-de-defensibilidade), deixando a métrica pronta para medição e apresentação no Demo Day.

!!! note "Status da validação de mercado"
    Nenhuma entrevista com usuários foi concluída até esta data (**0 entrevistas registradas**). Conforme a regra metodológica da seção 4.1 de [Validação do problema](validacao-problema-e-defensibilidade.md#41-o-que-construir), `VAL-01` e `VAL-02` têm **origem documental** e estão explicitamente classificados como **hipótese não validada com usuários**.

---

## 1. Resumo do catálogo inicial

| ID | Origem | Classificação | História Must | Teste automatizado vinculado (`6dd3933`) | Situação técnica | Revisão independente |
| --- | --- | --- | --- | --- | --- | --- |
| **VAL-01** | Documental (`exemplos-conferidos.md` + CA-01) | Hipótese documental | [CT-M03](../backlog/MoSCoW.md#ct-m03-coleta-validada-j2) · [CT-M05](../backlog/MoSCoW.md#ct-m05-calculo-e-reproducao-j3) | `backend/tests/test_dominio_calculo.py::test_teto_e_conferido_depois_da_conversao` | **Aprovado** (`593 passed`) | Implementado por `@felipecduque7`; conferido pelo PO (`@Thomas4ugust0`) com revisão técnica independente por `@pontesluis` / `@Bipelipe` |
| **VAL-02** | Documental (`GHG Protocol` F01 + `ADR-005`) | Hipótese documental | [CT-M07](../backlog/MoSCoW.md#ct-m07-correcao-retroativa-j2j3) · [CT-M04](../backlog/MoSCoW.md#ct-m04-fatores-imutaveis-j3) | `backend/tests/test_api_revisoes.py::test_correcao_mantem_a_versao_do_fator` | **Aprovado** (`593 passed`) | Implementado por `@felipecduque7`; conferido pelo PO (`@Thomas4ugust0`) com revisão técnica independente por `@pontesluis` / `@Bipelipe` |

---

## 2. Fichas detalhadas dos casos

### VAL-01 — Verificação de teto mensal após conversão de unidade (`MWh → kWh`)

| Campo | Registro |
| --- | --- |
| **ID** | `VAL-01` |
| **Origem** | Documental — [`docs/dados/exemplos-conferidos.md`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/dados/exemplos-conferidos.md) (seção *Tetos por fonte*) e [MoSCoW — Regras homologadas (CA-01)](../backlog/MoSCoW.md#regras-homologadas-do-produto-ca-01-cp4). **Hipótese não validada com usuários** (0 entrevistas registradas). |
| **Problema** | Na etapa de coleta mensal (J2), uma unidade informa consumo de eletricidade em `MWh` com valor numérico aparentemente baixo (`1001`), mas que após a conversão para a unidade base (`1.001.000 kWh`) ultrapassa o teto mensal homologado de `1.000.000 kWh`. Se o teto for conferido antes da conversão, um erro de digitação entra com magnitude 1.000× acima do permitido. |
| **Entrada sintética** | Fonte: `eletricidade` · Competência: `2025-06` · Catálogo: `v1` (`0,0385 kgCO2e/kWh`, unidade base `kWh`, teto mensal `1.000.000 kWh` pós-conversão) · Quantidade: `"1001"` · Unidade de medida: `"MWh"`. Fronteiras complementares verificadas: `"1000000"` `kWh` (limite inclusivo aceito → `38.500,000 kgCO2e`) e `"1000001"` `kWh` (rejeitado). |
| **Resultado esperado** | Rejeição com `QuantidadeAcimaDoTeto` (na API: HTTP `422`, mensagem `"acima do teto mensal da fonte"`). Nenhum lançamento é gravado, nenhuma revisão é criada e lançamentos anteriores da unidade permanecem inalterados. |
| **Teste automatizado** | [`backend/tests/test_dominio_calculo.py`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_calculo.py) — `test_teto_e_conferido_depois_da_conversao` (complementado por `test_exatamente_no_teto_passa` e `test_logo_acima_do_teto_e_recusado`). Histórias Must: [CT-M03](../backlog/MoSCoW.md#ct-m03-coleta-validada-j2) e [CT-M05](../backlog/MoSCoW.md#ct-m05-calculo-e-reproducao-j3). Implementado no commit [`d4fb274`](https://github.com/AI-Lab-G5/CarbonTrace/commit/d4fb274) e aprovado na suíte de `593` testes em [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9) / relatório `56d2efa`. |
| **Revisão independente** | **Autor da implementação/teste:** Felipe Couto (`@felipecduque7`, Backend). **Conferência independente do resultado esperado e regras homologadas:** Thomas Augusto (`@Thomas4ugust0`, PO, `07/12/2026`, sem participação na implementação do código) e validação da suíte completa por QA/Tech Lead (`@Bipelipe` / `@pontesluis`). |

### VAL-02 — Correção retroativa preservando a versão original do fator após nova publicação

| Campo | Registro |
| --- | --- |
| **ID** | `VAL-02` |
| **Origem** | Documental — [GHG Protocol, Corporate Standard](https://ghgprotocol.org/corporate-standard) (evidência F01 em [Validação do problema](validacao-problema-e-defensibilidade.md#3-evidencias-publicas-e-hipoteses-a-investigar)) e [ADR-005 — Fatores imutáveis](../adr/ADR-005-fatores-imutaveis.md). **Hipótese não validada com usuários** (0 entrevistas registradas). |
| **Problema** | Na etapa de correção retroativa (J2/J3), um funcionário corrige a quantidade de um lançamento de competência passada (`2025-06`, criado sob fator `v1`) depois que uma nova versão de fator (`v1b`) passa a cobrir o mesmo mês com valor diferente. Se a correção consultar o fator vigente em vez da versão gravada no lançamento original, consertar um erro de digitação troca silenciosamente a metodologia aplicada. *(Nota técnica: durante o desenvolvimento, a necessidade de publicar `v1b` para o mesmo mês foi evidenciada por teste de mutação, pois sem `v1b` o fator vigente coincidia com `v1`.)* |
| **Entrada sintética** | Unidade: `asa-norte` (`DF`) · Competência: `2025-06` · Fonte: `eletricidade`. Passo 1: `POST /v1/consumos` com `"1500"` `kWh` sob fator `v1` (`0,0385 kgCO2e/kWh`) → revisão `1`, `57.750 kgCO2e`. Passo 2: publicação da versão `v1b` (`vigencia_inicio="2025-06"`, eletricidade `0,0500 kgCO2e/kWh`). Passo 3 (controle): novo lançamento em `2025-06` (`diesel`, `"1000"` `L`) adota `v1b`. Passo 4: `POST /v1/consumos/{id}/corrigir` com `quantidade="1000"`, `unidade_medida="kWh"`, `motivo="leitura errada"`, `revisao_base=1`. |
| **Resultado esperado** | HTTP `200`; revisão `2` gravada preservando `fator_versao="v1"` e emissão exata de `38.500 kgCO2e` (`1000 × 0,0385`, e **não** `50.000` da `v1b`). A revisão `1` (`57.750 kgCO2e`, `tipo="criacao"`) permanece intacta e consultável em `GET /v1/consumos/{id}/revisoes`; novos lançamentos em `2025-06` continuam utilizando `v1b`. |
| **Teste automatizado** | [`backend/tests/test_api_revisoes.py`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_revisoes.py) — `test_correcao_mantem_a_versao_do_fator` (complementado por `test_correcao_preserva_a_revisao_anterior` e `test_revisao_base_desatualizada_da_409`). Histórias Must: [CT-M07](../backlog/MoSCoW.md#ct-m07-correcao-retroativa-j2j3) e [CT-M04](../backlog/MoSCoW.md#ct-m04-fatores-imutaveis-j3). Implementado no commit [`b044353`](https://github.com/AI-Lab-G5/CarbonTrace/commit/b044353) (`30/11/2026`) e aprovado na suíte de `593` testes em [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9) / relatório `56d2efa`. |
| **Revisão independente** | **Autor da implementação/teste:** Felipe Couto (`@felipecduque7`, Backend). **Conferência independente do resultado esperado e regras homologadas:** Thomas Augusto (`@Thomas4ugust0`, PO, `07/12/2026`, sem participação na implementação do código) e validação da suíte completa por QA/Tech Lead (`@Bipelipe` / `@pontesluis`). |

---

## 3. Registro de esforço (horas-equipe) e prontidão para medição

Conforme a [seção 4.2 de Validação do problema](validacao-problema-e-defensibilidade.md#42-metrica-da-hipotese):

- **Métrica:** soma das horas úteis de todas as pessoas envolvidas entre a entrega do caso completo revisado e a aprovação do teste automatizado (com eventual correção na aplicação e execução da suíte existente sem novas falhas).
- **Regra de soma:** duas pessoas trabalhando quatro horas em paralelo equivalem a **8 horas-equipe** de esforço.
- **Meta exploratória para o Demo Day:** até **8 horas-equipe** de esforço e até **2 dias úteis** de prazo corrido por caso inédito.
- **Regra anti-viés:** casos já conhecidos pelos implementadores ou que apenas troquem valores numéricos de testes existentes **não** contam como medição válida do exercício exploratório.

### 3.1 Estado do catálogo inicial (`VAL-01` e `VAL-02`)

Os casos `VAL-01` (`d4fb274`, CP2) e `VAL-02` (`b044353`, CP4) foram incorporados durante o ciclo regular de desenvolvimento das entregas Must, **sem cronometragem dedicada prévia da métrica de defensibilidade**. Por rigor metodológico, o esforço retroativo não é estimado nem fabricado; eles formam o **baseline catalogado e automatizado** pronto para auditoria no Demo Day:

| Caso | Versão / Commit | Entrega do caso revisado | Esforço medido (h-equipe) | Prazo útil | Suíte completa | Status na métrica |
| --- | --- | --- | --- | --- | --- | --- |
| `VAL-01` | `d4fb274` → `6dd3933` | Incorporado no fluxo regular do CP2 (`27/10/2026`) | Não cronometrado na origem | Não cronometrado na origem | `593 passed` (`56d2efa`) | **Baseline catalogado** (pronto para demonstração técnica) |
| `VAL-02` | `b044353` → `6dd3933` | Incorporado no fluxo regular do CP4 (`30/11/2026`) | Não cronometrado na origem | Não cronometrado na origem | `593 passed` (`56d2efa`) | **Baseline catalogado** (pronto para demonstração técnica) |

### 3.2 Planilha de medição cronometrada (novos casos inéditos `VAL-03+`)

Para executar a medição exploratória em novos casos (preparados por DevOps/QA, revisados pelo Tech Lead e entregues a Backend/Frontend), preencher uma linha por etapa e somar na coluna **Esforço total**:

| Caso | Etapa / Papel | Responsável | Início (data/hora) | Fim (data/hora) | Horas-pessoa | Esforço total (h-equipe) | Prazo útil decorrido | Meta (≤ 8 h / ≤ 2 d) | Versão / Evidência |
| --- | --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| `VAL-03` | Preparação do caso (DevOps/QA) | `@Bipelipe` | *(a preencher)* | *(a preencher)* | — | — | — | Pendente | *(commit / PR)* |
| `VAL-03` | Revisão do resultado esperado (Tech Lead) | `@pontesluis` | *(a preencher)* | *(a preencher)* | — | — | — | Pendente | *(link revisão)* |
| `VAL-03` | Implementação e teste (Backend/Frontend) | `@felipecduque7` / `@heitormontt` | *(a preencher)* | *(a preencher)* | — | — | — | Pendente | *(commit / CI)* |
| `VAL-03` | Consolidação da métrica (PO + QA) | `@Thomas4ugust0` / `@Bipelipe` | *(a preencher)* | *(a preencher)* | — | *(soma)* | *(dias úteis)* | *(Aprovado/Reprovado)* | *(run CI)* |

---

## 4. Como reproduzir os testes do catálogo

A partir do repositório [`AI-Lab-G5/CarbonTrace`](https://github.com/AI-Lab-G5/CarbonTrace) na revisão `6dd3933` (`main`) ou superior:

```bash
# VAL-01 — Domínio puro (dispensa emulador)
cd backend
python -m pytest tests/test_dominio_calculo.py -k "teto_e_conferido_depois_da_conversao or exatamente_no_teto_passa or logo_acima_do_teto_e_recusado" -v

# VAL-02 — Revisões de consumo com preservação de fator original
python -m pytest tests/test_api_revisoes.py -k "correcao_mantem_a_versao_do_fator or correcao_preserva_a_revisao_anterior or revisao_base_desatualizada_da_409" -v
```

---

## 5. Limites de interpretação para o Demo Day

Seguindo o protocolo da [seção 4.3 de Validação do problema](validacao-problema-e-defensibilidade.md#como-interpretar-o-resultado):

- **O que está comprovado:** o catálogo inicial (`VAL-01`, `VAL-02`) está estruturado com todos os campos obrigatórios, vinculado a testes automatizados reais que passam na suíte (`593 passed`), e a planilha de medição de horas-equipe está pronta para registrar casos inéditos.
- **O que não está comprovado:** como ambos os casos têm origem documental (0 entrevistas) e não há cronometragem comparativa com outra ferramenta, este artefato **não comprova** validação de mercado nem vantagem competitiva sobre concorrentes.
