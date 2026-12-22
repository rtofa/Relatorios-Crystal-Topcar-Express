# Comparacao de layout: PDF novo x PDF de referencia

- Referencia: `Impresso- ExtratoCaixaBanco.pdf`
- Novo: `novo.pdf`
- Contas comparadas: 2, 3, 6
- Tolerancia de posicao: 1.2 pt (~24 twips) em x e y.
- Dados de teste: lancamentos do proprio PDF de referencia (uso autorizado). O PDF novo e gerado pelo motor x86 com DataSet de teste; a paginacao pode diferir (fonte/driver).

## 1. Cabecalho da pagina 1 e titulos de coluna

| Status | Item | Detalhe |
|---|---|---|
| OK | Titulo "Emp": inicio x e y | ref x0=20.9 y=712.8 | novo x0=20.9 y=712.6 |
| OK | Titulo "Documento": inicio x e y | ref x0=40.3 y=712.8 | novo x0=40.3 y=712.6 |
| OK | Titulo "Pessoa": inicio x e y | ref x0=117.0 y=712.8 | novo x0=117.0 y=712.6 |
| OK | Titulo "Data": inicio x e y | ref x0=330.2 y=712.8 | novo x0=332.5 y=712.6 |
| OK | Titulo "ValorEntrada": presente e alinhado a direita | borda direita ref=438.2 | novo=438.2 |
| OK | Titulo "ValorSa": presente e alinhado a direita | borda direita ref=504.2 | novo=504.2 |
| OK | Titulo "SaldoAcumulado": presente e alinhado a direita | borda direita ref=576.1 | novo=576.0 |
| OK | Ordem fisica dos titulos de coluna (Saldo Acumulado por ultimo) | ref=Emp > Documen > Pessoa > Data > Valor Entrada > Valor Sa | novo=Emp > Documen > Pessoa > Data > Valor Entrada > Valor Sa |
| OK | Linhas do cabecalho (posicao vertical) | ref=[763.2, 770.3, 780.2, 795.8] | novo=[763.0, 770.1, 780.0, 795.7] |
| info | Texto do cabecalho (ref) | AGROAR ASSISTENCIA TECNICA LTDA Pá gina : 1 de10 Data Inicial : 01 / 12 / 2026 Relatório extrato caixa/banco Data Final : 17 / 12 / 2026 |
| info | Texto do cabecalho (novo) | EMPRESA TESTE Página : 1 de 2 Data Inicial: 01/12/2026 Relatorio extrato caixa/banco Data Final: 17/12/2026 |

## 2. Graficos (pagina 1)

| Status | Item | Detalhe |
|---|---|---|
| OK | Faixa cinza dos titulos (y inferior/superior) | ref=(707.40004325, 723.96004475) | novo=(707.4, 723.9499999999999) |
| OK | Linha grossa sob o cabecalho (y) | ref=733.6 | novo=733.0 |
| OK | Caixa da conta 2 (y inferior/superior) | ref=(677.8, 701.2) | novo=(678.0, 700.6) |
| info | Linhas pontilhadas/tracejadas na pagina 1 | ref=48 | novo=48 |

## 3.2 Conta 2

| Status | Item | Detalhe |
|---|---|---|
| info | Cabecalho da conta | ref=`Conta :2- CAIXA SALDO INICIAL :` novo=`Conta: 2 - CAIXA SALDO INICIAL :` |
| OK | Saldo inicial | ref=1.135,80 novo=1.135,80 |
| OK | Cabecalho "Conta: 2 - nome" sem [Classificacao] | novo contem "Classifica": False |
| OK | Sequencia de linhas (detalhe/subtotal/saldo final) | ref: 43 detalhes, 13 subtotais, 1 saldos finais | novo: 43, 13, 1 |
| OK | Valores e datas linha a linha (entrada, saida, saldo acumulado) | 57 linhas comparadas; 0 divergencias |
| info | Borda direita dos 3 valores (detalhe) | referencia=[438.2, 504.2, 576.1] novo=[438.2, 504.2, 576.1] |
| OK | Colunas Entrada, Saida e Saldo alinhadas a direita (detalhe) | Entrada sob "Valor Entrada", Saida sob "Valor Saida" |
| info | Borda direita dos 3 valores (subtotal) | referencia=[438.0, 504.0, 576.0] novo=[438.0, 504.0, 576.0] |
| OK | Colunas Entrada, Saida e Saldo alinhadas a direita (subtotal) | Entrada sob "Valor Entrada", Saida sob "Valor Saida" |
| info | Borda direita dos 3 valores (saldo_final) | referencia=[437.9, 504.0, 576.3] novo=[437.9, 503.9, 576.4] |
| OK | Colunas Entrada, Saida e Saldo alinhadas a direita (saldo_final) | Entrada sob "Valor Entrada", Saida sob "Valor Saida" |
| OK | SALDO FINAL (entradas, saidas, saldo final) | ref=['6.130,65', '1.289,65', '5.976,80'] novo=['6.130,65', '1.289,65', '5.976,80'] |
| OK | Passo vertical conta -> saldo_inicial (pt) | ref=3.2 novo=3.4 |
| OK | Passo vertical detalhe -> detalhe (pt) | ref=12.0 novo=12.0 |
| OK | Passo vertical detalhe -> subtotal (pt) | ref=13.1 novo=13.1 |
| OK | Passo vertical saldo_inicial -> detalhe (pt) | ref=16.0 novo=15.9 |
| OK | Passo vertical subtotal -> detalhe (pt) | ref=16.9 novo=16.9 |
| OK | Passo vertical subtotal -> saldo_final (pt) | ref=24.0 novo=24.1 |

## 3.3 Conta 3

| Status | Item | Detalhe |
|---|---|---|
| info | Cabecalho da conta | ref=`Conta :3- COFRE SALDO INICIAL :` novo=`Conta: 3 - COFRE SALDO INICIAL :` |
| OK | Saldo inicial | ref=971,86 novo=971,86 |
| OK | Cabecalho "Conta: 3 - nome" sem [Classificacao] | novo contem "Classifica": False |
| OK | Sequencia de linhas (detalhe/subtotal/saldo final) | ref: 0 detalhes, 0 subtotais, 1 saldos finais | novo: 0, 0, 1 |
| OK | Valores e datas linha a linha (entrada, saida, saldo acumulado) | 1 linhas comparadas; 0 divergencias |
| info | Borda direita dos 3 valores (saldo_final) | referencia=[437.9, 504.0, 576.3] novo=[437.9, 503.9, 576.4] |
| OK | Colunas Entrada, Saida e Saldo alinhadas a direita (saldo_final) | Entrada sob "Valor Entrada", Saida sob "Valor Saida" |
| OK | SALDO FINAL (entradas, saidas, saldo final) | ref=['0,00', '0,00', '971,86'] novo=['0,00', '0,00', '971,86'] |
| OK | Passo vertical conta -> saldo_inicial (pt) | ref=3.4 novo=3.4 |
| OK | Passo vertical saldo_inicial -> saldo_final (pt) | ref=22.9 novo=23.0 |

## 3.6 Conta 6

| Status | Item | Detalhe |
|---|---|---|
| info | Cabecalho da conta | ref=`Conta :6- BANCO SICREDI - AUTOMOTIVO SALDO INICIAL :` novo=`Conta: 6 - BAN CO SICREDI - AUTOMOTIVO SALDO INICIAL :` |
| OK | Saldo inicial | ref=19.396,55 novo=19.396,55 |
| OK | Cabecalho "Conta: 6 - nome" sem [Classificacao] | novo contem "Classifica": False |
| OK | Sequencia de linhas (detalhe/subtotal/saldo final) | ref: 0 detalhes, 0 subtotais, 1 saldos finais | novo: 0, 0, 1 |
| OK | Valores e datas linha a linha (entrada, saida, saldo acumulado) | 1 linhas comparadas; 0 divergencias |
| info | Borda direita dos 3 valores (saldo_final) | referencia=[437.9, 504.0, 576.3] novo=[437.9, 503.9, 576.4] |
| OK | Colunas Entrada, Saida e Saldo alinhadas a direita (saldo_final) | Entrada sob "Valor Entrada", Saida sob "Valor Saida" |
| OK | SALDO FINAL (entradas, saidas, saldo final) | ref=['0,00', '0,00', '19.396,55'] novo=['0,00', '0,00', '19.396,55'] |
| OK | Passo vertical conta -> saldo_inicial (pt) | ref=3.2 novo=3.4 |
| OK | Passo vertical saldo_inicial -> saldo_final (pt) | ref=23.0 novo=23.0 |

## 3b. Passo vertical entre contas consecutivas

| Status | Item | Detalhe |
|---|---|---|
| OK | SALDO FINAL da conta 2 -> cabecalho da conta 3 (pt) | ref=36.5 novo=36.5 |
| info | SALDO FINAL da conta 3 -> cabecalho da conta 6 | nao comparavel (paginas diferentes): ref=None novo=36.5 |

## 4. Rodape de pagina

| Status | Item | Detalhe |
|---|---|---|
| OK | Rodape: posicao vertical (y) | ref=22.8 novo=22.8 |
| OK | Formato "dd/mm/aaaa - hh:mm:ss" | ref=`18 / 12 / 2026 - 07 : 59 : 06TopCar` novo=`21/12/2026 - 08:41:57 TopCar` |
| OK | Texto final "TopCar" (no novo vem de {@NomeAplicativo}; no teste o harness grava TopCar como a aplicacao faria) | ref=`:59:06TopCar` novo=`:41:57TopCar` |

## 5. Palavra "PENDENTE" no PDF novo

| OK | Nenhuma ocorrencia de "PENDENTE" no PDF novo |  |
| OK | Nao imprime "Filtros Utilizados" (filtro vazio) |  |
| OK | Coluna "Historico" removida do cabecalho |  |

## Resultado

- Divergencias: **0**
