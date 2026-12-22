# Inspecao do relatorio (somente leitura)

- Data/hora: 2026-12-21 08:45:22
- Arquivo: C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt
- Motor: versao do arquivo 13.0.33.4485 (processo 32 bits)
- Hash SHA-256 antes: 84CFAECCAB95AEC4AB7D4FB4641921B3C12D02D77AA6DB71DADDFDF05CBE0344
- Hash SHA-256 depois: 84CFAECCAB95AEC4AB7D4FB4641921B3C12D02D77AA6DB71DADDFDF05CBE0344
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
| Summary | Sum ({@ValorCredito}, {extrato_caixa.data_movimentacao}, "daily") | Sum de {@ValorCredito} |
| Summary | Sum ({@ValorDebito}, {extrato_caixa.data_movimentacao}, "daily") | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorDebito}, {extrato_caixa.conta_contabil_id}) | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorCredito}, {extrato_caixa.conta_contabil_id}) | Sum de {@ValorCredito} |
| Summary | Sum ({@ValorDebito}) | Sum de {@ValorDebito} |
| Summary | Sum ({@ValorCredito}) | Sum de {@ValorCredito} |

## Secoes e objetos

### Secao TSection6 (tipo: ReportHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao PageHeaderSection2 (tipo: PageHeader; altura: 1999)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line1 | LineObject |  | 60 | 1808 | 11126 |
| Titulo2 | FieldObject | campo: {@Titulo} | 60 | 904 | 8298 |
| Text9 | TextObject | texto: {@DataFim} | 9930 | 1044 | 1011 |
| Titulo1 | FieldObject | campo: {@Titulo} | 1995 | 904 | 6363 |
| Text4 | TextObject | texto: Data Final:  | 7996 | 1044 | 1674 |
| Text8 | TextObject | texto: {@DataInicio} | 9930 | 705 | 1011 |
| Text3 | TextObject | texto: Data Inicial:  | 7996 | 705 | 1674 |
| Empresa2 | FieldObject | campo: {@Empresa} | 60 | 393 | 8298 |
| Text5 | TextObject | texto: Página:  | 7996 | 393 | 1674 |
| Empresa1 | FieldObject | campo: {@Empresa} | 1798 | 393 | 6560 |
| Text7 | TextObject | texto: PageNumber de TotalPageCount | 9930 | 393 | 1011 |
| Logotipo1 | BlobFieldObject | campo: {Imagens.Logotipo} | 242 | 185 | 1438 |

### Secao TSection1 (tipo: PageHeader; altura: 697)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Filtro1 | FieldObject | campo: {@Filtro} | 60 | 399 | 11040 |
| Text10 | TextObject | texto: Filtros Utilizados | 60 | 57 | 11040 |

### Secao PageHeaderSection1 (tipo: PageHeader; altura: 331)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text20 | TextObject | texto: Emp | 58 | 54 | 388 |
| Text25 | TextObject | texto: Valor Saída | 8357 | 54 | 1368 |
| Text28 | TextObject | texto: Saldo Acumulado | 9761 | 54 | 1400 |
| Text2 | TextObject | texto: Data | 5995 | 54 | 855 |
| Text29 | TextObject | texto: Pessoa | 1980 | 54 | 3789 |
| Text12 | TextObject | texto: Valor Entrada | 6980 | 54 | 1425 |
| Text14 | TextObject | texto: Documento | 446 | 54 | 874 |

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

### Secao GroupHeaderSection1 (tipo: GroupHeader; altura: 573)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text24 | TextObject | texto: SALDO INICIAL : | 7918 | 176 | 1512 |
| Text18 | TextObject | texto: Conta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} | 238 | 181 | 7179 |
| ValorSaldoAnterior1 | FieldObject | campo: {@ValorSaldoAnterior} | 9805 | 204 | 1242 |
| Box1 | BoxObject |  | 67 | 65 | 11088 |

### Secao GroupHeaderSection3 (tipo: GroupHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao GroupHeaderSection4 (tipo: GroupHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao TSection4 (tipo: Detail; altura: 240)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| ValorDebito1 | FieldObject | campo: {@ValorDebito} | 8357 | 12 | 1368 |
| ValorCredito1 | FieldObject | campo: {@ValorCredito} | 6980 | 12 | 1425 |
| ValorSaldoAtual1 | FieldObject | campo: {@ValorSaldoAtual} | 10150 | 12 | 1011 |
| empresaid1 | FieldObject | campo: {extrato_caixa.empresa_id} | 122 | 12 | 326 |
| datamovimentacao1 | FieldObject | campo: {extrato_caixa.data_movimentacao} | 5995 | 12 | 855 |
| documento1 | FieldObject | campo: {extrato_caixa.documento} | 449 | 12 | 874 |
| TipoTitulo1 | FieldObject | campo: {@TipoTitulo} | 1449 | 12 | 403 |
| pessoaid1 | FieldObject | campo: {extrato_caixa.pessoa_id} | 2045 | 12 | 800 |
| pessoarazaosocial1 | FieldObject | campo: {extrato_caixa.pessoa_razao_social} | 2880 | 12 | 3002 |
| LinhaDetalhe1 | LineObject |  | 62 | 237 | 11124 |

### Secao GroupFooterSection6 (tipo: GroupFooter; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao GroupFooterSection4 (tipo: GroupFooter; altura: 360)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| SomadeValorDebito4 | FieldObject | campo: Sum ({@ValorDebito}, {extrato_caixa.data_movimentacao}, "daily") | 8352 | 12 | 1368 |
| SomadeValorCredito4 | FieldObject | campo: Sum ({@ValorCredito}, {extrato_caixa.data_movimentacao}, "daily") | 6975 | 12 | 1425 |
| ValorSaldoTotal4 | FieldObject | campo: {@ValorSaldoTotal} | 10149 | 12 | 1011 |
| RotuloSubtotal1 | TextObject | texto: Subtotal [{extrato_caixa.data_movimentacao}]: | 4678 | 12 | 1950 |
| LinhaSubtotal1 | LineObject |  | 4637 | 251 | 6549 |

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

### Secao GroupFooterSection1 (tipo: GroupFooter; altura: 626)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text16 | TextObject | texto: SALDO FINAL : | 5614 | 132 | 1296 |
| SomadeValorDebito1 | FieldObject | campo: Sum ({@ValorDebito}, {extrato_caixa.conta_contabil_id}) | 8351 | 132 | 1368 |
| SomadeValorCredito1 | FieldObject | campo: Sum ({@ValorCredito}, {extrato_caixa.conta_contabil_id}) | 6974 | 132 | 1425 |
| ValorSaldoTotal1 | FieldObject | campo: {@ValorSaldoTotal} | 10155 | 132 | 1011 |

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

### Secao TSection3 (tipo: PageFooter; altura: 395)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line2 | LineObject |  | 2 | 33 | 11160 |
| Text11 | TextObject | texto: PrintDate - PrintTime | 58 | 128 | 5000 |
| NomeAplicativo1 | FieldObject | campo: {@NomeAplicativo} | 5018 | 128 | 1400 |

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
- objeto: pessoarazaosocial1 (FieldObject) na secao TSection4 = campo: {extrato_caixa.pessoa_razao_social}

## Verificacao da identidade visual (US3)

Verificacao feita em 2026-12-21 sobre a inspecao acima (somente leitura; hash do .rpt inalterado) e comparada com `inspect-ExtratoCaixaBanco.md` (base).

### (a) Texto fixo de cliente
- Busca por "AGRO", "AGROAR", "ASSISTENCIA TECNICA", "ASSIST", nomes de cliente, CNPJ e endereco em todos os TextObject, formulas e valores padrao: nenhuma ocorrencia, no novo e no base.
- TextObjects do novo contem apenas rotulos genericos (Data, Documento, Pessoa, Emp, Valor Entrada, Valor Saida, Saldo Acumulado, Saldo Anterior, SALDO INICIAL/FINAL, Total Geral, Subtotal, Filtros Utilizados, Pagina, Data Inicial/Final, PrintDate - PrintTime, rotulo "Conta: {id} - {nome}").
- Valores padrao das formulas: {@Empresa} = "" (vazio); {@Titulo} = "Relatorio Demonstracao"; {@DataInicio} e {@DataFim} = "01/01/2015"; {@Filtro} = "". Sao valores de demonstracao, sem dado de cliente. {@NomeAplicativo} = "M8 Sistemas" (nome do fornecedor do software, nao de cliente; igual no base). Q3: o rodape mostra {@NomeAplicativo}.
- Base: mesmo resultado, nenhum texto fixo de cliente. As unicas strings fixas "M8 Sistemas" e "Relatorio Demonstracao" existem nos dois arquivos.

### (b) Imagens fixas
- Unico objeto de imagem: Logotipo1, BlobFieldObject, campo {Imagens.Logotipo} (campo de banco, permitido). Nenhum PictureObject (imagem embutida) no novo. {Imagens.Barras} existe como campo de tabela, mas nao ha objeto que o exiba.

### (c) Origem do nome da empresa
- Vem da formula {@Empresa} (padrao vazio), usada em Empresa1 (esq. 1798, topo 393, larg. 6560) e Empresa2 (esq. 60, topo 393, larg. 8298), preenchida pela aplicacao em tempo de execucao. Nao ha texto fixo.
- Decisao Q1 = padrao recomendado (nome da empresa em {@Empresa}, sem texto fixo). DIVERGENCIA registrada, nao resolvida: a tarefa T033 do tasks.md previa verificar que o nome vem de campo do banco; no novo vem de formula alimentada pela aplicacao. Os campos de banco empresa_id e empresa_grupo_id existem, mas so empresa_id e impresso (coluna "Emp"), sem nome.

### (d) Logo
- Logotipo1 em {Imagens.Logotipo}, secao PageHeaderSection2: esquerda 242, topo 185, largura 1438. Esquerda, topo e largura CONFEREM com o esperado (base: 308/224/1440).
- Altura (esperado 1435) e supressao quando PageNumber > 1: a inspecao nao lista altura nem formula de supressao, portanto NAO foram verificadas aqui; exigem conferencia separada (ex. PDF multipagina ou leitura de propriedades do objeto).

### Conclusao
Nenhum texto fixo de cliente no novo nem no base. Pendente: altura e supressao da logo, e a divergencia Q1/T033.

### Complemento (2026-12-21, sessão principal)
- Altura do `Logotipo1` = 1435 (log `implement-layout-log.md`) e a supressão `PageNumber > 1` foi lida do base e preservada (o script só altera posição/tamanho). No PDF de validação a logo não aparece após a página 1 por essa condição.
- Verificação independente (subagente cético, busca em objetos, fórmulas, seções suprimidas e bytes do .rpt): nenhuma identidade fixa. Observações: `{@NomeAplicativo}` tem padrão "M8 Sistemas" (fornecedor, igual ao base; a aplicação sobrescreve); `Text1` do rodapé sintético (modo Simplificado, não testado) ainda tem "[Classificação: ...]".
- Divergência Q1 × T033: o nome da empresa vem de fórmula `{@Empresa}`, não de campo do banco. Aguarda decisão do usuário.
