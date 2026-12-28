# Calculo manual (T029) - feito a partir de `testdata-pedido.json` (dados fictícios), nunca do PDF de exemplo

Regra: Vl. Total do item = QTD x V.V.U. (valor_total da base); subtotal por cliente = soma dos itens; Totalizadores = soma geral.

| Cliente | Soma QTD. | Soma Vl. Total |
|---|---|---|
| 3 - CLIENTE TESTE TRES | 5,50 | 300,00 |
| 7 - CLIENTE TESTE SETE | 6,00 | 341,25 |
| 9 - CLIENTE TESTE NOVE | 1,00 | 1.234,56 |
| **Totalizadores** | **12,50** | **1.875,81** |

Total de Pedidos (Total Vendas do modelo, DistinctCount de documento.id): documentos distintos 201, 202, 203, 204, 205 = **5**.
