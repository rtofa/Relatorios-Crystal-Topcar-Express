# A - Harness de dados de teste: ExtratoCaixaBanco.rpt atual x PDF de referencia

- Data/hora: 2026-12-18
- Relatorio executado (somente leitura): `RELATORIOS\ExtratoCaixaBanco.rpt` (copia temporaria, nunca salvo)
- Dados de teste: 43 lancamentos da conta 2 - CAIXA do PDF de referencia (uso autorizado pelo usuario como dados de teste locais)
- Scripts novos: `tools\build-testdata.py`, `tools\run-with-testdata.ps1`
- Saidas: `evidence\research\testdata-conta2.json`, `evidence\research\base-with-testdata.pdf` (2 paginas)

## Resultado resumido

1. O harness FUNCIONA: o `.rpt` (fonte ADO.NET XML) executa com um `System.Data.DataSet` montado em memoria e exporta PDF.
2. Valores: 43 de 43 linhas iguais ao PDF de referencia (Emp, Documento, tipo, Data, Valor Entrada, Valor Saida, Saldo Acumulado). Saldo inicial 1.135,80 igual.
   13 de 13 subtotais diarios: os TRES numeros (e o saldo) batem com a referencia, MAS as duas somas aparecem TROCADAS de coluna (ver O1).
   Totais da conta: 1.289,65 / 6.130,65 / 5.976,80 (mesmos tres numeros da referencia; as duas somas trocadas de coluna).
3. Veredito O1: CONFIRMADO. Nas linhas de Subtotal e de Totais do relatorio atual, a soma de DEBITO (saidas) fica sob o titulo "Valor Entrada" e a soma de CREDITO (entradas) fica sob "Valor Saida".
4. Hash do `.rpt` identico antes e depois (73A59A34...D0B0D0). Hashes de `PedidoCliente.rpt` e do PDF de referencia conferem com o baseline.

## Metodo

### 1. Extracao dos dados do PDF (`tools\build-testdata.py`)
- `pypdf` 7.0.0 com `page.extract_text(visitor_text=...)`, compondo as matrizes `cm` e `tm` para obter x/y de cada fragmento.
- Linhas agrupadas por y (tolerancia 3 pt). Faixas de x (A4, 595 pt): Emp x<38; Documento+Pessoa 38 a 315; Data 315 a 385; 1o valor (Entrada) 385 a 455; 2o valor (Saida) 455 a 520; Saldo >=520.
- Documento / tipo / codigo / pessoa: o PDF imprime numa so area `documento TIPO codigo nome`; separado por expressao regular (tipo = NFE, CP, CX, CR, IMP, EV, SV ou TF; codigo com ponto de milhar).
- Conferencia interna do script: para cada linha, saldo = saldo anterior + Entrada - Saida (43/43), soma das entradas 6.130,65, das saidas 1.289,65, saldo final 5.976,80. O hash do PDF nao mudou.
- Regra de natureza deduzida das formulas: `{@ValorCredito}` = IF natureza_movimentacao = 1 THEN 0 ELSE valor; `{@ValorDebito}` = IF natureza_movimentacao = -1 THEN 0 ELSE valor.
  Portanto **natureza_movimentacao = -1 gera ENTRADA (Credito)** e **natureza_movimentacao = +1 gera SAIDA (Debito)**. (Valor 0 ou nulo geraria o valor nos DOIS lados; nao usado.)
- `tipo_titulo` (formula `{@TipoTitulo}`): CR=51; CP=2; NFE=1; IMP=99; CX=4 (saida) ou 52 (entrada). Nao aparece CX/NFE/IMP na conta 2.
  **Tipo sem mapeamento claro:** `EV` (linha 19, "VENDA DE OLEO USADO", pessoa 4461, entrada de 150,00). A formula nao tem `case` para EV; usei `tipo_titulo = 0` (a formula imprime vazio). Outros tipos vistos em outras contas do PDF (SV, TF) tambem nao tem mapeamento e nao foram usados.
- `saldo_anterior_atual` = -1135.80 em todas as linhas (a formula `{@SaldoAnterior}` multiplica por -1 e resulta em 1.135,80). Demais campos: numericos 0, texto e datas nulos. `conta_contabil_classificacao` = "1.1.1.01" (valor inventado; o PDF nao mostra). `data_lancamento_cadastro` = `data_movimentacao`. `id` sequencial 1..43, ordem do PDF mantida.
- Pessoa: `pessoa_id` = codigo sem ponto de milhar (ex.: 7.564 -> 7564); `pessoa_razao_social` = nome impresso (linha 19 fica sem nome: o PDF nao imprime nome).
- Textos com acento: o `pypdf` nao decodifica alguns acentos deste PDF (aparece U+FFFD). Foram gravados como `?` (ex.: `ALMO?O`, `A?UCAR`). Isso nao altera valores. A comparacao de texto normaliza os nao-ASCII para `?`.

### 2. Execucao (`tools\run-with-testdata.ps1`)
- PowerShell 5.1 x86, `common.ps1` (`Import-CrEngine`, `Open-ReportReadOnly`, `Get-FileSha256`). Nenhuma chamada de gravacao de `.rpt`.
- `DataSet` com tabela `extrato_caixa` (46 colunas; Int32sField=Int32, NumberField=Decimal, StringField=String, DateTimeField=DateTime) e tabela `Imagens` (`Logotipo`, `Barras` como `byte[]`, 1 linha; PNGs sinteticos sem texto).
- JSON lido com `ConvertFrom-Json`; decimais (gravados como texto) por `[decimal]::Parse(..., InvariantCulture)` e datas por `[datetime]::ParseExact('yyyy-MM-dd')`.
- Formulas `{@Titulo}`, `{@Empresa}`, `{@DataInicio}`, `{@DataFim}` ajustadas so no `Text` da copia carregada (valores: "Relatorio extrato caixa/banco", "EMPRESA TESTE", "01/12/2026", "17/12/2026").
- Exportacao: `ExportToDisk(ExportFormatType.PortableDocFormat, ...)`.

Saida do comando final:

```
Motor: 13.0.33.4485 ; processo: 32 bits
Hash .rpt antes : 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0
Linhas no JSON: 43
DataSet: extrato_caixa=46 colunas/43 linhas ; Imagens=2 colunas/1 linha
Ligacao de dados: PerTable
PDF exportado: C:/Users/conta/MEUS PROJETOS/Relat�rios Crystal/RELAT�RIOS/specs/001-extrato-caixa-geral/evidence/research/base-with-testdata.pdf (45617 bytes)
Hash .rpt depois: 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0
Hash inalterado : True
```

## Obstaculos

1. **`SetDataSource(DataSet)` falhou na exportacao.** Com `$doc.SetDataSource($ds)` a chamada passou, mas `ExportToDisk` retornou "Falha de logon no banco de dados." (o `.rpt` tem duas conexoes internas do tipo CRQE, `extrato_caixa` e `Imagem`, sem usuario/senha).
   Solucao: ligar tabela por tabela, `Database.Tables[i].SetDataSource(DataTable)` (`-BindMode PerTable`, padrao do script). Com `PerTable` e com `Both` o PDF saiu (45.617 bytes, 2 paginas). O modo `DataSet` fica disponivel no script apenas para reproduzir o erro. Nao investiguei a causa exata (hipotese: o `SetDataSource(DataSet)` nao substitui a conexao da tabela `Imagens`, cujo servidor se chama `Imagem`).
2. `pypdf` junta varios campos de um mesmo bloco de texto do PDF EXPORTADO (o Crystal usa `Td` dentro de um `BT`), e a ordem sai misturada (`0,00 135,00 1.270,80 1 01/12/202611778`). Para o PDF exportado usei um leitor de fluxo de conteudo proprio (decodifica `ToUnicode`, calcula posicao inicial e final de cada fragmento com `Widths`). Esse leitor e o comparador ficaram no scratchpad (`...\scratchpad\A\layout.py`, `compare.py`), fora do projeto.
3. Acentos nao decodificados pelo `pypdf` (ver acima) - so afeta texto, nao numeros.

## Comparacao com o PDF de referencia (conta 2 - CAIXA)

### Cabecalho e saldo inicial

| Item | Referencia | Exportado | Status |
|---|---|---|---|
| Empresa | AGROAR ASSISTENCIA TECNICA LTDA | EMPRESA TESTE (parametro; a aplicacao define) | n/a (definido por parametro) |
| Titulo | Relatorio extrato caixa/banco | Relatorio extrato caixa/banco | OK |
| Data Inicial / Final | 01/12/2026 / 17/12/2026 | 01/12/2026 / 17/12/2026 | OK |
| Saldo inicial da conta | 1.135,80 | 1.135,80 (campo "Saldo Anterior :" do cabecalho de grupo) | OK |
| Ordem das colunas | Emp, Documento, Pessoa, Data, Entrada, Saida, Saldo | Emp, Documento, tipo, Historico(vazio), Data, Entrada, Saida, Saldo | DIFERE (layout atual; esperado, ja mapeado em mapeamento.md) |
| Paginas | 10 (todas as contas) | 2 (so a conta 2) | n/a |

### 43 linhas (documento, tipo, data, valores, saldo acumulado)

Resultado: **43 de 43 linhas iguais** em todos os campos comparados (Emp, Documento, tipo, Data, Valor Entrada, Valor Saida, Saldo Acumulado).
A coluna "Tipo" e a sigla impressa pela formula `{@TipoTitulo}` (linha 19, tipo EV: vazio, conforme esperado). O relatorio atual nao imprime codigo/nome da pessoa nem o campo Historico (sem dado no teste).

| # | Data | Documento (PDF ref) | Entrada ref | Entrada exp. | Saida ref | Saida exp. | Saldo ref | Saldo exp. | Tipo | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 01/12/2026 | 11778 | 135,00 | 135,00 | 0,00 | 0,00 | 1.270,80 | 1.270,80 | CR | OK |
| 2 | 02/12/2026 | 11793 | 150,00 | 150,00 | 0,00 | 0,00 | 1.420,80 | 1.420,80 | CR | OK |
| 3 | 02/12/2026 | 200514 | 0,00 | 0,00 | 45,00 | 45,00 | 1.375,80 | 1.375,80 | CP | OK |
| 4 | 02/12/2026 | 204884 | 0,00 | 0,00 | 45,00 | 45,00 | 1.330,80 | 1.330,80 | CP | OK |
| 5 | 03/12/2026 | 1139 | 25,00 | 25,00 | 0,00 | 0,00 | 1.355,80 | 1.355,80 | CR | OK |
| 6 | 04/12/2026 | 11824 | 380,00 | 380,00 | 0,00 | 0,00 | 1.735,80 | 1.735,80 | CR | OK |
| 7 | 04/12/2026 | 74810 | 0,00 | 0,00 | 45,00 | 45,00 | 1.690,80 | 1.690,80 | CP | OK |
| 8 | 05/12/2026 | 11843 | 380,00 | 380,00 | 0,00 | 0,00 | 2.070,80 | 2.070,80 | CR | OK |
| 9 | 07/12/2026 | 173781 HDS | 0,00 | 0,00 | 30,00 | 30,00 | 2.040,80 | 2.040,80 | CP | OK |
| 10 | 07/12/2026 | 177839 SELVANO | 0,00 | 0,00 | 30,00 | 30,00 | 2.010,80 | 2.010,80 | CP | OK |
| 11 | 07/12/2026 | 173726 HDS | 0,00 | 0,00 | 30,00 | 30,00 | 1.980,80 | 1.980,80 | CP | OK |
| 12 | 07/12/2026 | 173935 | 0,00 | 0,00 | 30,00 | 30,00 | 1.950,80 | 1.950,80 | CP | OK |
| 13 | 07/12/2026 | 124894 | 0,00 | 0,00 | 30,00 | 30,00 | 1.920,80 | 1.920,80 | CP | OK |
| 14 | 07/12/2026 | 499998 | 0,00 | 0,00 | 30,00 | 30,00 | 1.890,80 | 1.890,80 | CP | OK |
| 15 | 07/12/2026 | 11855 | 550,00 | 550,00 | 0,00 | 0,00 | 2.440,80 | 2.440,80 | CR | OK |
| 16 | 07/12/2026 | 66762 | 0,00 | 0,00 | 30,00 | 30,00 | 2.410,80 | 2.410,80 | CP | OK |
| 17 | 07/12/2026 | 11848 | 189,65 | 189,65 | 0,00 | 0,00 | 2.600,45 | 2.600,45 | CR | OK |
| 18 | 07/12/2026 | OS 11848 QAZ5A50 | 0,00 | 0,00 | 189,65 | 189,65 | 2.410,80 | 2.410,80 | CP | OK |
| 19 | 08/12/2026 | VENDA DE OLEO USADO | 150,00 | 150,00 | 0,00 | 0,00 | 2.560,80 | 2.560,80 | (vazio) | OK |
| 20 | 08/12/2026 | 1300625 | 0,00 | 0,00 | 45,00 | 45,00 | 2.515,80 | 2.515,80 | CP | OK |
| 21 | 09/12/2026 | 11894 | 400,00 | 400,00 | 0,00 | 0,00 | 2.915,80 | 2.915,80 | CR | OK |
| 22 | 11/12/2026 | COMPRAS CAFE 4 UN | 0,00 | 0,00 | 106,39 | 106,39 | 2.809,41 | 2.809,41 | CP | OK |
| 23 | 11/12/2026 | COMPRAS A?UCAR 1 UN | 0,00 | 0,00 | 7,59 | 7,59 | 2.801,82 | 2.801,82 | CP | OK |
| 24 | 11/12/2026 | COMPRAS PAPEL HIG 1 UN | 0,00 | 0,00 | 13,49 | 13,49 | 2.788,33 | 2.788,33 | CP | OK |
| 25 | 11/12/2026 | COMPRAS DETERGENTE 3 UN | 0,00 | 0,00 | 8,55 | 8,55 | 2.779,78 | 2.779,78 | CP | OK |
| 26 | 11/12/2026 | COMPRAS SACO DE LIXO 3 UN | 0,00 | 0,00 | 20,97 | 20,97 | 2.758,81 | 2.758,81 | CP | OK |
| 27 | 11/12/2026 | COMPRAS COPAS DESCARTAVEIS 10 UN | 0,00 | 0,00 | 59,50 | 59,50 | 2.699,31 | 2.699,31 | CP | OK |
| 28 | 11/12/2026 | COMPRAS QBOA 1 UN | 0,00 | 0,00 | 11,49 | 11,49 | 2.687,82 | 2.687,82 | CP | OK |
| 29 | 11/12/2026 | COMPRAS COALA 1 UN | 0,00 | 0,00 | 22,59 | 22,59 | 2.665,23 | 2.665,23 | CP | OK |
| 30 | 11/12/2026 | COMPRAS DESINFETANTE 1 UN | 0,00 | 0,00 | 9,49 | 9,49 | 2.655,74 | 2.655,74 | CP | OK |
| 31 | 11/12/2026 | COMPRAS VEJA 2 UN | 0,00 | 0,00 | 26,98 | 26,98 | 2.628,76 | 2.628,76 | CP | OK |
| 32 | 11/12/2026 | COMPRAS RESMA 4 UN | 0,00 | 0,00 | 119,96 | 119,96 | 2.508,80 | 2.508,80 | CP | OK |
| 33 | 11/12/2026 | OS 9992-9857-9919 | 1.728,00 | 1.728,00 | 0,00 | 0,00 | 4.236,80 | 4.236,80 | CR | OK |
| 34 | 11/12/2026 | 2 CAIXA SABAO EM P? MECANICA NOVA | 0,00 | 0,00 | 42,00 | 42,00 | 4.194,80 | 4.194,80 | CP | OK |
| 35 | 11/12/2026 | ALMO?O MATA SEDE WELINTON OS FERRO FORTE | 0,00 | 0,00 | 36,00 | 36,00 | 4.158,80 | 4.158,80 | CP | OK |
| 36 | 11/12/2026 | IDA MOTOR PARTIDA INDUCAR JD LORENDER | 0,00 | 0,00 | 45,00 | 45,00 | 4.113,80 | 4.113,80 | CP | OK |
| 37 | 12/12/2026 | 1153 | 23,00 | 23,00 | 0,00 | 0,00 | 4.136,80 | 4.136,80 | CR | OK |
| 38 | 12/12/2026 | DEVOLU??O ALMO?O ATENDI AR | 0,00 | 0,00 | 45,00 | 45,00 | 4.091,80 | 4.091,80 | CP | OK |
| 39 | 12/12/2026 | 1156 | 20,00 | 20,00 | 0,00 | 0,00 | 4.111,80 | 4.111,80 | CR | OK |
| 40 | 14/12/2026 | FRETE INMTRO | 0,00 | 0,00 | 45,00 | 45,00 | 4.066,80 | 4.066,80 | CP | OK |
| 41 | 16/12/2026 | 42607 | 0,00 | 0,00 | 45,00 | 45,00 | 4.021,80 | 4.021,80 | CP | OK |
| 42 | 16/12/2026 | 438879 | 0,00 | 0,00 | 45,00 | 45,00 | 3.976,80 | 3.976,80 | CP | OK |
| 43 | 17/12/2026 | 11907 | 2.000,00 | 2.000,00 | 0,00 | 0,00 | 5.976,80 | 5.976,80 | CR | OK |

### 13 subtotais diarios

Resultado: os tres numeros de cada subtotal (e o saldo) batem com a referencia nos 13 casos, **mas as duas somas estao em colunas trocadas** em 13 de 13 (posicao igual a referencia: 0 de 13; colunas trocadas: 13 de 13).
O relatorio atual nao imprime rotulo `Subtotal [data]` (so os numeros).

| # | Dia | Ref: 1o valor (Entrada) | Ref: 2o valor (Saida) | Saldo ref | Exportado: valor sob 'Valor Entrada' | Exportado: valor sob 'Valor Saida' | Saldo exp. | Igual a ref. na mesma posicao | Igual a ref. com colunas trocadas |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 01/12/2026 | 135,00 | 0,00 | 1.270,80 | 0,00 (x dir. 448.3) | 135,00 (x dir. 519.6) | 1.270,80 | NAO | SIM |
| 2 | 02/12/2026 | 150,00 | 90,00 | 1.330,80 | 90,00 (x dir. 448.3) | 150,00 (x dir. 519.6) | 1.330,80 | NAO | SIM |
| 3 | 03/12/2026 | 25,00 | 0,00 | 1.355,80 | 0,00 (x dir. 448.3) | 25,00 (x dir. 519.6) | 1.355,80 | NAO | SIM |
| 4 | 04/12/2026 | 380,00 | 45,00 | 1.690,80 | 45,00 (x dir. 448.3) | 380,00 (x dir. 519.6) | 1.690,80 | NAO | SIM |
| 5 | 05/12/2026 | 380,00 | 0,00 | 2.070,80 | 0,00 (x dir. 448.3) | 380,00 (x dir. 519.6) | 2.070,80 | NAO | SIM |
| 6 | 07/12/2026 | 739,65 | 399,65 | 2.410,80 | 399,65 (x dir. 448.3) | 739,65 (x dir. 519.6) | 2.410,80 | NAO | SIM |
| 7 | 08/12/2026 | 150,00 | 45,00 | 2.515,80 | 45,00 (x dir. 448.3) | 150,00 (x dir. 519.6) | 2.515,80 | NAO | SIM |
| 8 | 09/12/2026 | 400,00 | 0,00 | 2.915,80 | 0,00 (x dir. 448.3) | 400,00 (x dir. 519.6) | 2.915,80 | NAO | SIM |
| 9 | 11/12/2026 | 1.728,00 | 530,00 | 4.113,80 | 530,00 (x dir. 448.3) | 1.728,00 (x dir. 519.6) | 4.113,80 | NAO | SIM |
| 10 | 12/12/2026 | 43,00 | 45,00 | 4.111,80 | 45,00 (x dir. 448.3) | 43,00 (x dir. 519.6) | 4.111,80 | NAO | SIM |
| 11 | 14/12/2026 | 0,00 | 45,00 | 4.066,80 | 45,00 (x dir. 448.3) | 0,00 (x dir. 519.6) | 4.066,80 | NAO | SIM |
| 12 | 16/12/2026 | 0,00 | 90,00 | 3.976,80 | 90,00 (x dir. 448.3) | 0,00 (x dir. 519.6) | 3.976,80 | NAO | SIM |
| 13 | 17/12/2026 | 2.000,00 | 0,00 | 5.976,80 | 0,00 (x dir. 448.3) | 2.000,00 (x dir. 519.6) | 5.976,80 | NAO | SIM |

### Totais da conta (linha "Totais :")

| Item | Referencia (SALDO FINAL) | Exportado: sob "Valor Entrada" (x dir. 448,3) | Exportado: sob "Valor Saida" (x dir. 519,6) | Saldo |
|---|---|---|---|---|
| Totais | Entradas 6.130,65 / Saidas 1.289,65 / Saldo final 5.976,80 | 1.289,65 (soma de DEBITO = saidas) | 6.130,65 (soma de CREDITO = entradas) | 5.976,80 (igual) |

O saldo final 5.976,80 bate. "Total Geral :" (TSection7, rodape do relatorio) NAO aparece no PDF exportado: a secao esta com supressao ligada no arquivo (EnableSuppress = True; tambem a secao GroupFooterSection2, que so zera a variavel). Nao investiguei por que "Filtros Utilizados" e o bloco "Simplificado" tambem nao aparecem no PDF (provavelmente supressao condicional; nao verificado).

## Veredito O1

**Confirmado.** Evidencia por coordenadas x no PDF exportado (pontos PDF, borda direita dos numeros, que sao alinhados a direita):

| Elemento | Faixa x do titulo | Borda direita do valor |
|---|---|---|
| Titulo "Valor Entrada" | 413,2 a 451,1 | detalhe (Entrada): 451,1 |
| Titulo "Valor Saida" | 488,1 a 519,6 | detalhe (Saida): 522,4 |
| Subtotal diario: 1o numero | (sob "Valor Entrada") | 448,3 = soma de **{@ValorDebito}** (saidas do dia) |
| Subtotal diario: 2o numero | (sob "Valor Saida") | 519,6 = soma de **{@ValorCredito}** (entradas do dia) |
| Totais: 1o numero | (sob "Valor Entrada") | 448,3 = 1.289,65 (saidas) |
| Totais: 2o numero | (sob "Valor Saida") | 519,6 = 6.130,65 (entradas) |

Exemplo (subtotal de 11/12/2026): referencia 1.728,00 (Entrada) e 530,00 (Saida); relatorio atual mostra 530,00 sob "Valor Entrada" e 1.728,00 sob "Valor Saida". Isso vale para os 13 subtotais e para a linha de Totais.
Causa: em `GroupFooterSection4` e `GroupFooterSection1` o objeto `Sum({@ValorDebito}...)` esta a esquerda (7239 twips) e `Sum({@ValorCredito}...)` a direita (8607), o oposto do detalhe (Entrada a esquerda, 7239; Saida a direita, ~8721). Nenhuma formula e o problema: so a posicao dos objetos. No novo relatorio, os somatorios devem ficar Entrada (credito) sob "Valor Entrada" e Saida (debito) sob "Valor Saida", como no PDF de referencia.

## Limitacoes

- O harness NAO reproduz o que a aplicacao faz em runtime: a aplicacao (TopCar / M8) monta o DataSet real (46 campos, todos preenchidos, ordem das linhas, `natureza_movimentacao`, `saldo_anterior_atual`, contas sem movimento, logotipo) e define as formulas. Aqui os valores foram deduzidos das formulas e do PDF.
- `natureza_movimentacao` (-1 entrada, +1 saida) e `tipo_titulo` (EV = 0) sao deducoes; o comportamento com natureza 0/nulo e outros tipos nao foi testado.
- Tipo numerico das colunas NumberField (Decimal) foi escolhido; o tipo real enviado pela aplicacao pode ser Double (o script tem `-NumberType Double`, nao testado no fim).
- Apenas a conta 2 (uma conta, um dia por grupo conforme o PDF) foi testada; varias contas, contas sem movimento e grupo 3 (`data_lancamento_cadastro`) com datas diferentes nao foram testados.
- O PDF exportado e do motor instalado (13.0.33.4485, x86), nao da aplicacao; fontes e quebras de pagina podem diferir.
- Acentos do PDF de referencia nao foram recuperados (U+FFFD gravado como `?`).
- Imagens (Logotipo, Barras) sao PNGs sinteticos; o layout real do logotipo nao foi validado.
- `Total Geral`, `Filtros Utilizados` e o modo Simplificado nao puderam ser avaliados (suprimidos ou nao exibidos).
