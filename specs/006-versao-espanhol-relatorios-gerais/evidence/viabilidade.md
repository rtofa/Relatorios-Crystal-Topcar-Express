# Viabilidade de edição pelo motor (x86) e riscos

Provas feitas SOMENTE em cópias de rascunho em `..\tools\rascunho-es\` (fora de RELATÓRIOS); hashes dos originais conferidos antes e depois: **inalterados**. Scripts: `..\tools\diagnostico\probe-es-*.ps1`.

| Prova | Resultado | Método | Evidência (resumo) |
|---|---|---|---|
| P1 Gravar n com til, ponto de interrogacao e exclamacao invertidos em TextObject (VENDAS/Comi | provado | ReportClientDocument.ReportDefController.ReportObjectController.Modify(old, Clone(true)) com ParagraphElements[0].Text; rcd.SaveAs(arquivo,  | Texto gravado 'A\u00F1o \u00BFFecha? \u00A1Listo! Pi\u00F1ata'; arquivo salvo por SaveAs em temp + Move-Item, reaberto por Open-ReportReadOnly e relido pelo motor (ReportDefinition.ReportObjects) e pelo RAS: codepoints 00F1, 00BF, 00A1 presentes; igual ao gravado (motor=True, RAS=True). Extra: em OrdemServicoDocumento Text9 ('Data final: {@DataFim}') trocado so o texto fixo par |
| P2 Alterar so literais de exibicao de formula {@NomeStatus} mantendo Syntax. {@NomeStatus} ex | provado | rcd.DataDefController.FormulaFieldController.Modify(ff, ff.Clone(true) com .Text novo) no principal; no sub: Get-SubRas -> Ddc.FormulaFieldC | Via SubreportController.GetSubreport + DataDefController do sub + FormulaFieldController.Modify: 'Pendente'->'Pendiente', 'Faturado'->'Facturado', 'Aprovado'->'Aprobado', 'Agrupado/Faturado'->'Agrupado/Facturado'. Reaberto e relido (RAS do sub e motor doc.Subreports): texto relido igual ao gravado; Syntax=1 antes e depois; os 'case N:' e 'select {documento.status}' intactos; de |
| P3 Alterar o prompt de parametro (Pm-documento.id) em Orcamento.rpt. | provado | Get-SubRas (SubreportController.GetSubreport + tipagem COM) -> Ddc.ParameterFieldController.Modify(pfAntigo, pf.Clone(true) com .Description | O prompt que o motor chama PromptText corresponde a propriedade Description do ISCRParameterField no RAS (HeadingText nao e o prompt; atribuir HeadingText nao persistiu/nao alterou o PromptText). Orcamento.rpt NAO tem parametros no principal (DataDefinition.ParameterFields.Count=0); os 4 parametros 'Pm-documento.id' vivem nos subrelatorios Itens, ItensNaoAprovados, ObjetoManute |
| P4 Editar um TextObject DENTRO do subrelatorio 'ResumoGeral' de ComissoesLiquido.rpt via RAS. | provado | rcd.SubreportController.GetSubreport(nome) + InvokeMember(ISCRSubreportClientDocument,'ReportDefController') + Marshal.GetTypedObjectForIUnk | Caminho: rcd.SubreportController.GetSubreport('ResumoGeral') devolve um System.__ComObject (SubreportClientDocument) cru que o PowerShell nao adapta e nao aceita cast direto. Contorno provado: ler ReportDefController/DataDefController por InvokeMember na interface ISCRSubreportClientDocument e tipar o resultado com Marshal.GetTypedObjectForIUnknown(ptr, ReportDefController2 / D |
| P5 Alterar so simbolo e formato de moeda de um FieldObject numerico (OrdemServico.rpt, campo  | provado | ReportObjectController.Modify(old, Clone(true)) com FieldFormat.NumericFormat.CurrencySymbol/CurrencySymbolFormat/CurrencyPosition/DecimalSy | FieldObject.FieldFormat.NumericFormat: graveis e relidos apos SaveAs/reabertura (RAS): CurrencySymbol ('R$ ' -> '$U ' e 'U$S '), CurrencySymbolFormat (2 Floating -> 1 Fixed), CurrencyPosition (0 -> 1), DecimalSymbol e ThousandSymbol (',' e '.' trocados para '.' e ',' na segunda prova, para distinguir do valor original). Motor reabre sem erro e informa CurrencySymbolFormat=Fixed |
| P6 Editar titulos do ChartObject 'Ranking_Atendentes' no sub 'Resumo Atendente' de OrdemServi | provado | Get-SubRas -> Rdc.QueryChartObjects().Item(0); clone.ChartStyle.TextOptions.Title/DataTitle/GroupTitle; Rdc.ModifyChartObject(old,new) | RAS: ReportDefController.QueryChartObjects() do sub devolve o ChartObject (Kind=7) com ChartStyle.TextOptions (Title, Subtitle, Footnote, DataTitle, GroupTitle, SeriesTitle; fontes). Valores originais: Title='Ranking Por Vendedor Atendente', DataTitle='Total de Venda (%)', GroupTitle='Vendedor Atendente'. Alterados Title, DataTitle e GroupTitle por ReportDefController.ModifyCha |
| P7 Informativo: leitura de Width, fonte, CanGrow e quebra de linha de TextObjects (OrdemServi | provado | RAS TextObject.Width/Height/Format.EnableCanGrow/MaxNumberOfLines + fonte por reflexao; medicao aproximada com System.Drawing.Graphics.Measu | 50 TextObjects no principal de OrdemServico.rpt: nenhum com Format.EnableCanGrow=True e nenhum com MaxNumberOfLines<>0 (motor confirma CanGrow=False em Text1/Text15/Text16). Logo o objeto NAO cresce: o texto quebra dentro da largura fixa e e cortado na altura do objeto. Exemplos (largura em twips): Text5 'ORDEM DE SERVICO' Segoe UI Black 12pt largura=2658, texto medido 2518 ->  |

## Achados transversais

- SaveAs do rcd principal persiste edicoes feitas nos subrelatorios (textos, formulas, parametros, graficos).
- GetSubreport devolve COM cru; precisa do helper de tipagem (Get-Typed) em probe-es-lib.ps1.
- Parametros e a formula NomeStatus vivem nos subrelatorios, nao no principal, em Orcamento/OrdemServicoDocumento.
- Prompt de parametro = propriedade Description do ISCRParameterField (nao HeadingText).
- Nenhum TextObject ou formula contem 'R$' literal nos 34 relatorios levantados.

## Riscos

1. **Estouro/corte**: os objetos não crescem (CanGrow = falso, sem limite de linhas): o texto quebra na largura e corta na altura. Estimativa abaixo (GDI/PIL, sem renderização Crystal; negrito e MS PGothic aproximados por Arial/Segoe regular).
2. **Subrelatórios** (27 de 34 arquivos): caminho de edição PROVADO (GetSubreport + tipagem COM + RAS, helper `probe-es-lib.ps1`), mas testado em 1 subrelatório de cada tipo; cada subrelatório tem seus próprios parâmetros e fórmulas e exige edição individual.
3. **Texto fixo dentro de fórmula**: provado em fórmula do principal e em fórmula de subrelatório (Syntax=1, restante idêntico); toda fórmula precisa de conferência literal a literal (literais de lógica nunca são tocados).
4. **Aplicativo hospedeiro**: `@Titulo`, `@Filtro`, `@DataInicio`, `@DataFim`, `@NomeAplicativo` têm valores padrão de teste que o aplicativo pode sobrescrever em tempo de execução; traduzir o padrão pode não ter efeito (D-09).
5. **Siglas fiscais e máscaras brasileiras**: CPF/CNPJ por tamanho 11/14 não casam com dados uruguaios (C.I./RUT); fora do escopo de texto fixo, vai para decisão do usuário (D-03).
6. **Moeda**: nenhum TextObject ou fórmula contém "R$"; o símbolo existe só no formato dos campos numéricos (provado editável: P5). A variante `_ES_PESOS` altera esse formato por campo.
7. **Gráficos**: títulos editáveis (P6); categorias e legenda vêm dos dados e não mudam.

## Candidatos a estouro (estimativa)

Critério: texto fixo ES com largura estimada acima de 98% da largura do objeto e maior que o PT; para textos com campo embutido, acréscimo de mais de 200 twips só na parte fixa. Total de ocorrências sinalizadas: 146 em 27 textos distintos.

| Texto PT | ES proposto | Largura do objeto (twips) | PT estim. | ES estim. | Situação | Ocorrências (arquivo/objeto) |
|---|---|---|---|---|---|---|
| DESC GERAL | DESC GENERAL | 752 | 1271 | 1545 | estoura | OrdemServicoDocumento/Text4; OrdemServicoDocumento/Text37; OrdemServicoDocumento_Cliente/Text4 (+33) |
| L.B.$ = Lucro Bruto Valor DESC. = Desconto V.V.U. = Valor Venda Unitario | B.B.$ = Beneficio Bruto Valor DESC. = Descuento V.V.U. = Valor Venta Unitario | 2400 | 5425 | 5755 | estoura | OrdemServicoCliente/Text30; OrdemServicoDocumento/Text30; OrdemServicoDocumento_Cliente/Text30 (+16) |
| V.V.L. = Valor Venda Liquido L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. P | V.V.N. = Valor Venta Neto B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc. | 2505 | 6820 | 6970 | estoura | OrdemServicoDocumento/Text7; OrdemServicoDocumento_Cliente/Text7; OrdemServicoDocumento_CondicaoPagamentos/Text7 (+15) |
| PLACA | MATRÍCULA | 932 | 645 | 1140 | estoura | OrdemServicoDocumento/Text13; OrdemServicoDocumento_Cliente/Text13; OrdemServicoDocumento_CondicaoPagamentos/Text13 (+15) |
| Ordem de Serviço: {documento.id} - Cliente: {documento.cliente_id} - {documento. | Orden de Servicio: {documento.id} - Cliente: {documento.cliente_id} - {documento | 22398 | 5681 | 6015 | campo embutido: +334 twips fixos | OrdemServicoDocumento/Text1; OrdemServicoDocumento_Cliente/Text1; OrdemServicoDocumento_CondicaoPagamentos/Text1 (+15) |
| CEP: {documento.empresa_endereco_cep} | Cód. Postal: {documento.empresa_endereco_cep} | 1800 | 458 | 1252 | campo embutido: +795 twips fixos | Orcamento/Text7; OrdemServico/Text7; OrdemServico_Ocean/Text7 |
| TOTAL DESCONTOS GERAL: | TOTAL GENERAL DE DESCUENTOS: | 2409 | 2441 | 3074 | estoura | Orcamento/Text14; OrdemServico/Text48; OrdemServico_Ocean/Text48 |
| OBSERVAÇÕES: {documento_manutencao.observacoes} | OBSERVACIONES: {documento_manutencao.observacoes} | 14654 | 1361 | 1564 | campo embutido: +202 twips fixos | Orcamento/Text9; OrdemServico/Text9; OrdemServico_Ocean/Text9 |
| LAUDO: {documento_manutencao.diagnostico} | DIAGNÓSTICO: {documento_manutencao.diagnostico} | 14654 | 686 | 1331 | campo embutido: +645 twips fixos | Orcamento/Text10; OrdemServico/Text10; OrdemServico_Ocean/Text10 |
| Cidade/UF: | Ciudad/Dpto.: | 945 | 964 | 1219 | estoura | OrdemServico/Text22; OrdemServico_Ocean/Text22 |
| {documento.cliente_municipio_nome} / {documento.cliente_estado_uf} - CEP: {@Masc | {documento.cliente_municipio_nome} / {documento.cliente_estado_uf} - Cód. Postal | 9960 | 705 | 1350 | campo embutido: +645 twips fixos | OrdemServico/Text12; OrdemServico_Ocean/Text12 |
| Prezado cliente, informamos que as peças aplicadas em seu veículo quando forneci | Estimado cliente, le informamos que los repuestos aplicados en su vehículo, cuan | 15885 | 46237 | 49695 | estoura | OrdemServico/Text52; OrdemServico_Ocean/Text52 |
| Cidade/UF: {documento.pessoa_municipio} / {documento.pessoa_uf} - CEP: {@Mascara | Ciudad/Dpto.: {documento.pessoa_municipio} / {documento.pessoa_uf} - Cód. Postal | 7065 | 1440 | 2167 | campo embutido: +727 twips fixos | OrdemServicoModelo2/Text22; OrdemServicoOficina/Text22 |
| TOTAL GERAL: {documento.valor_total_geral} | TOTAL GENERAL: {documento.valor_total_geral} | 2717 | 1023 | 1226 | campo embutido: +202 twips fixos | OrdemServicoModelo2/Text40; OrdemServicoModelo2/Text32 |
| Placa: {objeto_manutencao.placa} | Matrícula: {objeto_manutencao.placa} | 1395 | 401 | 698 | campo embutido: +296 twips fixos | OrdemServicoModelo2/Text3; OrdemServicoModelo2/Text3 |
| Vl. Juros | Vl. Intereses | 714 | 581 | 844 | estoura | PagamentosContaContabil/Text14; PagamentosContaContabil_NOVO/Text14 |
| Data Inicial: | Fecha Inicial: | 870 | 814 | 889 | estoura | ComissoesLiquido/Text3 |
| Preço de Custo | Precio de Costo | 930 | 1072 | 1114 | estoura | EstoqueSaldoFamilia/Text14 |
| VALOR ENTRADA | VALOR DE ENTRADA | 1425 | 1252 | 1492 | estoura | ExtratoCaixaBanco_NOVO/Text12 |
| V.P.V. = Venda Por Veiculo V.P.A. = Veiculo por Atendente M.P.V. = Media Por Vei | V.P.V. = Venta Por Vehículo V.P.A. = Vehículo por Asesor M.P.V. = Media Por Vehí | 2400 | 6312 | 6327 | estoura | OrdemServicoCliente/Text50 |
| V.V.T. = Valor Venda Total L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. Por | V.V.T. = Valor Venta Total B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc | 2520 | 6662 | 6970 | estoura | OrdemServicoCliente/Text7 |
| Cidade: {documento.empresa_municipio} - Estado: {documento.empresa_uf} - CEP: {@ | Ciudad: {documento.empresa_municipio} - Departamento: {documento.empresa_uf} - C | 8925 | 1740 | 2820 | campo embutido: +1080 twips fixos | OrdemServicoModelo2/Text29 |
| Site: {documento.empresa_site} | Sitio web: {documento.empresa_site} | 2430 | 296 | 682 | campo embutido: +386 twips fixos | OrdemServicoModelo2/Text31 |
| Cidade/UF: {documento.pessoa_municipio} / {documento.pessoa_uf} - CEP: {document | Ciudad/Dpto.: {documento.pessoa_municipio} / {documento.pessoa_uf} - Cód. Postal | 7065 | 1440 | 2167 | campo embutido: +727 twips fixos | OrdemServicoModelo2/Text14 |
| CEP: {@MascaraCepEmpresa} | Cód. Postal: {@MascaraCepEmpresa} | 2106 | 308 | 829 | campo embutido: +521 twips fixos | OrdemServicoOficina/Text49 |
| OBSERVAÇÕES: {objeto_manutencao.observacoes} | OBSERVACIONES: {objeto_manutencao.observacoes} | 10932 | 1361 | 1564 | campo embutido: +202 twips fixos | OrdemServicoOficina/Text19 |
| LAUDO: {objeto_manutencao.diagnostico} | DIAGNÓSTICO: {objeto_manutencao.diagnostico} | 10932 | 686 | 1331 | campo embutido: +645 twips fixos | OrdemServicoOficina/Text20 |
