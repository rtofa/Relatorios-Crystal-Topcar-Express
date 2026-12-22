# Comparacao de valores: novo x base (mesmos dados de teste)

- Base: `base.pdf` | Novo: `novo.pdf` | Dados: `testdata-validacao.json`
- Dados de teste: lancamentos do PDF de referencia (uso autorizado pelo usuario).
- Criterio: divergencia zero em entrada, saida e saldo acumulado (SC-005).
- Esperado calculado dos dados: Entrada = valor se natureza <> 1; Saida = valor se natureza <> -1; saldo = saldo inicial + Entrada - Saida (regras das formulas do base).

## Conta 2

| Status | Verificacao | Detalhe |
|---|---|---|
| OK | Saldo inicial (novo x esperado) | novo=1.135,80 esperado=1.135,80 |
| OK | Saldo inicial (novo x base) | novo=1.135,80 base=1.135,80 |
| OK | Quantidade de lancamentos (novo x esperado) | novo=43 esperado=43 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x esperado) | 43 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de lancamentos (novo x base) | novo=43 base=43 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x base) | 43 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de subtotais diarios (novo x esperado) | novo=13 esperado=13 |
| OK | Subtotais: data, Entrada, Saida e Saldo (novo x esperado) | divergencias nas linhas [] |
| OK | Subtotais (novo x base): mesmos tres numeros, aceitando a troca de coluna do base (O1) | mesma posicao=0; colunas trocadas no base (O1)=13 de 13 |
| OK | SALDO FINAL: Entradas, Saidas e Saldo final (novo x esperado) | novo=('6.130,65', '1.289,65', '5.976,80') esperado=('6.130,65', '1.289,65', '5.976,80') |
| OK | Totais (novo x base): mesmos tres numeros, aceitando a troca de coluna do base (O1) | novo=('6.130,65', '1.289,65', '5.976,80') base=('1.289,65', '6.130,65', '5.976,80') (troca O1 no base: True) |

## Conta 3

| Status | Verificacao | Detalhe |
|---|---|---|
| OK | Saldo inicial (novo x esperado) | novo=971,86 esperado=971,86 |
| OK | Saldo inicial (novo x base) | novo=971,86 base=971,86 |
| OK | Quantidade de lancamentos (novo x esperado) | novo=0 esperado=0 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x esperado) | 0 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de lancamentos (novo x base) | novo=0 base=0 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x base) | 0 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de subtotais diarios (novo x esperado) | novo=0 esperado=0 |
| OK | Subtotais: data, Entrada, Saida e Saldo (novo x esperado) | divergencias nas linhas [] |
| OK | SALDO FINAL: Entradas, Saidas e Saldo final (novo x esperado) | novo=('0,00', '0,00', '971,86') esperado=('0,00', '0,00', '971,86') |
| info | Base nao imprime "Totais" para conta sem movimento (suprimido por data 01/01/1900); o novo imprime SALDO FINAL (regra R12 do PDF de referencia) | novo=('0,00', '0,00', '971,86') |

## Conta 6

| Status | Verificacao | Detalhe |
|---|---|---|
| OK | Saldo inicial (novo x esperado) | novo=19.396,55 esperado=19.396,55 |
| OK | Saldo inicial (novo x base) | novo=19.396,55 base=19.396,55 |
| OK | Quantidade de lancamentos (novo x esperado) | novo=0 esperado=0 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x esperado) | 0 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de lancamentos (novo x base) | novo=0 base=0 |
| OK | Entrada, Saida e Saldo acumulado de cada lancamento (novo x base) | 0 lancamentos comparados; divergencias nas linhas [] |
| OK | Quantidade de subtotais diarios (novo x esperado) | novo=0 esperado=0 |
| OK | Subtotais: data, Entrada, Saida e Saldo (novo x esperado) | divergencias nas linhas [] |
| OK | SALDO FINAL: Entradas, Saidas e Saldo final (novo x esperado) | novo=('0,00', '0,00', '19.396,55') esperado=('0,00', '0,00', '19.396,55') |
| info | Base nao imprime "Totais" para conta sem movimento (suprimido por data 01/01/1900); o novo imprime SALDO FINAL (regra R12 do PDF de referencia) | novo=('0,00', '0,00', '19.396,55') |

## Resultado

- Divergencias: **0**
