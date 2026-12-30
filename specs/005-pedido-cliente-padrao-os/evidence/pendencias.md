# Pendências para o pessoal responsável (feature 005)

Itens do `OrdemServicoCliente.rpt` (modelo) que NÃO têm campo equivalente na fonte de dados do `PedidoCliente.rpt` (base). Para cada um: nome sugerido do campo, o que ele alimenta e as siglas afetadas. Nada foi inventado nem derivado de outro campo (research.md R4). Os IDs C/F/B/H apontam para `levantamento.md`.

A tabela `documento` da base tem 79 campos; a do modelo tem 517. O modelo usa 20 campos de banco; 12 existem na base e 8 faltam.

## 1. Campos de banco que faltam na base

| Campo no modelo | ID | Nome sugerido na fonte do pedido | O que alimenta no modelo | Siglas e totais afetados |
|---|---|---|---|---|
| `documento.custo_item` | C-04 | custo unitário do item | custo unitário, quando o item é produto (`servico = 0`) ou serviço com custo informado | V.C.U., V.C.T., L.B.$, L.B.%, Lucratividade, Ticket Médio S/Lucro |
| `documento.valor_custo_ultima_compra` | C-12 | custo da última compra | custo do serviço sem custo informado, e o custo no resumo de Ticket Médio por Veículo | V.C.U., V.C.T., L.B.$, L.B.% |
| `documento.valor_desconto_rateio` | C-13 | desconto do item rateado | desconto por item; V.V.T. = valor total menos esse desconto | DESC., V.V.T., Total Geral Líquido, Total Descontos, Ticket Médio S/Venda |
| `documento.valor_total_com_rateio` | C-15 | valor total do item com rateio | soma por grupo no rodapé do formato simplificado | V.V.T. (simplificado) |
| `documento.servico` | C-10 | indicador produto/serviço (0 ou 1) | separação produto x serviço (custo, código, totais). A base tem `tipo_item`, mas o dicionário de valores é desconhecido (D-02) | Total Produtos, Total Serviços, Total Geral Bruto, Total Descontos |
| `documento.pessoa_id` | C-07 | id da pessoa (cliente) do documento | chave do grupo e das somas por grupo. A base usa `cliente_id` (D-01) | grupo por cliente, L.B.% do subtotal |
| `documento.veiculo_placa` | C-18 | placa do veículo | contagem de veículos e Ticket Médio por veículo | V.P.A., V.P.V., M.P.V., Q.V.A., Ticket Médio (por placa), Total de Veículos |
| `documento.veiculo_modelo` | C-17 | modelo do veículo | cabeçalho do grupo no resumo por veículo | resumo Ticket Médio Veículo |

Exemplo de uso (do próprio `.rpt`, sem dados de cliente):
- `@CustoUnitario`: se `servico = 0` usa `custo_item`; se `servico = 1` e `custo_item > 0` usa `custo_item`; se `servico = 1` e `custo_item = 0` usa `valor_custo_ultima_compra`; senão 0.
- `@ValorTotalComRateio`: `valor_total - valor_desconto_rateio`, tratando nulos como 0.

## 2. Itens estruturais que dependem de decisão ou de trabalho no designer

| Item | IDs | Situação |
|---|---|---|
| Subrelatórios Resumo Condição de Pagamento, Resumo Atendente, Resumo por Situação, Resumo Ticket Médio Veículo e SubOcultar | B-01 a B-05 | A base não tem subrelatórios. Ver D-03 (opção A recomendada: PENDENTE). |
| Gráficos de ranking (condição de pagamento, atendente, situação) | H-01 a H-03 | Vivem dentro dos subrelatórios. Ver D-03 e D-11. |
| Seções de rodapé do relatório (`ReportFooterSection1`, `2`, `3`, `4`, `5`, `6`) | S-10 a S-15 | Não existem na base. Dependem de D-03 (resumos) e dos campos acima (Resumo Geral). |

## 3. O que foi aplicado no PedidoCliente_NOVO.rpt (campos que a base já tem)

Aplicado e validado (`implement-pedido-log.md`, `comparacao-valores.md`):
- Página A4 paisagem com margens do modelo; cabeçalho de página com logo (`Imagens.Logotipo`) e nome da empresa (`{@Empresa}`) parametrizáveis, Data Inicial/Final, número de página, título "Relatório de Pedido Agrupado por Cliente" (T-01) e legenda só com as siglas aplicadas (DOC., V.V.U.).
- Formato detalhado: Cod. - Produto (`produto_id`, `nome_produto`), DOC. (`id`), QTD. (`quantidade`), V.V.U. (`valor_unitario`) e Vl. Total (`valor_total`, coluna da base mantida com o rótulo original, não é o V.V.T.); grupo por cliente (`cliente_id`, D-01) com subtotal de QTD. e de Vl. Total; Totalizadores de QTD. e Vl. Total; Total de Pedidos (Total Vendas do modelo, `DistinctCount(id)`).
- Formato simplificado: Cod. - Cliente, QTD. e Vl. Total por cliente e Totalizadores.
- Rodapé de página com data/hora e `{@NomeAplicativo}` ("M8 Sistemas", D-13). Fontes e alinhamentos copiados dos objetos equivalentes do modelo.
- Removidas (D-06a): colunas ICMS, COFINS e PIS. Não replicados (D-05): os 3 objetos "Verdadeiro".

## 4. Onde cada campo faltante seria usado no layout do NOVO

As colunas ficam na grade do modelo (posições em twips), com espaço vazio onde o item está PENDENTE, para encaixar sem refazer o layout:

| Posição no layout | Coluna / item PENDENTE | Campo que falta | Onde também aparece |
|---|---|---|---|
| 6840 (largura 1320) | V.C.U. | `custo_item`, `valor_custo_ultima_compra` | linha de detalhe e legenda |
| 8160 (1320) detalhado / 9480 simplificado | V.C.T. | `custo_item`, `valor_custo_ultima_compra`, `servico` | detalhe, subtotal do cliente, linha do cliente no simplificado, Totalizadores |
| 9480 detalhado / 10800 simplificado | DESC. | `valor_desconto_rateio` | detalhe, subtotal, simplificado, Totalizadores |
| 12240 (1440) | V.V.T. (hoje "Vl. Total" da base) | `valor_desconto_rateio`, `valor_total_com_rateio` | detalhe, subtotais, Totalizadores |
| 13680 (1320) | L.B.$ | custos + desconto rateado | detalhe, subtotal, simplificado, Totalizadores |
| 15000 (1320) | L.B.% | custos + desconto rateado | detalhe, subtotal, simplificado, Totalizadores |
| Rodapé "Resumo Geral" (ReportFooterSection3) | Total Produtos, Total Serviços, Total Geral Bruto/Líquido, Total Descontos, Lucratividade, Ticket Médio S/Lucro e S/Venda, TOTAL DE VEÍCULOS | `servico`, `valor_desconto_rateio`, custos, `veiculo_placa` | Resumo Geral |
| Rodapé (subrelatórios) | Resumo por Condição de Pagamento, por Atendente (Vendedor), por Situação e Ticket Médio por Veículo, com os 3 gráficos | Situação e Condição de Pagamento existem na base (`status`, `condicao_pagamento_*`, `vendedor_*`), mas os subrelatórios e gráficos precisam ser criados no designer (D-03/D-11); veículo depende de `veiculo_placa`/`veiculo_modelo` | fim do relatório |
| Legenda (caixa do cabeçalho) | Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., V.C.U., V.C.T., V.V.T., L.B.$, L.B.%, DESC. | os mesmos campos acima | cabeçalho de todas as páginas |

## 5. Itens do pedido original que continuam PENDENTES

L.B.$, L.B.%, V.C.T., V.C.U., DESC., V.V.T., Ticket Médio (S/Lucro, S/Venda e por placa), Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S./Ranking por situação (subrelatório e gráfico), resumos por condição de pagamento e por atendente com ranking. Total Vendas foi aplicado como "Total de Pedidos". Para o responsável: com os campos da seção 1 na fonte de dados do pedido, os itens acima podem ser adicionados na grade indicada na seção 4.
