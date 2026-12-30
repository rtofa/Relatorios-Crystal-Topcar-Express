# Data Model

Fonte única: tabela `comissoes`, um registro por item e vendedor. Nenhum campo novo.

## Vendedor
| Campo | Uso |
|---|---|
| `funcionario_id` | grupo externo |
| `funcionario_razao_social` | cabeçalho e total |

## Documento (dentro do vendedor)
| Campo | Regra |
|---|---|
| `documento` | inteiro; grupo interno; identifica o documento (informação do usuário) |
| `data_emissao` | exibido |
| `pessoa_razao_social` | exibido como Cliente; cortado se não couber |

## Item
| Campo | Regra |
|---|---|
| `eh_servico` | 0 = produto, 1 = serviço, outro não soma; não aceita nulo no banco |
| `valor_total_com_rateio` | Valor Venda; base de Total Produtos e Total Serviços |
| `valor_total` | base do Liquido |
| `custo_informado`, `preco_compra` | Custo: o informado se > 0, senão o preço de compra |
| `valor_desconto_item`, `valor_desconto_rateio` | Desconto |
| `percentual_comissao` | % e comissão |

## Relações
Vendedor 1-N Documento 1-N Item. O mesmo `documento` pode aparecer em mais de um vendedor.
