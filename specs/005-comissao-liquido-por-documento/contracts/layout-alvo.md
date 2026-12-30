# Contrato de layout: modo detalhado

Retrato. Posições e larguras em twips.

| Coluna | Esquerda | Largura | Linha do documento | Total do vendedor |
|---|---|---|---|---|
| Documento | 60 | 957 | `documento` | rótulo "Total: id - nome" (1017, largura 2928) |
| Emissão | 1017 | 978 | `data_emissao` | - |
| Cliente | 1995 | 1950 | `pessoa_razao_social` | - |
| Total Produtos | 3945 | 1125 | `@DocTotalProdutos` | `@VendedorTotalProdutos` |
| Total Serviços | 5070 | 1125 | `@DocTotalServicos` | `@VendedorTotalServicos` |
| Custo | 6195 | 750 | `@DocCusto` | soma atual |
| Desconto | 6945 | 915 | `@DocDesconto` | soma atual |
| Liquido | 7860 | 1020 | `@DocLiquido` | soma atual |
| % Comissão | 8868 | 915 | `@DocPercentual` | - |
| Vl. Comissão | 9783 | 1227 | `@DocComissao` | `@TotalComissao` |

## Regras
- `@DocPercentual`: o percentual único do documento; se variar, comissão / Liquido x 100; 0,00 se Liquido for zero.
- Seções do novo grupo: cabeçalho sempre suprimido (só conta documentos para o zebrado); rodapé suprimido no Simplificado.
- Detail sempre suprimida.
- Simplificado, ResumoGeral, cabeçalho de página e rodapé: inalterados.
