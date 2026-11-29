# ADR-009 — Plano Custo Zero no CP3 e CP4

## Status

Decisão de produto registrada em 15/11/2026 e atualizada no CP4 em 29/11/2026 com as evidências da [issue #37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37) (PRs #41–#45, commit `765edbf`, e PR #52, commit `211ab60`). A arquitetura de custo zero (US$ 0) está implantada e operacional em produção. Permanecem registradas as pendências formais do **CA-02** quanto ao vínculo da confirmação do professor sobre as exceções e à decisão sobre backup/exportação manual no Spark. [Issue #33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33) · [Revisão da S6](../backlog/revisao-2026-11-15-s3.md) · [Aceite do CP4](../backlog/aceite-cp4-po.md)

## Contexto

O CP3 e o CP4 exigem a demonstração pública com meta de **US$ 0** sem o voucher do GCP. O Plano Custo Zero mantém o frontend no Firebase Hosting e a autenticação e persistência no Firebase Auth e Firestore, todos no plano **Spark**, com a API hospedada em uma instância **Render Free**. Os fluxos da aplicação continuam sob o perfil `funcionario`, com autorização por empresa na API e Security Rules `deny-all`. [FinOps](https://github.com/AI-Lab-G5/CarbonTrace/blob/main/docs/finops/README.md) · [ADR-002](ADR-002-autenticacao.md)

## Decisão e exceções aplicadas

| Área | Adaptação do CarbonTrace | Estado verificado (`765edbf` / `211ab60`) |
| --- | --- | --- |
| **Hospedagem e CORS (Firebase Spark + Render Free)** | Frontend React/Vite publicado no **Firebase Hosting (Spark)** (`https://carbontrace-c6fd6.web.app`) e API FastAPI em um único serviço **Render Free** (`https://carbontrace-api-tyn2.onrender.com`). A esteira publica produção após merge na `main` com lint, testes, build, `deny-all` e `gitleaks`, seguida de smokes automáticos de versão e saúde. | **Implantado e verificado em produção** ([run 45728384489](https://github.com/AI-Lab-G5/CarbonTrace/actions/runs/45728384489)). **Limitação de preview:** os canais atuais de PR exibem *"homologação indisponível"* por ausência de projeto Firebase e API separados de homologação. |
| **Credencial protegida em lugar de WIF** | Credenciais separadas para publicação (Hosting) e execução da API. O backend usa conta de serviço com princípio de privilégio mínimo (**Usuário do Cloud Datastore** + permissões específicas de consulta e atualização de usuários no Firebase Auth), armazenada como variável protegida no Render. | **Implantado e verificado.** Histórico do repositório verificado por `gitleaks` no CI antes das publicações. |
| **Logs JSON e UptimeRobot** | Logs JSON estruturados no Render com `gravidade`, `requestId`, `rota`, `status`, `latenciaMs` e `tenantId` (sem tokens ou dados pessoais). Sondas públicas `/healthz` (processo) e `/readyz` (prontidão do Firestore), monitoradas pelo **UptimeRobot** com alerta por e-mail. | **Implantado e verificado.** Registros reais de sucesso e bloqueio correlacionados pelo `requestId`; e-mail de teste do UptimeRobot recebido. Tolerância a *cold start* ampliada para `90 s` no frontend (PR #52). |
| **Imagens** | O Render gera a imagem da API a partir do `Dockerfile` versionado, dispensando Artifact Registry e rotina de retenção de cinco imagens do guia. | **Implantado.** |
| **Faturamento** | Firebase Hosting, Auth e Firestore no plano Spark e um web service Render Free, sem cartão ou conta de faturamento vinculada. | **Conta GCP anterior encerrada** (`R$ 0` em 01–02/11). Prints consolidados de FinOps do novo ambiente seguem em fechamento na #37. |
| **Backup / exportação no Spark (CA-02)** | O plano Firebase **Spark** (sem Blaze/faturamento e sem Cloud Storage faturável) **não oferece exportação gerenciada agendada do Firestore**. Como alternativa operacional para o MVP acadêmico com dados sintéticos, eventuais extrações de contingência dependem de exportação manual via API/Admin SDK controlado pela equipe, sujeita às cotas diárias do Spark (50 mil leituras/dia). | **Decisão formal pendente de acordo (CA-02).** Ver seção abaixo. |

[Render Free](https://render.com/docs/free) · [Planos do Firebase](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)

## Acordo explícito do Plano Custo Zero e Backup Spark (CA-02)

| Item do CA-02 | Escopo do acordo | Status atual | Evidência / encaminhamento |
| --- | --- | --- | --- |
| **Exceções do Plano Custo Zero** | Confirmação formal do professor/tutor para as substituições: **Firebase Spark + Render Free + UptimeRobot/logs JSON + credencial protegida** (no lugar de Cloud Run, WIF, Cloud Logging/Monitoring e Cloud Scheduler). | **Pendente de confirmação do professor** | Exceções técnicas já implantadas e validadas na [#37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37). Aguarda vínculo do comprovante da solicitação ao professor/tutor e respectiva confirmação nas issues [#33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33), [#34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34) e [#37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37). |
| **Backup / exportação manual do Firestore no Spark** | Decisão explícita sobre dispensa de backup gerenciado no Spark durante o MVP (dados sintéticos) ou definição de procedimento manual de exportação via script/Admin SDK respeitando as cotas do plano gratuito. | **Pendente de decisão explícita** | Sem Blaze/Cloud Storage não há backup automático gerenciado no Firestore. Aguarda registro da solicitação e acordo do professor/PO junto às definições de operação da [#34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34) e [#33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33). |

> **Nota de transparência:** A documentação não declara o CA-02 como aprovado pelo professor enquanto a evidência da solicitação e a confirmação formal não estiverem vinculadas neste ADR e no [aceite do CP4](../backlog/aceite-cp4-po.md).

## Evidências e pendências operacionais

| Evidência | Situação em 29/11/2026 | Responsável |
| --- | --- | --- |
| Encerramento da conta GCP anterior | Print mostra a conta `011A96-0659CC-786640` encerrada e custo `R$ 0` no período de 01 a 02/11/2026. [Evidência em FinOps](https://github.com/AI-Lab-G5/CarbonTrace/blob/main/docs/finops/evidencias/2026-11-02_conta-faturamento-encerrada.png) | DevOps |
| Deploy, credencial separada e smokes | Produção publicada no Firebase Hosting (`https://carbontrace-c6fd6.web.app`) e Render Free (`https://carbontrace-api-tyn2.onrender.com`), commit `765edbf` ([run 45728384489](https://github.com/AI-Lab-G5/CarbonTrace/actions/runs/45728384489)) e atualização de *cold start* em `211ab60` (PR #52). Preview exibe *"homologação indisponível"* por ausência de ambiente separado. Aguardam vínculo os prints finais de Spark/Render Free em `docs/finops`. | DevOps + QA ([#37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37)) |
| Sondas, logs e alerta UptimeRobot | `/healthz`, `/readyz`, UptimeRobot com e-mail de teste recebido e logs JSON correlacionados por `requestId` verificados. Aguardam anexo de amostra sanitizada de log e relatório consolidado da #37. | TL + DevOps/QA ([#34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34), [#37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37)) |
| Confirmação do professor e backup Spark (CA-02) | **Pendente.** Vincular evidência da solicitação e resposta do professor sobre as exceções do Plano Custo Zero e a estratégia de backup/exportação manual no Spark. | PO + TL ([#33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33), [#34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34)) |

O acompanhamento público de testes e aceite consta em [aceite do CP3](../backlog/aceite-cp3-po.md) e [aceite do CP4](../backlog/aceite-cp4-po.md).
