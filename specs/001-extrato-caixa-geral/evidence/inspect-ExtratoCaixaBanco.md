# Inspecao do relatorio (somente leitura)

- Data/hora: 2026-12-18 17:12:02
- Arquivo: C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\ExtratoCaixaBanco.rpt
- Motor: versao do arquivo 13.0.33.4485 (processo 32 bits)
- Hash SHA-256 antes: 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0
- Hash SHA-256 depois: 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0
- Hash inalterado: True

## Tabelas e conexao (sem credenciais)

| Tabela | Local | Servidor | Banco | Qtde campos |
|---|---|---|---|---|
| extrato_caixa | extrato_caixa | extrato_caixa |  | 46 |
| Imagens | Imagens | Imagem |  | 2 |

## Campos de banco

| Tabela | Campo | Nome na formula | Tipo |
|---|---|---|---|
| extrato_caixa | id | {extrato_caixa.id} | Int32sField |
| extrato_caixa | data_movimentacao | {extrato_caixa.data_movimentacao} | DateTimeField |
| extrato_caixa | data_lancamento_cadastro | {extrato_caixa.data_lancamento_cadastro} | DateTimeField |
| extrato_caixa | valor | {extrato_caixa.valor} | NumberField |
| extrato_caixa | valor_limite | {extrato_caixa.valor_limite} | NumberField |
| extrato_caixa | saldo | {extrato_caixa.saldo} | NumberField |
| extrato_caixa | saldo_anterior | {extrato_caixa.saldo_anterior} | NumberField |
| extrato_caixa | titulo_id | {extrato_caixa.titulo_id} | Int32sField |
| extrato_caixa | conta_contabil_id | {extrato_caixa.conta_contabil_id} | Int32sField |
| extrato_caixa | tipo_movimentacao | {extrato_caixa.tipo_movimentacao} | Int32sField |
| extrato_caixa | controle | {extrato_caixa.controle} | Int32sField |
| extrato_caixa | movimentacao_id | {extrato_caixa.movimentacao_id} | Int32sField |
| extrato_caixa | meio_pagamento | {extrato_caixa.meio_pagamento} | Int32sField |
| extrato_caixa | empresa_id | {extrato_caixa.empresa_id} | Int32sField |
| extrato_caixa | empresa_grupo_id | {extrato_caixa.empresa_grupo_id} | Int32sField |
| extrato_caixa | conta_contabil_nome | {extrato_caixa.conta_contabil_nome} | StringField |
| extrato_caixa | conta_contabil_classificacao | {extrato_caixa.conta_contabil_classificacao} | StringField |
| extrato_caixa | conta_contabil_tipo_conta | {extrato_caixa.conta_contabil_tipo_conta} | Int32sField |
| extrato_caixa | titulos_documento | {extrato_caixa.titulos_documento} | StringField |
| extrato_caixa | titulos_descricao | {extrato_caixa.titulos_descricao} | StringField |
| extrato_caixa | titulos_observacao | {extrato_caixa.titulos_observacao} | StringField |
| extrato_caixa | observacao_baixa | {extrato_caixa.observacao_baixa} | StringField |
| extrato_caixa | titulos_complemento | {extrato_caixa.titulos_complemento} | StringField |
| extrato_caixa | titulos_data_lancamento | {extrato_caixa.titulos_data_lancamento} | DateTimeField |
| extrato_caixa | titulos_data_emissao | {extrato_caixa.titulos_data_emissao} | DateTimeField |
| extrato_caixa | titulos_data_vencimento | {extrato_caixa.titulos_data_vencimento} | DateTimeField |
| extrato_caixa | natureza_conta | {extrato_caixa.natureza_conta} | Int32sField |
| extrato_caixa | natureza_movimentacao | {extrato_caixa.natureza_movimentacao} | Int32sField |
| extrato_caixa | historico | {extrato_caixa.historico} | StringField |
| extrato_caixa | pessoa_id | {extrato_caixa.pessoa_id} | Int32sField |
| extrato_caixa | pessoa_razao_social | {extrato_caixa.pessoa_razao_social} | StringField |
| extrato_caixa | pessoa_fantasia | {extrato_caixa.pessoa_fantasia} | StringField |
| extrato_caixa | tipo_titulo | {extrato_caixa.tipo_titulo} | Int32sField |
| extrato_caixa | operacao_financeira_id | {extrato_caixa.operacao_financeira_id} | Int32sField |
| extrato_caixa | operacao_financeira_nome | {extrato_caixa.operacao_financeira_nome} | StringField |
| extrato_caixa | meio_pagamento_id | {extrato_caixa.meio_pagamento_id} | Int32sField |
| extrato_caixa | iniciou_conciliacao | {extrato_caixa.iniciou_conciliacao} | Int32sField |
| extrato_caixa | data_conciliacao | {extrato_caixa.data_conciliacao} | DateTimeField |
| extrato_caixa | documento | {extrato_caixa.documento} | StringField |
| extrato_caixa | razao_social | {extrato_caixa.razao_social} | StringField |
| extrato_caixa | saldo_anterior_atual | {extrato_caixa.saldo_anterior_atual} | NumberField |
| extrato_caixa | conta_contabil_codigo | {extrato_caixa.conta_contabil_codigo} | Int32sField |
| extrato_caixa | conta_contabil_codigo_importacao | {extrato_caixa.conta_contabil_codigo_importacao} | StringField |
| extrato_caixa | conta_contabil_codigo_importacao_ems | {extrato_caixa.conta_contabil_codigo_importacao_ems} | Int32sField |
| extrato_caixa | pessoa_lancamento_id | {extrato_caixa.pessoa_lancamento_id} | Int32sField |
| extrato_caixa | meio_pagamento_nome | {extrato_caixa.meio_pagamento_nome} | StringField |
| Imagens | Logotipo | {Imagens.Logotipo} | BlobField |
| Imagens | Barras | {Imagens.Barras} | BlobField |

## Formulas

### {@Titulo} (tipo: StringField)

```
"Relatório Demonstração"
```

### {@Empresa} (tipo: StringField)

```
""
```

### {@DataInicio} (tipo: StringField)

```
"01/01/2015"
```

### {@DataFim} (tipo: StringField)

```
"01/01/2015"
```

### {@Filtro} (tipo: StringField)

```
""
```

### {@Simplificado} (tipo: NumberField)

```
0
```

### {@ValorSaldoAnterior} (tipo: NumberField)

```
Shared numberVar ValorSaldoAnterior;
```

### {@ValorSaldoAnteriorZerar} (tipo: NumberField)

```
Shared numberVar ValorSaldoAnterior := 0;
```

### {@ValorCredito} (tipo: NumberField)

```
//IF {razao.natureza} = 1 THEN 0 ELSE {razao.valor} * ({razao.natureza} *-1)
//IF {razao.natureza_movimentacao} = 1 THEN 0 ELSE {razao.valor} //* ({razao.natureza})
//if {extrato_caixa.tipo_titulo} = 99 then
    //IF {extrato_caixa.natureza_movimentacao} = -1 THEN 0 ELSE {extrato_caixa.valor} 
//else
//    IF {extrato_caixa.natureza_movimentacao} = 1 THEN 0 ELSE {extrato_caixa.valor} //* ({razao.natureza})

IF {extrato_caixa.natureza_movimentacao} = 1 THEN 0 ELSE {extrato_caixa.valor}
```

### {@ValorDebito} (tipo: NumberField)

```
//IF {razao.natureza} = -1 THEN 0 ELSE {razao.valor} * ({razao.natureza} *-1)
//IF {razao.natureza_movimentacao} = -1 THEN 0 ELSE {razao.valor} //* ({razao.natureza})
//if {extrato_caixa.tipo_titulo} = 99 then
// IF {extrato_caixa.natureza_movimentacao} = 1 THEN 0 ELSE {extrato_caixa.valor} 
//else
// IF {extrato_caixa.natureza_movimentacao} = -1 THEN 0 ELSE {extrato_caixa.valor} //* ({razao.natureza})

IF {extrato_caixa.natureza_movimentacao} = -1 THEN 0 ELSE {extrato_caixa.valor};
```

### {@ValorSaldoAtual} (tipo: NumberField)

```
WhilePrintingRecords;
Shared numberVar ValorSaldoAnterior := ValorSaldoAnterior + {@ValorCredito} - {@ValorDebito};
```

### {@ValorSaldoTotal} (tipo: NumberField)

```
WhilePrintingRecords;
Shared numberVar ValorSaldoAnterior;
```

### {@NomeAplicativo} (tipo: StringField)

```
"M8 Sistemas"
```

### {@TipoTitulo} (tipo: StringField)

```
select {extrato_caixa.tipo_titulo}
case 1: "NFE"
case 2: "CP"
case 4: "CX"//saida
case 51: "CR"
case 52: "CX"//entrada
case 99: "IMP";
```

### {@ValorSaldoAnteriorSintetico} (tipo: NumberField)

```
//Shared numberVar ValorSaldoAnterior - (sum({@ValorCredito}, {extrato_caixa.conta_contabil_id}) - sum({@ValorDebito}, {extrato_caixa.conta_contabil_id}));
//Shared numberVar ValorSaldoAnterior + ((sum({@ValorCredito}, {extrato_caixa.conta_contabil_id}) - sum({@ValorDebito}, {extrato_caixa.conta_contabil_id})));
({extrato_caixa.saldo_anterior_atual} * (-1))
```

### {@SaldoAnterior} (tipo: NumberField)

```
Shared numberVar ValorSaldoAnterior := {extrato_caixa.saldo_anterior_atual} * (-1);
```

### {@ValorSaldoTotalSintetico} (tipo: NumberField)

```
({extrato_caixa.saldo_anterior_atual} * (-1)) + ((sum({@ValorCredito}, {extrato_caixa.conta_contabil_id}) - sum({@ValorDebito}, {extrato_caixa.conta_contabil_id})));

```

## Parametros

| Nome | Texto de prompt | Tipo de valor | Tem valor atual |
|---|---|---|---|

## Selecao de registros e de grupos

```
RecordSelectionFormula: 
GroupSelectionFormula: 
```

## Grupos

| Indice | Campo de condicao | Ordem |
|---|---|---|
| 1 | {extrato_caixa.conta_contabil_id} | 0 |
| 2 | {extrato_caixa.data_movimentacao} | 0 |
| 3 | {extrato_caixa.data_lancamento_cadastro} | 0 |

## Campos de totalizacao (Summary) e totais acumulados (Running Total)

| Tipo | Nome | Operacao / campo resumido |
|---|---|---|
| Summary | Sum ({@ValorDebito}, {extrato_caixa.data_movimentacao}, "daily") | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorCredito}, {extrato_caixa.data_movimentacao}, "daily") | Sum de {@ValorCredito} |
| Summary | Sum ({@ValorDebito}, {extrato_caixa.conta_contabil_id}) | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorCredito}, {extrato_caixa.conta_contabil_id}) | Sum de {@ValorCredito} |
| Summary | Sum ({@ValorDebito}) | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorCredito}) | Sum de {@ValorCredito} |

## Secoes e objetos

### Secao TSection6 (tipo: ReportHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao PageHeaderSection2 (tipo: PageHeader; altura: 1883)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line1 | LineObject |  | 60 | 1808 | 11040 |
| Titulo2 | FieldObject | campo: {@Titulo} | 60 | 904 | 8298 |
| Text9 | TextObject | texto: {@DataFim} | 10089 | 1044 | 1011 |
| Titulo1 | FieldObject | campo: {@Titulo} | 1995 | 904 | 6363 |
| Text4 | TextObject | texto: Data Final:  | 8358 | 1044 | 1674 |
| Text8 | TextObject | texto: {@DataInicio} | 10089 | 705 | 1011 |
| Text3 | TextObject | texto: Data Inicial:  | 8358 | 705 | 1674 |
| Empresa2 | FieldObject | campo: {@Empresa} | 60 | 393 | 8298 |
| Text5 | TextObject | texto: Página:  | 8358 | 393 | 1674 |
| Empresa1 | FieldObject | campo: {@Empresa} | 1995 | 393 | 6363 |
| Text7 | TextObject | texto: PageNumber de TotalPageCount | 10089 | 393 | 1011 |
| Logotipo1 | BlobFieldObject | campo: {Imagens.Logotipo} | 308 | 224 | 1440 |

### Secao TSection1 (tipo: PageHeader; altura: 697)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Filtro1 | FieldObject | campo: {@Filtro} | 60 | 399 | 11040 |
| Text10 | TextObject | texto: Filtros Utilizados | 60 | 57 | 11040 |

### Secao PageHeaderSection1 (tipo: PageHeader; altura: 339)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text20 | TextObject | texto: Emp | 60 | 54 | 388 |
| Text25 | TextObject | texto: Valor Saída | 8664 | 53 | 1368 |
| Text28 | TextObject | texto: Saldo Acumulado | 10089 | 53 | 1011 |
| Text2 | TextObject | texto: Data | 6384 | 54 | 855 |
| Text29 | TextObject | texto: Histórico | 2595 | 53 | 3789 |
| Text12 | TextObject | texto: Valor Entrada | 7239 | 53 | 1425 |
| Text14 | TextObject | texto: Documento | 545 | 60 | 1065 |

### Secao PageHeaderSection3 (tipo: PageHeader; altura: 1056)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text13 | TextObject | texto: Conta | 60 | 741 | 6180 |
| Line4 | LineObject |  | 30 | 1054 | 11140 |
| Line3 | LineObject |  | 30 | 655 | 11140 |
| Text15 | TextObject | texto: Relatório Simplificado/Resumido | 60 | 256 | 11040 |
| Text19 | TextObject | texto: Valor Saída | 8790 | 735 | 1260 |
| Text21 | TextObject | texto: Valor Entrada | 7530 | 735 | 1260 |
| Text23 | TextObject | texto: Saldo | 10089 | 741 | 1011 |
| Text6 | TextObject | texto: Saldo Anterior | 6384 | 735 | 1146 |

### Secao GroupHeaderSection2 (tipo: GroupHeader; altura: 60)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| SaldoAnterior1 | FieldObject | campo: {@SaldoAnterior} | 10150 | 0 | 950 |

### Secao GroupHeaderSection1 (tipo: GroupHeader; altura: 1102)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text24 | TextObject | texto: Saldo Anterior :  | 8325 | 70 | 1512 |
| Text18 | TextObject | texto: Conta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome}  [Classificação: {extrato_caixa.conta_contabil_classificacao}] | 351 | 83 | 7179 |
| ValorSaldoAnterior1 | FieldObject | campo: {@ValorSaldoAnterior} | 9889 | 75 | 1242 |
| Box1 | BoxObject |  | 195 | 36 | 7515 |

### Secao GroupHeaderSection3 (tipo: GroupHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao GroupHeaderSection4 (tipo: GroupHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao TSection4 (tipo: Detail; altura: 337)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| ValorDebito1 | FieldObject | campo: {@ValorDebito} | 8721 | 32 | 1368 |
| ValorCredito1 | FieldObject | campo: {@ValorCredito} | 7239 | 32 | 1425 |
| ValorSaldoAtual1 | FieldObject | campo: {@ValorSaldoAtual} | 10089 | 32 | 1011 |
| empresaid1 | FieldObject | campo: {extrato_caixa.empresa_id} | 60 | 27 | 388 |
| datamovimentacao1 | FieldObject | campo: {extrato_caixa.data_movimentacao} | 6384 | 27 | 855 |
| historico1 | FieldObject | campo: {extrato_caixa.historico} | 2580 | 32 | 3804 |
| documento1 | FieldObject | campo: {extrato_caixa.documento} | 535 | 45 | 1065 |
| TipoTitulo1 | FieldObject | campo: {@TipoTitulo} | 1610 | 40 | 403 |

### Secao GroupFooterSection6 (tipo: GroupFooter; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao GroupFooterSection4 (tipo: GroupFooter; altura: 264)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| SomadeValorDebito4 | FieldObject | campo: Sum ({@ValorDebito}, {extrato_caixa.data_movimentacao}, "daily") | 7239 | 16 | 1368 |
| SomadeValorCredito4 | FieldObject | campo: Sum ({@ValorCredito}, {extrato_caixa.data_movimentacao}, "daily") | 8607 | 16 | 1425 |
| ValorSaldoTotal4 | FieldObject | campo: {@ValorSaldoTotal} | 10089 | 0 | 1011 |

### Secao GroupFooterSection3 (tipo: GroupFooter; altura: 226)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| SomadeValorCredito2 | FieldObject | campo: Sum ({@ValorCredito}, {extrato_caixa.conta_contabil_id}) | 8790 | 0 | 1242 |
| SomadeValorDebito2 | FieldObject | campo: Sum ({@ValorDebito}, {extrato_caixa.conta_contabil_id}) | 7530 | 0 | 1260 |
| Text1 | TextObject | texto: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome}  [Classificação: {extrato_caixa.conta_contabil_classificacao}] | 60 | 0 | 6180 |
| ValorSaldoAnteriorSintetico1 | FieldObject | campo: {@ValorSaldoAnteriorSintetico} | 6384 | 0 | 1146 |
| ValorSaldoTotalSintetico1 | FieldObject | campo: {@ValorSaldoTotalSintetico} | 10089 | 0 | 1011 |

### Secao GroupFooterSection5 (tipo: GroupFooter; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao GroupFooterSection1 (tipo: GroupFooter; altura: 340)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text16 | TextObject | texto: Totais :  | 5943 | 114 | 1296 |
| SomadeValorDebito1 | FieldObject | campo: Sum ({@ValorDebito}, {extrato_caixa.conta_contabil_id}) | 7239 | 113 | 1368 |
| SomadeValorCredito1 | FieldObject | campo: Sum ({@ValorCredito}, {extrato_caixa.conta_contabil_id}) | 8607 | 113 | 1425 |
| ValorSaldoTotal1 | FieldObject | campo: {@ValorSaldoTotal} | 10089 | 112 | 1011 |
| Line5 | LineObject |  | 5943 | 57 | 5243 |

### Secao GroupFooterSection2 (tipo: GroupFooter; altura: 274)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| ValorSaldoAnteriorZerar1 | FieldObject | campo: {@ValorSaldoAnteriorZerar} | 1995 | 57 | 1325 |

### Secao TSection7 (tipo: ReportFooter; altura: 406)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| ValorSaldoTotal3 | FieldObject | campo: {@ValorSaldoTotal} | 10089 | 112 | 1011 |
| SomadeValorCredito3 | FieldObject | campo: Sum ({@ValorCredito}) | 8607 | 112 | 1425 |
| SomadeValorDebito3 | FieldObject | campo: Sum ({@ValorDebito}) | 7239 | 112 | 1368 |
| Text27 | TextObject | texto: Total Geral :  | 5943 | 112 | 1296 |
| Line6 | LineObject |  | 5925 | 57 | 5236 |

### Secao TSection3 (tipo: PageFooter; altura: 317)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line2 | LineObject |  | 45 | 33 | 11055 |
| Text11 | TextObject | texto: PrintDate - PrintTime | 60 | 50 | 11040 |

## Subrelatorios

Quantidade: 0

## Candidatos a logo (por nome ou objeto de imagem)

- campo_banco: Imagens.Logotipo
- objeto: Logotipo1 (BlobFieldObject) na secao PageHeaderSection2 = campo: {Imagens.Logotipo}

## Candidatos a nome da empresa (por nome)

- campo_banco: extrato_caixa.empresa_id
- campo_banco: extrato_caixa.empresa_grupo_id
- campo_banco: extrato_caixa.pessoa_razao_social
- campo_banco: extrato_caixa.pessoa_fantasia
- campo_banco: extrato_caixa.razao_social
- formula: {@Empresa}
- objeto: Empresa2 (FieldObject) na secao PageHeaderSection2 = campo: {@Empresa}
- objeto: Empresa1 (FieldObject) na secao PageHeaderSection2 = campo: {@Empresa}
- objeto: empresaid1 (FieldObject) na secao TSection4 = campo: {extrato_caixa.empresa_id}
