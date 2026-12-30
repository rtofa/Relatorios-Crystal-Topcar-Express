# Research: comissão O.S. CARTECH

Levantamento e protótipo de 2026-12-30, sobre cópias fora do repositório. Origens conferidas depois, com o mesmo hash:

- `ComissaoOrdemServicoBruto.rpt`: `d23899dd9c8cece810df33bfc072a2eb58908daebca4b58fd98461757b968ec3`
- `ComissaoOrdemServicoDocumentoBruto.rpt`: `0124543e7a1e3b748b16dfbe3669c503c9aef677dec4bd44a32f343a5c6ddb39`

## D1. Versão por vendedor: só quatro fórmulas

**Decision**: `@ItemProduto` e `@ItemServico` passam a usar `valor_total_bruto`; `@DocTotalGeral` e `@VendedorTotalGeral` subtraem o desconto.

**Rationale**: as colunas e o visual já são os do padrão. Simplificado e Resumo Geral já calculam a comissão pela mesma regra.

**Alternatives considered**: campos e colunas novos, desnecessários.

## D2. Versão por documento: alterar a cópia, não derivar da outra

**Decision**: alterar a cópia do `DocumentoBruto`, reaproveitando seus objetos nas posições da versão por vendedor.

**Rationale**: preserva o Simplificado e o Resumo Geral próprios desse relatório, como a spec pede.

**Alternatives considered**: partir da versão por vendedor e renomear; traria o Simplificado e o Resumo Geral dela, com Custo e Liquido, que a origem não tem.

## D3. Totais correntes existentes

Produtos e serviços da origem são totais correntes com condição `eh_servico = 0` e `eh_servico = 1`, reiniciados por documento ou por vendedor, sobre `valor_total_bruto`. Já são o valor antes do desconto e são mantidos.

A comissão são três totais correntes sobre o valor gravado (`valor_comissao`), mais dois no Resumo Geral e uma soma no rodapé do simplificado.

**Decision**: trocar o campo somado pelos totais correntes para a fórmula nova `@ItemComissao` e trocar a soma do rodapé por um campo com `Sum({@ItemComissao})`.

**Rationale**: nenhuma posição ou formato muda no Simplificado nem no Resumo Geral.

## D4. Agrupamento pelo número do documento

**Decision**: o segundo grupo passa de `documento_fiscal_id` para `documento`, como no padrão.

**Rationale**: os totais correntes acompanham o grupo alterado (conferido: 67 linhas com os valores esperados).

## D5. Desconto entra uma vez

**Decision**: Total Geral = produtos brutos + serviços brutos - (desconto do item + desconto rateado).

Comissão: (`valor_total` - custo) x percentual, igual ao `Liquido_NOVO`; não usa o desconto uma segunda vez.

## D6. Valor Venda no relatório por documento: menos o desconto

**Decision** (responsável, 2026-12-30): "Valor Venda" do Simplificado, do Resumo Geral e o rodapé "Valor Total" passam a subtrair o desconto. Os campos somados são trocados por fórmulas na mesma posição e formato.

**Rationale**: sem isso, o Resumo Geral diferia do Total Geral, na mesma página, pelo valor do desconto (no protótipo, 11.391,26 contra 11.291,23).

**Alternatives considered**: manter como na origem, recusado.

A versão por vendedor não precisa disso: seu Resumo Geral já usa o valor com desconto.

## D7. Limites conhecidos

- Se `valor_total_bruto` - desconto não for igual a `valor_total` nos dados reais, o Total Geral e a base da comissão não conversam. Só dá para conferir com dados da CARTECH.
- Desconto de item que não é produto nem serviço é subtraído sem que o item some nas colunas (mesmo comportamento da versão por vendedor).
- Na versão por documento, o Simplificado e o Resumo Geral somam ainda itens que não são produto nem serviço, como na origem; havendo item assim, diferem do detalhado por ele.
- Nome de cliente longo continua cortado na largura da coluna.

## D8. Protótipo: resultado

Dados fictícios (`mkcartech.py`): 2 vendedores, 67 documentos, desconto de item e rateado, devolução, total negativo, percentuais diferentes no mesmo documento, valor gravado de comissão 999,99 para denunciar uso indevido.

| Conferência | Resultado |
|---|---|
| Linhas e totais de produtos, serviços, desconto, total geral e comissão, nas duas versões | iguais ao esperado |
| Linhas e totais das duas versões entre si | idênticos |
| Por vendedor: Simplificado e Resumo Geral contra a origem | idênticos |
| Por documento: valor venda e comissão no Simplificado, Resumo Geral e rodapé | iguais ao detalhado |
| Valor gravado de comissão em algum PDF CARTECH | não aparece |
| Visual do detalhado por documento (2 páginas) | colunas alinhadas, zebrado, espaço entre vendedores |

Não conferido no protótipo: conexão e estrutura contra a origem, visual do Simplificado, filtro preenchido e dados reais.
