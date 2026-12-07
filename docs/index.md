# CarbonTrace: documentação do MVP

O **CarbonTrace** é uma plataforma web para redes de varejo e franquias registrarem os consumos mensais de suas unidades, calcularem emissões de gases de efeito estufa (Escopos 1 e 2) com fatores versionados e consolidarem resultados auditáveis em dashboard, PDF e CSV.

- **Aplicação publicada:** <https://carbontrace-c6fd6.web.app>
- **API publicada:** <https://carbontrace-api-tyn2.onrender.com>
- **Código-fonte:** [AI-Lab-G5/CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace) (`main` em [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9))

---

## Mapa da documentação

| Assunto | Leitura |
| --- | --- |
| Problema, público e jornadas (J1–J5) | [Visão do produto](visao-de-produto.md) |
| Requisitos Must/Should/Won't e regras homologadas | [Backlog MoSCoW](backlog/MoSCoW.md) |
| **Requisitos → código → interface → testes** | [**Matriz de rastreabilidade**](backlog/rastreabilidade.md) |
| **Síntese de encerramento e aceite do CP4** | [**Consolidação do CP4**](backlog/aceite-cp4-po.md) |
| Endpoints, autenticação e exemplos da API v0.4.0 | [Guia da API](api/README.md) |
| Escolhas técnicas e arquiteturais (ADR-001 a ADR-009) | [Decisões arquiteturais](adr/README.md) |
| Hipótese de defensibilidade e casos `VAL-01`/`VAL-02` | [Catálogo de defensibilidade](validacao/catalogo-defensibilidade.md) · [Validação do problema](validacao/validacao-problema-e-defensibilidade.md) |
| Condições de entrega e colaboração | [Definition of Done](definition-of-done.md) · [Como contribuir](contribuir.md) |

---

## Recorte entregue no MVP

As **cinco jornadas** do MVP foram implementadas ponta a ponta para o recorte de **eletricidade comprada (Escopo 2)**, **diesel e gasolina de frota própria (Escopo 1)** e **GLP estacionário (Escopo 1)**:

1. **J1 — Organizar lojas e fontes:** cadastro, edição, desativação lógica e configuração de fontes esperadas por unidade.
2. **J2 — Coletar e corrigir consumos:** validação estrita (`Decimal`, tetos pós-conversão, faixa `2025-01..atual`, `Idempotency-Key`), correção retroativa com motivo e cancelamento lógico preservando histórico.
3. **J3 — Calcular e reproduzir emissões:** fatores versionados (`v1`/`v2`), `ROUND_HALF_EVEN` em 3 casas decimais e recálculo idêntico com o fator original.
4. **J4 — Acompanhar a rede:** snapshots imutáveis, agrupamento por **Macrorregião IBGE via UF**, filtros, paginação, ranking, mediana e alertas de outlier (`abs(desvio) > 50%`).
5. **J5 — Exportar resultados:** download síncrono em **PDF** e **CSV** diretamente do mesmo snapshot exibido no dashboard.
