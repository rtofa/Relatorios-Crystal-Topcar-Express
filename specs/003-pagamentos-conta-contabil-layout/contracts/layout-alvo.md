# Contrato: layout alvo de PagamentosContaContabil_NOVO.rpt

Fonte: `REFERENCIAS\DRE 012026 Agro AR Jardim v2.pdf` (A4 paisagem, 2 páginas).

## O que o novo relatório DEVE ter (se houver campo equivalente)
| Elemento | Detalhe do PDF |
|---|---|
| Nome da empresa | negrito; página 1 ao lado da logo; página 2 na margem esquerda; vem de campo, não fixo |
| Logo | só página 1; parametrizável; variável existente não é movida |
| Título | "Relatório de Pagamento Agrupado por Conta/Caixa", regular, mesma posição nas 2 páginas |
| Página | "Página: X de Y" |
| Datas | "Data Inicial" e "Data Final" (dd/mm/aaaa) |
| Faixa | cinza clara, linhas no alto e na base; "Relatório Simplificado/Resumido" |
| Cabeçalho de colunas | "emp" (regular, maior, canto inferior esquerdo), "Código - Grupo Conta Contabil" (negrito), "Valor Pago" (negrito, à direita); coluna "Contas" sem título; repete em cada página |
| Linha de dados | "Plano de Contas: <cód> - <nome>" (negrito itálico, cortado na coluna) · traço longo em coluna própria · "Contas: <cód> - <nome>" (negrito itálico) · valor pago (negrito, à direita, `#.##0,00`) · filete pontilhado |
| Rodapé | linha acima; data/hora `dd/mm/aaaa - hh:mm:ss` à esquerda; texto central |
| Total Geral | última página, "Total Geral -" + valor, negrito, corpo maior, = soma das linhas |

## Diferenças intencionais
- Rodapé: "TopCar" → "Undercar Tecnologia", verde RGB 0,128,0, mesma fonte, tamanho e posição.
- Nome da empresa e logo: parametrizados, nunca AgroAr fixo.

## O que NÃO muda
Conexão, tabelas, fórmulas existentes, agrupamento (`lancamentos.conta_contabil_id`, crescente), formato detalhado (se houver), seleção de registros, qualquer outro relatório.

## Reportar, sem decidir
"emp" sem valores no PDF vs campo de empresa; ordem por `conta_contabil_id` vs código do Plano; níveis de agrupamento / mais de uma conta por Plano; formato detalhado; logo em todas as páginas.
