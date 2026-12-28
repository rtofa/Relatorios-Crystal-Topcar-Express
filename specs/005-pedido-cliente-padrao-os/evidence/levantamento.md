# Levantamento: modelo OrdemServicoCliente x PedidoCliente (somente leitura)

Gerado por `tools/build-levantamento.py` a partir de `inspect-*.md` e `probe-*.txt` (leitura pelo SDK, x86). Nenhum `.rpt` foi criado ou alterado.

- Modelo: tabela `documento` com 517 campos; base: tabela `documento` com 79 campos.
- Campos de banco que o modelo usa: 20; existem na base: 12.
- Equivalencia: so "mesmo campo"/"mesma formula". Candidatos por significado aparecem como sugestao em `duvidas.md` e NAO sao aplicados.

## Quadro-resumo

| Tipo | Itens | MAPEADO | PENDENTE | Com duvida (sem mapear) |
|---|---|---|---|---|
| secao | 16 | 10 | 6 | 0 |
| campo | 20 | 12 | 8 | 0 |
| formula | 122 | 23 | 97 | 2 |
| parametro | 1 | 1 | 0 | 0 |
| filtro | 2 | 1 | 1 | 0 |
| grupo | 1 | 0 | 1 | 0 |
| ordenacao | 6 | 4 | 2 | 0 |
| subrelatorio | 5 | 0 | 5 | 0 |
| grafico | 3 | 0 | 3 | 0 |
| texto | 10 | 0 | 0 | 10 |
| **Total** | **186** | **51** | **123** | **12** |

Conferencia: 51 + 123 + 12 = 186 (igual ao total 186). Os objetos (campos e rodapes) estao na tabela de objetos abaixo; cada um herda o status da fonte.

## Secoes (relatorio principal)

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| S-01 | PRINCIPAL | TSection6 (area=ReportHeader; 0 objetos) | TSection6 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-02 | PRINCIPAL | PageHeaderSection2 (area=PageHeader; 16 objetos) | PageHeaderSection2 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-03 | PRINCIPAL | PageHeaderSection1 (area=PageHeader; 14 objetos) | PageHeaderSection1 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-04 | PRINCIPAL | PageHeaderSection3 (area=PageHeader; 11 objetos) | PageHeaderSection3 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-05 | PRINCIPAL | GroupHeaderSection1 (area=GroupHeader; 1 objetos) | GroupHeaderSection1 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-06 | PRINCIPAL | TSection4 (area=Detail; 13 objetos) | TSection4 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-07 | PRINCIPAL | GroupFooterSection2 (area=GroupFooter; 8 objetos) | GroupFooterSection2 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-08 | PRINCIPAL | GroupFooterSection1 (area=GroupFooter; 10 objetos) | GroupFooterSection1 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-09 | PRINCIPAL | TSection7 (area=ReportFooter; 16 objetos) | TSection7 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |
| S-10 | PRINCIPAL | ReportFooterSection6 (area=ReportFooter; 16 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-11 | PRINCIPAL | ReportFooterSection4 (area=ReportFooter; 1 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-12 | PRINCIPAL | ReportFooterSection1 (area=ReportFooter; 1 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-13 | PRINCIPAL | ReportFooterSection2 (area=ReportFooter; 1 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-14 | PRINCIPAL | ReportFooterSection5 (area=ReportFooter; 1 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-15 | PRINCIPAL | ReportFooterSection3 (area=ReportFooter; 32 objetos) | PENDENTE: secao nao existe na base (criar secao nova) | sem equivalente |  |  | precisa ser criada na copia; so se o usuario aprovar |
| S-16 | PRINCIPAL | TSection3 (area=PageFooter; 3 objetos) | TSection3 existe na base (mesmo nome e tipo) | mesmo nome de secao |  |  | objetos conferidos nas tabelas de objetos |

## Campos de banco usados pelo modelo

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| C-01 | - | {documento.cliente_razao_social} | {documento.cliente_razao_social} (existe na base) | mesmo campo |  |  | usado em 1 lugar(es) |
| C-02 | - | {documento.condicao_pagamento_id} | {documento.condicao_pagamento_id} (existe na base) | mesmo campo |  |  | usado em 5 lugar(es) |
| C-03 | - | {documento.condicao_pagamento_nome} | {documento.condicao_pagamento_nome} (existe na base) | mesmo campo |  |  | usado em 1 lugar(es) |
| C-04 | - | {documento.custo_item} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 7 lugar(es) |
| C-05 | - | {documento.id} | {documento.id} (existe na base) | mesmo campo |  |  | usado em 18 lugar(es) |
| C-06 | - | {documento.nome_produto} | {documento.nome_produto} (existe na base) | mesmo campo |  |  | usado em 1 lugar(es) |
| C-07 | - | {documento.pessoa_id} | PENDENTE (nao existe na base) | sem equivalente por nome |  | D-01 | candidato por significado, SO para decisao: {documento.cliente_id}; NAO aplicado; usado em 3 lugar(es) |
| C-08 | - | {documento.produto_id} | {documento.produto_id} (existe na base) | mesmo campo |  |  | usado em 1 lugar(es) |
| C-09 | - | {documento.quantidade} | {documento.quantidade} (existe na base) | mesmo campo |  |  | usado em 11 lugar(es) |
| C-10 | - | {documento.servico} | PENDENTE (nao existe na base) | sem equivalente por nome |  | D-02 | candidato por significado, SO para decisao: {documento.tipo_item}; NAO aplicado; usado em 9 lugar(es) |
| C-11 | - | {documento.status} | {documento.status} (existe na base) | mesmo campo |  |  | usado em 6 lugar(es) |
| C-12 | - | {documento.valor_custo_ultima_compra} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 5 lugar(es) |
| C-13 | - | {documento.valor_desconto_rateio} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 11 lugar(es) |
| C-14 | - | {documento.valor_total} | {documento.valor_total} (existe na base) | mesmo campo |  |  | usado em 12 lugar(es) |
| C-15 | - | {documento.valor_total_com_rateio} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 2 lugar(es) |
| C-16 | - | {documento.valor_unitario} | {documento.valor_unitario} (existe na base) | mesmo campo |  |  | usado em 6 lugar(es) |
| C-17 | - | {documento.veiculo_modelo} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 1 lugar(es) |
| C-18 | - | {documento.veiculo_placa} | PENDENTE (nao existe na base) | sem equivalente |  |  | usado em 14 lugar(es) |
| C-19 | - | {documento.vendedor_id} | {documento.vendedor_id} (existe na base) | mesmo campo |  |  | usado em 8 lugar(es) |
| C-20 | - | {documento.vendedor_razao_social} | {documento.vendedor_razao_social} (existe na base) | mesmo campo |  |  | usado em 1 lugar(es) |

## Formulas (principal e subrelatorios)

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| F-01 | PRINCIPAL | @Titulo | @Titulo (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-02 | PRINCIPAL | @Empresa | @Empresa (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-03 | PRINCIPAL | @DataInicio | @DataInicio (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-04 | PRINCIPAL | @DataFim | @DataFim (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-05 | PRINCIPAL | @Filtro | @Filtro (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-06 | PRINCIPAL | @Simplificado | @Simplificado (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-07 | PRINCIPAL | @QuantidadeRegistros | @QuantidadeRegistros (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-08 | PRINCIPAL | @NomeAplicativo | @NomeAplicativo (existe na base; parametro/rotulo, valor definido fora do .rpt) | mesma formula |  |  | valor por formula, parametrizavel |
| F-09 | PRINCIPAL | @MargemPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 |  |
| F-10 | PRINCIPAL | @MargemValorUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-11 | PRINCIPAL | @CustoTotalUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-12 | PRINCIPAL | @CustoUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-13 | PRINCIPAL | @TotalMargemPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, pessoa_id, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-01 |  |
| F-14 | PRINCIPAL | @TotalMargemPorcentagemGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 |  |
| F-15 | PRINCIPAL | @ValorTotalLiquido | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-16 | PRINCIPAL | @DescontoItem | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-17 | PRINCIPAL | @CodigoProdServ | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-18 | PRINCIPAL | @TotalGeralBruto | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-19 | PRINCIPAL | @TicketMedioLucro | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, veiculo_placa | D-02 |  |
| F-20 | PRINCIPAL | @TicketMedioVenda | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  |  |
| F-21 | PRINCIPAL | @ValorTotalGeralDesconto | PENDENTE (depende de campo ausente na base) | sem equivalente | servico, valor_desconto_rateio | D-02 |  |
| F-22 | PRINCIPAL | @cabpagamento | nao replicar sem decisao (variavel compartilhada impressa como "Verdadeiro") | campo estranho |  | D-05 |  |
| F-23 | PRINCIPAL | @TicketMedioVendaOS | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-24 | PRINCIPAL | @TicketMedioLucroOS | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-25 | PRINCIPAL | @ValorTotalComRateio | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-26 | PRINCIPAL | @FaltaM8_codigo_importacao | formula nova com campos existentes na base: id | campos existem na base |  |  |  reproduzivel se aprovado |
| F-27 | PRINCIPAL | @FaltaM8_valor_desconto_item | formula nova com campos existentes na base: id | campos existem na base |  |  |  reproduzivel se aprovado |
| F-28 | PRINCIPAL | @RTF_TotalGeralProdutos | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-29 | PRINCIPAL | @RTF_TotalGeralServicos | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-30 | PRINCIPAL | @RT_TotalVendaGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-31 | PRINCIPAL | @RT_MargemValorUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-32 | PRINCIPAL | @RT_VendaUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-33 | PRINCIPAL | @RT_ValorUnitarioGeral | formula nova com campos existentes na base: valor_unitario | campos existem na base |  |  |  reproduzivel se aprovado |
| F-34 | PRINCIPAL | @RT_TotalDescontoGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  |  |
| F-35 | PRINCIPAL | @RT_CustoUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-36 | PRINCIPAL | @RT_CustoTotalGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 |  |
| F-37 | PRINCIPAL | @RT_QuantidadeTotalGeral | formula nova com campos existentes na base: quantidade | campos existem na base |  |  |  reproduzivel se aprovado |
| F-38 | PRINCIPAL | @RT_TotalGeralProdutos | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-39 | PRINCIPAL | @RT_TotalGeralServicos | PENDENTE (depende de campo ausente na base) | sem equivalente | servico | D-02 |  |
| F-40 | SUB:Resumo Atendente | @MargemValorUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-41 | SUB:Resumo Atendente | @DescontoItem | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-42 | SUB:Resumo Atendente | @CustoTotalUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-43 | SUB:Resumo Atendente | @CustoUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-44 | SUB:Resumo Atendente | @LucroAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-45 | SUB:Resumo Atendente | @LucroAtendentePercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-46 | SUB:Resumo Atendente | @TotalLucroAtendentePercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-47 | SUB:Resumo Atendente | @TotalMargemAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-48 | SUB:Resumo Atendente | @RankingAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-49 | SUB:Resumo Atendente | @RankingAtendentes | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-50 | SUB:Resumo Atendente | @MediaVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-51 | SUB:Resumo Atendente | @ValorTotalComRateio | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-52 | SUB:Resumo Atendente | @FaltaM8_valor_desconto_item | formula nova com campos existentes na base: id | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-53 | SUB:Resumo Atendente | @RTF_VeiculoAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | veiculo_placa |  | subrelatorio (ver B-nn) |
| F-54 | SUB:Resumo Atendente | @RTF_ValorVendaPorVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-55 | SUB:Resumo Atendente | @RTF_GeralValorVendaPorVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-56 | SUB:Resumo Atendente | @RTF_GeralVeiculoAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | veiculo_placa |  | subrelatorio (ver B-nn) |
| F-57 | SUB:Resumo Atendente | @RT_ValorUnitarioGeral | formula nova com campos existentes na base: valor_unitario | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-58 | SUB:Resumo Atendente | @RT_VendaUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-59 | SUB:Resumo Atendente | @RT_MargemValorUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-60 | SUB:Resumo Atendente | @RT_CustoUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-61 | SUB:Resumo Atendente | @RT_CustoTotalGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-62 | SUB:Resumo Atendente | @RT_TotalVendaGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-63 | SUB:Resumo Atendente | @RT_VeiculoAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | veiculo_placa |  | subrelatorio (ver B-nn) |
| F-64 | SUB:Resumo Atendente | @RT_ValorVendaPorVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-65 | SUB:Resumo Atendente | @RT_GeralValorVendaPorVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-66 | SUB:Resumo Atendente | @RT_GeralVeiculoAtendente | PENDENTE (depende de campo ausente na base) | sem equivalente | veiculo_placa |  | subrelatorio (ver B-nn) |
| F-67 | SUB:Resumo Condição de Pagamento | @MargemValorUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-68 | SUB:Resumo Condição de Pagamento | @CustoUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-69 | SUB:Resumo Condição de Pagamento | @CustoTotalUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-70 | SUB:Resumo Condição de Pagamento | @DescontoItem | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-71 | SUB:Resumo Condição de Pagamento | @LucroCondicao | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-72 | SUB:Resumo Condição de Pagamento | @TotalMargemCondicao | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-73 | SUB:Resumo Condição de Pagamento | @LucroCondicaoPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-74 | SUB:Resumo Condição de Pagamento | @TotalLucroCondicaoPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-75 | SUB:Resumo Condição de Pagamento | @RankingCondPagamento | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-76 | SUB:Resumo Condição de Pagamento | @ValorTotalComRateio | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-77 | SUB:Resumo Condição de Pagamento | @FaltaM8_valor_desconto_item | formula nova com campos existentes na base: id | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-78 | SUB:Resumo Condição de Pagamento | @RT_MargemValorUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-79 | SUB:Resumo Condição de Pagamento | @RT_VendaUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-80 | SUB:Resumo Condição de Pagamento | @RT_ValorUnitarioGeral | formula nova com campos existentes na base: valor_unitario | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-81 | SUB:Resumo Condição de Pagamento | @RT_CustoUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-82 | SUB:Resumo Condição de Pagamento | @RT_CustoTotalGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-83 | SUB:Resumo Condição de Pagamento | @RT_TotalVendaGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-84 | SUB:Resumo Ticket Médio Veículo | @LucroPercentagemTotal | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-02 | subrelatorio (ver B-nn) |
| F-85 | SUB:Resumo Ticket Médio Veículo | @LucroReais | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-86 | SUB:Resumo Ticket Médio Veículo | @VendaTotal | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-87 | SUB:Resumo Ticket Médio Veículo | @CustoTotal | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-88 | SUB:Resumo Ticket Médio Veículo | @TicketMedioLucro | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-02 | subrelatorio (ver B-nn) |
| F-89 | SUB:Resumo Ticket Médio Veículo | @TicketMedioVenda | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio, veiculo_placa |  | subrelatorio (ver B-nn) |
| F-90 | SUB:Resumo Ticket Médio Veículo | @CustoTotalUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-91 | SUB:Resumo Ticket Médio Veículo | @MargemValorUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-92 | SUB:Resumo Ticket Médio Veículo | @TotalMargemPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-02 | subrelatorio (ver B-nn) |
| F-93 | SUB:Resumo Ticket Médio Veículo | @TotalMargemPorcentagemGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-94 | SUB:Resumo Ticket Médio Veículo | @TotalDeProdutos | formula nova com campos existentes na base: (sem campo de banco) | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-95 | SUB:Resumo Ticket Médio Veículo | @LucroVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-02 | subrelatorio (ver B-nn) |
| F-96 | SUB:Resumo Ticket Médio Veículo | @LucroVeiculoPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-02 | subrelatorio (ver B-nn) |
| F-97 | SUB:Resumo Ticket Médio Veículo | @TotalLucroVeiculoPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-98 | SUB:Resumo Ticket Médio Veículo | @TotalMargemVeiculo | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-99 | SUB:Resumo Ticket Médio Veículo | @ValorTotalComRateio | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-100 | SUB:Resumo Ticket Médio Veículo | @FaltaM8_valor_desconto_item | formula nova com campos existentes na base: id | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-101 | SUB:Resumo Ticket Médio Veículo | @RT_MargemValorUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-102 | SUB:Resumo Ticket Médio Veículo | @RT_VendaUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-103 | SUB:Resumo Ticket Médio Veículo | @RT_CustoTotalGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-104 | SUB:Resumo Ticket Médio Veículo | @RT_CustoUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_custo_ultima_compra | D-02 | subrelatorio (ver B-nn) |
| F-105 | SUB:Resumo Ticket Médio Veículo | @RT_TotalVendaGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-106 | SUB:Resumo por Situação | @LucroStatusPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-107 | SUB:Resumo por Situação | @LucroStatus | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-108 | SUB:Resumo por Situação | @DescontoItem | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-109 | SUB:Resumo por Situação | @CustoTotalUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico | D-02 | subrelatorio (ver B-nn) |
| F-110 | SUB:Resumo por Situação | @CustoUnitario | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico | D-02 | subrelatorio (ver B-nn) |
| F-111 | SUB:Resumo por Situação | @NomeStatus | formula nova com campos existentes na base: status | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-112 | SUB:Resumo por Situação | @TotalLucroCondicaoPercentual | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-113 | SUB:Resumo por Situação | @TotalMargemCondicao | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico, valor_desconto_rateio | D-02 | subrelatorio (ver B-nn) |
| F-114 | SUB:Resumo por Situação | @RankingStatus | formula nova com campos existentes na base: id, status | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-115 | SUB:Resumo por Situação | @ValorTotalComRateio | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-116 | SUB:Resumo por Situação | @FaltaM8_valor_desconto_item | formula nova com campos existentes na base: id | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-117 | SUB:Resumo por Situação | @FaltaM8_preco_compra | formula nova com campos existentes na base: id | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-118 | SUB:Resumo por Situação | @RT_VendaUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | valor_desconto_rateio |  | subrelatorio (ver B-nn) |
| F-119 | SUB:Resumo por Situação | @RT_ValorUnitarioGeral | formula nova com campos existentes na base: valor_unitario | campos existem na base |  |  | subrelatorio (ver B-nn) reproduzivel se aprovado |
| F-120 | SUB:Resumo por Situação | @RT_CustoTotalGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico | D-02 | subrelatorio (ver B-nn) |
| F-121 | SUB:Resumo por Situação | @RT_CustoUnitarioGeral | PENDENTE (depende de campo ausente na base) | sem equivalente | custo_item, servico | D-02 | subrelatorio (ver B-nn) |
| F-122 | SUB:SubOcultar | @cabpagamento | nao replicar sem decisao (variavel compartilhada impressa como "Verdadeiro") | campo estranho |  | D-05 | subrelatorio (ver B-nn) |

## Parametros

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| P-01 | PRINCIPAL | Parametros do .rpt | nenhum parametro nos dois relatorios (Data Inicial/Final, empresa, filtro sao FORMULAS fixas) | igual |  |  | valores vem de formula; "01/01/2015" e valor de demonstracao |

## Filtros (selecao de registros e de grupos)

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| R-01 | PRINCIPAL | Selecao de registros e de grupos (principal) | vazia no modelo e na base | igual |  |  |  |
| R-02 | SUB:Resumo Ticket Médio Veículo | Selecao de registros: (  {documento.veiculo_placa} <> ""  ) | PENDENTE (usa campo ausente na base) | sem equivalente | veiculo_placa |  |  |

## Grupos

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| G-01 | PRINCIPAL | Grupo 1 = {documento.pessoa_id}, ordem crescente | PENDENTE por nome ({documento.pessoa_id} nao existe). A base ja agrupa por {documento.cliente_id}, crescente | sem equivalente por nome | pessoa_id | D-01 | nao aplicar sem decisao |

## Ordenacao

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| O-01 | PRINCIPAL | Ordenacao campo={documento.pessoa_id}\|direcao=AscendingOrder | PENDENTE (campo ausente na base) | sem equivalente | pessoa_id | D-01 |  |
| O-02 | PRINCIPAL | Ordenacao campo={documento.id}\|direcao=AscendingOrder | {documento.id} existe na base | mesmo campo |  |  |  |
| O-03 | SUB:Resumo Atendente | Ordenacao campo={documento.vendedor_id}\|direcao=AscendingOrder | {documento.vendedor_id} existe na base | mesmo campo |  |  |  |
| O-04 | SUB:Resumo Condição de Pagamento | Ordenacao campo={documento.condicao_pagamento_id}\|direcao=AscendingOrder | {documento.condicao_pagamento_id} existe na base | mesmo campo |  |  |  |
| O-05 | SUB:Resumo Ticket Médio Veículo | Ordenacao campo={documento.veiculo_placa}\|direcao=AscendingOrder | PENDENTE (campo ausente na base) | sem equivalente | veiculo_placa |  |  |
| O-06 | SUB:Resumo por Situação | Ordenacao campo={documento.status}\|direcao=AscendingOrder | {documento.status} existe na base | mesmo campo |  |  |  |

## Subrelatorios

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| B-01 | SUB:Resumo Atendente | Resumo Atendente | PENDENTE (a base nao tem subrelatorios; importar traria a fonte de dados do modelo, vedada pelo Principio V) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-03 | 27 formulas; tabela propria documento |
| B-02 | SUB:Resumo Condição de Pagamento | Resumo Condição de Pagamento | PENDENTE (a base nao tem subrelatorios; importar traria a fonte de dados do modelo, vedada pelo Principio V) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio | D-03 | 17 formulas; tabela propria documento |
| B-03 | SUB:Resumo Ticket Médio Veículo | Resumo Ticket Médio Veículo | PENDENTE (a base nao tem subrelatorios; importar traria a fonte de dados do modelo, vedada pelo Principio V) | sem equivalente | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio, veiculo_placa | D-03 | 22 formulas; tabela propria documento |
| B-04 | SUB:Resumo por Situação | Resumo por Situação | PENDENTE (a base nao tem subrelatorios; importar traria a fonte de dados do modelo, vedada pelo Principio V) | sem equivalente | custo_item, servico, valor_desconto_rateio | D-03 | 16 formulas; tabela propria documento |
| B-05 | SUB:SubOcultar | SubOcultar | PENDENTE (a base nao tem subrelatorios; importar traria a fonte de dados do modelo, vedada pelo Principio V) | sem equivalente |  | D-03 | 1 formulas; sem tabela de banco (so variavel compartilhada) |

## Graficos

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| H-01 | SUB:Resumo Atendente | Grafico Ranking_Atendentes (ChartObject) em SUB:Resumo Atendente | PENDENTE (grafico vive no subrelatorio; base sem subrelatorio) | sem equivalente |  | D-03 | a API de leitura nao expoe dados nem tipo do grafico |
| H-02 | SUB:Resumo Condição de Pagamento | Grafico Ranking_Atendentes (ChartObject) em SUB:Resumo Condição de Pagamento | PENDENTE (grafico vive no subrelatorio; base sem subrelatorio) | sem equivalente |  | D-03 | a API de leitura nao expoe dados nem tipo do grafico |
| H-03 | SUB:Resumo por Situação | Grafico Ranking_Atendentes (ChartObject) em SUB:Resumo por Situação | PENDENTE (grafico vive no subrelatorio; base sem subrelatorio) | sem equivalente |  | D-03 | a API de leitura nao expoe dados nem tipo do grafico |

## Textos fixos com termos de OS/orcamento

| ID | Escopo | Item no modelo | Equivalente em PedidoCliente | Criterio | Campos que faltam | Duvida | Observacao |
|---|---|---|---|---|---|---|---|
| T-01 | PRINCIPAL | "Relatório de Ordem de Serviço Agrupado por Cliente" (PageHeaderSection2/Text14) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: ordem de servi |
| T-02 | PRINCIPAL | "Q.V.A.    =    Qtde Venda Por          		Atendente" (PageHeaderSection2/Text54) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: atendente |
| T-03 | PRINCIPAL | "V.P.V.    =    Venda Por Veiculo V.P.A.    =    Veiculo por Atendente M.P.V.   =    Media Por Veiculo" (PageHeaderSection2/Text50) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: atendente, veiculo |
| T-04 | PRINCIPAL | "Total Vendas Orçadas:" (ReportFooterSection3/Text61) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: orçad |
| T-05 | PRINCIPAL | "TOTAL ORÇADO" (ReportFooterSection3/Text62) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: orçad |
| T-06 | PRINCIPAL | "TOTAL DE VEICULOS" (ReportFooterSection3/Text63) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: veiculo |
| T-07 | SUB:Resumo Atendente | "ATENDENTE" (ReportHeaderSection2/Text2) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: atendente |
| T-08 | SUB:Resumo Atendente | "RESUMO POR ATENDENTES" (ReportHeaderSection2/Text1) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: atendente |
| T-09 | SUB:Resumo Ticket Médio Veículo | "VEÍCULO - PLACA" (ReportHeaderSection2/Text4) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: veículo |
| T-10 | SUB:Resumo Ticket Médio Veículo | "Total Veículos:" (ReportFooterSection2/Text8) | mantido como no modelo ate decisao | texto fixo |  | D-04 | termos: veículo |

## Siglas e totais pedidos x formulas do modelo

| Sigla / total | Significado | Formula do modelo | ID | Status | Campos que faltam |
|---|---|---|---|---|---|
| V.C.T. | Valor Custo Total | PRINCIPAL/@CustoTotalUnitario | F-11 | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| V.C.U. | Valor Custo Unitario | PRINCIPAL/@CustoUnitario | F-12 | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| V.V.T. | Valor Venda Total (valor total menos desconto rateado) | PRINCIPAL/@ValorTotalComRateio | F-25 | PENDENTE | valor_desconto_rateio |
| V.V.U. | Valor Venda Unitario | PRINCIPAL/@RT_ValorUnitarioGeral | F-33 | MAPEADO |  |
| DESC. | Desconto | PRINCIPAL/@DescontoItem | F-16 | PENDENTE | valor_desconto_rateio |
| L.B.$ | Lucro Bruto Valor | PRINCIPAL/@MargemValorUnitario | F-10 | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| L.B.% | Lucro Bruto Percentual | PRINCIPAL/@MargemPercentual | F-09 | PENDENTE | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| L.B.% (subtotal) | Margem percentual do grupo | PRINCIPAL/@TotalMargemPercentual | F-13 | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| Lucratividade | Margem percentual geral | PRINCIPAL/@TotalMargemPorcentagemGeral | F-14 | PENDENTE | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| Ticket Medio S/Lucro | Lucro por documento | PRINCIPAL/@TicketMedioLucroOS | F-24 | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| Ticket Medio S/Venda | Venda por documento | PRINCIPAL/@TicketMedioVendaOS | F-23 | PENDENTE | valor_desconto_rateio |
| Ticket Medio (por placa) | Venda e lucro por veiculo | PRINCIPAL/@TicketMedioVenda | F-20 | PENDENTE | valor_desconto_rateio, veiculo_placa |
| Total Produtos | Total Geral de Produtos | PRINCIPAL/@RT_TotalGeralProdutos | F-38 | PENDENTE | servico |
| Total Servicos | Total Geral de Servicos | PRINCIPAL/@RT_TotalGeralServicos | F-39 | PENDENTE | servico |
| Total Geral Bruto | Produtos + Servicos | PRINCIPAL/@TotalGeralBruto | F-18 | PENDENTE | servico |
| Total Geral Liquido | Venda total liquida | PRINCIPAL/@RT_VendaUnitarioGeral | F-32 | PENDENTE | valor_desconto_rateio |
| Total Descontos | Bruto menos liquido | PRINCIPAL/@ValorTotalGeralDesconto | F-21 | PENDENTE | servico, valor_desconto_rateio |
| Q.V.A. | Qtde venda por atendente | SUB:Resumo Atendente/@RT_GeralVeiculoAtendente | F-66 | PENDENTE | veiculo_placa |
| V.P.A. | Veiculo por atendente | SUB:Resumo Atendente/@RT_VeiculoAtendente | F-63 | PENDENTE | veiculo_placa |
| V.P.V. | Venda por veiculo | SUB:Resumo Atendente/@RT_ValorVendaPorVeiculo | F-64 | PENDENTE | valor_desconto_rateio, veiculo_placa |
| M.P.V. | Media por veiculo | SUB:Resumo Atendente/@MediaVeiculo | F-50 | PENDENTE | valor_desconto_rateio, veiculo_placa |
| Q.D.S. | Qtde doc. por situacao | SUB:Resumo por Situação/@RankingStatus | F-114 | MAPEADO |  |
| Ranking condicao de pagamento | Participacao por condicao | SUB:Resumo Condição de Pagamento/@RankingCondPagamento | F-75 | PENDENTE | valor_desconto_rateio |
| Ranking situacao | Participacao por situacao | SUB:Resumo por Situação/@RankingStatus | F-114 | MAPEADO |  |
| Total Vendas | Quantidade de documentos | DistinctCount({documento.id}) (objeto DistinctCountdenrdocumento2) | - | MAPEADO | |
| Total de Veiculos | Placas distintas | DistinctCount({documento.veiculo_placa}) no subrelatorio Resumo Ticket Medio Veiculo | B-03 | PENDENTE | veiculo_placa |

## Itens que existem so na base (o modelo nao os tem)

| Secao | Objeto | Fonte/texto na base | O modelo usa a mesma fonte? |
|---|---|---|---|
| PageHeaderSection2 | Titulo2 | {@Titulo} | nao (so a base) - decisao D-06 |
| PageHeaderSection2 | Titulo1 | {@Titulo} | nao (so a base) - decisao D-06 |
| TSection1 | Filtro1 | {@Filtro} | nao (so a base) - decisao D-06 |
| TSection4 | produtoid1 | {documento.produto_id} | nao (so a base) - decisao D-06 |
| TSection4 | valoricms1 | {documento.valor_icms} | nao (so a base) - decisao D-06 |
| TSection4 | valorcofins1 | {documento.valor_cofins} | nao (so a base) - decisao D-06 |
| TSection4 | valorpis1 | {documento.valor_pis} | nao (so a base) - decisao D-06 |
| TSection4 | valortotal1 | {documento.valor_total} | nao (so a base) - decisao D-06 |
| GroupFooterSection2 | Somadevaloricms1 | Sum ({documento.valor_icms}, {documento.cliente_id}) | nao (so a base) - decisao D-06 |
| GroupFooterSection2 | Somadevalorcofins1 | Sum ({documento.valor_cofins}, {documento.cliente_id}) | nao (so a base) - decisao D-06 |
| GroupFooterSection2 | Somadevalorpis1 | Sum ({documento.valor_pis}, {documento.cliente_id}) | nao (so a base) - decisao D-06 |
| GroupFooterSection2 | Somadevalortotal1 | Sum ({documento.valor_total}, {documento.cliente_id}) | nao (so a base) - decisao D-06 |
| GroupFooterSection1 | clienteid1 | {documento.cliente_id} | nao (so a base) - decisao D-06 |
| GroupFooterSection1 | Somadevalortotal3 | Sum ({documento.valor_total}, {documento.cliente_id}) | nao (so a base) - decisao D-06 |
| TSection7 | Somadevalortotal2 | Sum ({documento.valor_total}) | nao (so a base) - decisao D-06 |
| TSection7 | Somadevaloricms2 | Sum ({documento.valor_icms}) | nao (so a base) - decisao D-06 |
| TSection7 | Somadevalorcofins2 | Sum ({documento.valor_cofins}) | nao (so a base) - decisao D-06 |
| TSection7 | Somadevalorpis2 | Sum ({documento.valor_pis}) | nao (so a base) - decisao D-06 |

## Objetos de campo e subrelatorio do relatorio principal 

| Secao | Objeto | Tipo | Fonte | Status | Campos ausentes na base |
|---|---|---|---|---|---|
| PageHeaderSection2 | Logotipo1 | BlobFieldObject |  | MAPEADO |  |
| PageHeaderSection2 | Empresa1 | FieldObject | {@Empresa} | MAPEADO |  |
| PageHeaderSection2 | Empresa2 | FieldObject | {@Empresa} | MAPEADO |  |
| PageHeaderSection1 | cabpagamento1 | FieldObject | {@cabpagamento} | DUVIDA | D-05 (imprime "Verdadeiro") |
| PageHeaderSection3 | cabpagamento3 | FieldObject | {@cabpagamento} | DUVIDA | D-05 (imprime "Verdadeiro") |
| TSection4 | MargemPercentual1 | FieldObject | {@MargemPercentual} | PENDENTE | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| TSection4 | MargemValorUnitario1 | FieldObject | {@MargemValorUnitario} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection4 | valorunitario1 | FieldObject | {documento.valor_unitario} | MAPEADO |  |
| TSection4 | CustoTotalUnitario1 | FieldObject | {@CustoTotalUnitario} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection4 | CustoUnitario1 | FieldObject | {@CustoUnitario} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection4 | quantidade1 | FieldObject | {documento.quantidade} | MAPEADO |  |
| TSection4 | nomeproduto2 | FieldObject | {documento.nome_produto} | MAPEADO |  |
| TSection4 | DescontoItem1 | FieldObject | {@DescontoItem} | PENDENTE | valor_desconto_rateio |
| TSection4 | CodigoProdServ1 | FieldObject | {@CodigoProdServ} | PENDENTE | servico |
| TSection4 | nrdocumento1 | FieldObject | {documento.id} | MAPEADO |  |
| TSection4 | valortotalcomrateio1 | FieldObject | {@ValorTotalComRateio} | PENDENTE | valor_desconto_rateio |
| GroupFooterSection2 | TotalMargemPercentual1 | FieldObject | {@TotalMargemPercentual} | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| GroupFooterSection2 | SomadeMargemValorUnitario1 | FieldObject | Sum ({@MargemValorUnitario}, {documento.pessoa_id}) | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra |
| GroupFooterSection2 | SomadeCustoTotalUnitario1 | FieldObject | Sum ({@CustoTotalUnitario}, {documento.pessoa_id}) | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra |
| GroupFooterSection2 | Somadequantidade1 | FieldObject | Sum ({documento.quantidade}, {documento.pessoa_id}) | PENDENTE | pessoa_id |
| GroupFooterSection2 | Somadevalortotalcomrateio2 | FieldObject | Sum ({@ValorTotalComRateio}, {documento.pessoa_id}) | PENDENTE | pessoa_id, valor_desconto_rateio |
| GroupFooterSection2 | SomadeDescontoItem1 | FieldObject | Sum ({@DescontoItem}, {documento.pessoa_id}) | PENDENTE | pessoa_id, valor_desconto_rateio |
| GroupFooterSection1 | TotalMargemPercentual2 | FieldObject | {@TotalMargemPercentual} | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| GroupFooterSection1 | SomadeMargemValorUnitario2 | FieldObject | Sum ({@MargemValorUnitario}, {documento.pessoa_id}) | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra |
| GroupFooterSection1 | SomadeCustoTotalUnitario2 | FieldObject | Sum ({@CustoTotalUnitario}, {documento.pessoa_id}) | PENDENTE | custo_item, pessoa_id, servico, valor_custo_ultima_compra |
| GroupFooterSection1 | Somadequantidade2 | FieldObject | Sum ({documento.quantidade}, {documento.pessoa_id}) | PENDENTE | pessoa_id |
| GroupFooterSection1 | pessoaid1 | FieldObject | {documento.pessoa_id} | PENDENTE | pessoa_id |
| GroupFooterSection1 | Somadevalortotalcomrateio1 | FieldObject | Sum ({documento.valor_total_com_rateio}, {documento.pessoa_id}) | PENDENTE | pessoa_id, valor_total_com_rateio |
| GroupFooterSection1 | SomadeDescontoItem2 | FieldObject | Sum ({@DescontoItem}, {documento.pessoa_id}) | PENDENTE | pessoa_id, valor_desconto_rateio |
| GroupFooterSection1 | pessoarazaosocial1 | FieldObject | {documento.cliente_razao_social} | MAPEADO |  |
| TSection7 | TotalMargemPorcentagemGeral1 | FieldObject | {@TotalMargemPorcentagemGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| TSection7 | MáxdeDescontoItem1 | FieldObject | Sum ({@DescontoItem}) | PENDENTE | valor_desconto_rateio |
| TSection7 | MargemValorTotal1 | FieldObject | {@RT_MargemValorUnitarioGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection7 | CustoUnitarioTotal1 | FieldObject | {@RT_CustoUnitarioGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection7 | QuantidadeTotalGeral1 | FieldObject | {@RT_QuantidadeTotalGeral} | MAPEADO |  |
| TSection7 | ValorTotal1 | FieldObject | {@RT_VendaUnitarioGeral} | PENDENTE | valor_desconto_rateio |
| ReportFooterSection6 | TotalMargemPorcentagemGeral2 | FieldObject | {@TotalMargemPorcentagemGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra, valor_desconto_rateio |
| ReportFooterSection6 | SomadeDescontoItem3 | FieldObject | Sum ({@DescontoItem}) | PENDENTE | valor_desconto_rateio |
| ReportFooterSection6 | MargemValorUnitarioGeral1 | FieldObject | {@RT_MargemValorUnitarioGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| ReportFooterSection6 | CustoUnitarioGeral1 | FieldObject | {@RT_CustoUnitarioGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| ReportFooterSection6 | QuantidadeTotalGeral2 | FieldObject | {@RT_QuantidadeTotalGeral} | MAPEADO |  |
| ReportFooterSection6 | VendaUnitarioGeral2 | FieldObject | {@RT_VendaUnitarioGeral} | PENDENTE | valor_desconto_rateio |
| ReportFooterSection4 | Subreport2 | SubreportObject | SubOcultar | PENDENTE | subrelatorio (B-nn) |
| ReportFooterSection1 | ResumoCondicaoPagamento | SubreportObject | Resumo Condição de Pagamento | PENDENTE | subrelatorio (B-nn) |
| ReportFooterSection2 | ResumoAtendente | SubreportObject | Resumo Atendente | PENDENTE | subrelatorio (B-nn) |
| ReportFooterSection5 | Subreport3 | SubreportObject | Resumo por Situação | PENDENTE | subrelatorio (B-nn) |
| ReportFooterSection3 | Subreport1 | SubreportObject | Resumo Ticket Médio Veículo | PENDENTE | subrelatorio (B-nn) |
| ReportFooterSection3 | cabpagamento2 | FieldObject | {@cabpagamento} | DUVIDA | D-05 (imprime "Verdadeiro") |
| ReportFooterSection3 | TotalGeralBruto1 | FieldObject | {@TotalGeralBruto} | PENDENTE | servico |
| ReportFooterSection3 | ValorTotalGeralDesconto1 | FieldObject | {@ValorTotalGeralDesconto} | PENDENTE | servico, valor_desconto_rateio |
| ReportFooterSection3 | DistinctCountdenrdocumento2 | FieldObject | DistinctCount ({documento.id}) | MAPEADO |  |
| ReportFooterSection3 | TicketMedioVendaOS2 | FieldObject | {@TicketMedioVendaOS} | PENDENTE | valor_desconto_rateio |
| ReportFooterSection3 | TicketMedioLucroOS2 | FieldObject | {@TicketMedioLucroOS} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| ReportFooterSection3 | TotalGeralProdutos1 | FieldObject | {@RT_TotalGeralProdutos} | PENDENTE | servico |
| ReportFooterSection3 | TotalGeralServicos1 | FieldObject | {@RT_TotalGeralServicos} | PENDENTE | servico |
| ReportFooterSection3 | VendaUnitarioGeral1 | FieldObject | {@RT_VendaUnitarioGeral} | PENDENTE | valor_desconto_rateio |
| ReportFooterSection3 | MargemValorUnitarioGeral2 | FieldObject | {@RT_MargemValorUnitarioGeral} | PENDENTE | custo_item, servico, valor_custo_ultima_compra |
| TSection3 | NomeAplicativo1 | FieldObject | {@NomeAplicativo} | MAPEADO |  |

## Formato numerico por campo (principal, leitura RAS)

| Perfil (simbolo decimal; milhar; moeda) | Objetos |
|---|---|
| DecimalSymbol=,;ThousandSymbol=.;CurrencySymbol= | 33: TSection4/MargemValorUnitario1, TSection4/valorunitario1, TSection4/CustoTotalUnitario1, TSection4/CustoUnitario1, TSection4/quantidade1, TSection4/DescontoItem1, TSection4/nrdocumento1, TSection4/valortotalcomrateio1, GroupFooterSection2/SomadeMargemValorUnitario1, GroupFooterSection2/Somadequantidade1, GroupFooterSection2/SomadeDescontoItem1, GroupFooterSection1/SomadeMargemValorUnitario2, Group |
| DecimalSymbol=;ThousandSymbol=;CurrencySymbol= | 9: PageHeaderSection2/Empresa1, PageHeaderSection2/Empresa2, PageHeaderSection1/cabpagamento1, PageHeaderSection3/cabpagamento3, TSection4/nomeproduto2, TSection4/CodigoProdServ1, GroupFooterSection1/pessoarazaosocial1, TSection3/NomeAplicativo1, ReportFooterSection3/cabpagamento2 |
| DecimalSymbol=,;ThousandSymbol=.;CurrencySymbol=% | 5: TSection4/MargemPercentual1, GroupFooterSection2/TotalMargemPercentual1, GroupFooterSection1/TotalMargemPercentual2, TSection7/TotalMargemPorcentagemGeral1, ReportFooterSection6/TotalMargemPorcentagemGeral2 |
| DecimalSymbol=.;ThousandSymbol=,;CurrencySymbol=$ | 5: GroupFooterSection2/SomadeCustoTotalUnitario1, GroupFooterSection2/Somadevalortotalcomrateio2, TSection7/MáxdeDescontoItem1, ReportFooterSection6/SomadeDescontoItem3, ReportFooterSection3/DistinctCountdenrdocumento2 |

## Objetos da base (para comparacao)

Secoes da base: GroupFooterSection1, GroupFooterSection2, GroupHeaderSection1, PageHeaderSection1, PageHeaderSection2, PageHeaderSection3, TSection1, TSection3, TSection4, TSection6, TSection7.

