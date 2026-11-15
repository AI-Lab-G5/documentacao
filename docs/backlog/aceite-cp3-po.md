# Conferência do PO no CP3 — aceite público de J1–J4

**Registro:** 15/11/2026, America/Sao_Paulo. **Responsável pelo aceite:** PO @Thomas4ugust0. **Situação do CA-04:** bloqueado antes da abertura do aplicativo. A URL e o SHA do deploy público da aplicação no Firebase Hosting permanecem pendentes de vinculação. [Issue #33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33) · [Deployments do CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace/deployments) · [Site de documentação](https://ai-lab-g5.github.io/documentacao/)

## Casos de aceite público

| Nº | Verificação | Resultado esperado | Execução em 15/11 |
| --- | --- | --- | --- |
| 1 | Abrir o frontend publicado e entrar com a conta da empresa A. | Login individual com papel `funcionario` e acesso aos dados da própria empresa. | Bloqueada enquanto a URL pública está pendente. |
| 2 | Em J1, cadastrar uma unidade sintética e vincular pelo menos uma fonte esperada. Consultar o cadastro após recarregar. | Unidade e fonte vinculada permanecem disponíveis após recarga. | Pendente dos casos anteriores. |
| 3 | Em J2 e J3, lançar um consumo válido. Abrir o cálculo e, após recarregar, consultar o mesmo lançamento. | Quantidade, competência, valor e versão do fator e emissão permanecem disponíveis e iguais. Conferir a emissão pela quantidade convertida multiplicada pelo fator exibido. | Pendente dos casos anteriores. |
| 4 | Tentar registrar um consumo negativo para uma fonte e competência ainda sem coleta. | A interface mostra a validação e a consulta continua sem lançamento para a combinação testada. | Pendente dos casos anteriores. |
| 5 | Em dados sintéticos próprios desse caso, configurar duas fontes esperadas, lançar zero em uma fonte e deixar a outra sem coleta. Abrir J4 e recarregar. | Zero explícito aparece como coletado. A fonte sem registro aparece como pendência e a unidade como parcial. A unidade incompleta fica fora da comparação por mediana. | Pendente dos casos anteriores. |
| 6 | Em J4, usar a base de QA com 3 unidades, 2 regiões e 2 competências. Abrir o consolidado da rede, trocar a competência e aplicar os filtros de unidade e região. | `2026-10` mostra 100, 100 e 200 kgCO2e por unidade, total 400, mediana 100 e regiões 200/200. `2026-11` mostra total 60, mediana 20 e regiões 30/30. Voltar a outubro restaura os números esperados. Filtrar Sudeste e Sul separadamente mostra as unidades das regiões correspondentes. [Cenário do CA-02](MoSCoW.md#regras-e-cenario-de-aceite-de-j4) | Pendente dos casos anteriores. |
| 7 | Entrar como `funcionario` da empresa B em outra sessão. Conferir listagens e dashboard e tentar acessar, pela interface, a unidade ou o snapshot de teste identificado na sessão A. | A sessão B mostra somente dados da própria empresa e o acesso direto ao recurso de A é recusado. | Pendente do deploy e das duas contas. |

## Insumos para o reteste

O consolidado da API recebe competência e devolve total, mediana e linhas por unidade, com leitura dos consumos a cada requisição. O contrato de região, os snapshots e os agregados prontos seguem nas issues de TL e Backend. A branch de retomada do frontend documenta o painel de J4 exercitado com dados sintéticos de componentes, com integração pública ainda pendente. [Consolidado no commit consultado](https://github.com/AI-Lab-G5/CarbonTrace/blob/dce2a46f4e66816fdd5c46cc4b16e1106ce94663/backend/app/routers/consolidado.py) · [Retomada do frontend](https://github.com/AI-Lab-G5/CarbonTrace/blob/265de366fad217ba9a4333a67face74506a49ca9/docs/frontend/retomada-j1-j4-cp3.md)

O TL e o Backend definem o contrato regional e entregam a consulta aos agregados. O Frontend integra J4 e DevOps + QA disponibiliza o deploy e as contas sintéticas. A conferência pública do PO permanece pendente. [TL #34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34) · [Backend #35](https://github.com/AI-Lab-G5/CarbonTrace/issues/35) · [Frontend #36](https://github.com/AI-Lab-G5/CarbonTrace/issues/36) · [DevOps + QA #37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37) · [ADR do Plano Custo Zero](../adr/ADR-009-plano-custo-zero.md)
