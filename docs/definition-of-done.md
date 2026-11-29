# Definition of Done: CarbonTrace

Esta lista define quais evidências permitem considerar uma entrega concluída. Aplicar os itens pertinentes ao tipo de mudança e ao comportamento que ela pretende entregar. A descrição de um requisito, o código implementado e uma jornada testada são resultados diferentes.

As regras de produto estão no [MoSCoW](backlog/MoSCoW.md), e a [rastreabilidade](backlog/rastreabilidade.md) relaciona capacidades a evidências. Os marcos acadêmicos permanecem na seção específica, sem substituir a avaliação da entrega.

## Toda entrega

- [ ] Identificar a issue e descrever o critério de aceite atendido, com nome e referência. Não usar apenas um número sem contexto.
- [ ] Explicar o resultado da mudança e suas limitações para o revisor.
- [ ] Ter revisão por outra pessoa e vincular os resultados reais das verificações e do CI.
- [ ] Atualizar documentação e vínculo entre requisito, critério, teste e resultado quando aplicável.
- [ ] Verificar segredos e dados pessoais em logs. Se uma ferramenta for citada como evidência, informar o resultado da execução.
- [ ] Justificar e registrar em ADR novos recursos de nuvem, acompanhando seu custo.
- [ ] Identificar falhas, dependências e testes pulados ou não executados, sem contá-los como aprovados.

## Alteração somente documental

- [ ] Conferir consistência entre visão, prioridades, IDs, ADRs, exemplos e contrato planejado.
- [ ] Explicar termos e referências para que o trecho seja compreensível sem reconstruir outros documentos.
- [ ] Verificar links, âncoras e descrição das cinco jornadas. Manter as exclusões e prioridades acordadas.
- [ ] Validar a OpenAPI e seus exemplos quando alterados. Em revisão textual, comparar sua estrutura para confirmar que as regras do contrato foram preservadas.
- [ ] Distinguir funcionalidades planejadas, código encontrado e testes executados. Uma alteração documental não encerra automaticamente uma issue de software.
- [ ] Preservar código da aplicação, workflow e CODEOWNERS quando a entrega for a revisão textual aqui descrita.

## Implementação, quando aplicável

- [ ] Vincular testes aos critérios entregues, com ambiente, versão e comandos reproduzíveis. Incluir contrato e testes de partições e fronteiras (EP/BVA) pertinentes.
- [ ] Conferir estados de carregamento, vazio, erro e sucesso. Verificar teclado, rótulos e status com texto e ícone além da cor. Ao implementar cancelamento, conferir confirmação e aviso sobre a ausência de reativação.
- [ ] Validar token Firebase, empresa e papel `funcionario` em cada rota protegida. Testar sem token, expirado, papel incorreto e empresa incorreta. Permitir as unidades da própria empresa.
- [ ] Conferir as exceções públicas `/healthz` e `/readyz` e o bloqueio direto ao Firestore para clientes anônimos e autenticados.
- [ ] Usar Decimal e texto decimal para valores do domínio, aplicando `ROUND_HALF_EVEN` com três casas por lançamento e somando os valores já arredondados na consolidação, conforme o [ADR-007](adr/ADR-007-arimetica-decimal.md). Não calcular total da rede pela soma de uma página.
- [ ] Guardar os dados exigidos para explicar o cálculo entregue, incluindo consumo, conversão, autoria, datas e valor e versão do fator. Um fator novo não deve alterar um cálculo salvo.
- [ ] Ao entregar histórico, conferir revisões, motivos, concorrência e preservação de cálculos anteriores. Ao entregar idempotência, testar reenvio e conflito conforme o contrato.
- [ ] Identificar corretamente fatores sintéticos, preliminares e verificados, com reprodução histórica coerente.
- [ ] Usar consultas paginadas e controladas. Justificar listeners amplos.
- [ ] Ao entregar exportação, conferir PDF e CSV do mesmo snapshot, com origem e pendências.
- [ ] Verificar metas de qualidade e operação nos marcos aplicáveis, com evidências. Alterações das exigências do curso dependem do tutor.

## Evidências específicas do CP2

Esta seção preserva o compromisso de avaliação definido em 25/10/2026. São evidências exigidas para o recorte de cadastro, coleta e cálculo, e não uma declaração de que esse checkpoint foi aprovado. A conferência da issue #15, incluindo resultados e pendências, está no [registro do PO](backlog/aceite-cp2-po.md).

- [ ] Demonstrar as três jornadas com interface, API e emuladores reais, incluindo recarga e mensagem de erro. Inicializar a partir de checkout limpo e Compose, sem ajustes manuais não documentados.
- [ ] Confirmar e documentar os tetos de consumo com Backend e TL antes dos testes de fronteira. QA verifica abaixo, no e acima do teto, além de zero, negativo, medida e mês, com resultados conferidos à mão.
- [ ] Preservar consumo original, autoria, datas, fator, versão, valor e resultado. Reproduzir o cálculo original mesmo após disponibilizar outro fator. Os mecanismos completos de revisão, cancelamento, idempotência de 24 horas e snapshot da rede continuavam para as entregas posteriores.
- [ ] QA publica `docs/rastreabilidade.md` e `docs/relatorio-testes-v1.md` no CarbonTrace, identificando executados, aprovados, reprovados, pulados, cobertura e falhas. Registros `docs/bugs/BUG-xxx.md` devem apontar para as issues responsáveis.
- [ ] O CI executa lint, build e testes, e o merge com falha é bloqueado. A revisão do PR é feita por outra pessoa. O pipeline completo de produção pertence aos marcos posteriores.
- [ ] PO registra as revisões S3 e S4 quando realizadas, confere a matriz, testa o fluxo pessoalmente e prepara demonstração de cinco a dez linhas, incluindo um erro.
- [ ] DevOps fornece estimativa e faturamento com premissas e data. PO confere gasto acumulado até US$ 5. Excesso exige justificativa e ações em `docs/finops` na aplicação e apresentação ao tutor.
- [ ] Dashboard, PDF e CSV permanecem obrigatórios no MVP, mas não impedem o aceite do núcleo desse recorte histórico.

## N/A e aceite

Marcar um item como não aplicável exige justificativa e revisão explícita. N/A não substitui falha, teste pulado ou requisito ainda pendente. Uma mudança documental deve comprovar sua própria coerência e validação, sem simular testes de funcionalidades não implementadas.

O responsável pelo produto aprovou o recorte registrado no ADR-008. O aceite de uma entrega e a aprovação dos marcos dependem das evidências e do processo com o tutor. As etapas TODO no workflow deste repositório não comprovam testes ou segurança da aplicação.
