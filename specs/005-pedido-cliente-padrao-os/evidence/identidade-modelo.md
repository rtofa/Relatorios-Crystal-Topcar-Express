SEC TSection6 kind=ReportHeader suppress=True
SEC PageHeaderSection2 kind=PageHeader suppress=False
OBJ PageHeaderSection2|Logotipo1|BlobFieldObject|supp=False|
OBJ PageHeaderSection2|Empresa1|FieldObject|supp=False|
  FIELD {@Empresa}
OBJ PageHeaderSection2|Empresa2|FieldObject|supp=False|
  FIELD {@Empresa}
OBJ PageHeaderSection2|Text9|TextObject|supp=False|{@DataFim}
OBJ PageHeaderSection2|Text8|TextObject|supp=False|{@DataInicio}
OBJ PageHeaderSection2|Text12|TextObject|supp=False|PageNumber de TotalPageCount
OBJ PageHeaderSection2|Text4|TextObject|supp=False|Data Final: 
OBJ PageHeaderSection2|Text3|TextObject|supp=False|Data Inicial: 
OBJ PageHeaderSection2|Text5|TextObject|supp=False|Página: 
OBJ PageHeaderSection2|Text14|TextObject|supp=False|Relatório de Ordem de Serviço Agrupado por Cliente
OBJ PageHeaderSection2|Box1|BoxObject|supp=False|
OBJ PageHeaderSection2|Text54|TextObject|supp=False|Q.V.A.    =    Qtde Venda Por          		Atendente


OBJ PageHeaderSection2|Text50|TextObject|supp=False|V.P.V.    =    Venda Por Veiculo
V.P.A.    =    Veiculo por Atendente
M.P.V.   =    Media Por Veiculo

OBJ PageHeaderSection2|Text7|TextObject|supp=False|V.V.T.    =    Valor Venda Total
L.B.%   =     Lucro Bruto Percentual
Q.D.S.   = Qtde Doc. Por Situação
OBJ PageHeaderSection2|Text30|TextObject|supp=False|L.B.$     = Lucro Bruto Valor
DESC.    =    Desconto
V.V.U.  =    Valor Venda Unitario

OBJ PageHeaderSection2|Text29|TextObject|supp=False|DOC.   = Documento	               
V.C.U.   = Valor Custo Unitário	
V.C.T.     =       Valor Custo Total 	
		

SEC PageHeaderSection1 kind=PageHeader suppress=False
OBJ PageHeaderSection1|Line11|LineObject|supp=False|
OBJ PageHeaderSection1|Line1|LineObject|supp=False|
OBJ PageHeaderSection1|Text24|TextObject|supp=False|Relatório Completo/Detalhado
OBJ PageHeaderSection1|Text23|TextObject|supp=False|L.B. %

OBJ PageHeaderSection1|Text17|TextObject|supp=False|L.B.$

OBJ PageHeaderSection1|Text28|TextObject|supp=False|V.V.T.
OBJ PageHeaderSection1|Text16|TextObject|supp=False|V.V.U.
OBJ PageHeaderSection1|Text20|TextObject|supp=False|DESC.

OBJ PageHeaderSection1|Text6|TextObject|supp=False|V.C.T.

OBJ PageHeaderSection1|Text27|TextObject|supp=False|V.C.U.
OBJ PageHeaderSection1|Text25|TextObject|supp=False|QTD.
OBJ PageHeaderSection1|Text18|TextObject|supp=False|DOC.
OBJ PageHeaderSection1|Text21|TextObject|supp=False|        Cod.  -   Produto
OBJ PageHeaderSection1|cabpagamento1|FieldObject|supp=True|
  FIELD {@cabpagamento}
SEC PageHeaderSection3 kind=PageHeader suppress=False
OBJ PageHeaderSection3|Line10|LineObject|supp=False|
OBJ PageHeaderSection3|Line3|LineObject|supp=False|
OBJ PageHeaderSection3|Text15|TextObject|supp=False|Relatório Simplificado/Resumido
OBJ PageHeaderSection3|Text46|TextObject|supp=False|L.B. %

OBJ PageHeaderSection3|Text45|TextObject|supp=False|L.B.$

OBJ PageHeaderSection3|Text44|TextObject|supp=False|V.V.T.
OBJ PageHeaderSection3|Text35|TextObject|supp=False|DESC.

OBJ PageHeaderSection3|Text34|TextObject|supp=False|V.C.T.

OBJ PageHeaderSection3|Text32|TextObject|supp=False|QTD.
OBJ PageHeaderSection3|Text10|TextObject|supp=False|    Cod.  -   Cliente
OBJ PageHeaderSection3|cabpagamento3|FieldObject|supp=True|
  FIELD {@cabpagamento}
SEC GroupHeaderSection1 kind=GroupHeader suppress=False
OBJ GroupHeaderSection1|Text1|TextObject|supp=False|Cliente : {documento.pessoa_id}  -  {documento.cliente_razao_social}
SEC TSection4 kind=Detail suppress=False
OBJ TSection4|MargemPercentual1|FieldObject|supp=False|
  FIELD {@MargemPercentual}
OBJ TSection4|MargemValorUnitario1|FieldObject|supp=False|
  FIELD {@MargemValorUnitario}
OBJ TSection4|valorunitario1|FieldObject|supp=False|
  FIELD {documento.valor_unitario}
OBJ TSection4|CustoTotalUnitario1|FieldObject|supp=False|
  FIELD {@CustoTotalUnitario}
OBJ TSection4|CustoUnitario1|FieldObject|supp=False|
  FIELD {@CustoUnitario}
OBJ TSection4|quantidade1|FieldObject|supp=False|
  FIELD {documento.quantidade}
OBJ TSection4|Text26|TextObject|supp=False| -
OBJ TSection4|nomeproduto2|FieldObject|supp=False|
  FIELD {documento.nome_produto}
OBJ TSection4|DescontoItem1|FieldObject|supp=False|
  FIELD {@DescontoItem}
OBJ TSection4|CodigoProdServ1|FieldObject|supp=False|
  FIELD {@CodigoProdServ}
OBJ TSection4|Line9|LineObject|supp=False|
OBJ TSection4|nrdocumento1|FieldObject|supp=False|
  FIELD {documento.id}
OBJ TSection4|valortotalcomrateio1|FieldObject|supp=False|
  FIELD {@ValorTotalComRateio}
SEC GroupFooterSection2 kind=GroupFooter suppress=False
OBJ GroupFooterSection2|TotalMargemPercentual1|FieldObject|supp=False|
  FIELD {@TotalMargemPercentual}
OBJ GroupFooterSection2|SomadeMargemValorUnitario1|FieldObject|supp=False|
  FIELD Sum ({@MargemValorUnitario}, {documento.pessoa_id})
OBJ GroupFooterSection2|SomadeCustoTotalUnitario1|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.pessoa_id})
OBJ GroupFooterSection2|Somadequantidade1|FieldObject|supp=False|
  FIELD Sum ({documento.quantidade}, {documento.pessoa_id})
OBJ GroupFooterSection2|Text2|TextObject|supp=False|Subtotal  {documento.cliente_razao_social}:  
OBJ GroupFooterSection2|Line5|LineObject|supp=False|
OBJ GroupFooterSection2|Somadevalortotalcomrateio2|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio}, {documento.pessoa_id})
OBJ GroupFooterSection2|SomadeDescontoItem1|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem}, {documento.pessoa_id})
SEC GroupFooterSection1 kind=GroupFooter suppress=False
OBJ GroupFooterSection1|TotalMargemPercentual2|FieldObject|supp=False|
  FIELD {@TotalMargemPercentual}
OBJ GroupFooterSection1|SomadeMargemValorUnitario2|FieldObject|supp=False|
  FIELD Sum ({@MargemValorUnitario}, {documento.pessoa_id})
OBJ GroupFooterSection1|SomadeCustoTotalUnitario2|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.pessoa_id})
OBJ GroupFooterSection1|Somadequantidade2|FieldObject|supp=False|
  FIELD Sum ({documento.quantidade}, {documento.pessoa_id})
OBJ GroupFooterSection1|Text13|TextObject|supp=False| -
OBJ GroupFooterSection1|pessoaid1|FieldObject|supp=False|
  FIELD {documento.pessoa_id}
OBJ GroupFooterSection1|Somadevalortotalcomrateio1|FieldObject|supp=False|
  FIELD Sum ({documento.valor_total_com_rateio}, {documento.pessoa_id})
OBJ GroupFooterSection1|SomadeDescontoItem2|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem}, {documento.pessoa_id})
OBJ GroupFooterSection1|Line8|LineObject|supp=False|
OBJ GroupFooterSection1|pessoarazaosocial1|FieldObject|supp=False|
  FIELD {documento.cliente_razao_social}
SEC TSection7 kind=ReportFooter suppress=False
OBJ TSection7|Text43|TextObject|supp=False|L.B. %

OBJ TSection7|Text41|TextObject|supp=False|L.B.$

OBJ TSection7|Text39|TextObject|supp=False|V.V.T.
OBJ TSection7|Text37|TextObject|supp=False|DESC.

OBJ TSection7|Text36|TextObject|supp=False|V.C.T.

OBJ TSection7|Text22|TextObject|supp=False|QTD.
OBJ TSection7|Text19|TextObject|supp=False|Totalizadores:
OBJ TSection7|Line7|LineObject|supp=False|
OBJ TSection7|TotalMargemPorcentagemGeral1|FieldObject|supp=False|
  FIELD {@TotalMargemPorcentagemGeral}
OBJ TSection7|Line4|LineObject|supp=False|
OBJ TSection7|MáxdeDescontoItem1|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem})
OBJ TSection7|Line6|LineObject|supp=False|
OBJ TSection7|MargemValorTotal1|FieldObject|supp=False|
  FIELD {@RT_MargemValorUnitarioGeral}
OBJ TSection7|CustoUnitarioTotal1|FieldObject|supp=False|
  FIELD {@RT_CustoUnitarioGeral}
OBJ TSection7|QuantidadeTotalGeral1|FieldObject|supp=False|
  FIELD {@RT_QuantidadeTotalGeral}
OBJ TSection7|ValorTotal1|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
SEC ReportFooterSection6 kind=ReportFooter suppress=False
OBJ ReportFooterSection6|Text31|TextObject|supp=False|L.B. %

OBJ ReportFooterSection6|Text33|TextObject|supp=False|L.B.$

OBJ ReportFooterSection6|Text38|TextObject|supp=False|V.V.T.
OBJ ReportFooterSection6|Text40|TextObject|supp=False|DESC.

OBJ ReportFooterSection6|Text42|TextObject|supp=False|V.C.T.

OBJ ReportFooterSection6|Text47|TextObject|supp=False|QTD.
OBJ ReportFooterSection6|Text48|TextObject|supp=False|Totalizadores:
OBJ ReportFooterSection6|Line12|LineObject|supp=False|
OBJ ReportFooterSection6|TotalMargemPorcentagemGeral2|FieldObject|supp=False|
  FIELD {@TotalMargemPorcentagemGeral}
OBJ ReportFooterSection6|Line13|LineObject|supp=False|
OBJ ReportFooterSection6|SomadeDescontoItem3|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem})
OBJ ReportFooterSection6|Line14|LineObject|supp=False|
OBJ ReportFooterSection6|MargemValorUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_MargemValorUnitarioGeral}
OBJ ReportFooterSection6|CustoUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_CustoUnitarioGeral}
OBJ ReportFooterSection6|QuantidadeTotalGeral2|FieldObject|supp=False|
  FIELD {@RT_QuantidadeTotalGeral}
OBJ ReportFooterSection6|VendaUnitarioGeral2|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
SEC ReportFooterSection4 kind=ReportFooter suppress=False
OBJ ReportFooterSection4|Subreport2|SubreportObject|supp=False|
  SUB SubOcultar
SEC SUB:ReportHeaderSection1 kind=ReportHeader suppress=False
OBJ SUB:ReportHeaderSection1|cabpagamento1|FieldObject|supp=False|
  FIELD {@cabpagamento}
SEC SUB:ReportHeaderSection2 kind=ReportHeader suppress=False
SEC SUB:DetailSection1 kind=Detail suppress=False
SEC SUB:ReportFooterSection1 kind=ReportFooter suppress=False
SEC SUB:ReportFooterSection2 kind=ReportFooter suppress=False
SEC ReportFooterSection1 kind=ReportFooter suppress=False
OBJ ReportFooterSection1|ResumoCondicaoPagamento|SubreportObject|supp=False|
  SUB Resumo Condição de Pagamento
SEC SUB:ReportHeaderSection2 kind=ReportHeader suppress=False
SEC SUB:ReportHeaderSection1 kind=ReportHeader suppress=False
OBJ SUB:ReportHeaderSection1|Text46|TextObject|supp=False|L.B. %

OBJ SUB:ReportHeaderSection1|Text45|TextObject|supp=False|L.B.$

OBJ SUB:ReportHeaderSection1|Text44|TextObject|supp=False|V.V.T.
OBJ SUB:ReportHeaderSection1|Text35|TextObject|supp=False|DESC.

OBJ SUB:ReportHeaderSection1|Text34|TextObject|supp=False|V.C.T.

OBJ SUB:ReportHeaderSection1|Text2|TextObject|supp=False|COND. DE PAGAMENTO
OBJ SUB:ReportHeaderSection1|Text3|TextObject|supp=False|ID
OBJ SUB:ReportHeaderSection1|Text1|TextObject|supp=False|RESUMO CONDIÇÃO DE PAGAMENTO
OBJ SUB:ReportHeaderSection1|Text6|TextObject|supp=False|-
OBJ SUB:ReportHeaderSection1|Line2|LineObject|supp=False|
OBJ SUB:ReportHeaderSection1|Line3|LineObject|supp=False|
SEC SUB:GroupHeaderSection1 kind=GroupHeader suppress=False
SEC SUB:DetailSection1 kind=Detail suppress=False
SEC SUB:GroupFooterSection1 kind=GroupFooter suppress=False
OBJ SUB:GroupFooterSection1|condicaopagamentonome1|FieldObject|supp=False|
  FIELD {documento.condicao_pagamento_nome}
OBJ SUB:GroupFooterSection1|Somadevalortotalcomrateio2|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio}, {documento.condicao_pagamento_id})
OBJ SUB:GroupFooterSection1|SomadeCustoTotalUnitario1|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.condicao_pagamento_id})
OBJ SUB:GroupFooterSection1|condicaopagamentoid1|FieldObject|supp=False|
  FIELD {documento.condicao_pagamento_id}
OBJ SUB:GroupFooterSection1|SomadeDescontoItem2|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem}, {documento.condicao_pagamento_id})
OBJ SUB:GroupFooterSection1|Text7|TextObject|supp=False|-
OBJ SUB:GroupFooterSection1|Line1|LineObject|supp=False|
OBJ SUB:GroupFooterSection1|LucroCondicao1|FieldObject|supp=False|
  FIELD {@LucroCondicao}
OBJ SUB:GroupFooterSection1|LucroCondicaoPercentual1|FieldObject|supp=False|
  FIELD {@LucroCondicaoPercentual}
SEC SUB:ReportFooterSection1 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection1|SomadeDescontoItem1|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem})
OBJ SUB:ReportFooterSection1|Line7|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Text43|TextObject|supp=False|L.B. %

OBJ SUB:ReportFooterSection1|Text41|TextObject|supp=False|L.B.$

OBJ SUB:ReportFooterSection1|Text39|TextObject|supp=False|V.V.T.
OBJ SUB:ReportFooterSection1|Text37|TextObject|supp=False|DESC.

OBJ SUB:ReportFooterSection1|Text36|TextObject|supp=False|V.C.T.

OBJ SUB:ReportFooterSection1|Text19|TextObject|supp=False|Totalizadores:
OBJ SUB:ReportFooterSection1|Line6|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Line5|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|TotalMargemCondicao1|FieldObject|supp=False|
  FIELD {@TotalMargemCondicao}
OBJ SUB:ReportFooterSection1|TotalLucroCondicaoPercentual1|FieldObject|supp=False|
  FIELD {@TotalLucroCondicaoPercentual}
OBJ SUB:ReportFooterSection1|VendaUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
OBJ SUB:ReportFooterSection1|CustoTotalGeral1|FieldObject|supp=False|
  FIELD {@RT_CustoTotalGeral}
SEC SUB:ReportFooterSection2 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection2|Ranking_Atendentes|ChartObject|supp=False|
SEC ReportFooterSection2 kind=ReportFooter suppress=False
OBJ ReportFooterSection2|ResumoAtendente|SubreportObject|supp=False|
  SUB Resumo Atendente
SEC SUB:ReportHeaderSection1 kind=ReportHeader suppress=False
SEC SUB:ReportHeaderSection2 kind=ReportHeader suppress=False
OBJ SUB:ReportHeaderSection2|Text46|TextObject|supp=False|L.B. %

OBJ SUB:ReportHeaderSection2|Text45|TextObject|supp=False|L.B.$

OBJ SUB:ReportHeaderSection2|Text44|TextObject|supp=False|V.V.T.
OBJ SUB:ReportHeaderSection2|Text35|TextObject|supp=False|DESC.

OBJ SUB:ReportHeaderSection2|Text34|TextObject|supp=False|V.C.T.

OBJ SUB:ReportHeaderSection2|Text2|TextObject|supp=False|ATENDENTE
OBJ SUB:ReportHeaderSection2|Text3|TextObject|supp=False|ID
OBJ SUB:ReportHeaderSection2|Text1|TextObject|supp=False|RESUMO POR ATENDENTES
OBJ SUB:ReportHeaderSection2|Text6|TextObject|supp=False|-
OBJ SUB:ReportHeaderSection2|Line4|LineObject|supp=False|
OBJ SUB:ReportHeaderSection2|Line2|LineObject|supp=False|
OBJ SUB:ReportHeaderSection2|Text5|TextObject|supp=False|Q.V.A
OBJ SUB:ReportHeaderSection2|Text13|TextObject|supp=False|V.P.A
OBJ SUB:ReportHeaderSection2|Text8|TextObject|supp=False|V.P.V
OBJ SUB:ReportHeaderSection2|Text14|TextObject|supp=False|M.P.V
SEC SUB:GroupHeaderSection1 kind=GroupHeader suppress=False
SEC SUB:DetailSection1 kind=Detail suppress=False
SEC SUB:GroupFooterSection1 kind=GroupFooter suppress=False
OBJ SUB:GroupFooterSection1|Text4|TextObject|supp=False|-
OBJ SUB:GroupFooterSection1|Line1|LineObject|supp=False|
OBJ SUB:GroupFooterSection1|LucroAtendente1|FieldObject|supp=False|
  FIELD {@LucroAtendente}
OBJ SUB:GroupFooterSection1|LucroAtendentePercentual1|FieldObject|supp=False|
  FIELD {@LucroAtendentePercentual}
OBJ SUB:GroupFooterSection1|Text9|TextObject|supp=False|{@RT_VeiculoAtendente}
OBJ SUB:GroupFooterSection1|MediaVeiculo1|FieldObject|supp=False|
  FIELD {@MediaVeiculo}
OBJ SUB:GroupFooterSection1|atendenteid1|FieldObject|supp=False|
  FIELD {documento.vendedor_id}
OBJ SUB:GroupFooterSection1|atendenterazaosocial1|FieldObject|supp=False|
  FIELD {documento.vendedor_razao_social}
OBJ SUB:GroupFooterSection1|ValorVendaPorVeiculo1|FieldObject|supp=False|
  FIELD {@RT_ValorVendaPorVeiculo}
OBJ SUB:GroupFooterSection1|Somadevalortotalcomrateio2|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio}, {documento.vendedor_id})
OBJ SUB:GroupFooterSection1|SomadeDescontoItem2|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem}, {documento.vendedor_id})
OBJ SUB:GroupFooterSection1|SomadeCustoTotalUnitario1|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.vendedor_id})
OBJ SUB:GroupFooterSection1|DistinctCountdeid1|FieldObject|supp=False|
  FIELD DistinctCount ({documento.id}, {documento.vendedor_id})
SEC SUB:ReportFooterSection1 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection1|SomadeDescontoItem1|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem})
OBJ SUB:ReportFooterSection1|Line7|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Text43|TextObject|supp=False|L.B. %

OBJ SUB:ReportFooterSection1|Text41|TextObject|supp=False|L.B.$

OBJ SUB:ReportFooterSection1|Text39|TextObject|supp=False|V.V.T.
OBJ SUB:ReportFooterSection1|Text37|TextObject|supp=False|DESC.

OBJ SUB:ReportFooterSection1|Text36|TextObject|supp=False|V.C.T.

OBJ SUB:ReportFooterSection1|Text19|TextObject|supp=False|Totalizadores:
OBJ SUB:ReportFooterSection1|Line6|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Line5|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|TotalMargemAtendente1|FieldObject|supp=False|
  FIELD {@TotalMargemAtendente}
OBJ SUB:ReportFooterSection1|TotalLucroCondicaoPercentual1|FieldObject|supp=False|
  FIELD {@TotalLucroAtendentePercentual}
OBJ SUB:ReportFooterSection1|Text11|TextObject|supp=False|V.P.V
OBJ SUB:ReportFooterSection1|Text12|TextObject|supp=False|V.P.A
OBJ SUB:ReportFooterSection1|Text7|TextObject|supp=False|Q.V.A
OBJ SUB:ReportFooterSection1|Text10|TextObject|supp=False|{@RT_GeralVeiculoAtendente}
OBJ SUB:ReportFooterSection1|DistinctCountdeid2|FieldObject|supp=False|
  FIELD DistinctCount ({documento.id})
OBJ SUB:ReportFooterSection1|VendaUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
OBJ SUB:ReportFooterSection1|CustoTotalGeral1|FieldObject|supp=False|
  FIELD {@RT_CustoTotalGeral}
OBJ SUB:ReportFooterSection1|GeralValorVendaPorVeiculo1|FieldObject|supp=False|
  FIELD {@RT_GeralValorVendaPorVeiculo}
SEC SUB:ReportFooterSection2 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection2|Ranking_Atendentes|ChartObject|supp=False|
SEC ReportFooterSection5 kind=ReportFooter suppress=False
OBJ ReportFooterSection5|Subreport3|SubreportObject|supp=False|
  SUB Resumo por Situação
SEC SUB:ReportHeaderSection1 kind=ReportHeader suppress=False
SEC SUB:ReportHeaderSection2 kind=ReportHeader suppress=False
OBJ SUB:ReportHeaderSection2|Line2|LineObject|supp=False|
OBJ SUB:ReportHeaderSection2|Line3|LineObject|supp=False|
OBJ SUB:ReportHeaderSection2|Text1|TextObject|supp=False|RESUMO POR SITUAÇÃO
OBJ SUB:ReportHeaderSection2|Text46|TextObject|supp=False|L.B. %

OBJ SUB:ReportHeaderSection2|Text45|TextObject|supp=False|L.B.$

OBJ SUB:ReportHeaderSection2|Text44|TextObject|supp=False|V.V.T.
OBJ SUB:ReportHeaderSection2|Text35|TextObject|supp=False|DESC.

OBJ SUB:ReportHeaderSection2|Text34|TextObject|supp=False|V.C.T.

OBJ SUB:ReportHeaderSection2|Text5|TextObject|supp=False|Q.D.S
OBJ SUB:ReportHeaderSection2|Text2|TextObject|supp=False|SITUAÇÃO
OBJ SUB:ReportHeaderSection2|Text6|TextObject|supp=False|-
OBJ SUB:ReportHeaderSection2|Text3|TextObject|supp=False|ID
SEC SUB:GroupHeaderSection1 kind=GroupHeader suppress=False
SEC SUB:DetailSection1 kind=Detail suppress=False
SEC SUB:GroupFooterSection1 kind=GroupFooter suppress=False
OBJ SUB:GroupFooterSection1|LucroAtendentePercentual1|FieldObject|supp=False|
  FIELD {@LucroStatusPercentual}
OBJ SUB:GroupFooterSection1|LucroAtendente1|FieldObject|supp=False|
  FIELD {@LucroStatus}
OBJ SUB:GroupFooterSection1|Somadevalortotalcomrateio2|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio}, {documento.status})
OBJ SUB:GroupFooterSection1|SomadeDescontoItem2|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem}, {documento.status})
OBJ SUB:GroupFooterSection1|SomadeCustoTotalUnitario1|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.status})
OBJ SUB:GroupFooterSection1|DistinctCountdestatus1|FieldObject|supp=False|
  FIELD DistinctCount ({documento.id}, {documento.status})
OBJ SUB:GroupFooterSection1|NomeStatus1|FieldObject|supp=False|
  FIELD {@NomeStatus}
OBJ SUB:GroupFooterSection1|Text4|TextObject|supp=False|-
OBJ SUB:GroupFooterSection1|status1|FieldObject|supp=False|
  FIELD {documento.status}
OBJ SUB:GroupFooterSection1|Line1|LineObject|supp=False|
SEC SUB:ReportFooterSection1 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection1|Text43|TextObject|supp=False|L.B. %

OBJ SUB:ReportFooterSection1|Text41|TextObject|supp=False|L.B.$

OBJ SUB:ReportFooterSection1|Text39|TextObject|supp=False|V.V.T.
OBJ SUB:ReportFooterSection1|Text37|TextObject|supp=False|DESC.

OBJ SUB:ReportFooterSection1|Text36|TextObject|supp=False|V.C.T.

OBJ SUB:ReportFooterSection1|Text7|TextObject|supp=False|Q.D.S
OBJ SUB:ReportFooterSection1|Text19|TextObject|supp=False|Totalizadores:
OBJ SUB:ReportFooterSection1|Line7|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|TotalLucroCondicaoPercentual1|FieldObject|supp=False|
  FIELD {@TotalLucroCondicaoPercentual}
OBJ SUB:ReportFooterSection1|TotalMargemCondicao1|FieldObject|supp=False|
  FIELD {@TotalMargemCondicao}
OBJ SUB:ReportFooterSection1|SomadeDescontoItem1|FieldObject|supp=False|
  FIELD Sum ({@DescontoItem})
OBJ SUB:ReportFooterSection1|DistinctCountdeid1|FieldObject|supp=False|
  FIELD DistinctCount ({documento.id})
OBJ SUB:ReportFooterSection1|Line5|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Line6|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|VendaUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
OBJ SUB:ReportFooterSection1|CustoTotalGeral1|FieldObject|supp=False|
  FIELD {@RT_CustoTotalGeral}
SEC SUB:ReportFooterSection2 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection2|Ranking_Atendentes|ChartObject|supp=False|
SEC ReportFooterSection3 kind=ReportFooter suppress=False
OBJ ReportFooterSection3|Subreport1|SubreportObject|supp=False|
  SUB Resumo Ticket Médio Veículo
SEC SUB:ReportHeaderSection1 kind=ReportHeader suppress=False
SEC SUB:ReportHeaderSection2 kind=ReportHeader suppress=False
OBJ SUB:ReportHeaderSection2|Text46|TextObject|supp=True|L.B. %

OBJ SUB:ReportHeaderSection2|Text45|TextObject|supp=True|L.B.$

OBJ SUB:ReportHeaderSection2|Text44|TextObject|supp=True|V.V.T.
OBJ SUB:ReportHeaderSection2|Text34|TextObject|supp=True|V.C.T.

OBJ SUB:ReportHeaderSection2|Text2|TextObject|supp=False|RESUMO GERAL
OBJ SUB:ReportHeaderSection2|Text4|TextObject|supp=True|VEÍCULO - PLACA
OBJ SUB:ReportHeaderSection2|Line9|LineObject|supp=False|
OBJ SUB:ReportHeaderSection2|Line6|LineObject|supp=False|
SEC SUB:GroupHeaderSection1 kind=GroupHeader suppress=True
OBJ SUB:GroupHeaderSection1|Text3|TextObject|supp=False|{documento.veiculo_modelo} - {documento.veiculo_placa}
OBJ SUB:GroupHeaderSection1|Line19|LineObject|supp=False|
OBJ SUB:GroupHeaderSection1|LucroVeiculo1|FieldObject|supp=False|
  FIELD {@LucroVeiculo}
OBJ SUB:GroupHeaderSection1|LucroVeiculoPercentual1|FieldObject|supp=False|
  FIELD {@LucroVeiculoPercentual}
OBJ SUB:GroupHeaderSection1|SomadeCustoTotalUnitario1|FieldObject|supp=False|
  FIELD Sum ({@CustoTotalUnitario}, {documento.veiculo_placa})
OBJ SUB:GroupHeaderSection1|Somadevalortotalcomrateio2|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio}, {documento.veiculo_placa})
SEC SUB:DetailSection1 kind=Detail suppress=False
SEC SUB:GroupFooterSection1 kind=GroupFooter suppress=False
SEC SUB:ReportFooterSection1 kind=ReportFooter suppress=True
OBJ SUB:ReportFooterSection1|Text9|TextObject|supp=False|L.B. %

OBJ SUB:ReportFooterSection1|Text10|TextObject|supp=False|L.B.$

OBJ SUB:ReportFooterSection1|Text11|TextObject|supp=False|V.V.T.
OBJ SUB:ReportFooterSection1|Text12|TextObject|supp=False|V.C.T.

OBJ SUB:ReportFooterSection1|Text13|TextObject|supp=False|Totalizadores:
OBJ SUB:ReportFooterSection1|Line16|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Line17|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|Line18|LineObject|supp=False|
OBJ SUB:ReportFooterSection1|TotalMargemVeiculo1|FieldObject|supp=False|
  FIELD {@TotalMargemVeiculo}
OBJ SUB:ReportFooterSection1|TotalLucroVeiculoPercentual1|FieldObject|supp=False|
  FIELD {@TotalLucroVeiculoPercentual}
OBJ SUB:ReportFooterSection1|VendaUnitarioGeral2|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
OBJ SUB:ReportFooterSection1|CustoTotalGeral2|FieldObject|supp=False|
  FIELD {@RT_CustoTotalGeral}
SEC SUB:ReportFooterSection2 kind=ReportFooter suppress=False
OBJ SUB:ReportFooterSection2|Text1|TextObject|supp=False|Ticket Médio P/Lucro:
OBJ SUB:ReportFooterSection2|Text5|TextObject|supp=False|Ticket Médio S/Venda:
OBJ SUB:ReportFooterSection2|Text6|TextObject|supp=False|Lucratividade:
OBJ SUB:ReportFooterSection2|Text7|TextObject|supp=False|Total Vendas:
OBJ SUB:ReportFooterSection2|Text8|TextObject|supp=False|Total Veículos:
OBJ SUB:ReportFooterSection2|Line3|LineObject|supp=False|
OBJ SUB:ReportFooterSection2|Line1|LineObject|supp=False|
OBJ SUB:ReportFooterSection2|Line8|LineObject|supp=False|
OBJ SUB:ReportFooterSection2|Line4|LineObject|supp=False|
OBJ SUB:ReportFooterSection2|Line5|LineObject|supp=False|
OBJ SUB:ReportFooterSection2|DistinctCountdeveiculomanutencaoplaca1|FieldObject|supp=False|
  FIELD DistinctCount ({documento.veiculo_placa})
OBJ SUB:ReportFooterSection2|TicketMedioLucro2|FieldObject|supp=False|
  FIELD {@TicketMedioLucro}
OBJ SUB:ReportFooterSection2|TicketMedioVenda2|FieldObject|supp=False|
  FIELD {@TicketMedioVenda}
OBJ SUB:ReportFooterSection2|TotalMargemVeiculo2|FieldObject|supp=False|
  FIELD {@TotalMargemVeiculo}
OBJ SUB:ReportFooterSection2|Somadevalortotalcomrateio3|FieldObject|supp=False|
  FIELD Sum ({@ValorTotalComRateio})
OBJ ReportFooterSection3|cabpagamento2|FieldObject|supp=True|
  FIELD {@cabpagamento}
OBJ ReportFooterSection3|Text52|TextObject|supp=False|Total Geral Liquido:
OBJ ReportFooterSection3|Text53|TextObject|supp=False|Total Descontos:
OBJ ReportFooterSection3|Text55|TextObject|supp=False|Total Geral Bruto:
OBJ ReportFooterSection3|Text56|TextObject|supp=False|Total Serviços:
OBJ ReportFooterSection3|Text57|TextObject|supp=False|Total Produtos:
OBJ ReportFooterSection3|TotalGeralBruto1|FieldObject|supp=False|
  FIELD {@TotalGeralBruto}
OBJ ReportFooterSection3|ValorTotalGeralDesconto1|FieldObject|supp=False|
  FIELD {@ValorTotalGeralDesconto}
OBJ ReportFooterSection3|Line20|LineObject|supp=False|
OBJ ReportFooterSection3|Line21|LineObject|supp=False|
OBJ ReportFooterSection3|Line22|LineObject|supp=False|
OBJ ReportFooterSection3|Line23|LineObject|supp=False|
OBJ ReportFooterSection3|Line24|LineObject|supp=False|
OBJ ReportFooterSection3|Text51|TextObject|supp=False|VALOR GERAL
OBJ ReportFooterSection3|Text58|TextObject|supp=False|Lucratividade:
OBJ ReportFooterSection3|Text59|TextObject|supp=False|Ticket Médio S/Lucro:
OBJ ReportFooterSection3|Text60|TextObject|supp=False|Ticket Médio S/Venda:
OBJ ReportFooterSection3|Text61|TextObject|supp=False|Total Vendas Orçadas:
OBJ ReportFooterSection3|DistinctCountdenrdocumento2|FieldObject|supp=False|
  FIELD DistinctCount ({documento.id})
OBJ ReportFooterSection3|TicketMedioVendaOS2|FieldObject|supp=False|
  FIELD {@TicketMedioVendaOS}
OBJ ReportFooterSection3|TicketMedioLucroOS2|FieldObject|supp=False|
  FIELD {@TicketMedioLucroOS}
OBJ ReportFooterSection3|Line19|LineObject|supp=False|
OBJ ReportFooterSection3|Line25|LineObject|supp=False|
OBJ ReportFooterSection3|Line26|LineObject|supp=False|
OBJ ReportFooterSection3|Line27|LineObject|supp=False|
OBJ ReportFooterSection3|Text62|TextObject|supp=False|TOTAL ORÇADO
OBJ ReportFooterSection3|Text63|TextObject|supp=False|TOTAL DE VEICULOS
OBJ ReportFooterSection3|TotalGeralProdutos1|FieldObject|supp=False|
  FIELD {@RT_TotalGeralProdutos}
OBJ ReportFooterSection3|TotalGeralServicos1|FieldObject|supp=False|
  FIELD {@RT_TotalGeralServicos}
OBJ ReportFooterSection3|VendaUnitarioGeral1|FieldObject|supp=False|
  FIELD {@RT_VendaUnitarioGeral}
OBJ ReportFooterSection3|MargemValorUnitarioGeral2|FieldObject|supp=False|
  FIELD {@RT_MargemValorUnitarioGeral}
SEC TSection3 kind=PageFooter suppress=False
OBJ TSection3|Text11|TextObject|supp=False|PrintDate - PrintTime
OBJ TSection3|NomeAplicativo1|FieldObject|supp=False|
  FIELD {@NomeAplicativo}
OBJ TSection3|Line2|LineObject|supp=False|
FORMULA Titulo :: "Relatório Demonstração"
FORMULA Empresa :: ""
FORMULA DataInicio :: "01/01/2015"
FORMULA DataFim :: "01/01/2015"
FORMULA Filtro :: ""
FORMULA Simplificado :: 0
FORMULA QuantidadeRegistros :: RecordNumber
FORMULA NomeAplicativo :: "TopCar"
FORMULA MargemPercentual :: if {@CustoTotalUnitario} > 0 and {@ValorTotalComRateio} > 0 then ~     ({@MargemValorUnitario} / {@ValorTotalComRateio}) * 100 ~  ~ else if {@CustoTotalUnitario} = 0 and {@ValorTotalComRateio} > 0 then ~     100 ~  ~ else if {@CustoTotalUnitario} > 0 and {@ValorTotalComRateio} = 0 then ~     -100 ~  ~ else  ~     0 ~ 
FORMULA MargemValorUnitario :: {documento.valor_total} - {@CustoTotalUnitario}
FORMULA CustoTotalUnitario :: {@CustoUnitario} * {documento.quantidade} ~     
FORMULA CustoUnitario :: if {documento.servico} = 0 then ~     {documento.custo_item} ~  ~ else if {documento.servico} = 1 and {documento.custo_item} > 0 then ~     {documento.custo_item} ~  ~ else if {documento.servico} = 1 and {documento.custo_item} = 0 then ~     {documento.valor_custo_ultima_compra} ~  ~ else ~     0.00 ~  ~ 
FORMULA TotalMargemPercentual :: if Sum ({@CustoTotalUnitario}, {documento.pessoa_id}) > 0 and Sum ({@ValorTotalComRateio}, {documento.pessoa_id}) > 0 then ~     (Sum ({@MargemValorUnitario}, {documento.pessoa_id}) / Sum ({@ValorTotalComRateio}, {documento.pessoa_id})) * 100 ~  ~ else if Sum ({@CustoTotalUnitario}, {documento.pessoa_id}) > 0 and Sum ({@ValorTotalComRateio}, {documento.pessoa_id}) = 0 then ~     -100.00 ~  ~ else if Sum ({@CustoTotalUnitario}, {documento.pessoa_id}) = 0 and Sum ({@ValorTotalComRateio}, {documento.pessoa_id}) = 0 then ~     0.00 ~  ~ else  ~     0.00 ~ 
FORMULA TotalMargemPorcentagemGeral :: if {@RT_CustoUnitarioGeral} > 0 and {@RT_TotalVendaGeral} > 0 then ~             ({@RT_MargemValorUnitarioGeral} / {@RT_TotalVendaGeral}) * 100 ~  ~ else if {@RT_CustoUnitarioGeral} > 0 and {@RT_TotalVendaGeral} = 0 then ~             -100.00 ~  ~ else  ~     0.00
FORMULA ValorTotalLiquido :: {@ValorTotalComRateio}
FORMULA DescontoItem :: if {documento.valor_desconto_rateio} > 0 then ~     {documento.valor_desconto_rateio} ~ else ~     {@FaltaM8_valor_desconto_item}
FORMULA CodigoProdServ :: IF {documento.servico} = 1 THEN ~    TOTEXT({documento.produto_id},"0") ~ ELSE IF {documento.servico} = 0 AND {@FaltaM8_codigo_importacao} <> '' THEN  ~    {@FaltaM8_codigo_importacao} ~ ELSE     ~     TOTEXT({documento.produto_id},"0") ~ 
FORMULA TotalGeralBruto :: {@RT_TotalGeralProdutos} + {@RT_TotalGeralServicos}
FORMULA TicketMedioLucro :: if Sum ({@MargemValorUnitario}) <> 0 then ~     Sum ({@MargemValorUnitario}) / DistinctCount ({documento.veiculo_placa}) ~  ~ else ~     0 ~ 
FORMULA TicketMedioVenda :: IF Sum ({@ValorTotalComRateio}) > 0 ~ THEN ~ Sum ({@ValorTotalComRateio}) / DistinctCount ({documento.veiculo_placa}) ~ ELSE ~ 0 ~  ~  ~ 
FORMULA ValorTotalGeralDesconto :: {@TotalGeralBruto} - {@RT_VendaUnitarioGeral}
FORMULA cabpagamento :: shared booleanvar cabpagamento;
FORMULA TicketMedioVendaOS :: {@RT_VendaUnitarioGeral} / DistinctCount ({documento.id})
FORMULA TicketMedioLucroOS :: {@RT_MargemValorUnitarioGeral} / DistinctCount ({documento.id})
FORMULA ValorTotalComRateio :: (if isnull({documento.valor_total}) then 0 else {documento.valor_total}) - (if isnull({documento.valor_desconto_rateio}) then 0 else {documento.valor_desconto_rateio})
FORMULA FaltaM8_codigo_importacao :: if isnull({documento.id}) then "" else Left(ToText({documento.id}), 0)
FORMULA FaltaM8_valor_desconto_item :: if isnull({documento.id}) then 0 else {documento.id} * 0
FORMULA RTF_TotalGeralProdutos :: if ({documento.servico} = 0) then {documento.valor_total} else 0
FORMULA RTF_TotalGeralServicos :: if ({documento.servico} = 1) then {documento.valor_total} else 0
FORMULA RT_TotalVendaGeral :: Sum ({@ValorTotalComRateio})
FORMULA RT_MargemValorUnitarioGeral :: Sum ({@MargemValorUnitario})
FORMULA RT_VendaUnitarioGeral :: Sum ({@ValorTotalComRateio})
FORMULA RT_ValorUnitarioGeral :: Sum ({documento.valor_unitario})
FORMULA RT_TotalDescontoGeral :: Sum ({documento.valor_desconto_rateio})
FORMULA RT_CustoUnitarioGeral :: Sum ({@CustoTotalUnitario})
FORMULA RT_CustoTotalGeral :: Sum ({@CustoUnitario})
FORMULA RT_QuantidadeTotalGeral :: Sum ({documento.quantidade})
FORMULA RT_TotalGeralProdutos :: Sum ({@RTF_TotalGeralProdutos})
FORMULA RT_TotalGeralServicos :: Sum ({@RTF_TotalGeralServicos})
BLOB Logotipo1 ds={Imagens.Logotipo}
TABLE documento
TABLE Imagens
