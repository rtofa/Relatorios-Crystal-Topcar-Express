# D - Regras de layout do PDF de referencia (10 paginas)

- Arquivo analisado (somente leitura): `RELATÓRIOS/REFERENCIAS/Impresso- ExtratoCaixaBanco.pdf`
  (SHA-256 `DB1ECA80...00D5A6`, igual ao baseline; nada foi gravado no PDF).
- Metodo: pypdf 7.0.0 (texto com coordenadas por `visitor_text`, fluxo de conteudo de cada pagina,
  imagens da pagina). Coordenadas abaixo em pontos PDF, origem no canto inferior esquerdo, pagina A4
  retrato (595,32 x 841,92 pt; `/Rotate` = 0 em todas as paginas). Nao havia renderizador de PDF; nada foi
  avaliado "a olho" (exceto a imagem do logotipo extraida do PDF).
- Metadados do PDF: Producer `Microsoft: Print To PDF`, Title `Crystal Reports - ExtratoCaixaBanco.jsp`,
  criado em 18/12/2026 07:59:55.
- Autorizacao do usuario: os 43 lancamentos da conta 2 (e os demais dados deste PDF) podem ser usados
  como dados de teste locais da validacao. Este arquivo NAO reproduz nomes/valores linha a linha alem do
  necessario para citar evidencias.
- Scripts temporarios em `C:/Users/conta/AppData/Local/Temp/claude/s/024485367127/scratchpad/D/`
  (`rows.py`, `parse.py`); nada novo foi criado em `tools`.

## 1. Tabela das 10 contas (na ordem impressa)

Todos os valores em R$, exatamente como impressos. "Aritmetica" = saldo inicial + entradas - saidas =
saldo final impresso, saldo acumulado linha a linha e subtotais diarios = soma das linhas do dia
(verificado por script, ver secao 2).

| # | Id | Nome (como impresso) | Saldo inicial | Entradas (impr.) | Saidas (impr.) | Saldo final | Linhas | Subtotais diarios | Paginas em que aparece | Cabecalho da conta em | SALDO FINAL em | Aritmetica |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 | CAIXA | 1.135,80 | 6.130,65 | 1.289,65 | 5.976,80 | 43 | 13 | 1-2 | p1 (y=685,8) | p2 (y=571,8) | OK |
| 2 | 3 | COFRE | 971,86 | 0,00 | 0,00 | 971,86 | 0 | 0 | 2 | p2 (y=535,3) | p2 (y=509,0) | OK |
| 3 | 5 | BANCO SICREDI - ASSISTENCIA | 1.850,53 | 238.231,05 | 173.561,75 | 66.519,83 | 341 | 13 | 2-8 | p2 (y=472,6) | p8 (y=73,8) | OK |
| 4 | 6 | BANCO SICREDI - AUTOMOTIVO | 19.396,55 | 0,00 | 0,00 | 19.396,55 | 0 | 0 | 9 | p9 (y=685,8) | p9 (y=659,5) | OK |
| 5 | 7 | BANCO SICREDI - INVEST - ASSISTENCIA | 72.221,79 | 0,00 | 0,00 | 72.221,79 | 0 | 0 | 9 | p9 (y=623,0) | p9 (y=596,8) | OK |
| 6 | 8 | BANCO SICREDI - INVEST - AUTOMOTIVA | 52.000,00 | 0,00 | 0,00 | 52.000,00 | 0 | 0 | 9 | p9 (y=560,3) | p9 (y=534,1) | OK |
| 7 | 148 | BANCO CONTA - COMPENSA??O (*) | 3.145,56 | 0,00 | 0,00 | 3.145,56 | 0 | 0 | 9 | p9 (y=497,5) | p9 (y=471,4) | OK |
| 8 | 149 | BANCO SANTANDER | 376,78 | 19.600,00 | 19.412,06 | 564,72 | 27 | 5 | 9-10 | p9 (y=434,8) | p10 (y=649,8) | OK |
| 9 | 152 | CAIXA ADIANTAMENTO A FORNECEDOR | 29,59 | 0,00 | 0,00 | 29,59 | 0 | 0 | 10 | p10 (y=613,3) | p10 (y=587,0) | OK |
| 10 | 154 | BANCO SICREDI - JARDIM | -26,98 | 0,00 | 0,00 | -26,98 | 0 | 0 | 10 | p10 (y=550,6) | p10 (y=524,3) | OK |

(*) A extracao de texto devolve U+FFFD no lugar de todos os caracteres acentuados do PDF (fonte
embutida sem ToUnicode: `Relatório`, `Página`, `Saída`, `AÇÚCAR`, ...). O nome da conta 148 e extraido como
`COMPENSA` + 2 caracteres nao decodificados + `O`; a leitura `COMPENSAÇÃO` e INFERIDA, nao verificada.

Totais do PDF (calculados): 411 linhas de lancamento (43 + 341 + 27), 31 subtotais diarios (13 + 13 + 5),
10 cabecalhos de conta, 10 linhas `SALDO FINAL`, 7 contas sem movimento. Contas ordenadas por id numerico
crescente (2, 3, 5, 6, 7, 8, 148, 149, 152, 154); nao e ordem alfabetica nem de texto (148 vem depois de 8).

### Quadro por pagina

| Pag. | Linhas de lancamento | Subtotais | Cabecalhos de conta | Linhas SALDO FINAL | Primeiro item abaixo do cabecalho de colunas | Ultimo item (y) |
|---|---|---|---|---|---|---|
| 1 | 39 | 9 | 1 (conta 2) | 0 | `Conta: 2` + SALDO INICIAL | linha 1156 CR (y=48,6) |
| 2 | 37 | 5 | 2 (contas 3, 5) | 2 (contas 2, 3) | `Subtotal [12/12/2026]` (y=697,8) | linha 11779 CR (y=51,4) |
| 3 | 52 | 2 | 0 | 0 | linha de lancamento (y=698,9) | linha EV 464 (y=50,9) |
| 4 | 52 | 2 | 0 | 0 | linha de lancamento (y=698,9) | linha CR 3.810 (y=50,9) |
| 5 | 52 | 2 | 0 | 0 | linha de lancamento (y=698,9) | linha TF 1 (y=50,9) |
| 6 | 52 | 2 | 0 | 0 | linha de lancamento (y=698,9) | linha TF 1 (y=50,9) |
| 7 | 53 | 1 | 0 | 0 | linha de lancamento (y=698,9) | linha CP 5.262 (y=56,9) |
| 8 | 47 | 3 | 0 | 1 (conta 5) | linha de lancamento (y=698,9) | SALDO FINAL conta 5 (y=73,8) |
| 9 | 25 | 4 | 5 (contas 6, 7, 8, 148, 149) | 4 (contas 6, 7, 8, 148) | `Conta: 6` + SALDO INICIAL (y=685,8) | linha CP 390 (y=55,6) |
| 10 | 2 | 1 | 2 (contas 152, 154) | 3 (contas 149, 152, 154) | linha de lancamento (y=698,9) | SALDO FINAL conta 154 (y=524,3) |

Soma das linhas por pagina: 39+37+52+52+52+52+53+47+25+2 = 411 (confere com a soma por conta).

## 2. Verificacao aritmetica (feita por script sobre as coordenadas)

1. Saldo inicial + entradas - saidas = saldo final impresso: OK nas 10 contas (inclusive 5:
   1.850,53 + 238.231,05 - 173.561,75 = 66.519,83; 149: 376,78 + 19.600,00 - 19.412,06 = 564,72).
2. Saldo acumulado linha a linha (anterior + 1o valor - 2o valor = saldo impresso): 411 de 411 linhas OK
   (43 conta 2, 341 conta 5, 27 conta 149). Nenhuma linha tem entrada e saida simultaneamente > 0 e nenhuma
   tem as duas = 0,00.
3. Subtotais diarios = soma das linhas do dia (entrada, saida) e saldo do subtotal = saldo da ultima linha
   do dia: 31 de 31 OK.
4. Totais da linha `SALDO FINAL` = soma de todas as linhas da conta: OK (43, 341, 27 linhas).
5. Conclusao confirmada: o 1o valor numerico da linha e Entrada (soma) e o 2o e Saida (subtrai).
6. Nota de metodo: dois lancamentos da conta 5 (p4 y=356,9 e p7 y=116,9) tem Documento curto (`8`, `-`) e a
   primeira versao do script os classificou mal; corrigido e re-verificado (os numeros acima sao os finais).

## 3. Regras estruturais numeradas (com evidencia)

### 3.1 Cabecalho de pagina (repete em TODAS as paginas)

R01. Em cada uma das 10 paginas aparecem: nome da empresa (`AGROAR ASSISTENCIA TECNICA LTDA`, y=795,8),
titulo `Relatório extrato caixa/banco` (y=770,3), `Página : N de 10` (y=795,8, x~476-540),
`Data Inicial : 01/12/2026` (y=780,2) e `Data Final : 17/12/2026` (y=763,2). Evidencia: linhas `795.8`,
`780.2`, `770.3`, `763.2` das 10 paginas (rows.txt). Datas e rotulos iguais em todas as paginas; paginacao
`N de TotalPaginas` (p10: `10 de 10`).

R02. Ordem vertical do cabecalho (de cima para baixo): empresa/Pagina (795,8) -> Data Inicial (780,2) ->
titulo (770,3) -> Data Final (763,2) -> regua preta horizontal x 21-577 (y 733, espessura 0,64) -> faixa
cinza #E8E8E8 (RGB 0,9098) x 18-577, y 707-724 com os titulos de coluna (y=712,8). Evidencia: fluxo de
conteudo da p1 (`0.909804 rg`, retangulo 18-577 x 707-724; `S` 0,64 em y 733).

R03. Titulos de coluna repetidos em todas as paginas (y=712,8), nesta ordem fisica: `Emp` (x=21),
`Documento` (x=40), `Pessoa` (x=117), `Data` (x=330), `Valor Entrada` (x=387), `Valor Saída` (x=462),
`Saldo Acumulado` (extraido na mesma corrida de texto que `Pessoa`; ver R39). O titulo e `Pessoa`, nao
`Histórico` (ver issue I1). Evidencia: linha `712.8` em cada pagina.

R04. O logotipo aparece SOMENTE na pagina 1: o PDF inteiro tem 1 unico objeto de imagem (`Image1`, JPEG
500x500, logo "AgroAr" com fundo branco), na p1, ocupando x 30-102, y 743-815 (72 x 72 pt = 1440 twips, igual a
largura de `Logotipo1` no .rpt). Nenhuma outra pagina tem XObject de imagem. Nao ha imagem de codigo de
barras em nenhuma pagina (o campo `Imagens.Barras` nao foi usado visivelmente). Evidencia: `p.images` (p1: 1;
p2-p10: 0) e `p['/Resources']['/XObject']`.

R05. Na p1 empresa e titulo ficam deslocados para a direita do logo (empresa em x=108, titulo em x=118); nas
p2-p10 ficam alinhados a esquerda (x=21), sem logo. Isto casa com os dois pares de objetos do .rpt
(`Empresa1`/`Titulo1` em left=1995 twips ao lado do logo; `Empresa2`/`Titulo2` em left=60 twips), com
supressao condicional por pagina: pagina 1 mostra o par com logo, demais paginas o par sem logo. Evidencia:
linhas `795.8`/`770.3` p1 x 108/118 vs p2 x 21. (A formula de supressao em si NAO foi lida aqui.)

R06. Nao aparecem no PDF: `Filtros Utilizados`/`{@Filtro}`, `Relatório Simplificado/Resumido`, `Total Geral`,
`Totais :` nem `[Classificação: ...]` no cabecalho da conta. Evidencia: busca em todo o texto extraido
(unica ocorrencia de `FILTRO` e a palavra dentro de `FAT CARTAO FILTRO MAQUINA...`, p9). Para o filtro, ver
issue I2.

### 3.2 Estrutura de grupos (conta, dia)

R07. Ordem das contas: por id numerico crescente (2, 3, 5, 6, 7, 8, 148, 149, 152, 154), conforme grupo 1 do
.rpt (`{extrato_caixa.conta_contabil_id}`). Evidencia: ordem de `Conta:` nas p1, p2, p9, p10.

R08. Cabecalho de conta = caixa retangular (borda 0,64, x 21-576, altura ~23 pt) contendo `Conta: <id> - <nome>`
em fonte 13,28 (unid. de conteudo; ~10 pt) a esquerda e `SALDO INICIAL :` (fonte 12,0, x~423-487) com o valor
na mesma faixa a direita (fonte 14,72; valor alinhado a direita, borda direita ~578). O rotulo e `Conta: 2 -
CAIXA` (sem a classificacao). Evidencia: p1 y=685,8 e retangulo y 678-701; p2 y=535,3 e 472,6; p9 5 caixas;
p10 2 caixas. (20 arestas de caixa na p9 = 5 caixas x 4.)

R09. O cabecalho da conta NAO se repete quando a conta continua na pagina seguinte. Conta 2 (p1->p2), conta 5
(p2->p8, 6 paginas de continuacao) e conta 149 (p9->p10): as paginas de continuacao comecam direto com
linha de lancamento ou subtotal, sem `Conta:` nem `SALDO INICIAL`. Evidencia: `Conta` so ocorre em p1, p2,
p9 e p10 (e so onde a conta inicia); p3-p8 nao tem nenhum `Conta`.

R10. Quebra de pagina CONTINUA (fluxo), sem salto de pagina entre contas: a conta 3 inicia no meio da p2
(y=535) logo apos o `SALDO FINAL` da conta 2; p9 contem 5 cabecalhos de conta; p10 comeca com as ultimas 2
linhas da conta 149. Nao ha "nova pagina apos o grupo". Evidencia: quadro por pagina.

R11. Espaco vertical entre contas sem movimento: bloco = cabecalho (y) -> SALDO INICIAL (valor ~3 pt
abaixo, y-3,2) -> SALDO FINAL (y-26 aprox.) ; proximo cabecalho ~62,7 pt abaixo do anterior (p9: 685,8; 623,0;
560,3; 497,5). Evidencia: p9.

R12. Conta sem movimento no periodo: continua aparecendo, com cabecalho, `SALDO INICIAL : <v>` e em seguida
`SALDO FINAL : 0,00 0,00 <v>` (entradas 0,00, saidas 0,00, saldo = saldo inicial). Sem linhas de lancamento e
sem subtotais. Evidencia: contas 3, 6, 7, 8, 148, 152, 154 (7 de 10 contas; ex.: conta 3 p2 y=509: `0,00 0,00
971,86`).

R13. Linhas de lancamento em ordem cronologica ASCENDENTE por data dentro de cada conta, sem repetir
cabecalho de dia; os dias sem movimento nao aparecem (conta 2 pula 06/12, 10/12, 13/12, 15/12). Evidencia:
datas monotonicas em todas as contas com linhas (script). Corresponde ao grupo 2 do .rpt
(`data_movimentacao`).

R14. Ordem DENTRO do dia: nao e por documento, nem por tipo (entrada/saida), nem por valor, nem por saldo
(testado em todos os dias com 2 ou mais linhas: conta 2, 7 dias; conta 5, 13 dias; conta 149, 4 dias;
entradas e saidas aparecem intercaladas, p.ex. conta 5 em 01/12). A ordem nao e deduzivel do PDF. O .rpt tem
um 3o grupo oculto por `{extrato_caixa.data_lancamento_cadastro}` (altura 0), que e a explicacao provavel
(ordem de cadastro do lancamento) - HIPOTESE, nao confirmada pelo PDF. Regra de aceite: preservar a ordem dos
dados fornecidos (data_movimentacao asc, depois data_lancamento_cadastro).

R15. Subtotal diario: apos a ultima linha de cada dia COM movimento aparece `Subtotal [dd/mm/aaaa]:` (rotulo em
x=252, fonte 12,0 negrito) com soma de Entrada (verde), soma de Saida (vermelho) e Saldo Acumulado do fim do dia.
Uma linha fina (0,5) de x=250 a x=577 fica logo abaixo do subtotal. Evidencia: 31 subtotais; todos batem
(secao 2).

R16. Um dia pode ser dividido entre paginas: o subtotal pode ficar em outra pagina que suas linhas. Casos:
conta 2 12/12 (linhas p1, subtotal no topo da p2, y=697,8); conta 5 02/12 (p2-p3), 04/12 (p3-p4), 08/12 (p4-p5),
10/12 (p5-p6), 14/12 (p6-p7), 15/12 (p7-p8); conta 149 15/12 (p9-p10). Nao ha subtotal "viuvo/orfao" alem do
caso da p2 (subtotal sozinho no topo da pagina). Nenhum cabecalho de dia e repetido na continuacao.

R17. Nao ha subtotal por conta separado do `SALDO FINAL` e nao ha total geral das contas no fim do relatorio
(o relatorio termina na p10 com o `SALDO FINAL` da conta 154 em y=524,3; ver R06).

R18. Linha `SALDO FINAL :` por conta (rotulo x=304 e `:` x=361; fonte 12,0 negrito): na ordem fisica, Valor Entrada
(total de entradas, fonte 13,28 verde), Valor Saida (total de saidas, vermelho) e saldo final (fonte 14,72,
azul), valores alinhados a direita nas mesmas colunas. Ocorre uma vez por conta, mesmo quando a conta tem
movimento. Evidencia: p2 y=571,8 (`6.130,65`, `1.289,65`, `5.976,80`); p8 y=73,8; p10 y=649,8 etc. Nao ha linha
nem caixa em volta do `SALDO FINAL`.

R19. Cores (inferidas pelas instrucoes de cor do fluxo e pela contagem de ocorrencias; nao verificadas
visualmente): Entrada = verde (RGB 0,128,0; no fluxo `0 0.501961 0 rg`); Saida = vermelho (255,0,0); valores de `SALDO
INICIAL` e do saldo de `SALDO FINAL` = azul (0,0,255); demais textos pretos. Em cada pagina o numero de
ocorrencias de verde = vermelho = linhas+subtotais (+ `SALDO FINAL`), p.ex. p1: 48 = 39 + 9; p2: 44 = 37 + 5 + 2.
Saldo acumulado das linhas e de subtotais: preto.

### 3.3 Linhas de lancamento

R20. Cada linha ocupa 12,0 pt de passo vertical (373 pares de linhas consecutivas com passo exato de 12,0;
os demais pares tem subtotal/cabecalho/quebra de pagina entre eles). Subtotal: ~13,1 pt abaixo da linha anterior e
~16,9 pt acima da proxima linha. Nao ha quebra de linha dentro de uma linha de lancamento: todas as 411 ficam
em linha unica de 12 pt, mesmo com texto longo (maximo 120 caracteres extraidos, p.ex. `CONSORCIO PARC 07/95
GRUPO 02379 COTA 0342.00 PROPOSTA 009002989 CP 4.481`, conta 5 p8 y=380,9). Evidencia: coordenadas y.

R21. Cada linha de lancamento tem uma linha fina (0,5 pt, x 21-577) logo abaixo; subtotais tem apenas a linha
curta (x 250-577). Evidencia: fluxo de conteudo p1: linhas em y=664,5; 634,5; 622,5; ... e linha curta
em y=651,0; 597,0 ...

R22. Coluna Emp: sempre `1` (x~24). Toda linha comeca com `1`. Evidencia: 411 de 411.

R23. Coluna Documento + Pessoa: aparecem na mesma linha como `<Documento> <Tipo> <Codigo> <Nome>`; Documento pode
ser numerico (`11778`, `200514`) ou texto livre (`COMPRAS RESMA 4 UN`, `OS 9992-9857-9919`,
`TRANSFERENCIA ENTRE CONTAS`) e pode ser curto (`8`, `-`). Pessoa = tipo (`CR`, `CP`, `EV`, `TF`, `SV`; 153 CR,
233 CP, 16 EV, 8 TF, 1 SV) + codigo (com ponto de milhar quando >= 1.000, p.ex. `CR 7.564`) + nome da pessoa.
O nome pode estar vazio (11 casos, p.ex. `CP 390`, `CP 4.748`, `EV 4.461`, conta 149 e 5). Para `TF`/`SV` o
codigo e `1` e o nome e o da empresa (`TF 1 AGROAR ASSISTENCIA TECNICA LTDA`). Evidencia: conta 149 p9 y=385,6
e conta 5 p4 y=464,9.

R24. Posicoes x observadas: Emp 24; Documento 40; corrida de Pessoa comeca em x~96 (nome curto) ou x~162
(nome longo, apos tipo+codigo) - quando o Documento e numerico e curto, Documento+tipo+codigo+nome saem como UMA
corrida de texto iniciada em x=40. A posicao exata do campo Pessoa nao e confiavel por esta extracao; usar
as larguras dos objetos do .rpt (`documento1` 535 twips, `TipoTitulo1` 1610, `historico1` 2580) para
comparar, nao o PDF. Nao foi observado corte/truncamento do texto (verificacao visual nao feita).

R25. Data da linha: `dd/mm/aaaa` (2 digitos de dia e mes, 4 de ano), x=319, alinhada a esquerda, fonte 10,72.

R26. Valor Entrada e Valor Saida: duas colunas SEMPRE preenchidas; a que nao se aplica sai `0,00` (nao fica em
branco). Fonte 10,72 (~8 pt), alinhadas a direita (borda direita ~440 e ~506 pt). Entrada em verde, Saida em
vermelho. Evidencia: p1 `135,00 | 0,00` e `0,00 | 45,00`. 411 de 411 linhas (secao 2).

R27. Saldo Acumulado da linha: fonte 12,0 (~9 pt), alinhado a direita (borda ~577), preto, na mesma altura da
linha (~1 pt abaixo da baseline das demais colunas). Saldo recalculado linha a linha na ordem impressa; nao
reinicia a cada dia nem a cada pagina; reinicia no saldo inicial de cada conta. Evidencia: secao 2 item 2.

### 3.4 Formatos

R28. Numero: milhar com ponto, decimal com virgula, 2 casas, sem simbolo de moeda, sem espaco
(`1.135,80`, `238.231,05`, `0,00`). Evidencia: todas as paginas.

R29. Sinal negativo: prefixo `-` colado ao numero, sem parenteses e sem cor diferente de azul do campo (`-26,98`
na conta 154: SALDO INICIAL e saldo final, p10 y=547,2 e 524,3). Os 411 saldos acumulados de linha sao todos
positivos (min 130,25; max 75.482,44), entao o formato negativo so foi observado nesses 2 valores. Nao ha caso
de entrada ou saida negativa.

R30. Data: `dd/mm/aaaa` em Data Inicial/Data Final, nas linhas e no rotulo `Subtotal [dd/mm/aaaa]:` (colchetes e dois-pontos
depois: `Subtotal [01/12/2026]:`).

R31. Paginacao: `Página : N de T`; `N` 1..10 e `T` = 10. Numero da pagina nao tem zero a esquerda.

### 3.5 Rodape

R32. Rodape em TODAS as paginas, y=22,8, x=21: `dd/mm/aaaa - hh:mm:ss TopCar` (ex.: `18/12/2026 - 07:58:57
TopCar`). A data e a de IMPRESSAO (18/12), distinta de `Data Final` (17/12). Hora variavel: p1 = 07:58:57; p2-p10 =
07:59:06, ou seja, e um campo dinamico (PrintDate/PrintTime), nao texto fixo - nao testar a hora exata.
`TopCar` e o texto final fixo/identificacao da aplicacao (ver issue I3).

R33. Linha fina horizontal (x 18-576, y~35,6) acima do rodape detectada em 6 de 10 paginas (p1, p3-p7) e nao
detectada em p2, p8, p9, p10; causa nao determinada. NAO usar como criterio de aceite sem verificacao visual.

### 3.6 Densidade e limites de pagina

R34. Area de corpo: de y~699 (primeira linha logo abaixo da faixa cinza em 707-724) ate y~46-50 (ultima linha
em 48,6-56,9; rodape em 22,8). Linhas de lancamento por pagina: 39, 37, 52, 52, 52, 52, 53, 47, 25, 2 (soma
411). Paginas cheias comportam ate 53 linhas (p7, com 1 subtotal) ou 52 linhas + 2 subtotais (p3-p6); a p1
tem 39 porque contem cabecalho de conta + SALDO INICIAL + 9 subtotais. O total de 10 paginas depende de fonte/driver
(Microsoft Print To PDF); usar como referencia, nao como criterio exato.

R35. Fontes (do fluxo de conteudo; nomes de fonte anonimizados pelo gerador de PDF - `F1`, `F2` - provavel
regular e negrito): corpo das linhas 10,72 unid. (~8 pt); saldos 12,0 (~9 pt); `Conta:` 13,28 (~10 pt); saldo
inicial/final 14,72 (~11 pt) / 12,0; cabecalho de pagina 10,72; titulos de coluna 10,72 em `F2`. Nao ha como
confirmar o nome da familia (Arial/etc.) a partir do PDF.

### 3.7 Contas especificas

R36. Conta 2 - CAIXA (alvo do teste): 43 linhas (39 na p1 e 4 na p2),
13 subtotais (01, 02, 03, 04, 05, 07, 08, 09, 11, 12, 14, 16, 17/12), saldo inicial 1.135,80, entradas
6.130,65, saidas 1.289,65, saldo final 5.976,80; `SALDO FINAL` impresso na p2 (y=571,8). Em 02/12 e 07/12 ha
varias linhas no mesmo dia; em 07/12 as entradas/saidas estao intercaladas.
Detalhe: a p1 tem 39 linhas da conta 2 (ate as 3 linhas de 12/12); as 4 restantes ficam na p2: 14/12 (1), 16/12 (2) e
17/12 (1); o subtotal de 12/12 abre a p2. Evidencia: quadro por pagina.

R37. Linhas duplicadas existem e nao sao eliminadas: conta 5, `11427 CR 1.777 APAE MARACAJU 02/12/2026 1.938,60`
aparece 3 vezes seguidas (p2, y=147,4; 135,4; 123,4), cada uma somando no saldo acumulado. Regra: nao fazer
DISTINCT/dedup.

R38. Textos longos de Documento/Historico nao quebram linha e nao alteram o passo de 12 pt (R20).

R39. Observacao sobre `Pessoa Saldo Acumulado`: o titulo da coluna Saldo Acumulado e extraido na mesma corrida
de texto que `Pessoa` (x=117); a posicao x do titulo `Saldo Acumulado` nao e recuperavel por esta extracao.
Pelo desenho, o titulo fica a direita, sobre os valores (borda ~578).

## 4. Itens nao verificados / limitacoes

- Nao houve renderizacao visual do PDF (sem poppler/PyMuPDF): fonte, negrito, cores e linhas foram lidos do fluxo de conteudo
  (instrucoes `Tf`, `rg`, `RG`, `S`, `f`), nao conferidos por imagem.
- O texto acentuado nao e decodificavel (U+FFFD); `COMPENSAÇÃO` e inferido.
- A ordem dentro do dia (R14) nao e deduzivel do PDF; a hipotese de `data_lancamento_cadastro` nao foi testada.
- O numero total de paginas (10) depende de fonte/driver (Microsoft Print To PDF); use-o como referencia, nao como criterio exato.

## 5. Divergencias / questoes para o usuario (issues)

- I1. O titulo de coluna impresso no PDF e `Pessoa` (corrida `Pessoa Saldo Acumulado`), mas o `ExtratoCaixaBanco.rpt` atual
  (inspect-ExtratoCaixaBanco.md, secao PageHeaderSection1) tem `Histórico` (Text29). Outras diferencas de rotulos entre
  PDF e .rpt: PDF `SALDO INICIAL :` x .rpt `Saldo Anterior :`; PDF `SALDO FINAL :` (entradas/saidas/saldo) x .rpt `Totais :`;
  PDF tem `Subtotal [data]:` (nao ha texto `Subtotal` no .rpt inspecionado - so campos Sum diarios sem rotulo);
  PDF nao tem `Total Geral`, `Filtros Utilizados`, `[Classificação: ...]` (todos presentes no .rpt). Pode ser que o PDF
  tenha sido gerado por outra versao do relatorio (o titulo do PDF cita `ExtratoCaixaBanco.jsp`, sistema web). Decisao
  necessaria sobre qual e a fonte da verdade (PDF x .rpt) para os rotulos.
- I2. `{@Filtro}`/`Filtros Utilizados` esta no .rpt e nao aparece no PDF (provavelmente a secao fica suprimida quando o filtro
  e vazio - nao verificado).
- I3. `TopCar` no rodape nao aparece no texto do `Text11` do .rpt (`PrintDate - PrintTime`); de onde vem (literal no objeto,
  nome de usuario/empresa da aplicacao, outra formula) nao foi determinado aqui.
- I4. O arquivo `evidence/pdf-elementos.md` descreve a pagina do PDF como "paisagem (rotacionada)" e usa coordenadas diferentes;
  o PDF e A4 retrato (595 x 842, `/Rotate` 0). A ordem das colunas (Entrada antes de Saida) e a conclusao Entrada/Saida
  concordam nas duas analises; so as coordenadas absolutas divergem (aquelas estao em unidades do fluxo de conteudo, escala 0,75).
