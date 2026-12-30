# Data Model: comissão O.S. CARTECH

Todos os campos são de `comissoes` e já existem nas origens.

## Item (registro)

| Campo | Uso |
|---|---|
| `funcionario_id`, `funcionario_razao_social` | grupo do vendedor |
| `documento` | grupo do documento |
| `data_emissao`, `pessoa_razao_social` | Emissão, Cliente |
| `eh_servico` | 0 = produto, 1 = serviço |
| `valor_total_bruto` | produtos e serviços antes do desconto |
| `valor_desconto_item`, `valor_desconto_rateio` | desconto |
| `valor_total` | base da comissão (com desconto) |
| `custo_informado`, `preco_compra` | custo: o informado, se maior que zero; senão o de compra |
| `percentual_comissao` | percentual |

`valor_comissao` (gravado) deixa de ser usado nas cópias.

## Documento do vendedor (uma linha)

| Coluna | Regra |
|---|---|
| Total Produtos | soma de `valor_total_bruto` com `eh_servico = 0` |
| Total Serviços | soma de `valor_total_bruto` com `eh_servico = 1` |
| Desconto | soma de desconto do item + rateado, de todos os itens do documento |
| Total Geral | Total Produtos + Total Serviços - Desconto (pode ser negativo) |
| % Comissão | o percentual, se único no documento; senão média ponderada pela base; 0 se a base somar zero |
| Vl. Comissão | soma de (`valor_total` - custo) x percentual / 100 |

## Total do vendedor

Soma das linhas; sem % Comissão.

## Simplificado e Resumo Geral (versão por documento)

| Coluna | Regra |
|---|---|
| Valor Venda | soma de `valor_total_bruto` de todos os itens - desconto |
| Valor Comissão | soma de (`valor_total` - custo) x percentual / 100 |
