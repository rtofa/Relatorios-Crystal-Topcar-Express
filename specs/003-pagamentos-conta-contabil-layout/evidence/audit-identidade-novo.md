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
OBJ PageHeaderSection2|Text7|TextObject|supp=False|PageNumber de TotalPageCount
OBJ PageHeaderSection2|Text5|TextObject|supp=False|Página: 
OBJ PageHeaderSection2|Empresa1|FieldObject|supp=False|
  FIELD {@Empresa}
OBJ PageHeaderSection2|Logotipo1|BlobFieldObject|supp=False|
SEC TSection1 kind=PageHeader suppress=False
OBJ TSection1|Filtro1|FieldObject|supp=False|
  FIELD {@Filtro}
OBJ TSection1|Text6|TextObject|supp=False|Filtros Utilizados
SEC PageHeaderSection1 kind=PageHeader suppress=False
OBJ PageHeaderSection1|Text20|TextObject|supp=False|Emp.
OBJ PageHeaderSection1|Text21|TextObject|supp=False|Lancto.
OBJ PageHeaderSection1|Text22|TextObject|supp=False|Documento
OBJ PageHeaderSection1|Text24|TextObject|supp=False|Emissão
OBJ PageHeaderSection1|Text25|TextObject|supp=False|Vl. Título
OBJ PageHeaderSection1|Text27|TextObject|supp=False|Vl. Líquido
OBJ PageHeaderSection1|Text17|TextObject|supp=False|Pagamento
OBJ PageHeaderSection1|Text28|TextObject|supp=False|Tipo
OBJ PageHeaderSection1|Text14|TextObject|supp=False|Vl. Juros
OBJ PageHeaderSection1|Text26|TextObject|supp=False|Vl. Multas
OBJ PageHeaderSection1|Text29|TextObject|supp=False|Vl. Desc.
OBJ PageHeaderSection1|Text12|TextObject|supp=False|Pessoa
SEC PageHeaderSection3 kind=PageHeader suppress=False
OBJ PageHeaderSection3|Line3|LineObject|supp=False|
OBJ PageHeaderSection3|Line4|LineObject|supp=False|
OBJ PageHeaderSection3|Text2|TextObject|supp=False|Valor Pago
OBJ PageHeaderSection3|Text15|TextObject|supp=False|Relatório Simplificado/Resumido
OBJ PageHeaderSection3|Text10|TextObject|supp=False|Código - Grupo Conta Contabil
OBJ PageHeaderSection3|RotuloEmp1|TextObject|supp=False|emp
SEC GroupHeaderSection1 kind=GroupHeader suppress=False
OBJ GroupHeaderSection1|Text1|TextObject|supp=False|Conta Contábil : {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome}
SEC TSection4 kind=Detail suppress=False
OBJ TSection4|TipoMovimentacao1|FieldObject|supp=False|
  FIELD {@TipoMovimentacao}
OBJ TSection4|datamovimentacao1|FieldObject|supp=False|
  FIELD {lancamentos.data_movimentacao}
OBJ TSection4|titulosdocumento1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_documento}
OBJ TSection4|titulosid1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_id}
OBJ TSection4|empresaid1|FieldObject|supp=False|
  FIELD {lancamentos.empresa_id}
OBJ TSection4|titulosvalor1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_valor}
OBJ TSection4|titulosjuros1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_juros}
OBJ TSection4|titulosmulta1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_multa}
OBJ TSection4|titulosdesconto1|FieldObject|supp=False|
  FIELD {lancamentos.titulos_desconto}
OBJ TSection4|VlLiquido1|FieldObject|supp=False|
  FIELD {@VlLiquido}
OBJ TSection4|Text13|TextObject|supp=False|{lancamentos.pessoa_id} - {lancamentos.pessoa_fantasia}
OBJ TSection4|dataemissao2|FieldObject|supp=False|
  FIELD {lancamentos.data_emissao}
SEC GroupFooterSection2 kind=GroupFooter suppress=False
OBJ GroupFooterSection2|Text16|TextObject|supp=False|Total Por Conta Contábil [ {lancamentos.conta_contabil_nome} ] : 
OBJ GroupFooterSection2|Line8|LineObject|supp=False|
OBJ GroupFooterSection2|SomadeVlLiquido1|FieldObject|supp=False|
  FIELD Sum ({@VlLiquido}, {@GrupoConta})
SEC GroupFooterSection1 kind=GroupFooter suppress=False
OBJ GroupFooterSection1|SomadeVlLiquido2|FieldObject|supp=False|
  FIELD Sum ({@VlLiquido}, {@GrupoConta})
OBJ GroupFooterSection1|Text30|TextObject|supp=False|Plano de Contas: {lancamentos.operacao_financeira_classificacao} - {lancamentos.operacao_financeira_nome}
OBJ GroupFooterSection1|ContasSimpl1|TextObject|supp=False|Contas: {lancamentos.conta_contabil_classificacao} - {lancamentos.conta_contabil_nome}
OBJ GroupFooterSection1|TracoSimpl1|TextObject|supp=False|—
OBJ GroupFooterSection1|LinhaSimpl1|LineObject|supp=False|
SEC ReportFooterSection1 kind=ReportFooter suppress=False
OBJ ReportFooterSection1|Text18|TextObject|supp=False|Total Geral -
OBJ ReportFooterSection1|SomadeVlLiquido4|FieldObject|supp=False|
  FIELD Sum ({@VlLiquido})
SEC TSection7 kind=ReportFooter suppress=False
OBJ TSection7|Text19|TextObject|supp=False|Total Geral :    
OBJ TSection7|Line5|LineObject|supp=False|
OBJ TSection7|SomadeVlLiquido5|FieldObject|supp=False|
  FIELD Sum ({@VlLiquido})
SEC TSection3 kind=PageFooter suppress=False
OBJ TSection3|Line2|LineObject|supp=False|
OBJ TSection3|Text11|TextObject|supp=False|PrintDate - PrintTime
OBJ TSection3|TextoRodapeSimpl1|TextObject|supp=False|Undercar Tecnologia
FORMULA Titulo :: "Relatório Demonstração"
FORMULA Empresa :: ""
FORMULA DataInicio :: "01/01/2015"
FORMULA DataFim :: "01/01/2015"
FORMULA Filtro :: ""
FORMULA ValorRecebido :: 0//{Titulos.valor} - {Titulos.saldo}
FORMULA Simplificado :: 0
FORMULA TipoMovimentacao :: select {lancamentos.tipo_movimentacao} ~ case 0: "Caixa" ~ case 1: "CP" ~ case 2: "AN"
FORMULA NomeAplicativo :: "M8 Sistemas"
FORMULA Valor :: if {lancamentos.tipo_movimentacao} = 5 then {lancamentos.valor} * -1 else {lancamentos.valor}
FORMULA GrupoLancamento :: if {lancamentos.tipo_titulo} <> 99 then "1: Pagamentos" ELSE "2: Adiantamentos"
FORMULA VlLiquido :: if {lancamentos.tipo_movimentacao} = 5 then {lancamentos.valor_liquido}  * -1 else {lancamentos.valor_liquido}
FORMULA GrupoConta :: if {@Simplificado} = 1 then {lancamentos.operacao_financeira_classificacao} ~ else Right("0000000000" + ToText({lancamentos.conta_contabil_id}, 0, ""), 10)
BLOB Logotipo1 ds={Imagens.Logotipo}
TABLE lancamentos
TABLE Imagens
