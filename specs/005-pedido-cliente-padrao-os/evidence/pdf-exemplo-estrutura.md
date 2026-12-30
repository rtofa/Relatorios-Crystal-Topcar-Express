# Estrutura do PDF de exemplo (T009) - somente forma, sem números nem nomes

Arquivo: `REFERENCIAS\59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf` (SHA-256 `17F843870A42FA7F77FEF92DE8EEF80ADABBBEAA5BD8ECEF8EF46829ED492980`, igual ao do plan.md; não commitado). Leitura com `pypdf`, em 2026-12-28. 5 páginas, A4 paisagem (841 x 595 pt). O conteúdo (empresa, cliente, atendente, valores) NÃO é copiado para estes documentos; serve só para conferir estrutura e formato (FR-018).

| Página | Elementos estruturais conferidos | Corresponde a |
|---|---|---|
| Todas | nome da empresa; "Data Inicial:" e "Data Final:" com duas datas; "Página: N de M"; título "Relatório de Ordem de Serviço Agrupado por Cliente"; legenda de 13 siglas (Q.V.A., V.P.V., V.P.A., M.P.V., V.V.T., L.B.%, Q.D.S., L.B.$, DESC., V.V.U., DOC., V.C.U., V.C.T.); rodapé com data e hora | `PageHeaderSection2` (S-02), `TSection3` (S-16), T-01 a T-03 |
| 1 | "Relatório Completo/Detalhado"; colunas L.B.%, L.B.$, V.V.T., V.V.U., DESC., V.C.T., V.C.U., QTD., DOC., Cod. - Produto; cabeçalho do grupo "Cliente : <id> - <nome>"; linhas de detalhe; "Subtotal <cliente>"; linha "Totalizadores"; texto solto "Verdadeiro" | `PageHeaderSection1` (S-03), `GroupHeaderSection1` (S-05), `TSection4` (S-06), `GroupFooterSection2` (S-07), `TSection7` (S-09), D-05 |
| 2 | "RESUMO CONDIÇÃO DE PAGAMENTO" com colunas COND. DE PAGAMENTO, ID, V.V.T., DESC., V.C.T., L.B.$, L.B.%; Totalizadores; gráfico "Ranking por Condição de Pagamento" | subrelatório B-02, gráfico H-02 |
| 3 | "RESUMO POR ATENDENTES" com ATENDENTE, ID, Q.V.A, V.P.A, V.P.V, M.P.V e as colunas financeiras; Totalizadores | subrelatório B-01 |
| 4 | "RESUMO POR SITUAÇÃO" com SITUAÇÃO-ID, Q.D.S e as colunas financeiras; Totalizadores; gráfico "Ranking Por Situação" (eixo "Total de Venda Orçada %") | subrelatório B-04, gráfico H-03 |
| 5 | "RESUMO GERAL": Ticket Médio P/Lucro, S/Venda e S/Lucro; Lucratividade; Total Vendas (Orçadas); Total Veículos; Total Geral Líquido; Total Descontos; Total Geral Bruto; Total Serviços; Total Produtos; rótulos "VALOR GERAL", "TOTAL ORÇADO", "TOTAL DE VEICULOS" | `ReportFooterSection3` (S-15), B-03, T-04 a T-06 |

Conferência cruzada com o `.rpt` (levantamento): todas as seções, rótulos e colunas acima existem no modelo; o exemplo só mostra o formato detalhado (o simplificado existe no modelo, D-08). O PDF tem Ticket Médio com três linhas; o `.rpt` tem `@TicketMedioLucroOS` (S/Lucro), `@TicketMedioVendaOS` (S/Venda) e `@TicketMedioVenda`/`@TicketMedioLucro` (por placa).
