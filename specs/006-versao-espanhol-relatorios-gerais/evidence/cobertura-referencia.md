# Cobertura: PDF de referência × glossário (feature 006)

Arquivo pedido: `REFERENCIAS\OrdemServicoCliente_exemplo.pdf` **não existe** na pasta (há 3 PDFs: `59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf`, `DRE 012026 Agro AR Jardim v2.pdf`, `Impresso- ExtratoCaixaBanco.pdf`). Usei o `59821d30-….pdf` (5 páginas, "Relatório de Ordem de Serviço Agrupado por Cliente", que corresponde ao OrdemServicoCliente). **Confirme se é esse o exemplo**. O PDF não é commitado nem copiado; nenhum dado de cliente foi gravado aqui.

## Os 8 itens que você listou

| Item no PDF | Situação | Onde está / o que fazer |
|---|---|---|
| "Página:" (e "de" entre PageNumber e TotalPageCount) | COBERTO (igual em ES) | texto 161 "Página:" e 162 "Página:PageNumber de TotalPageCount"; "Página" e "de" são iguais em espanhol; só os campos mudam. Seção 6 do glossário |
| "Cliente :" | COBERTO (igual em ES) | textos 28, 29 ("Cliente : {…}") e 30–32; "Cliente" é igual. Seção 6 |
| "Subtotal" | COBERTO | textos 201 e 203 iguais em ES (seção 6); 202 "Subtotal Ordem de Serviço: {…}" → "Subtotal Orden de Servicio: {…}" (aprovado) |
| "Ranking por Condição de Pagamento" | **NÃO coberto antes** (é título de gráfico; só o 1º gráfico tinha sido lido) | agora lido pelo motor; ES proposto "Ranking por Condición de Pago"; glossário seção 9, estado proposto |
| "Ranking Por Situação" | **NÃO coberto antes** (gráfico) | ES proposto "Ranking por Situación"; seção 9, proposto |
| "Total de Venda Orçada" | **NÃO coberto antes** (DataTitle do gráfico "Resumo por Situação": "Total de Venda Orçada %") | ES proposto "Total de Venta Presupuestada %"; seção 9, proposto |
| "Total:" | COBERTO (igual em ES) | textos 250 ("Total: {…}") e 281 ("VALOR TOTAL:"); iguais. Seção 6 |
| "Verdadeiro" | **NÃO é texto fixo** | valor booleano impresso pelo campo `{@cabpagamento}` (fórmula `shared booleanvar cabpagamento;`, 3 objetos no OrdemServicoCliente: PageHeaderSection1, PageHeaderSection3, ReportFooterSection3; 94 ocorrências nos 34 relatórios). O Crystal escreve "Verdadeiro/Falso" conforme o idioma do motor. Traduzir exigiria mudar o formato do campo (saída do booleano), o que o Princípio XIV(b) proíbe sem decisão sua. **Nova dúvida D-17** |

## Varredura automática

Das 33 linhas do PDF que parecem texto fixo (terminam em ":" ou "=", são MAIÚSCULAS ou títulos), 32 têm texto correspondente no inventário; a restante é o nome da empresa (dado/manter). Os títulos dos gráficos não aparecem como TextObject: foram lidos pela sonda somente leitura `tools\diagnostico\probe-es-graficos.ps1`.

## Subrelatório suprimido (achado)

Em `OrdemServicoDocumento.rpt` o subrelatório "Resumo por Situação" (com gráfico e `{@NomeStatus}`) está na seção `ReportFooterSection5`, **suprimida**, e o "SubOcultar" na `ReportFooterSection4`, também suprimida: não imprimem nesse relatório. Foram levantados e serão traduzidos igualmente (edição não depende de imprimir); se preferir excluí-los, diga.
