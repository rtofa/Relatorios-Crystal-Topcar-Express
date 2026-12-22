# Alteracoes aplicadas (implement-pagamentos-layout.ps1)

- Data/hora: 2026-12-22 15:09:51
- Motor: 13.0.33.4485 (processo 32 bits)
- Origem: c:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\PagamentosContaContabil.rpt
- Destino: c:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\PagamentosContaContabil_NOVO.rpt
- Conexoes, tabelas e formulas existentes inalteradas: True

| Secao | Objeto | Propriedade | Valor antigo | Valor novo |
|---|---|---|---|---|
| (formula) | {@GrupoConta} | Formula nova | (nao existia) | if {@Simplificado} = 1 then {lancamentos.operacao_financeira_classificacao} else Right("0000000000" + ToText({lancamentos.conta_contabil_id}, 0, ""), 10) |
| (grupo 1) | Campo do grupo | {lancamentos.conta_contabil_id} | {@GrupoConta} |  |
| (grupo 1) | Ordenacao do grupo | {lancamentos.conta_contabil_id} crescente | {@GrupoConta} crescente (acompanhou) |  |
| (resumo) | SummaryField[0] | Formula |  | Sum ({@VlLiquido}, {@GrupoConta}) |
| (resumo) | SummaryField[1] | Formula |  | Sum ({@VlLiquido}) |
| PageHeaderSection3 | (secao) | Cor de fundo | 15263976 | 15132390 |
| PageHeaderSection3 | Text10 | Texto | Conta Contábil | Código - Grupo Conta Contabil |
| PageHeaderSection3 | Text10 | Esquerda | 459 | 75 |
| PageHeaderSection3 | Text10 | Largura | 4182 | 4600 |
| PageHeaderSection3 | Text10 | Topo | 682 | 610 |
| PageHeaderSection3 | Text2 | Texto | Valor Líquido | Valor Pago |
| PageHeaderSection3 | Text2 | Topo | 682 | 610 |
| PageHeaderSection3 | Text15 | Negrito | True | False |
| PageHeaderSection3 | RotuloEmp1 | Objeto | (novo) | clone de Text10 |
| PageHeaderSection3 | RotuloEmp1 | Texto | Código - Grupo Conta Contabil | emp |
| PageHeaderSection3 | RotuloEmp1 | Esquerda | 75 | 75 |
| PageHeaderSection3 | RotuloEmp1 | Largura | 4600 | 500 |
| PageHeaderSection3 | RotuloEmp1 | Topo | 0 | 770 |
| PageHeaderSection3 | RotuloEmp1 | Fonte (pt) | 8 | 10 |
| PageHeaderSection3 | RotuloEmp1 | Negrito | True | False |
| GroupFooterSection1 | Text30 | Texto |  {{lancamentos.conta_contabil_id}} - {{lancamentos.conta_contabil_nome}} | Plano de Contas: {{lancamentos.operacao_financeira_classificacao}} - {{lancamentos.operacao_financeira_nome}} |
| GroupFooterSection1 | Text30 | Esquerda | 459 | 75 |
| GroupFooterSection1 | Text30 | Largura | 5916 | 4600 |
| GroupFooterSection1 | Text30 | Topo | 0 | 12 |
| GroupFooterSection1 | Text30 | Italico | False | True |
| GroupFooterSection1 | Text30 | Negrito | False | True |
| GroupFooterSection1 | ContasSimpl1 | Objeto | (novo) | clone de Text30 |
| GroupFooterSection1 | ContasSimpl1 | Texto | Plano de Contas: {{lancamentos.operacao_financeira_classificacao}} - {{lancamentos.operacao_financeira_nome}} | Contas: {{lancamentos.conta_contabil_classificacao}} - {{lancamentos.conta_contabil_nome}} |
| GroupFooterSection1 | ContasSimpl1 | Esquerda | 75 | 5150 |
| GroupFooterSection1 | ContasSimpl1 | Largura | 4600 | 4950 |
| GroupFooterSection1 | ContasSimpl1 | Topo | 0 | 12 |
| GroupFooterSection1 | ContasSimpl1 | Italico | True | True |
| GroupFooterSection1 | ContasSimpl1 | Negrito | True | True |
| GroupFooterSection1 | TracoSimpl1 | Objeto | (novo) | clone de Text30 |
| GroupFooterSection1 | TracoSimpl1 | Texto | Plano de Contas: {{lancamentos.operacao_financeira_classificacao}} - {{lancamentos.operacao_financeira_nome}} | — |
| GroupFooterSection1 | TracoSimpl1 | Italico | True | False |
| GroupFooterSection1 | TracoSimpl1 | Esquerda | 75 | 4700 |
| GroupFooterSection1 | TracoSimpl1 | Largura | 4600 | 400 |
| GroupFooterSection1 | TracoSimpl1 | Topo | 0 | 12 |
| GroupFooterSection1 | TracoSimpl1 | Alinhamento | 1 | 2 |
| GroupFooterSection1 | TracoSimpl1 | Negrito | True | False |
| GroupFooterSection1 | SomadeVlLiquido2 | Negrito | False | True |
| GroupFooterSection1 | SomadeVlLiquido2 | Topo | 0 | 12 |
| GroupFooterSection1 | LinhaSimpl1 | Objeto | (novo) | clone de Line2 |
| GroupFooterSection1 | LinhaSimpl1 | Linha | (n/a) | pontilhada, 75..11100, topo 237 |
| ReportFooterSection1 | Text18 | Texto | Total Geral : | Total Geral - |
| ReportFooterSection1 | Text18 | Fonte (pt) | 8 | 10 |
| ReportFooterSection1 | Text18 | Negrito | True | True |
| ReportFooterSection1 | SomadeVlLiquido4 | Fonte (pt) | 8 | 10 |
| ReportFooterSection1 | SomadeVlLiquido4 | Negrito | True | True |
| ReportFooterSection1 | Line6 | Objeto | linha acima do Total Geral | (removido: nao existe no PDF; secao so do simplificado) |
| TSection3 | TextoRodapeSimpl1 | Objeto | (novo) | clone de Text15 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Texto | Relatório Simplificado/Resumido | Undercar Tecnologia |
| PageHeaderSection3 | TextoRodapeSimpl1 | Esquerda | 75 | 4687 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Largura | 5433 | 1800 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Topo | 0 | 210 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Alinhamento | 1 | 2 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Cor (OLE) | 0 | 32768 |
| PageHeaderSection3 | TextoRodapeSimpl1 | Negrito | False | False |
| PageHeaderSection3 | TextoRodapeSimpl1 | Fonte (pt) | 8 | 8 |
| TSection3 | TextoRodapeSimpl1 | Condicao de supressao |  | {@Simplificado} = 0 (visivel so no simplificado) |
