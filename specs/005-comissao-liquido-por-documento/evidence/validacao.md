# Validação - ComissaoOrdemServicoLiquido_NOVO.rpt (2026-12-23)

Motor 13.0.33.4485, x86. Dados fictícios: testdata-A.json (principal) e testdata-B-sem-id.json (documentos 260, 261 e 262 com documento_fiscal_id 0/nulo). PDFs em `pdf/`.

Grupo por `comissoes.documento`. Resultados desta versão.

| Verificação | Resultado |
|---|---|
| Abre e exporta, detalhado e simplificado | OK |
| Uma linha por vendedor e documento | OK (A) |
| 5.007 / 250: 385,22; 214,84; 85,39; 514,67 | OK |
| 5.778 / 250: 0,00; 84,94 | OK |
| 260, 261 e 262 (B), antes numa linha só, em três linhas: 10,00 / 20,00 / 40,00, soma 70,00 | OK |
| 250 e 251, mesmo cliente, linhas separadas | OK |
| % variável (251): 8,00 / 110,00 = 7,27; Liquido zero (252): 0,00 | OK |
| eh_servico = 2 fora das duas colunas (253) | OK |
| eh_servico nulo fora das duas colunas (253) | somado como produto; limitação aceita (campo não aceita nulo no banco) |
| Custo, Desconto, Liquido, Comissão por vendedor iguais ao original | OK |
| Simplificado antes x depois (A e B) | OK, só muda o horário de impressão |
| Resumo Geral antes x depois (A e B), texto | OK |

No documento 253, Total Produtos + Total Serviços = 39,00 e o Valor Venda era 46,00: a diferença é o item tipo 2 (7,00).

Documento 250 nos dados de teste (valores de eh_servico atribuídos no teste, não lidos do sistema):

| Vendedor | Item | eh_servico | Valor |
|---|---|---|---|
| 5.007 | PRODUTO P1 | 0 | 200,00 |
| 5.007 | PRODUTO P2 | 0 | 185,22 |
| 5.007 | SERVICO 1 a 4 | 1 | 1,00 cada |
| 5.007 | VALOR TOTAL DE SERVICOS | 1 | 210,84 |
| 5.778 | SERVICO 7 | 1 | 84,94 |

## Revisão independente (2026-12-23)

Quatro revisores (cálculo, layout sob carga, requisitos, registros), cada um com um verificador; só cópias. Nenhum achado grave; os menores, confirmados:

| Achado | Também no original | Situação |
|---|---|---|
| Nome do vendedor cortado na linha "Total:" | não | aberto, aguarda decisão; correção testada em cópia (Text24 em 60, largura 3885) |
| Soma manual das linhas impressas pode diferir do total em centavos (arredondamento) | sim | informativo |
| Com valores de 3 ou mais casas, Total Produtos + Total Serviços pode diferir 0,01 do Valor Venda | não se aplica (colunas novas) | informativo; não se sabe se o banco tem esses valores |
| Custo perde dígitos à esquerda a partir de 10 milhões no total | sim | sem ação |
| Changelog, levantamento, tasks e research incompletos ou desatualizados | - | corrigidos |

Verificado sem defeito em 9 massas novas: linhas e totais conferidos contra cálculo independente, devoluções, percentuais nulos ou mistos, várias páginas com títulos repetidos e zebrado, Simplificado e Resumo Geral iguais ao original.
