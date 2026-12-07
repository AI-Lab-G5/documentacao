# Consolidação e aceite do CP4 — CarbonTrace

**Data de consolidação:** 07/12/2026 (America/Sao_Paulo)  
**Versão publicada (`main`):** [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9) (`AI-Lab-G5/CarbonTrace`)  
**Relatório formal de QA (`dev`):** [`56d2efa`](https://github.com/AI-Lab-G5/CarbonTrace/blob/dev/docs/testes/relatorio-56d2efa.md)  
**Produção publicada:** <https://carbontrace-c6fd6.web.app> (Firebase Hosting Spark) · <https://carbontrace-api-tyn2.onrender.com> (Render Free)

---

## 1. Resumo das entregas consolidadas

O MVP do CarbonTrace encerra o ciclo com **100% do escopo Must implementado** (`CT-M01` a `CT-M12`, exceto `CT-M06` excluído do MVP), cobrindo as cinco jornadas ponta a ponta:

- **J1 (Unidades e fontes):** cadastro de empresas e unidades com código único (`409`), edição cadastral (`PATCH`), vínculo de fontes esperadas e desativação lógica preservando histórico.
- **J2 e J3 (Coleta, revisões e cálculo versionado):** validação estrita de competência (`2025-01..atual`), decimal textual (`Decimal` + `ROUND_HALF_EVEN` em 3 casas), tetos pós-conversão (`MWh → kWh`), zero explícito, `Idempotency-Key` (24 h), correção retroativa com `motivo` e `revisao_base` preservando o fator original, cancelamento lógico e recálculo idêntico (`diferença 0.000`).
- **J4 (Dashboard, snapshots e mediana):** consolidação imutável com impressão digital SHA-256, agrupamento automático por **Macrorregião IBGE via UF** (fallback `--`), filtros por região e unidade, paginação `20/100`, ranking com desempate por código e alerta de outlier estrito (`abs(desvio) > 50%` pré-arredondamento visual).
- **J5 (Exportação PDF e CSV):** geração síncrona de relatórios em PDF e CSV a partir do mesmo snapshot preservado, mantendo período, totais, regiões, ranking, mediana, pendências e aviso de fator preliminar idênticos ao dashboard.
- **Qualidade, segurança e operação:** `593` testes backend aprovados (`95,16%` cobertura global; `99,12%` no domínio), `74` testes Vitest + `2` decimais, `9/9` testes de Security Rules `deny-all`, E2E reais J1–J5, acessibilidade Lighthouse `100/100` em 5 rotas, carga local `k6` (`p95` leitura `290,20 ms` / escrita `132,47 ms` / `0%` falha), `0` CVEs altas/críticas (`pip-audit` e `npm audit`), UptimeRobot ativo, logs JSON por `requestId`, runbook de rollback com ensaio cronometrado e custo acumulado de **US$ 0,00**.

---

## 2. Consolidação dos critérios de aceite do CP4

| Critério | Situação | Artefatos e evidências |
| --- | --- | --- |
| **CA-01 — Homologação de regras e congelamento de escopo** | **Concluído** | [MoSCoW](MoSCoW.md#regras-homologadas-do-produto-ca-01-cp4), [Rastreabilidade](rastreabilidade.md) e [ADR-007](../adr/ADR-007-arimetica-decimal.md) oficializam e implementam tetos pós-conversão, faixa `2025-01..atual`, `ROUND_HALF_EVEN` em 3 casas com soma exata, **Macrorregião IBGE via UF** (`dominio/regioes.py`) e congelamento do escopo Must. |
| **CA-02 — Plano Custo Zero e operação no Firebase Spark** | **Documentado e em operação** | [ADR-009](../adr/ADR-009-plano-custo-zero.md) e [`docs/finops/README.md`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/docs/finops/README.md) comprovam operação em **US$ 0,00** (`Firebase Spark + Render Free + UptimeRobot/logs JSON + credencial protegida`) com rotina documentada de exportação/backup no emulador. |
| **CA-03 — Classificação de bugs e zero críticos** | **Concluído** | Revisão de `docs/bugs/BUG-001.md` a `BUG-006.md` e `docs/bugs/README.md` no repositório `CarbonTrace`: todos os defeitos críticos e altos encerrados (**0 bugs críticos abertos**). |
| **CA-04 — Validação das jornadas J1–J5** | **Validado** | Cobertura automatizada integrada (incluindo cenário sintético `100/100/200 = 400`, Sudeste `200` / Sul `200`, mediana `100`, alerta `loja-pr` em dashboard, CSV e PDF em [`test_regressao_cp4.py`](https://github.com/AI-Lab-G5/CarbonTrace/blob/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9/backend/tests/test_regressao_cp4.py)), E2E real J1–J5 e smokes públicos aprovados em `6dd3933`. |
| **CA-05 — Métrica de defensibilidade pronta para medir** | **Concluído** | [Catálogo de defensibilidade (`VAL-01` e `VAL-02`)](../validacao/catalogo-defensibilidade.md) publicado com origem, entradas sintéticas, resultados esperados, testes automatizados vinculados (`6dd3933`), estrutura de revisão independente e planilha de esforço (horas-equipe). |

---

## 3. Referências de encerramento

- [Matriz de rastreabilidade do MVP](rastreabilidade.md)
- [Guia da API v0.4.0](../api/README.md)
- [Catálogo de defensibilidade (CA-05)](../validacao/catalogo-defensibilidade.md)
- [Relatório formal de QA (`56d2efa`)](https://github.com/AI-Lab-G5/CarbonTrace/blob/dev/docs/testes/relatorio-56d2efa.md)
