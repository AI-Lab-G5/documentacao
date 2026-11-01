# Ensaio assistido de execução local: 01/11/2026

Este registro contém as observações do ensaio técnico solicitado pelo PO para preparar o CP2. A finalidade é identificar o que pode ser demonstrado e o que precisa voltar aos responsáveis. Não substitui a matriz, o relatório de QA ou a execução pessoal do PO com a equipe.

## Ambiente e procedimento

- Revisão: `e6603a7217f7097c6e3ad03e161c0966aeb15541` do CarbonTrace.
- Origem: cópia local do repositório, com branch principal conferida no GitHub.
- Cópia de ensaio: `/tmp/carbontrace-po-20261101`, criada por `git clone --no-hardlinks /home/thomas/Downloads/CarbonTrace /tmp/carbontrace-po-20261101`.
- Sistema: Linux, Docker Engine 29.9.2 e Docker Compose v5.6.1.
- Projeto Compose: `carbontrace-po-20261101`, separado dos serviços já existentes na máquina.
- Dados: somente sintéticos, sem uso de credenciais ou banco de produção.
- Execução: agente, a pedido do PO. Não foi um ensaio conjunto com a equipe.

Antes de iniciar, `git status --short` retornou vazio e `git rev-parse HEAD` confirmou a revisão. Não foi necessário criar `.env`. Na raiz da cópia, foi executado:

```bash
docker compose -p carbontrace-po-20261101 up --build -d
docker compose -p carbontrace-po-20261101 ps
```

Build e inicialização concluíram. Backend, frontend e emuladores estavam em execução. O emulador estava saudável. O frontend respondeu no navegador, mas seu healthcheck de container apareceu como `unhealthy`. A causa específica desse healthcheck não foi diagnosticada.

## Verificações realizadas

| Verificação | Resultado observado | O que o resultado permite concluir |
| --- | --- | --- |
| Abrir `http://localhost:3000` | Página da calculadora carregou. Não há login, cadastro de lojas e fontes ou coleta mensal integrada. | A página está disponível, mas J1 a J3 não podem ser concluídas nela. |
| Calcular com os valores iniciais da página | Exibiu `3.051 kg CO2e / mês`, com fatores didáticos locais e resíduos entre as fontes. | A calculadora local responde. Não demonstra o motor versionado do backend. |
| Recarregar a página após calcular | O resultado da calculadora deixou de aparecer. | Não há demonstração de consumo persistido e recuperado pela interface. Não se conclui perda de um registro do backend, porque a calculadora não o criou. |
| `GET http://localhost:8000/healthz` | HTTP 200, `{"status":"ok","servico":"carbontrace-api","emulador":true}`. | A sonda de processo da API responde. |
| `GET http://localhost:8000/readyz` | HTTP 200, `{"status":"pronto","dependencia":"firestore"}`. | A API consegue consultar sua dependência nesse momento. |
| `GET http://localhost:3000/api/health` | HTTP 404, `{"detail":"Not Found"}`. A página mostra erro de conexão. | Há divergência entre a rota consultada pela interface e as sondas expostas pelo backend. |
| `GET http://localhost:8000/v1/unidades` sem token | HTTP 401, com mensagem de Bearer obrigatório. | Essa rota nega ausência de token. Não comprova os outros casos de autorização nem as demais rotas. |
| Conferir catálogo e contas antes de preparação manual | Zero documentos de fatores e zero contas no projeto `demo-carbontrace`. | O Compose limpo não preparou esses insumos da demonstração. |

A [captura da interface](../../../assets/cp2-po-interface-2026-11-01.png) foi feita após o cálculo e antes da recarga. A [captura da seção de disponibilidade](../../../assets/cp2-po-api-404-2026-11-01.png) registra a mensagem de erro 404 depois da recarga.

## Suíte existente do backend

Comando executado na cópia de ensaio:

```bash
docker compose -p carbontrace-po-20261101 exec -T backend pytest -q
```

Resultado observado:

```text
182 passed, 1 warning in 1.24s
```

Foram 182 aprovados, zero reprovados e zero pulados. O aviso é de depreciação de `anyio.abc.BlockingPortal` no TestClient de Starlette. Cobertura não foi medida nesta execução.

Os testes existentes usam substituição de identidade e um dublê de Firestore. Sua aprovação confirma as expectativas desses casos, incluindo comportamentos que divergem do backlog. Ela não comprova login real, Rules ou a experiência do funcionário. Não foi criada ou certificada uma nova suíte EP/BVA pelo PO.

## Diagnóstico complementar com preparação manual

Depois de registrar o estado inicial vazio, foi executado manualmente no container de Backend:

```bash
python scripts/seed.py
```

A carga concluiu com código zero. Também foi provisionada uma conta sintética de `empresa-a`, com papel `funcionario`, no Auth Emulator do projeto `demo-carbontrace`. Esses passos adicionais foram usados somente para investigar o bloqueio e não atendem à preparação automática exigida no ensaio limpo.

O login complementar pelo endpoint `accounts:signInWithPassword` do Auth Emulator retornou HTTP 400 com `EMAIL_NOT_FOUND`. O log do emulador informa que ele iniciou como `demo-no-project`, enquanto o Backend e o provisionamento usam `demo-carbontrace`. O fluxo autenticado de cadastro, consumo, cálculo e tentativa de empresa B não chegou a ser executado. Nenhum cabeçalho de debug ou identidade simulada foi usado para apresentar esse fluxo como concluído.

A [saída resumida do diagnóstico](2026-11-01-api-diagnostico.json) registra os resultados sem senha ou token. A preparação e o login foram realizados por script temporário, sem alteração no código da aplicação.

Após a carga manual, a leitura anônima abaixo retornou HTTP 200:

```text
GET http://localhost:8080/v1/projects/demo-carbontrace/databases/(default)/documents/fatores/v1
```

Essa resposta não atende ao bloqueio direto exigido pelo guia. Não foram executados os quatro testes de Rules, nem um diagnóstico completo de sua aplicação em cada projeto. Antes da nova prova, DevOps e QA precisam alinhar o projeto dos emuladores e testar leitura e escrita diretas com clientes anônimo e autenticado. A inspeção do arquivo `firebase/firestore.rules` também encontrou permissões incompatíveis com deny-all.

## Resultado e continuidade

O ensaio chegou à inicialização dos serviços, à calculadora local e a verificações técnicas parciais. Não concluiu as jornadas autenticadas nem o ensaio com PO e equipe. As observações OBS-01 a OBS-05 no [registro de aceite](../aceite-cp2-po.md#observações-para-triagem-do-qa) estão prontas para triagem e associação a Bug Reports do QA.

O encerramento do ambiente de teste deve usar o projeto isolado, sem atingir serviços de outros trabalhos:

```bash
docker compose -p carbontrace-po-20261101 down
```

O encerramento foi executado ao final do ensaio. A consulta por label do projeto não retornou containers remanescentes. O checkout original e o checkout de ensaio continuaram sem alterações em arquivos versionados. A aba temporária do navegador foi fechada.
