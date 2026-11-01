# ADR-006: Idempotência e identificação de lançamentos e cálculos

Este registro define como reenviar uma operação sem duplicar consumos e como impedir que uma correção apague outra feita por alguém da mesma empresa.

## Status

Registro original proposto em 16/10/2026, atribuído ao Tech Lead do Grupo 05. Revisado em 23/10 pelo [ADR-008](ADR-008-recorte-crud.md), mantendo a prevenção de duplicatas sem exigir IDs derivados de SHA-256. O código usa sobrescrita por chave de negócio e ainda diverge do histórico planejado, conforme a [rastreabilidade](../backlog/rastreabilidade.md).

## Contexto

Se a rede cair depois de o funcionário salvar um consumo, ele pode tentar novamente sem saber que a primeira operação foi concluída. A repetição não pode criar outro consumo e duplicar o total da loja. Essa propriedade é chamada de **idempotência**.

Outro caso é a edição simultânea. Duas pessoas abrem a revisão 1. Uma salva a revisão 2. A outra precisa ser avisada antes de substituir o trabalho recente usando dados desatualizados.

## Decisão

Identificar o lançamento pela combinação de empresa, loja, fonte e competência, o mês de referência. Deve existir um lançamento lógico para essa chave. Tentar criar outro retorna HTTP 409 e orienta corrigir o existente. A chave continua reservada depois de cancelar. A identificação não muda na correção.

Usar `Idempotency-Key` nas escritas, com janela de 24 horas e escopo composto por empresa, usuário, operação e recurso. A mesma chave com os mesmos dados normalizados retorna a resposta e o ID anteriores, sem nova revisão. Reutilizar a chave com outros dados retorna HTTP 409. Comparar os campos e guardar a referência à operação não exige hash ou canonicalização criptográfica.

Correção e cancelamento exigem motivo e número da revisão-base. Uma transação verifica a revisão vigente, cria outra revisão e atualiza a referência para ela. Se a base estiver desatualizada, retornar HTTP 409. Consultar a idempotência antes de validar a base permite reconhecer uma operação já concluída e aceitar seu reenvio sem criar revisão adicional.

Cálculos utilizam IDs opacos e referências explícitas a revisões e fatores. Reenviar a criação deve retornar o cálculo anterior. Uma execução diferente pode criar outro snapshot. O dashboard seleciona um snapshot por vez, sem somar versões distintas do mesmo cálculo. Reproduzir um snapshot não cria revisão de consumo nem troca o fator.

Alternativas descartadas:

- **Desabilitar apenas o botão de salvar:** não cobre repetição por rede nem chamadas diretas à API.
- **Criar outro documento a cada tentativa:** pode duplicar consumo sem mudança real.
- **Sobrescrever o registro vigente:** perde a origem e não protege duas edições concorrentes.
- **Exigir hash como identidade:** adiciona regras de serialização desnecessárias para o controle transacional e as referências pretendidas.

O [recorte histórico de entrega](../backlog/MoSCoW.md#recorte-de-aceite-do-cp2--01112026) previa prevenção básica de duplicatas antes da janela de 24 horas e do controle concorrente completo. Isso não transforma sobrescrita em histórico nem dispensa os critérios restantes do MVP.

## Consequências

O funcionário pode repetir uma operação com segurança e receber um conflito quando tentar corrigir dados antigos. A implementação precisa guardar chaves e respostas, controlar a janela e manter transações coerentes.

Testar repetição com os mesmos dados, chave reutilizada com outros dados, base desatualizada e isolamento das chaves entre empresas. Incluir empresa, usuário e recurso no escopo evita que uma operação interfira em outra.

Reavaliar a estratégia se houver operações assíncronas, importações ou necessidade demonstrada de deduplicação por conteúdo entre sessões. Preservar IDs e histórico existentes durante a evolução.
