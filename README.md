<p align="center"><img src="docs/assets/readme/favicon.svg" width="64" alt="Logo do CarbonTrace"></p>
<h1 align="center">CarbonTrace</h1>
<p align="center"><strong>Documentação do MVP</strong><br>Inventário de emissões para redes de varejo e franquias</p>

<p align="center">
  <a href="https://github.com/AI-Lab-G5/documentacao/actions/workflows/docs.yml"><img src="https://github.com/AI-Lab-G5/documentacao/actions/workflows/docs.yml/badge.svg" alt="Validação e publicação da documentação"></a>
  <a href="mkdocs.yml"><img src="https://img.shields.io/badge/MkDocs-Material-176447?logo=materialformkdocs&logoColor=white" alt="Material for MkDocs"></a>
  <img src="https://img.shields.io/badge/AI%20Lab%20Makers-G5-263D39" alt="AI Lab Makers, grupo G5">
</p>
<p align="center">
  <a href="https://ai-lab-g5.github.io/documentacao/"><strong>Site da documentação</strong></a> ·
  <a href="https://carbontrace-c6fd6.web.app"><strong>Aplicação em produção</strong></a> ·
  <a href="docs/backlog/rastreabilidade.md"><strong>Rastreabilidade</strong></a> ·
  <a href="https://github.com/AI-Lab-G5/CarbonTrace"><strong>Código-fonte</strong></a>
</p>

<img src="docs/assets/readme/inicio.png" width="100%" alt="Página inicial do CarbonTrace em desktop">

<details>
<summary>Ver a tela de entrada no celular</summary>
<p align="center"><img src="docs/assets/readme/entrada.png" width="280" alt="Tela de entrada do CarbonTrace em um celular"></p>
</details>

## Sobre o produto

O **CarbonTrace** é uma plataforma web entregue para redes de varejo e franquias registrarem os consumos mensais de suas unidades, calcularem emissões de gases de efeito estufa (Escopos 1 e 2) com fatores versionados e consolidarem resultados auditáveis.

O MVP atende integralmente às **cinco jornadas** (`11/11` requisitos Must entregues na revisão [`6dd3933`](https://github.com/AI-Lab-G5/CarbonTrace/commit/6dd39332bbd4bbd260aecbd40fdd39ce31ad19f9)):

1. **J1 — Organizar lojas e fontes:** cadastrar, editar, desativar unidades e configurar fontes esperadas (`eletricidade`, `diesel`, `gasolina` e `glp`).
2. **J2 — Registrar e corrigir consumos:** validar entradas (`Decimal`, tetos pós-conversão, faixa `2025-01..atual`, `Idempotency-Key`), corrigir retroativamente com motivo e cancelar logicamente preservando histórico.
3. **J3 — Calcular e reproduzir emissões:** aplicar fatores versionados (`v1`/`v2`), arredondamento `ROUND_HALF_EVEN` em 3 casas decimais e recálculo exato.
4. **J4 — Acompanhar a rede:** consolidar snapshots imutáveis, agrupar por **Macrorregião IBGE via UF**, filtrar, ranquear lojas e destacar outliers (`abs(desvio) > 50%` da mediana).
5. **J5 — Compartilhar resultados:** exportar **PDF** e **CSV** diretamente do mesmo snapshot preservado.

## Navegação rápida

- [Matriz de rastreabilidade do MVP](docs/backlog/rastreabilidade.md) — requisito Must → código → interface → testes (`593` testes backend, `95,16%` cobertura global, `99,12%` no domínio).
- [Consolidação e aceite do CP4](docs/backlog/aceite-cp4-po.md) — síntese final das entregas e critérios de aceite.
- [Guia da API v0.4.0](docs/api/README.md) — mapa de endpoints, autenticação Firebase, idempotência e exemplos.
- [Backlog MoSCoW](docs/backlog/MoSCoW.md) — prioridades, critérios verificáveis e regras homologadas do produto.
- [Visão do produto](docs/visao-de-produto.md) — problema, público e escopo do MVP.
- [Decisões arquiteturais (ADRs)](docs/adr/README.md) — stack, autenticação `deny-all`, persistência, fatores imutáveis, aritmética decimal e Plano Custo Zero (`US$ 0,00`).
- [Catálogo de defensibilidade (CA-05)](docs/validacao/catalogo-defensibilidade.md) e [Validação do problema](docs/validacao/validacao-problema-e-defensibilidade.md) — casos `VAL-01` e `VAL-02`, testes vinculados e protocolo de medição.

## Executar a aplicação localmente (com Makefile)

O repositório da aplicação ([`AI-Lab-G5/CarbonTrace`](https://github.com/AI-Lab-G5/CarbonTrace)) possui um `Makefile` compatível com **Windows, Linux e macOS** que automatiza a criação dos arquivos `.env`, a verificação do Docker e a subida de toda a stack (Emuladores Firebase, Seed, Backend FastAPI e Frontend React/Vite).

### Pré-requisitos

- **Git** e **Docker** (Docker Desktop no Windows/macOS ou Docker Engine no Linux) em execução
- **Make** instalado (`make --version`)

### Passo a passo

```bash
# 1. Clone o repositório da aplicação e entre na pasta
git clone https://github.com/AI-Lab-G5/CarbonTrace.git
cd CarbonTrace

# 2. Prepare os arquivos .env e construa as imagens Docker
make setup

# 3. Suba toda a stack local (emuladores, seed, API e frontend)
make dev
```

Com a stack no ar, acesse:

- **Frontend:** <http://localhost:3000>
- **Backend API:** <http://localhost:8000>
- **Swagger / OpenAPI:** <http://localhost:8000/docs>
- **Firebase Emulator Suite:** <http://localhost:4000>

#### Contas de demonstração (criadas automaticamente pelo seed)

| E-mail | Senha | Empresa |
| --- | --- | --- |
| `demo-a@carbontrace.local` | `carbontrace-demo` | `empresa-a` |
| `demo-b@carbontrace.local` | `carbontrace-demo` | `empresa-b` |

#### Outros comandos úteis do Makefile

| Comando | Ação |
| --- | --- |
| `make dev-d` | Sobe a stack completa em segundo plano (*detached*). |
| `make dev-front` | Mantém emulador e backend no Docker e inicia o frontend local com Vite HMR. |
| `make logs` / `make ps` | Acompanha logs em tempo real / lista containers ativos. |
| `make stop` / `make down` | Para os containers / para e remove os containers. |
| `make seed` | Reexecuta os scripts de seed no emulador. |
| `make test` / `make test-frontend` | Executa testes do backend (`pytest`) / frontend (`npm test`). |
| `make lint-backend` / `make lint-frontend` | Executa `ruff` no backend / `eslint` no frontend. |
| `make docs-lint` | Normaliza e valida o contrato OpenAPI com Redocly. |

## Executar a documentação localmente

Com Python 3.11 ou superior:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m mkdocs serve
```

Para validar o build estrito (mesmo comando executado pelo CI em `.github/workflows/docs.yml`):

```bash
python -m mkdocs build --strict
```

## Glossário rápido

- **Unidade:** loja, filial ou franquia cujos consumos são registrados.
- **Competência:** mês de referência do consumo no formato `AAAA-MM` (`2025-01` até o mês corrente).
- **Fator de emissão:** fator versionado (`v1`/`v2`) que converte consumo em `kgCO2e` e permanece imutável nos lançamentos já gravados.
- **Tenant:** empresa isolada por `tenant_id` no token Firebase e por caminho `/tenants/{id}/` no Firestore sob Security Rules `deny-all`.
- **Revisão:** histórico imutável de criação, correção ou cancelamento de um lançamento.
- **Snapshot:** fotografia preservada de uma consolidação mensal que alimenta dashboard, ranking, mediana e exportações PDF/CSV.
