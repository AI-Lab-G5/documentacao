# ADR-009 — Plano Custo Zero no CP3

## Status

Decisão de produto registrada em 15/11/2026. O PO confirmou na revisão de 09/11 a meta de US$ 0 com Firebase Hosting, Auth e Firestore no Spark e um serviço Render Free para a API. A comprovação da implantação e a aprovação das exceções pelo professor estão pendentes. [Issue #33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33) · [Revisão da S6](../backlog/revisao-2026-11-15-s3.md)

## Contexto

O CP3 exige a demonstração pública de J1–J4. Sem o voucher do GCP, o Plano Custo Zero mantém o frontend no Firebase Hosting e o login e os dados no Firebase Auth e Firestore, todos no Spark. A API vai para o Render Free com a meta de **US$ 0** para o ambiente. Os fluxos da aplicação continuam sob o perfil `funcionario`, com autorização por empresa na API. [FinOps](https://github.com/AI-Lab-G5/CarbonTrace/blob/main/docs/finops/README.md) · [ADR-002](ADR-002-autenticacao.md)

## Decisão

| Área | Adaptação do CarbonTrace |
| --- | --- |
| Hospedagem e CORS | Publicar o frontend React/Vite no **Firebase Hosting (Spark)**, com canal de preview por PR e publicação após merge conforme a esteira da issue #37. Usar um único serviço **Render Free** para a API FastAPI. O navegador chama diretamente a URL HTTPS do Render, definida na configuração de build. A API permite somente a origem de produção no Firebase Hosting e as origens dos previews autorizados para a conferência. Configurar os domínios usados pelo login no Firebase Auth. |
| Credencial em lugar de WIF | A API usa uma credencial Firebase Admin de privilégio mínimo, armazenada como segredo no Render. GitHub Actions usa segredo protegido apenas se a esteira precisar da credencial. O frontend recebe somente configuração pública do Firebase e endereço da API. |
| Logs e disponibilidade | Registrar logs JSON no Render com gravidade, `requestId`, rota, status, latência e `tenantId` quando houver contexto autenticado, sem tokens ou dados pessoais. Configurar a sonda do Render em `/healthz` e o UptimeRobot em `/readyz` com aviso por e-mail. `/healthz` verifica o processo e `/readyz` verifica a prontidão do Firestore. Monitoramento e logs cobrem disponibilidade e diagnóstico da operação. |
| Imagens | O Render gera a imagem da API a partir do Dockerfile versionado. A implantação dispensa Artifact Registry e a rotina de retenção de cinco imagens do guia. |
| Faturamento | Usar Firebase Hosting, Auth e Firestore no Spark e uma instância Render Free. Manter o projeto sem conta de faturamento vinculada, sem cartão e sem Blaze. DevOps registra em FinOps a modalidade de cada serviço, o uso e a ausência de cobrança. |

[Render Free](https://render.com/docs/free) · [Planos do Firebase](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)

## Evidências e pendências

| Evidência | Situação em 15/11/2026 | Responsável |
| --- | --- | --- |
| Encerramento da conta GCP anterior | O print mostra a conta fechada e custo de R$ 0,00 no período exibido de 01 a 02/11. Refere-se à conta anterior. [Evidência em FinOps](https://github.com/AI-Lab-G5/CarbonTrace/blob/8de3236534a9b26fb58c540111be73cb0a7997d4/docs/finops/evidencias/2026-11-02_conta-faturamento-encerrada.png) | DevOps |
| Deploy, configuração e custo do novo ambiente | Aguardam vínculo as URLs e versões do frontend no Firebase Hosting e da API no Render, a verificação do CORS, a evidência da credencial protegida sem expor seu valor e os comprovantes de Spark, Render Free e ausência de cobrança. [Issue #37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37) | DevOps + QA |
| Sondas, logs e alerta | Aguardam vínculo a resposta pública das sondas, uma amostra de log sanitizada e o comprovante do monitor e aviso por e-mail ativos. [Issue #34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34) · [Issue #37](https://github.com/AI-Lab-G5/CarbonTrace/issues/37) | TL e DevOps + QA |
| Aprovação das exceções pelo professor | Evidência pendente. O PO e o TL devem vincular a aprovação das substituições de infraestrutura às issues. [Issue #33](https://github.com/AI-Lab-G5/CarbonTrace/issues/33) · [Issue #34](https://github.com/AI-Lab-G5/CarbonTrace/issues/34) | PO e TL |

O [registro de aceite público](../backlog/aceite-cp3-po.md) reúne o estado do CA-04 e os casos para a conferência na URL publicada.
