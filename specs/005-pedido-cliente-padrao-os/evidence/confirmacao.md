# Confirmação e decisões do usuário (T018)

Data: 2026-12-28. Resposta literal do usuário ao Gate G1:

> "Aceito as propostas das dúvidas, pode gerar o NOVO. Somente com o que conseguir confirmar os campos, o que não conseguir monte em um arquivo explicando os campos que faltam e onde seriam usados."

## Decisões (propostas aceitas; onde havia opções, vale a recomendada)

| Dúvida | Decisão aplicada |
|---|---|
| D-01 | Manter o grupo da base `cliente_id`; usar `cliente_id` onde o modelo usa `pessoa_id` nas somas por grupo. |
| D-02 | `servico`/`tipo_item` sem equivalência confirmada: fórmulas dependentes PENDENTES (aguarda o pessoal responsável). |
| D-03 | Opção A: subrelatórios e gráficos PENDENTES; não importar nada do modelo. |
| D-04 | T-01 título trocado para "Relatório de Pedido Agrupado por Cliente"; T-04 "Total de Pedidos:"; T-05 "TOTAL DOS PEDIDOS"; T-03, T-06, T-09, T-10 e legendas de siglas que dependem de itens PENDENTES não entram (D-10). T-02/T-07/T-08 (Atendente): só existiriam nos resumos PENDENTES; a legenda não inclui siglas de colunas PENDENTES. |
| D-05 | NÃO replicar os 3 objetos "Verdadeiro"; condições de seção só com `{@Simplificado}`. |
| D-06 | Opção (a): seguir o modelo; remover as colunas ICMS/COFINS/PIS do novo relatório (o original permanece intacto). |
| D-07 | Padronizar em decimal "," e milhar ".". |
| D-08 | Reproduzir os dois formatos, `@Simplificado = 0` como padrão. |
| D-09 | Opção A: V.V.T., DESC., V.C.U., V.C.T., L.B.$, L.B.%, Lucratividade e derivados PENDENTES. |
| D-10 | Veículo PENDENTE. |
| D-11 | Sem designer; gráficos não reproduzidos. |
| D-12 | Adotar A4 paisagem do modelo. |
| D-13 | Manter "M8 Sistemas". |

## Pedido adicional
O que não puder ser aplicado com campos confirmados deve ser descrito em arquivo próprio (campos que faltam e onde seriam usados): `evidence/pendencias.md` (já existente; será atualizado ao final com o estado real do NOVO).
