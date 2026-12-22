# Elementos do PDF de referencia (somente leitura)

- Arquivo: RELATÓRIOS/REFERENCIAS/Impresso- ExtratoCaixaBanco.pdf
- Paginas: 10
- Hash SHA-256 do PDF (antes): DB1ECA80204C1334E8FC607D2F62A6EE42FD1F7495ECE3E7D69769047600D5A6
- Hash SHA-256 do PDF (depois): DB1ECA80204C1334E8FC607D2F62A6EE42FD1F7495ECE3E7D69769047600D5A6
- PDF inalterado: True
- Conta analisada: 2 - CAIXA (demais contas do PDF ignoradas)

## Cabecalho da pagina 1 (texto extraido, ordem do extrator)

```
17/12/2026
Relatório extrato caixa/banco
Data Final:
01/12/2026Data Inicial:
Página:AGROAR ASSISTENCIA TECNICA LTDA 1 de 10
Emp Valor SaídaValor EntradaDocumento Pessoa Saldo Acumulado Data
SALDO INICIAL:Conta: 2 -CAIXA 1.135,80
1 11778 CR 7.564 MOVISTAR OPERACOES 135,00 0,00 1.270,8001/12/2026
```

## Linha de titulos de coluna (texto extraido)

```
Emp Valor SaídaValor EntradaDocumento Pessoa Saldo Acumulado Data
```

## Saldo inicial da conta

- Linha: `SALDO INICIAL:Conta: 2 -CAIXA 1.135,80`
- Valor: 1.135,80

## Resumo da conta

- Linhas de lancamento: 43
- Subtotais diarios: 13
- Soma do 1o valor da linha: 6.130,65
- Soma do 2o valor da linha: 1.289,65
- Saldo final impresso (linha `SALDO FINAL`): `1.289,656.130,65 5.976,80SALDO FINAL:`
- Numeros nessa linha (ordem do extrator): 1.289,65, 6.130,65, 5.976,80
- Saldo final calculado pela ultima linha: 5.976,80

## Conferencia aritmetica (qual valor e Entrada e qual e Saida)

- Linhas em que saldo = anterior + 1o valor - 2o valor: 43 de 43
- Linhas em que saldo = anterior - 1o valor + 2o valor: 0 de 43
- **Conclusao: o 1o valor da linha e ENTRADA (soma) e o 2o valor e SAIDA (subtrai).**
- Subtotais diarios que batem com a soma das linhas do dia: 13 de 13
- Saldo inicial + soma(1o) - soma(2o) = 5.976,80 (saldo final calculado: 5.976,80)

## Subtotais diarios (linha `Subtotal [data]`)

| Data | 1o valor | 2o valor | Saldo acumulado |
|---|---|---|---|
| 01/12/2026 | 135,00 | 0,00 | 1.270,80 |
| 02/12/2026 | 150,00 | 90,00 | 1.330,80 |
| 03/12/2026 | 25,00 | 0,00 | 1.355,80 |
| 04/12/2026 | 380,00 | 45,00 | 1.690,80 |
| 05/12/2026 | 380,00 | 0,00 | 2.070,80 |
| 07/12/2026 | 739,65 | 399,65 | 2.410,80 |
| 08/12/2026 | 150,00 | 45,00 | 2.515,80 |
| 09/12/2026 | 400,00 | 0,00 | 2.915,80 |
| 11/12/2026 | 1.728,00 | 530,00 | 4.113,80 |
| 12/12/2026 | 43,00 | 45,00 | 4.111,80 |
| 14/12/2026 | 0,00 | 45,00 | 4.066,80 |
| 16/12/2026 | 0,00 | 90,00 | 3.976,80 |
| 17/12/2026 | 2.000,00 | 0,00 | 5.976,80 |

## Primeiras 5 linhas de lancamento (texto antes dos valores)

| Pagina | Texto da linha (Emp, Documento, tipo, codigo e pessoa) | 1o valor | 2o valor | Saldo | Data |
|---|---|---|---|---|---|
| 1 | 1 11778 CR 7.564 MOVISTAR OPERACOES | 135,00 | 0,00 | 1.270,80 | 01/12/2026 |
| 1 | 1 11793 CR 7.570 JULIANO KORCHAK | 150,00 | 0,00 | 1.420,80 | 02/12/2026 |
| 1 | 1 200514 CP 193 CUNHADOS DISTRIBUIDORA DE AUTOPECAS ELETRICAS S.A | 0,00 | 45,00 | 1.375,80 | 02/12/2026 |
| 1 | 1 204884 CP 789 BRAUTOPARTS | 0,00 | 45,00 | 1.330,80 | 02/12/2026 |
| 1 | 1 1139 CR 7.579 REGINALDO MARTINS DOS SANTOS | 25,00 | 0,00 | 1.355,80 | 03/12/2026 |

## Linhas nao classificadas dentro da conta (cabecalhos/rodapes repetidos por pagina)

```
p1: 18/12/2026 - 07:58:57 TopCar
p2: Relatório extrato caixa/banco
p2: 17/12/2026Data Final:
p2: 01/12/2026Data Inicial:
p2: AGROAR ASSISTENCIA TECNICA LTDA Página: 2 de 10
p2: Emp Valor SaídaValor EntradaDocumento Pessoa Saldo Acumulado Data
```

## Posicao fisica das colunas (T012 - resolvido por coordenadas, nao por imagem)

Fonte: coordenadas dos fragmentos de texto da pagina 1 (pypdf, `visitor_text`). A pagina do PDF e
impressa em paisagem (rotacionada). Posicoes em unidades do PDF, da esquerda para a direita:

| Ordem | Coluna (titulo impresso) | x do titulo | x dos valores nas linhas | Conteudo observado na linha |
|---|---|---|---|---|
| 1 | Emp | 28 | 32 | 1 |
| 2 | Documento | 54 | 54 | texto/numero do documento (ex.: `11778`, `COMPRAS RESMA 4 UN`, `OS 9992-9857-9919`) |
| 3 | Pessoa | 156 | 128 | tipo do titulo (`CR`/`CP`/...) + codigo da pessoa + nome (ex.: `CP 1.523 LEVEMAX SUPERATACADO MARACAJU`) |
| 4 | Data | 440 | 425 | data (ex.: `11/12/2026`) |
| 5 | Valor Entrada | 516 | 545 a 565 | 1o valor numerico (soma no saldo) |
| 6 | Valor Saida | 616 | 641 a 653 | 2o valor numerico (subtrai do saldo) |
| 7 | Saldo Acumulado | (a direita) | 724 | saldo apos a linha |

Confirmacao cruzada: a aritmetica do saldo (secao acima) mostra que o 1o valor e Entrada e o 2o e Saida,
e as coordenadas mostram Valor Entrada a esquerda de Valor Saida. As duas evidencias concordam.

Demais posicoes (pagina 1):

- Titulo `Relatorio extrato caixa/banco` e nome da empresa `AGROAR ASSISTENCIA TECNICA LTDA` no cabecalho
  da pagina, a esquerda; `Data Inicial: 01/12/2026`, `Data Final: 17/12/2026` e `Pagina: N de 10` a direita.
- Cabecalho de grupo da conta: `Conta : 2 - CAIXA` a esquerda; `SALDO INICIAL :` e o valor (1.135,80)
  a direita, na altura do Saldo Acumulado.
- Linha `Subtotal [dd/mm/aaaa]:` com valores sob Valor Entrada, Valor Saida e Saldo Acumulado.
- Linha final da conta `SALDO FINAL:` com total de entradas, total de saidas e saldo final.
- Rodape da pagina: `18/12/2026 - 07:58:57 TopCar` (data/hora de impressao seguida do nome da aplicacao).

## Observacoes

- A extracao de texto sozinha nao preserva a posicao horizontal; por isso foram usadas coordenadas e a
  aritmetica do saldo acumulado.
- Nenhuma imagem do PDF foi renderizada (nao ha poppler instalado). Aspectos puramente visuais
  (fonte, tamanho, linhas, caixas) nao foram avaliados.
