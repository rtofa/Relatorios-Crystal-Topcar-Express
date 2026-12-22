# Inspecao do relatorio (somente leitura)

- Data/hora: 2026-12-22 14:46:49
- Arquivo: c:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\PagamentosContaContabil.rpt
- Motor: versao do arquivo 13.0.33.4485 (processo 32 bits)
- Hash SHA-256 antes: 0D237C942534166D20037C8B0C1144CC1BE1E7A5AE71B1055B8D2ADF437DDBFC
- Hash SHA-256 depois: 0D237C942534166D20037C8B0C1144CC1BE1E7A5AE71B1055B8D2ADF437DDBFC
- Hash inalterado: True

## Tabelas e conexao (sem credenciais)

| Tabela | Local | Servidor | Banco | Qtde campos |
|---|---|---|---|---|
| lancamentos | lancamentos | lancamentos |  | 45 |
| Imagens | Imagens | Imagem |  | 2 |

## Campos de banco

| Tabela | Campo | Nome na formula | Tipo |
|---|---|---|---|
| lancamentos | id | {lancamentos.id} | Int32sField |
| lancamentos | tipo_movimentacao | {lancamentos.tipo_movimentacao} | Int32sField |
| lancamentos | tipo_titulo | {lancamentos.tipo_titulo} | Int32sField |
| lancamentos | valor | {lancamentos.valor} | NumberField |
| lancamentos | valor_liquido | {lancamentos.valor_liquido} | NumberField |
| lancamentos | titulo_id | {lancamentos.titulo_id} | Int32sField |
| lancamentos | conta_contabil_id | {lancamentos.conta_contabil_id} | Int32sField |
| lancamentos | movimentacao_id | {lancamentos.movimentacao_id} | Int32sField |
| lancamentos | meio_pagamento | {lancamentos.meio_pagamento} | Int32sField |
| lancamentos | conta_contabil_nome | {lancamentos.conta_contabil_nome} | StringField |
| lancamentos | operacao_financeira_id | {lancamentos.operacao_financeira_id} | Int32sField |
| lancamentos | operacao_financeira_nome | {lancamentos.operacao_financeira_nome} | StringField |
| lancamentos | operacao_financeira_classificacao | {lancamentos.operacao_financeira_classificacao} | StringField |
| lancamentos | conta_contabil_classificacao | {lancamentos.conta_contabil_classificacao} | StringField |
| lancamentos | conta_contabil_tipo_conta | {lancamentos.conta_contabil_tipo_conta} | Int32sField |
| lancamentos | titulos_documento | {lancamentos.titulos_documento} | StringField |
| lancamentos | titulos_descricao | {lancamentos.titulos_descricao} | StringField |
| lancamentos | titulos_observacao | {lancamentos.titulos_observacao} | StringField |
| lancamentos | empresa_razao_social | {lancamentos.empresa_razao_social} | StringField |
| lancamentos | empresa_fantasia | {lancamentos.empresa_fantasia} | StringField |
| lancamentos | pessoa_razao_social | {lancamentos.pessoa_razao_social} | StringField |
| lancamentos | pessoa_fantasia | {lancamentos.pessoa_fantasia} | StringField |
| lancamentos | pessoa_telefone | {lancamentos.pessoa_telefone} | StringField |
| lancamentos | empresa_id | {lancamentos.empresa_id} | Int32sField |
| lancamentos | pessoa_id | {lancamentos.pessoa_id} | Int32sField |
| lancamentos | titulos_valor | {lancamentos.titulos_valor} | NumberField |
| lancamentos | titulos_saldo | {lancamentos.titulos_saldo} | NumberField |
| lancamentos | titulos_juros | {lancamentos.titulos_juros} | NumberField |
| lancamentos | titulos_percentual_juros | {lancamentos.titulos_percentual_juros} | NumberField |
| lancamentos | titulos_multa | {lancamentos.titulos_multa} | NumberField |
| lancamentos | titulos_percentual_multa | {lancamentos.titulos_percentual_multa} | NumberField |
| lancamentos | titulos_desconto | {lancamentos.titulos_desconto} | NumberField |
| lancamentos | titulos_percentual_desconto | {lancamentos.titulos_percentual_desconto} | NumberField |
| lancamentos | titulos_outras_despesas | {lancamentos.titulos_outras_despesas} | NumberField |
| lancamentos | titulos_id | {lancamentos.titulos_id} | Int32sField |
| lancamentos | condicao_pagamento_id | {lancamentos.condicao_pagamento_id} | Int32sField |
| lancamentos | condicoes_pagamentos_nome | {lancamentos.condicoes_pagamentos_nome} | StringField |
| lancamentos | condicoes_pagamentos_meio | {lancamentos.condicoes_pagamentos_meio} | Int32sField |
| lancamentos | condicoes_pagamentos_tipo | {lancamentos.condicoes_pagamentos_tipo} | Int32sField |
| lancamentos | data_movimentacao | {lancamentos.data_movimentacao} | DateTimeField |
| lancamentos | data_lancamento | {lancamentos.data_lancamento} | DateTimeField |
| lancamentos | data_emissao | {lancamentos.data_emissao} | DateTimeField |
| lancamentos | data_vencimento | {lancamentos.data_vencimento} | DateTimeField |
| lancamentos | meio_pagamento_id | {lancamentos.meio_pagamento_id} | Int32sField |
| lancamentos | meio_pagamentos_nome | {lancamentos.meio_pagamentos_nome} | StringField |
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

### {@ValorRecebido} (tipo: NumberField)

```
0//{Titulos.valor} - {Titulos.saldo}
```

### {@Simplificado} (tipo: NumberField)

```
0
```

### {@TipoMovimentacao} (tipo: StringField)

```
select {lancamentos.tipo_movimentacao}
case 0: "Caixa"
case 1: "CP"
case 2: "AN"
```

### {@NomeAplicativo} (tipo: StringField)

```
"M8 Sistemas"
```

### {@Valor} (tipo: NumberField)

```
if {lancamentos.tipo_movimentacao} = 5 then {lancamentos.valor} * -1 else {lancamentos.valor}
```

### {@GrupoLancamento} (tipo: StringField)

```
if {lancamentos.tipo_titulo} <> 99 then "1: Pagamentos" ELSE "2: Adiantamentos"
```

### {@VlLiquido} (tipo: NumberField)

```
if {lancamentos.tipo_movimentacao} = 5 then {lancamentos.valor_liquido}  * -1 else {lancamentos.valor_liquido}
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
| 1 | {lancamentos.conta_contabil_id} | 0 |

## Campos de totalizacao (Summary) e totais acumulados (Running Total)

| Tipo | Nome | Operacao / campo resumido |
|---|---|---|
| Summary | Sum ({@VlLiquido}, {lancamentos.conta_contabil_id}) | Sum de {@VlLiquido} |
| Summary | Sum ({@VlLiquido}) | Sum de {@VlLiquido} |

## Secoes e objetos

### Secao TSection6 (tipo: ReportHeader; altura: 0)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|

### Secao PageHeaderSection2 (tipo: PageHeader; altura: 2001)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line1 | LineObject |  | 75 | 1808 | 11025 |
| Titulo2 | FieldObject | campo: {@Titulo} | 75 | 918 | 9615 |
| Text9 | TextObject | texto: {@DataFim} | 9792 | 1044 | 1308 |
| Titulo1 | FieldObject | campo: {@Titulo} | 2040 | 904 | 5082 |
| Text4 | TextObject | texto: Data Final:  | 7185 | 1044 | 2505 |
| Text8 | TextObject | texto: {@DataInicio} | 9792 | 705 | 1308 |
| Text3 | TextObject | texto: Data Inicial:  | 7185 | 705 | 2505 |
| Empresa2 | FieldObject | campo: {@Empresa} | 75 | 366 | 9615 |
| Text7 | TextObject | texto: PageNumber de TotalPageCount | 9792 | 366 | 1308 |
| Text5 | TextObject | texto: Página:  | 7185 | 366 | 2505 |
| Empresa1 | FieldObject | campo: {@Empresa} | 2040 | 366 | 5082 |
| Logotipo1 | BlobFieldObject | campo: {Imagens.Logotipo} | 300 | 184 | 1440 |

### Secao TSection1 (tipo: PageHeader; altura: 654)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Filtro1 | FieldObject | campo: {@Filtro} | 75 | 340 | 11025 |
| Text6 | TextObject | texto: Filtros Utilizados | 75 | 57 | 5433 |

### Secao PageHeaderSection1 (tipo: PageHeader; altura: 226)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text20 | TextObject | texto: Emp. | 75 | 0 | 384 |
| Text21 | TextObject | texto: Lancto. | 459 | 0 | 561 |
| Text22 | TextObject | texto: Documento | 1020 | 0 | 969 |
| Text24 | TextObject | texto: Emissão | 4692 | 0 | 816 |
| Text25 | TextObject | texto: Vl. Título | 6936 | 0 | 867 |
| Text27 | TextObject | texto: Vl. Líquido | 10149 | 0 | 951 |
| Text17 | TextObject | texto: Pagamento | 5508 | 0 | 867 |
| Text28 | TextObject | texto: Tipo | 6375 | 0 | 561 |
| Text14 | TextObject | texto: Vl. Juros | 7803 | 0 | 714 |
| Text26 | TextObject | texto: Vl. Multas | 8509 | 0 | 824 |
| Text29 | TextObject | texto: Vl. Desc. | 9333 | 0 | 765 |
| Text12 | TextObject | texto: Pessoa | 2040 | 0 | 2601 |

### Secao PageHeaderSection3 (tipo: PageHeader; altura: 1087)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line3 | LineObject |  | 75 | 570 | 11025 |
| Line4 | LineObject |  | 75 | 969 | 11025 |
| Text2 | TextObject | texto: Valor Líquido | 10149 | 682 | 951 |
| Text15 | TextObject | texto: Relatório Simplificado/Resumido | 75 | 171 | 5433 |
| Text10 | TextObject | texto: Conta Contábil | 459 | 682 | 4182 |

### Secao GroupHeaderSection1 (tipo: GroupHeader; altura: 257)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text1 | TextObject | texto: Conta Contábil : {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | 75 | 31 | 11025 |

### Secao TSection4 (tipo: Detail; altura: 226)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| TipoMovimentacao1 | FieldObject | campo: {@TipoMovimentacao} | 6375 | 0 | 561 |
| datamovimentacao1 | FieldObject | campo: {lancamentos.data_movimentacao} | 5508 | 0 | 867 |
| titulosdocumento1 | FieldObject | campo: {lancamentos.titulos_documento} | 1020 | 0 | 969 |
| titulosid1 | FieldObject | campo: {lancamentos.titulos_id} | 459 | 0 | 561 |
| empresaid1 | FieldObject | campo: {lancamentos.empresa_id} | 75 | 0 | 384 |
| titulosvalor1 | FieldObject | campo: {lancamentos.titulos_valor} | 6936 | 0 | 867 |
| titulosjuros1 | FieldObject | campo: {lancamentos.titulos_juros} | 7803 | 0 | 714 |
| titulosmulta1 | FieldObject | campo: {lancamentos.titulos_multa} | 8517 | 0 | 816 |
| titulosdesconto1 | FieldObject | campo: {lancamentos.titulos_desconto} | 9333 | 0 | 765 |
| VlLiquido1 | FieldObject | campo: {@VlLiquido} | 10149 | 0 | 951 |
| Text13 | TextObject | texto: {lancamentos.pessoa_id} - {lancamentos.pessoa_fantasia} | 2040 | 0 | 2601 |
| dataemissao2 | FieldObject | campo: {lancamentos.data_emissao} | 4692 | 0 | 816 |

### Secao GroupFooterSection2 (tipo: GroupFooter; altura: 383)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text16 | TextObject | texto: Total Por Conta Contábil [ {lancamentos.conta_contabil_nome} ] :  | 4641 | 155 | 5457 |
| Line8 | LineObject |  | 5814 | 60 | 5286 |
| SomadeVlLiquido1 | FieldObject | campo: Sum ({@VlLiquido}, {lancamentos.conta_contabil_id}) | 10149 | 155 | 951 |

### Secao GroupFooterSection1 (tipo: GroupFooter; altura: 244)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| SomadeVlLiquido2 | FieldObject | campo: Sum ({@VlLiquido}, {lancamentos.conta_contabil_id}) | 10149 | 0 | 951 |
| Text30 | TextObject | texto:  {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | 459 | 0 | 5916 |

### Secao ReportFooterSection1 (tipo: ReportFooter; altura: 411)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text18 | TextObject | texto: Total Geral : | 4641 | 157 | 5457 |
| Line6 | LineObject |  | 5999 | 57 | 5101 |
| SomadeVlLiquido4 | FieldObject | campo: Sum ({@VlLiquido}) | 10149 | 157 | 951 |

### Secao TSection7 (tipo: ReportFooter; altura: 402)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Text19 | TextObject | texto: Total Geral :     | 4641 | 112 | 5457 |
| Line5 | LineObject |  | 4026 | 60 | 7074 |
| SomadeVlLiquido5 | FieldObject | campo: Sum ({@VlLiquido}) | 10149 | 112 | 951 |

### Secao TSection3 (tipo: PageFooter; altura: 475)

| Objeto | Tipo | Conteudo / fonte | Esquerda | Topo | Largura |
|---|---|---|---|---|---|
| Line2 | LineObject |  | 75 | 113 | 11025 |
| Text11 | TextObject | texto: PrintDate - PrintTime | 78 | 210 | 2775 |

## Subrelatorios

Quantidade: 0

## Candidatos a logo (por nome ou objeto de imagem)

- campo_banco: Imagens.Logotipo
- objeto: Logotipo1 (BlobFieldObject) na secao PageHeaderSection2 = campo: {Imagens.Logotipo}

## Candidatos a nome da empresa (por nome)

- campo_banco: lancamentos.empresa_razao_social
- campo_banco: lancamentos.empresa_fantasia
- campo_banco: lancamentos.pessoa_razao_social
- campo_banco: lancamentos.pessoa_fantasia
- campo_banco: lancamentos.empresa_id
- formula: {@Empresa}
- objeto: Empresa2 (FieldObject) na secao PageHeaderSection2 = campo: {@Empresa}
- objeto: Empresa1 (FieldObject) na secao PageHeaderSection2 = campo: {@Empresa}
- objeto: empresaid1 (FieldObject) na secao TSection4 = campo: {lancamentos.empresa_id}
- objeto: Text13 (TextObject) na secao TSection4 = texto: {lancamentos.pessoa_id} - {lancamentos.pessoa_fantasia}
