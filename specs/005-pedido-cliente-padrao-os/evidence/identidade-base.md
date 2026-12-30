SEC TSection6 kind=ReportHeader suppress=True
SEC PageHeaderSection2 kind=PageHeader suppress=False
OBJ PageHeaderSection2|Line1|LineObject|supp=False|
OBJ PageHeaderSection2|Titulo2|FieldObject|supp=False|
  FIELD {@Titulo}
OBJ PageHeaderSection2|Text9|TextObject|supp=False|{@DataFim}
OBJ PageHeaderSection2|Titulo1|FieldObject|supp=False|
  FIELD {@Titulo}
OBJ PageHeaderSection2|Text4|TextObject|supp=False|Data Final: 
OBJ PageHeaderSection2|Text8|TextObject|supp=False|{@DataInicio}
OBJ PageHeaderSection2|Text3|TextObject|supp=False|Data Inicial: 
OBJ PageHeaderSection2|Empresa2|FieldObject|supp=False|
  FIELD {@Empresa}
OBJ PageHeaderSection2|Text5|TextObject|supp=False|Página: 
OBJ PageHeaderSection2|Empresa1|FieldObject|supp=False|
  FIELD {@Empresa}
OBJ PageHeaderSection2|Logotipo1|BlobFieldObject|supp=False|
OBJ PageHeaderSection2|Text7|TextObject|supp=False|PageNumber de TotalPageCount
SEC TSection1 kind=PageHeader suppress=False
OBJ TSection1|Filtro1|FieldObject|supp=False|
  FIELD {@Filtro}
OBJ TSection1|Text10|TextObject|supp=False|Filtros Utilizados
SEC PageHeaderSection1 kind=PageHeader suppress=False
OBJ PageHeaderSection1|Text20|TextObject|supp=False|Lcto.
OBJ PageHeaderSection1|Text21|TextObject|supp=False|Produto/Serviço
OBJ PageHeaderSection1|Text25|TextObject|supp=False|Qtde.
OBJ PageHeaderSection1|Text27|TextObject|supp=False|Vl. Unit.
OBJ PageHeaderSection1|Text6|TextObject|supp=False|V. Icms
OBJ PageHeaderSection1|Text16|TextObject|supp=False|V. Cofins
OBJ PageHeaderSection1|Text17|TextObject|supp=False|V. Pis
OBJ PageHeaderSection1|Text28|TextObject|supp=False|Vl. Total
SEC PageHeaderSection3 kind=PageHeader suppress=False
OBJ PageHeaderSection3|Line3|LineObject|supp=False|
OBJ PageHeaderSection3|Line4|LineObject|supp=False|
OBJ PageHeaderSection3|Text13|TextObject|supp=False|Pessoa
OBJ PageHeaderSection3|Text14|TextObject|supp=False|Código
OBJ PageHeaderSection3|Text15|TextObject|supp=False|Relatório Simplificado/Resumido
OBJ PageHeaderSection3|Text22|TextObject|supp=False|Vl. Total
SEC GroupHeaderSection1 kind=GroupHeader suppress=False
OBJ GroupHeaderSection1|Text1|TextObject|supp=False|Cliente: {documento.cliente_id} - {documento.cliente_razao_social}
SEC TSection4 kind=Detail suppress=False
OBJ TSection4|valorunitario1|FieldObject|supp=False|
  FIELD {documento.valor_unitario}
OBJ TSection4|produtoid1|FieldObject|supp=False|
  FIELD {documento.produto_id}
OBJ TSection4|nomeproduto1|FieldObject|supp=False|
  FIELD {documento.nome_produto}
OBJ TSection4|quantidade1|FieldObject|supp=False|
  FIELD {documento.quantidade}
OBJ TSection4|valoricms1|FieldObject|supp=False|
  FIELD {documento.valor_icms}
OBJ TSection4|valorcofins1|FieldObject|supp=False|
  FIELD {documento.valor_cofins}
OBJ TSection4|valorpis1|FieldObject|supp=False|
  FIELD {documento.valor_pis}
OBJ TSection4|id1|FieldObject|supp=False|
  FIELD {documento.id}
OBJ TSection4|valortotal1|FieldObject|supp=False|
  FIELD {documento.valor_total}
SEC GroupFooterSection2 kind=GroupFooter suppress=False
OBJ GroupFooterSection2|Text2|TextObject|supp=False|Total Por Cliente [ {documento.cliente_razao_social} ] : 
OBJ GroupFooterSection2|Somadevaloricms1|FieldObject|supp=False|
  FIELD Sum ({documento.valor_icms}, {documento.cliente_id})
OBJ GroupFooterSection2|Somadevalorcofins1|FieldObject|supp=False|
  FIELD Sum ({documento.valor_cofins}, {documento.cliente_id})
OBJ GroupFooterSection2|Somadevalorpis1|FieldObject|supp=False|
  FIELD Sum ({documento.valor_pis}, {documento.cliente_id})
OBJ GroupFooterSection2|Somadevalortotal1|FieldObject|supp=False|
  FIELD Sum ({documento.valor_total}, {documento.cliente_id})
SEC GroupFooterSection1 kind=GroupFooter suppress=False
OBJ GroupFooterSection1|clienteid1|FieldObject|supp=False|
  FIELD {documento.cliente_id}
OBJ GroupFooterSection1|clienterazaosocial1|FieldObject|supp=False|
  FIELD {documento.cliente_razao_social}
OBJ GroupFooterSection1|Somadevalortotal3|FieldObject|supp=False|
  FIELD Sum ({documento.valor_total}, {documento.cliente_id})
SEC TSection7 kind=ReportFooter suppress=False
OBJ TSection7|Text19|TextObject|supp=False|Total Geral: 
OBJ TSection7|Somadevalortotal2|FieldObject|supp=False|
  FIELD Sum ({documento.valor_total})
OBJ TSection7|Somadevaloricms2|FieldObject|supp=False|
  FIELD Sum ({documento.valor_icms})
OBJ TSection7|Somadevalorcofins2|FieldObject|supp=False|
  FIELD Sum ({documento.valor_cofins})
OBJ TSection7|Somadevalorpis2|FieldObject|supp=False|
  FIELD Sum ({documento.valor_pis})
OBJ TSection7|Line6|LineObject|supp=False|
SEC TSection3 kind=PageFooter suppress=False
OBJ TSection3|Line2|LineObject|supp=False|
OBJ TSection3|Text11|TextObject|supp=False|PrintDate - PrintTime
FORMULA Titulo :: "Relatório Demonstração"
FORMULA Empresa :: ""
FORMULA DataInicio :: "01/01/2015"
FORMULA DataFim :: "01/01/2015"
FORMULA Filtro :: ""
FORMULA Simplificado :: 0
FORMULA QuantidadeRegistros :: RecordNumber
FORMULA NomeAplicativo :: "M8 Sistemas"
BLOB Logotipo1 ds={Imagens.Logotipo}
TABLE documento
TABLE Imagens
