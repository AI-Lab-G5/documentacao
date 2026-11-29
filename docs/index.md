# CarbonTrace: documentação do MVP

O CarbonTrace é uma plataforma web em desenvolvimento para redes de varejo e franquias registrarem os consumos mensais de suas lojas e calcularem as emissões de gases de efeito estufa associadas. A proposta é reunir os dados das unidades e permitir que cada resultado seja explicado a partir do consumo e do fator de emissão utilizados.

Este site reúne o produto previsto, seus requisitos, decisões técnicas e evidências disponíveis. O código da aplicação está no repositório [CarbonTrace](https://github.com/AI-Lab-G5/CarbonTrace).

## Por onde começar

| Assunto | Leitura |
| --- | --- |
| Problema, público e jornadas | [Visão do produto](visao-de-produto.md) |
| Hipóteses e pesquisa com clientes | [Validação do problema](validacao/validacao-problema-e-defensibilidade.md) |
| Prioridades e critérios de aceite | [Backlog MoSCoW](backlog/MoSCoW.md) |
| Capacidades encontradas e diferenças para o planejado | [Rastreabilidade](backlog/rastreabilidade.md) |
| Escolhas técnicas e suas razões | [Decisões arquiteturais](adr/README.md) |
| Operações e dados do contrato pretendido | [Guia da API](api/README.md) e [OpenAPI](api/openapi.yaml) |
| Condições para concluir uma entrega | [Definition of Done](definition-of-done.md) |
| Demonstração, evidências e pendências do CP2 | [Conferência do PO](backlog/aceite-cp2-po.md) |
| Consolidação, homologação e aceite do CP4 | [Aceite do CP4](backlog/aceite-cp4-po.md) |

## Recorte do MVP

As cinco jornadas previstas cobrem organizar lojas e fontes, informar consumos mensais, calcular e explicar emissões, acompanhar a rede e compartilhar resultados em PDF e CSV. O recorte abrange eletricidade comprada, diesel e gasolina de frota própria e GLP estacionário, nos Escopos 1 e 2.

!!! note "Situação da implementação"
    Os documentos distinguem requisitos planejados de funcionalidades verificadas. Consulte a [rastreabilidade](backlog/rastreabilidade.md) e as [evidências do checkpoint](backlog/aceite-cp2-po.md) para avaliar a implementação. A publicação deste site não comprova aceite ou homologação do produto.

## Colaboração

Consulte [como contribuir](contribuir.md) para instalar o MkDocs, visualizar o site localmente, validar alterações e configurar a publicação.
