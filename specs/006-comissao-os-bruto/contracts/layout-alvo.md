# Layout alvo (formato detalhado)

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

Medidas em twips, início / largura. Retrato. "Variante" confirmada pelo responsável em 2026-12-23 e aplicada; "Base" fica como referência.

| Coluna | Cabeçalho | Linha | Total | Base | Variante |
|---|---|---|---|---|---|
| Documento | Text20 | DocNumero | - | 60 / 957 | igual |
| Emissão | Text21 | DocEmissao | - | 1017 / 978 | igual |
| Cliente | Text6 | DocCliente | - | 1995 / 1950 | 1995 / 2700 |
| Total Produtos | Text23 | DocProdutos | VendProdutos | 3945 / 1125 | 4695 / 1125 |
| Total Serviços | TextTotalServicos | DocServicos | VendServicos | 5070 / 1125 | 5820 / 1125 |
| (vão onde era Custo) | - | - | - | 6195 / 750 | não existe |
| Desconto | Text16 | DocDescontoCampo | SomadeValorDesconto1 | 6945 / 915 | igual |
| Total Geral | TextTotalGeral (7848) | DocTotalGeralCampo | VendTotalGeral | 7860 / 1020 | igual |
| % Comissão | Text18 | DocPercentualCampo | - | 8868 / 915 | igual |
| Vl. Comissão | Text12 | DocComissaoCampo | TotalComissao1 | 9783 / 1227 | igual |
| Rótulo "Total:" | - | - | Text24 | 1017 / 2928 | 60 / 4635 |

**Removidos**: Text10, DocCustoCampo, SomadeValorCusto1, Text13, DocLiquidoCampo, SomadeValorTotal1.

**Inalterado**: fórmulas existentes, seções e supressões, fundo zebrado, seção de itens (suprimida), cabeçalho, título, logo, Simplificado, Resumo Geral.

**Altura do total do vendedor** (GroupFooterSection2): 626, para separar os vendedores (ajuste pedido em 2026-12-23; antes 286).
