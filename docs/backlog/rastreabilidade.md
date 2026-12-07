# Matriz de rastreabilidade do MVP

Esta matriz conecta cada requisito **Must** do [Backlog MoSCoW](MoSCoW.md) ao código implementado, à interface entregue e às verificações automatizadas no repositório [CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace).

- **Versão publicada em produção (`main`):** [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9)
- **Relatório formal de QA (`dev`):** [`56d2efa`](https://github.com/AI-Lab-G5/CarbonTrace/blob/dev/docs/testes/relatorio-56d2efa.md) (`593` testes backend, `95,16%` cobertura global, `99,12%` no domínio, `74` Vitest + `2` decimais, `9` Rules `deny-all`, E2E real J1–J5 e carga `k6`)
- **Aplicação publicada:** <https://carbontrace-c6fd6.web.app> · **API:** <https://carbontrace-api-tyn2.onrender.com>

---

## 1. Resumo executivo do escopo Must

| Indicador | Resultado entregue |
| --- | --- |
| **Escopo Must do MVP** | **11 / 11 histórias implementadas** (`CT-M01`–`CT-M05`, `CT-M07`–`CT-M12`; `CT-M06` fora do MVP) |
| **Jornadas integradas** | **J1, J2, J3, J4 e J5** ponta a ponta (backend, frontend e exportações PDF/CSV) |
| **Cobertura de testes (backend)** | **95,16% global** (meta ≥ 60%) · **99,12% domínio** (meta ≥ 80%) · **593 testes aprovados** |
| **Frontend e acessibilidade** | **74 Vitest + 2 decimais** aprovados · **Acessibilidade 100/100** (Lighthouse em 5 rotas) |
| **Segurança e isolamento** | `deny-all` no Firestore (`9/9` testes), 100% das rotas inventariadas/autenticadas, `0` CVEs altas/críticas |
| **Desempenho local (`k6`)** | p95 leitura **290,20 ms** (meta ≤ 800 ms) · p95 escrita **132,47 ms** (meta ≤ 1.500 ms) · 0% falha HTTP |
| **Custo de operação (FinOps)** | **US$ 0,00** (Firebase Spark + Render Free + UptimeRobot) |

---

## 2. Matriz requisito → código → interface → verificação

| Requisito | Jornada | Backend (API e domínio) | Interface (Frontend) | Testes e evidências |
| --- | --- | --- | --- | --- |
| [**CT-M01**](MoSCoW.md#ct-m01-unidades-e-fontes-j1)<br>Unidades e fontes | **J1** | [`routers/empresas.py`][r-empresas], [`routers/unidades.py`][r-unidades], [`dominio/unidades.py`][d-unidades], [`routers/fontes.py`][r-fontes]<br>Código único (`409`), cadastro, edição (`PATCH`), fontes esperadas e desativação lógica. | [`UnidadesPage.tsx`][ui-unidades], [`UfSelect.tsx`][ui-uf], [`Onboarding.tsx`][ui-onboarding] | [`test_api_unidades_j1.py`][t-unidades], [`test_api_empresas.py`][t-empresas], E2E real J1–J5 |
| [**CT-M02**](MoSCoW.md#ct-m02-login-e-isolamento)<br>Login e isolamento | **Transversal** | [`auth.py`][auth], [`db.py`][db], [`routers/onboarding.py`][r-onboarding], [`firestore.rules`][rules]<br>Token Firebase obrigatório, `tenant_id` + `papel=funcionario`, coleções em `/tenants/{id}/` e Rules `deny-all`. | [`AuthPage.tsx`][ui-auth], [`Login.tsx`][ui-login], [`auth.ts`][ui-auth-lib] | [`test_autorizacao.py`][t-auth], [`test_isolamento_tenant.py`][t-tenant], [`qa/test_deny_all.py`][t-deny] (`9/9`), validação `401`/`403`/`404` em produção |
| [**CT-M03**](MoSCoW.md#ct-m03-coleta-validada-j2)<br>Coleta validada | **J2** | [`routers/consumos.py`][r-consumos], [`dominio/coleta.py`][d-coleta], [`dominio/competencia.py`][d-comp], [`services/idempotencia.py`][s-idemp]<br>Decimal textual (recusa `float`), `0` explícito, recusa negativo/incompatível/teto pós-conversão, faixa `2025-01..atual`, `409` em duplicado e `Idempotency-Key` (24 h). | [`ConsumosPage.tsx`][ui-consumos], [`validation.ts`][ui-val], [`decimal.ts`][ui-dec] | [`test_api_consumos.py`][t-consumos], [`test_api_validacao.py`][t-val], [`test_dominio_coleta.py`][t-dcoleta], [`test_dominio_competencia.py`][t-dcomp], [`test_api_idempotencia.py`][t-idemp] |
| [**CT-M04**](MoSCoW.md#ct-m04-fatores-imutaveis-j3)<br>Fatores imutáveis | **J3** | [`services/fatores.py`][s-fatores], [`fatores-v1.json`][f-v1], [`fatores-v2.json`][f-v2]<br>Catálogo versionado (`v1` 2025+, `v2` 2026+ `preliminar`), gravado no lançamento na criação e preservado em revisões e snapshots. | [`ConsumosPage.tsx`][ui-consumos], [`ResultadoConsumo.tsx`][ui-res] | [`test_dominio_calculo.py`][t-dcalc], [`test_api_revisoes.py`][t-rev], [`exemplos-conferidos.md`][exemplos] |
| [**CT-M05**](MoSCoW.md#ct-m05-calculo-e-reproducao-j3)<br>Cálculo e reprodução | **J3** | [`dominio/calculo.py`][d-calc], [`dominio/numeros.py`][d-num], `POST /v1/consumos/{id}/recalculo`<br>Conversão `MWh → kWh`, `Decimal` + `ROUND_HALF_EVEN` (3 casas) e reprodução exata (diferença `0.000`) com o fator original. | [`ResultadoConsumo.tsx`][ui-res], [`calculo.ts`][ui-calc] | [`test_dominio_calculo.py`][t-dcalc], [`test_dominio_numeros.py`][t-dnum], `frontend/tests/` (2 testes decimais + Vitest) |
| [**CT-M07**](MoSCoW.md#ct-m07-correcao-retroativa-j2j3)<br>Correção retroativa | **J2 / J3** | [`dominio/revisoes.py`][d-rev], `POST /v1/consumos/{id}/corrigir`, `GET /v1/consumos/{id}/revisoes`<br>Nova revisão com `motivo` obrigatório e `revisao_base` (controle otimista `409`), preservando fator original, revisões anteriores e snapshots já emitidos. | [`ConsumosPage.tsx`][ui-consumos], [`ActionDialog.tsx`][ui-dialog] | [`test_api_revisoes.py`][t-rev], [`test_dominio_revisoes.py`][t-drev], [`test_concorrencia.py`][t-conc], caso [`VAL-02`](../validacao/catalogo-defensibilidade.md#val-02-correcao-retroativa-preservando-a-versao-original-do-fator-apos-nova-publicacao) |
| [**CT-M08**](MoSCoW.md#ct-m08-consolidacao-j4)<br>Consolidação e snapshots | **J4** | [`routers/snapshots.py`][r-snap], [`services/snapshots.py`][s-snap], [`dominio/agregacao.py`][d-agreg], [`dominio/regioes.py`][d-reg]<br>Snapshots imutáveis com SHA-256 anti-duplicação, soma decimal exata, agrupamento por **Macrorregião IBGE via UF** (fallback `--`), filtros e paginação `20/100`. | [`DashboardPage.tsx`][ui-dash], [`DashboardPanel.tsx`][ui-dashpanel] | [`test_api_snapshots.py`][t-snap], [`test_dominio_agregacao.py`][t-dagreg], [`test_dominio_regioes.py`][t-dreg], [`test_api_paginacao.py`][t-pag], [`validar_j4_emulador.py`][s-j4] |
| [**CT-M09**](MoSCoW.md#ct-m09-origem-do-resultado-j3j5)<br>Origem do resultado | **J3 / J5** | [`services/autoria.py`][s-aut], [`routers/consolidado.py`][r-cons], [`services/persistencia.py`][s-pers]<br>Rastreabilidade completa de `criado_por_uid`, `atualizado_por_uid`, datas, revisões, fator/versão e itens do snapshot. | [`ResultadoConsumo.tsx`][ui-res], [`DashboardPanel.tsx`][ui-dashpanel] | [`test_api_autoria.py`][t-aut], [`test_api_snapshot_itens.py`][t-snapitens], [`test_api_consolidado.py`][t-cons] |
| [**CT-M10**](MoSCoW.md#ct-m10-pdfcsv-j5)<br>Exportação PDF e CSV | **J5** | [`services/exportacao.py`][s-exp], [`services/relatorio_pdf.py`][s-pdf], `GET /v1/snapshots/{id}/exportar.csv` e `.pdf`<br>Exportação síncrona a partir do mesmo snapshot preservado, mantendo período, totais, regiões, ranking, mediana, pendências e aviso de fator preliminar idênticos ao dashboard. | [`SnapshotExports.tsx`][ui-exp] | [`test_api_exportacao_csv.py`][t-csv], [`test_api_exportacao_pdf.py`][t-pdf], [`test_regressao_cp4.py`][t-regcp4] |
| [**CT-M11**](MoSCoW.md#ct-m11-cancelamento-logico-novo-j2)<br>Cancelamento lógico | **J2** | [`dominio/revisoes.py`][d-rev], `POST /v1/consumos/{id}/cancelar`<br>Cria revisão de cancelamento com motivo e `revisao_base`, exclui de novos totais, preserva histórico/snapshots anteriores e mantém a chave reservada. | [`ConsumosPage.tsx`][ui-consumos], [`ActionDialog.tsx`][ui-dialog] | [`test_api_revisoes.py`][t-rev], [`test_dominio_revisoes.py`][t-drev], E2E real J1–J5 |
| [**CT-M12**](MoSCoW.md#ct-m12-ranking-e-mediana-novo-j4)<br>Ranking e mediana | **J4** | [`dominio/agregacao.py`][d-agreg], `GET /v1/snapshots/{id}/unidades` e `/comparacao`<br>Elegibilidade por loja ativa com coleta completa, desempate por código, alerta estrito `abs(desvio) > 50%` (pré-arredondamento visual) e tratamento de `< 3` elegíveis ou mediana zero. | [`DashboardPanel.tsx`][ui-dashpanel] | [`test_dominio_agregacao.py`][t-dagreg], [`test_dominio_agregacao_cadastro.py`][t-dagregcad], [`test_regressao_cp4.py`][t-regcp4], [`validar_j4_emulador.py`][s-j4] |

---

## 3. Regras homologadas de produto (CA-01)

Todas as regras homologadas no fechamento do MVP estão refletidas tanto no código quanto na documentação:

| Regra | Especificação implementada | Módulo de referência |
| --- | --- | --- |
| **Tetos mensais (pós-conversão)** | Eletricidade `1.000.000 kWh`, Diesel `200.000 L`, Gasolina `100.000 L`, GLP `50.000 kg`. | [`dominio/calculo.py`][d-calc] · caso [`VAL-01`](../validacao/catalogo-defensibilidade.md#val-01-verificacao-de-teto-mensal-apos-conversao-de-unidade-mwh-kwh) |
| **Faixa de competência** | Formato `AAAA-MM`, válida de `2025-01` até o mês corrente; fora da faixa retorna HTTP `422`. | [`dominio/competencia.py`][d-comp] |
| **Precisão e arredondamento** | `Decimal` no domínio e texto decimal no JSON/Firestore; 3 casas com `ROUND_HALF_EVEN` por lançamento e soma exata sem rearredondamento nos agregados; alerta `abs(desvio) > 50%` pré-arredondamento visual. | [`dominio/numeros.py`][d-num], [`dominio/agregacao.py`][d-agreg], [ADR-007](../adr/ADR-007-arimetica-decimal.md) |
| **Agrupamento regional** | Mapeamento automático das 27 UFs para as 5 **Macrorregiões IBGE** (`Norte`, `Nordeste`, `Centro-Oeste`, `Sudeste`, `Sul`), com fallback explícito `--`. | [`dominio/regioes.py`][d-reg] |

---

## 4. Qualidade, operação, segurança e FinOps

| Camada | Ferramenta / Artefato | Resultado observado |
| --- | --- | --- |
| **CI/CD e gates** | [`.github/workflows/ci.yml`][ci] (Ruff, Pytest + cobertura mínima, OpenAPI lint, ESLint, Vitest, build, `deny-all`, `pip-audit`, `npm audit`, `gitleaks`, deploys + smokes por SHA) | Pipeline bloqueante validado (incluindo prova controlada de bloqueio em PR fechado sem merge) |
| **Observabilidade e saúde** | [`routers/health.py`][r-health], [`observabilidade.py`][obs], UptimeRobot em `/healthz` e `/readyz`, logs JSON correlacionados por `requestId` e timeout de *cold start* ajustado para `90 s` | Monitoramento externo ativo com alerta verificado e *cold start* medido em produção (`18 s`) |
| **Confiabilidade e carga** | Teste de carga local `k6` (`20 VUs`, `60 s`, `8.843` reqs) e [Runbook de rollback][runbook] com ensaio cronometrado | `0%` falhas HTTP; p95 leitura `290,20 ms`, escrita `132,47 ms`; rollback ensaiado e registrado |
| **Auditoria de custos** | [`docs/finops/README.md`][finops] e [ADR-009](../adr/ADR-009-plano-custo-zero.md) | **US$ 0,00** acumulado (Firebase Spark + Render Free + UptimeRobot) |

---

## 5. Documentos relacionados

- [Consolidação e aceite do CP4](aceite-cp4-po.md) — síntese de entrega das jornadas J1–J5 e dos critérios CA-01 a CA-05.
- [Catálogo de defensibilidade (CA-05)](../validacao/catalogo-defensibilidade.md) — casos `VAL-01` e `VAL-02`, testes automatizados vinculados e registro de esforço (horas-equipe).
- [Guia da API v0.4.0](../api/README.md) — referência prática dos endpoints implementados.
- [Relatório formal de QA (`56d2efa`)](https://github.com/AI-Lab-G5/CarbonTrace/blob/dev/docs/testes/relatorio-56d2efa.md) e [Matriz de QA na aplicação](https://github.com/AI-Lab-G5/CarbonTrace/blob/main/docs/rastreabilidade.md).

[r-empresas]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/empresas.py
[r-unidades]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/unidades.py
[r-fontes]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/fontes.py
[r-consumos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/consumos.py
[r-onboarding]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/onboarding.py
[r-snap]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/snapshots.py
[r-cons]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/consolidado.py
[r-health]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/routers/health.py
[d-unidades]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/unidades.py
[d-coleta]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/coleta.py
[d-comp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/competencia.py
[d-calc]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/calculo.py
[d-num]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/numeros.py
[d-rev]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/revisoes.py
[d-agreg]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/agregacao.py
[d-reg]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/dominio/regioes.py
[s-fatores]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/fatores.py
[s-idemp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/idempotencia.py
[s-snap]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/snapshots.py
[s-aut]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/autoria.py
[s-pers]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/persistencia.py
[s-exp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/exportacao.py
[s-pdf]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/services/relatorio_pdf.py
[auth]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/auth.py
[db]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/db.py
[obs]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/app/observabilidade.py
[rules]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/firebase/firestore.rules
[ci]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/.github/workflows/ci.yml
[f-v1]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/dados/fatores-v1.json
[f-v2]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/dados/fatores-v2.json
[exemplos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/dados/exemplos-conferidos.md
[runbook]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/runbook-rollback.md
[finops]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/finops/README.md
[ui-unidades]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/pages/UnidadesPage.tsx
[ui-uf]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/UfSelect.tsx
[ui-onboarding]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/Onboarding.tsx
[ui-auth]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/pages/AuthPage.tsx
[ui-login]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/Login.tsx
[ui-auth-lib]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/auth.ts
[ui-consumos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/pages/ConsumosPage.tsx
[ui-val]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/utils/validation.ts
[ui-dec]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/utils/decimal.ts
[ui-res]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/ResultadoConsumo.tsx
[ui-calc]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/utils/calculo.ts
[ui-dialog]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/ActionDialog.tsx
[ui-dash]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/pages/DashboardPage.tsx
[ui-dashpanel]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/dashboard/DashboardPanel.tsx
[ui-exp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/frontend/src/components/dashboard/SnapshotExports.tsx
[t-unidades]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_unidades_j1.py
[t-empresas]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_empresas.py
[t-auth]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_autorizacao.py
[t-tenant]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_isolamento_tenant.py
[t-deny]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/qa/test_deny_all.py
[t-consumos]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_consumos.py
[t-val]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_validacao.py
[t-dcoleta]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_coleta.py
[t-dcomp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_competencia.py
[t-idemp]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_idempotencia.py
[t-dcalc]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_calculo.py
[t-dnum]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_numeros.py
[t-rev]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_revisoes.py
[t-drev]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_revisoes.py
[t-conc]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_concorrencia.py
[t-snap]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_snapshots.py
[t-dagreg]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_agregacao.py
[t-dagregcad]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_agregacao_cadastro.py
[t-dreg]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_dominio_regioes.py
[t-pag]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_paginacao.py
[t-aut]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_autoria.py
[t-snapitens]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_snapshot_itens.py
[t-cons]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_consolidado.py
[t-csv]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_exportacao_csv.py
[t-pdf]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_api_exportacao_pdf.py
[t-regcp4]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_regressao_cp4.py
[s-j4]: https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/scripts/validar_j4_emulador.py
