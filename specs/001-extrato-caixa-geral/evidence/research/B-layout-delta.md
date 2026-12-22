# B - Delta de layout: PDF de referencia vs relatorio atual

Gerado por leitura somente-leitura do PDF (pypdf 7.0.0) e do .rpt (copia temporaria, motor SDK x86). Nada foi salvo.

## 1. Transformacao de coordenadas (validada)

- A pagina e A4 retrato: mediabox 595,32 x 841,92 pt, /Rotate 0 (NAO e paisagem).
- Cada pagina comeca com `0.75 0 0 -0.75 0 841.92 cm`: o fluxo de conteudo usa unidades de 96 dpi (1 unidade = 0,75 pt) com eixo Y invertido. Por isso `tm` vai ate x~768 e y~1092 (= 576 x 819 pt). O mediabox esta correto; as unidades do `tm` e que eram "px".
- Os textos usam `Tm = 1 0 0 -1 x y`: x = inicio do texto, y = linha de base (px, medido do topo da pagina). A imagem usa `cm` proprio: composicao com o cm da pagina resulta em 71,88 x 71,76 pt em (30,12; 742,92) pt.
- **Formula**: `twips_relativos_a_margem = px*15 - 360` (px do fluxo de conteudo). Equivalente em pontos: `pt*20 - 360`. A margem do relatorio (PrintOptions.PageMargins) e 360 twips nos quatro lados; PageContentWidth = 11186; pagina 11906 x 16838 twips.
- **Escala 1:1** (o PDF foi gerado na mesma escala do relatorio, A4 retrato, mesma margem). Pontos de validacao:
  - Titulo/Empresa nas paginas 2-10: x = 28,0 px -> 60,0 twips = esquerda de Titulo2/Empresa2 (60) - exato.
  - Titulo na pagina 1: x = 156,96 px -> 1994,4 twips = esquerda de Titulo1 (1995) - exato.
  - Linha grossa do cabecalho: y = 144,48 px -> 1807,2 twips = topo de Line1 (1808) - exato.
  - Linhas de base do cabecalho: Empresa 61,44 px, Data Inicial 82,24 px, Titulo 95,52 px, Data Final 104,96 px; subtraindo o ascendente do Segoe UI 8 pt (11,25 px) obtem-se topo 393, 705, 904 e 1044 twips = exatamente Empresa/Text8/Titulo/Text9 do atual.
  - Rodape: texto com topo estimado 15851 (secao PageFooter h 317 no fim de 16118: 15801+50 = 15851) - exato.
  - Logotipo: 95,84 px = 1437,6 twips de largura vs 1440 do Logotipo1 (diferenca de 2,4 twips = arredondamento).
  - Fonte: 10,7204 px = 8,04 pt (Segoe UI 8 do relatorio).
  - O rotulo `Data Inicial:` do atual (Text3, esq 8358) NAO e ponto de validacao direta: no PDF o rotulo esta alinhado a DIREITA e termina em 9667 (esq do texto 8865); o layout alvo mudou de lugar. A escala foi validada pelos pontos acima, que nao mudam entre atual e alvo.
- Origem: esquerda = margem esquerda (360 twips); topo = margem superior (360 twips). Posicoes "topo estimado" = base - 1,0547*corpo_px (calibrado nos 4 pontos do cabecalho; erro esperado ate ~15 twips).
- Posicoes de objetos alinhados a direita/centro sao dadas pela borda direita/centro da tinta; a largura do objeto e mantida igual a atual (exceto Documento e Nome, cuja caixa real aparece no recorte (clip) do PDF).

## 2. Estrutura (confirmada no PDF)

- Pagina 1: logotipo (so ela) + titulo/empresa a direita do logotipo; paginas 2-10: titulo/empresa a esquerda (L=60), sem logotipo. Mesmo par Titulo1/Titulo2 e Empresa1/Empresa2 do atual.
- Bloco "Filtros Utilizados" (TSection1, h 697) NAO aparece: entre a linha grossa (1808) e a faixa cinza (1999) so ha ~116 twips. Suprimir quando {@Filtro} vazio. O `Total Geral` (TSection7) tambem nao aparece no PDF (no atual ja esta suprimido).
- Subtotais: o objeto Sum(Debito) esta na coluna Entrada e o Sum(Credito) na coluna Saida do relatorio atual (observacao O1 de mapeamento.md); no alvo Credito (Entrada) vai para a coluna Entrada e Debito (Saida) para a coluna Saida.
- Elementos novos no alvo: faixa cinza dos titulos, linha pontilhada em cada linha de detalhe, linha tracejada sob cada subtotal, rotulo "Subtotal [data]:", rotulo "SALDO FINAL :", codigo da pessoa, texto "TopCar".
- Fontes (pt): corpo 8; Saldo Acumulado do detalhe 9; subtotal 9 negrito; Conta 10 negrito; SALDO INICIAL (rotulo) 9 negrito, valor 11 negrito; SALDO FINAL rotulo 9, totais Entrada/Saida 10, saldo final 11 (todos negrito). Negrito inferido da troca de nomes de fonte (F1/F2) entre as paginas.

## 3. Tabela de deltas (twips; posicoes relativas a margem; delta = PDF - atual)

| Grupo | Elemento | Posicao no PDF | Posicao atual | Delta | Alvo recomendado |
|---|---|---|---|---|---|
| Cabecalho (so pagina 1) | Logotipo (imagem 500x500 JPEG, so na pagina 1) | esq 242,4; topo 184,8; larg 1437,6; alt 1435,2 | Logotipo1: esq 308; topo 224; larg 1440; alt 1440 | esq -66; topo -39; larg -2; alt -5 | esq 242; topo 185; larg 1438; alt 1435 (quadrado ~1440). Aparece SOMENTE na pagina 1 |
| Cabecalho | Titulo (pag. 1, ao lado do logotipo), negrito 8 pt, alinhado a esquerda | esq 1994.4; topo est. 903 | Titulo1: esq 1995; topo 904; larg 6363 | esq -0,6; topo 0 | manter esq 1995; topo 904 (ja confere) |
| Cabecalho | Titulo (paginas 2-10, sem logotipo) | esq 60.0; topo est. 903 | Titulo2: esq 60; topo 904; larg 8298 | esq 0; topo 0 | manter esq 60; topo 904 |
| Cabecalho | Nome da empresa (pag. 1), negrito 8 pt | esq 1797.6; topo est. 392 | Empresa1: esq 1995; topo 393; larg 6363 | esq -197; topo 0 | esq 1798; larg 6560 (mantem a borda direita em 8358); topo 393 |
| Cabecalho | Nome da empresa (paginas 2-10) | esq 60.0; topo est. 392 | Empresa2: esq 60; topo 393; larg 8298 | esq 0; topo 0 | manter esq 60; topo 393 |
| Cabecalho | Rotulo "Pagina:" (8 pt, alinhado a DIREITA) | borda direita 9678.0; topo est. 392 | Text5: esq 8358; topo 393; larg 1674 (borda dir. 10032) | borda direita -354; topo 0 | esq 7996; larg 1674 (borda direita 9670), alinhar a direita; topo 393 |
| Cabecalho | Rotulo "Data Inicial:" (8 pt, alinhado a DIREITA) | borda direita 9668.4; topo est. 704 | Text3: esq 8358; topo 705; larg 1674 (borda dir. 10032) | borda direita -364; topo 0 | esq 7996; larg 1674 (borda direita 9670), alinhar a direita; topo 705 |
| Cabecalho | Rotulo "Data Final:" (8 pt, alinhado a DIREITA) | borda direita 9668.4; topo est. 1045 | Text4: esq 8358; topo 1044; larg 1674 (borda dir. 10032) | borda direita -364; topo 0 | esq 7996; larg 1674 (borda direita 9670), alinhar a direita; topo 1044 |
| Cabecalho | Valor Pagina N de M (8 pt, CENTRALIZADO em ~10440.0) | centro 10440.0; topo est. 392 | Text7: esq 10089; larg 1011; direita (centro 10594,5); topo 393 | centro -154; topo 0 | esq 9930; larg 1011; alinhamento CENTRO (centro 10435); topo 393 |
| Cabecalho | Valor {@DataInicio} (8 pt, CENTRALIZADO em ~10440.0) | centro 10422.0; topo est. 704 | Text8: esq 10089; larg 1011; direita (centro 10594,5); topo 705 | centro -172; topo 0 | esq 9930; larg 1011; alinhamento CENTRO (centro 10435); topo 705 |
| Cabecalho | Valor {@DataFim} (8 pt, CENTRALIZADO em ~10440.0) | centro 10431.0; topo est. 1045 | Text9: esq 10089; larg 1011; direita (centro 10594,5); topo 1044 | centro -164; topo 0 | esq 9930; larg 1011; alinhamento CENTRO (centro 10435); topo 1044 |
| Cabecalho | Linha horizontal grossa sob o cabecalho (retangulo preto 1,28 px ~ 1 pt) | esq 62.4; dir 11188.8; topo 1807.2 | Line1: esq 60; larg 11040 (dir 11100); topo 1808 | esq +2; dir +89; topo -1 | esq 60; larg 11126 (dir ~11188); topo 1808 |
| Titulos de coluna | Faixa de fundo cinza E8E8E8 (nova) | esq 2.4; dir 11188.8; topo 1999.2; alt 331 | nao existe (PageHeaderSection1 h 339, sem fundo) | novo | Cor de fundo da secao PageHeaderSection1 = RGB(232,232,232), largura total da area (0..11186); altura ~331-339; topo da faixa em 1999 na pagina |
| Titulos de coluna | Titulo "Emp" (negrito 8 pt) | esq 57.6 (base 2224.8); topo est. 2053 | Text20: esq 60; larg 388; esquerda; topo 53-60 | esq -2 | esq 58; larg 388; esquerda; topo 54 |
| Titulos de coluna | Titulo "Documento" (negrito 8 pt) | esq 446.4; topo est. 2053 | Text14: esq 545; larg 1065; topo 53-60 | esq -99 | esq 446; larg 874; topo 54 |
| Titulos de coluna | Titulo "Pessoa (historico)" (negrito 8 pt) | esq 1980.0; topo est. 2053 | Text29 "Historico": esq 2595; larg 3789; topo 53-60 | esq -615 (rotulo passa a "Pessoa") | esq 1980; larg 3789; topo 54 |
| Titulos de coluna | Titulo "Data" (negrito 8 pt) | esq 6244.8; centro 6421.3; topo est. 2053 | Text2: esq 6384; larg 855; centro 6811,5; topo 53-60 | centro -389 | esq 5995; larg 855; CENTRO; topo 54 |
| Titulos de coluna | Titulo "Valor Entrada" (negrito 8 pt) | borda dir 8407.8; topo est. 2053 | Text12: esq 7239; larg 1425 (dir 8664); topo 53-60 | dir -256 | esq 6980; larg 1425; DIREITA (dir 8405); topo 54 |
| Titulos de coluna | Titulo "Valor Saida" (negrito 8 pt) | borda dir 9705.4; topo est. 2053 | Text25: esq 8664; larg 1368 (dir 10032); topo 53-60 | dir -326 | esq 8357; larg 1368; DIREITA (dir 9725); topo 54 |
| Titulos de coluna | Titulo "Saldo Acumulado" (negrito 8 pt) | borda dir 11164.5; topo est. 2053 | Text28: esq 10089; larg 1011 (dir 11100); topo 53-60 | dir +65 | esq 10150; larg 1011; DIREITA (dir 11161); topo 54 |
| Cabecalho da conta | Caixa (borda 0,64 px) ao redor da linha Conta + SALDO INICIAL | esq 68.4; dir 11156.4; topo 2455.2; alt 473 | Box1: esq 195; topo 36; larg 7515; alt 345 | esq -128; larg +3573; alt +128 | esq 67; larg 11088; alt 473 (cobre a largura toda) |
| Cabecalho da conta | Conta : 2 - CAIXA (negrito 10 pt, esquerda) | esq 237.6; topo est. 2572 | Text18: esq 351; larg 7179; topo 83 (texto inclui [Classificacao]) | esq -113 | esq 238; mesmo texto sem "[Classificacao: ...]" (PDF so mostra id - nome) |
| Cabecalho da conta | Rotulo SALDO INICIAL : (negrito 9 pt) | esq 8100.0; dir 9430.4; topo est. 2573 | Text24 "Saldo Anterior :": esq 8325; larg 1512 (dir 9837); 10 pt; direita | dir -407; fonte 10->9 pt; texto "Saldo Inicial :" | esq 7918; larg 1512 (dir 9430); direita; 9 pt; texto "SALDO INICIAL :" |
| Cabecalho da conta | Valor do saldo inicial (negrito 11 pt, direita) | dir 11046.6; topo est. 2594 | ValorSaldoAnterior1: esq 9889; larg 1242 (dir 11131); 10 pt | dir -84; fonte 10->11 pt | esq 9805; larg 1242 (dir 11047); 11 pt negrito |
| Linha de detalhe | Emp (8 pt) | esq 122.4 (1 digito; alinhamento nao observavel) | empresaid1: esq 60; larg 388; esquerda | esq +62 | esq 122; esquerda (se for alinhar a direita: borda dir 209) |
| Linha de detalhe | Documento (8 pt, texto cortado/clipado na caixa) | caixa (clip) esq 448.8; larg 874; alt 211 | documento1: esq 535; larg 1065 | esq -86; larg -191 | esq 449; larg 874 (texto longo e cortado na borda) |
| Linha de detalhe | Tipo do titulo CR/CP/EV (CENTRALIZADO em 1650.8) | esq ~1552.8..1747.5 | TipoTitulo1: esq 1610; larg 403; Arial 10 negrito | centro -161; fonte Arial 10 negrito -> 8 pt normal (mesma da linha) | esq 1449; larg 403; CENTRO (centro 1651); Segoe UI 8 |
| Linha de detalhe | Codigo da pessoa (8 pt, esquerda) | esq 2044.8 (todas as linhas iniciam em 160,3 px) | nao existe objeto proprio no relatorio atual (ver mapeamento) | novo | esq 2045; larg ~800; esquerda |
| Linha de detalhe | Nome da pessoa (8 pt, texto cortado na caixa) | caixa (clip) esq 2880.0; larg 3002; alt 211 | historico1: esq 2580; larg 3804 | esq +300; larg -802 | esq 2880; larg 3002 |
| Linha de detalhe | Data (8 pt, CENTRALIZADA) | esq 6014.4; dir 6830.2; centro 6422.2 | datamovimentacao1: esq 6384; larg 855 (centro 6811,5); centro | centro -389 | esq 5995; larg 855; CENTRO |
| Linha de detalhe | Valor Entrada (8 pt, DIREITA) | borda dir 8404.5 | ValorCredito1: esq 7239; larg 1425 (dir 8664) | dir -259 | esq 6980; larg 1425; direita (dir 8405) |
| Linha de detalhe | Valor Saida (8 pt, DIREITA) | borda dir 9724.5 | ValorDebito1: esq 8721; larg 1368 (dir 10089) | dir -365 | esq 8357; larg 1368; direita (dir 9725) |
| Linha de detalhe | Saldo Acumulado (9 pt!, DIREITA) | borda dir 11161.4; topo est. 2978 | ValorSaldoAtual1: esq 10089; larg 1011 (dir 11100); 8 pt | dir +61; fonte 8->9 pt | esq 10150; larg 1011; direita (dir 11161); 9 pt |
| Linha de detalhe | Altura da linha = 16,00 px (passo constante) e linha pontilhada inferior (0,5 px; tracejado 0,5/0,5), de borda a borda | passo 240; linha pontilhada em y(px)=base+2,72; esq 62.4; dir 11188.8 | TSection4 h 337; sem linha pontilhada | altura -97; linha nova | TSection4 h 240; objetos T 27-32; linha pontilhada na base da secao esq 62 larg 11126 |
| Subtotal do dia | Rotulo "Subtotal [dd/mm/aaaa]:" (negrito 9 pt) | esq 4677.6; dir 6611.1; topo est. 3218 | nao existe no relatorio atual (Group footer 4 sem rotulo) | novo | texto novo; esq 4678; larg ~1950; esquerda; 9 pt negrito |
| Subtotal do dia | Subtotal Entrada (negrito 9 pt, DIREITA) | borda dir 8399.7 | SomadeValorCredito4: esq 8607 larg 1425 (dir 10032) - na coluna ERRADA (Saida) | dir -1632 (mover) | Sum(@ValorCredito,diario): esq 6975; larg 1425; direita (dir 8400); 9 pt negrito |
| Subtotal do dia | Subtotal Saida (negrito 9 pt, DIREITA) | borda dir 9720.0 | SomadeValorDebito4: esq 7239 larg 1368 (dir 8607) - na coluna ERRADA (Entrada) | dir +1113 (mover) | Sum(@ValorDebito,diario): esq 8352; larg 1368; direita (dir 9720); 9 pt negrito |
| Subtotal do dia | Saldo acumulado do subtotal (negrito 9 pt, DIREITA) | borda dir 11159.9 | ValorSaldoTotal4: esq 10089; larg 1011 (dir 11100) | dir +60 | esq 10149; larg 1011; direita (dir 11160); 9 pt negrito |
| Subtotal do dia | Linha tracejada sob o subtotal (0,5 px; tracejado 3/1 px), do rotulo ate a borda | esq 4636.8; dir 11188.8; y(px)=base+3,2 | nao existe | nova | linha esq 4637; larg 6552 (dir 11189); altura da secao 360 (24 px) em vez de 264 |
| Rodape da conta | Rotulo "SALDO FINAL :" (negrito 9 pt) | esq 5714.4; dir 6910.4; topo est. 4853 | Text16 "Totais :": esq 5943; larg 1296 (dir 7239); 8 pt; direita | dir -329; texto "Totais :" -> "SALDO FINAL :"; 8->9 pt | esq 5614; larg 1296 (dir 6910); direita; 9 pt negrito |
| Rodape da conta | Total Entradas da conta (negrito 10 pt, DIREITA) | borda dir 8398.6; topo est. 4854 | SomadeValorCredito1: esq 8607 larg 1425 (dir 10032) - na coluna ERRADA | mover | esq 6974; larg 1425; direita (dir 8399); 10 pt negrito |
| Rodape da conta | Total Saidas da conta (negrito 10 pt, DIREITA) | borda dir 9719.4 | SomadeValorDebito1: esq 7239 larg 1368 (dir 8607) - na coluna ERRADA | mover | esq 8351; larg 1368; direita (dir 9719); 10 pt negrito |
| Rodape da conta | Saldo final da conta (negrito 11 pt, DIREITA) | borda dir 11166.6; topo est. 4853 | ValorSaldoTotal1: esq 10089; larg 1011 (dir 11100); 8 pt | dir +66; 8->11 pt | esq 10155; larg 1011; direita (dir 11166); 11 pt negrito |
| Rodape da conta | Linha acima do total: NAO existe no PDF | - | Line5: esq 5943; larg 5243; topo 57 | remover | remover/suprimir (a unica linha antes de SALDO FINAL e a tracejada do subtotal) |
| Rodape | Linha grossa do rodape (retangulo preto ~1 pt) | esq 2.4; dir 11162.4; topo 15756.0 | Line2: esq 45; larg 11055; topo 33 na secao (topo na pagina 15834) | esq -43; larg +105; topo -78 | esq 2; larg 11160; topo na pagina 15756 (aumentar PageFooter de 317 para 395 mantendo a linha em T=33) |
| Rodape | Data/hora de impressao "dd/mm/aaaa - hh:mm:ss" (8 pt, esquerda) | esq 57.6; base 16022.4; topo est. 15853 | Text11: esq 60; larg 11040; topo 50 (topo na pagina 15851) | esq -2; topo 0 (na pagina) | esq 58; topo na pagina 15851 (T=128 se footer 395) |
| Rodape | Texto "TopCar" (8 pt), isolado no rodape | esq 5462.6; dir 5969.1; base 16022.4 | nao existe | novo | TextObject "TopCar"; esq 5463; larg ~510; mesma linha do rodape (topo na pagina 15851) |

## 4. Alturas de secao sugeridas (derivadas do passo vertical)

- Detalhe (TSection4): 240 twips (passo de 16,00 px; atual 337).
- Rodape de subtotal (GroupFooterSection4): 360 twips (24 px entre a linha da ultima linha do dia e o topo da proxima linha); atual 264.
- Faixa cinza (PageHeaderSection1): topo na pagina 1999, altura 331 (atual 339).
- Cabecalho da conta: caixa de 2455 a 2928 na pagina (alt 473); primeira linha comeca em 2947 (topo da linha) e a faixa termina em 2330.
- Rodape de pagina: 395 se a linha grossa deve ficar em 15756 sem mexer na posicao do texto.

## 5. Limites e incertezas (honestidade)

- Alinhamento de Emp e do codigo/tipo observado apenas com 1 digito (Emp) - ver nota na tabela.
- A largura exata de objetos que nao sofrem corte no PDF (Emp, tipo, datas, valores) nao e observavel; foi mantida a largura atual e deslocada a posicao para a borda medida.
- Fatores verticais abaixo do cabecalho (secoes) dependem de quais secoes aparecem; as alturas sugeridas vem do passo entre linhas, nao de leitura direta do .rpt do alvo.
- Os pequenos desvios de 0,1-1,3 px (2-20 twips) entre linhas do PDF vem do arredondamento de pixel do exportador; considerar tolerancia de +-20 twips.
- Nenhuma conclusao sobre o conteudo dos dados alem das coordenadas; dados do PDF usados somente como teste (autorizado).
