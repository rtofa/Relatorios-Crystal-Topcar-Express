# Validação - ComissaoOrdemServicoBruto.rpt (2026-12-23)

Motor 13.0.33.4485, x86. Dados fictícios: `testdata-C.json`. PDFs em `pdf/`. SHA-256 entregue: `8DCBD5AE58D59B985E67A503FFD9E907FA27DEB4525381F87B18A84CECEFF418`.

| Verificação | Resultado |
|---|---|
| Abre e exporta, detalhado e simplificado | OK |
| 250 / 204 / 254: 599,59 / 615,54 / 99,00 | OK |
| 5.007: 6.150,88; 4.911,94; 151,95; 10.910,87 | OK |
| 47 linhas: Total Geral = Produtos + Serviços - Desconto; totais = soma das linhas | OK |
| Negativos com sinal (900 = -15,00; 901 = -1.234,56) | OK em linha; total de vendedor negativo conferido nas verificações independentes, com outras massas |
| Colunas mantidas iguais à origem | OK |
| Sem Custo e Liquido no detalhado fora do Resumo Geral | OK |
| Resumo Geral e Simplificado iguais à origem (só data e hora) | OK |
| Estrutura: só os objetos, fórmulas e posições previstos (mudam contadores de uso e ordem dos resumos) | OK |
| Conexão (servidor, banco, tipo) do principal e do sub-relatório | igual |
| Demais .rpt da pasta e origem com o mesmo hash | OK |
| Alinhamento e zebrado (visual, 2 páginas) | OK |

## Revisão independente

Sem defeito introduzido pela mudança: massa própria com 179 linhas e 5 páginas (cálculo independente, devoluções, total negativo, valores até centenas de milhões inteiros). Dois pontos baixos, sem alteração:

- Se o banco tiver valores com mais de 2 casas, a soma das linhas impressas pode diferir do total por centavos.
- O ano de Data Inicial e Data Final sai cortado ("01/12/202") nos testes, igual na origem; depende do formato de data que o sistema passa.

## Limites

- Só dados fictícios; dados reais pendentes (T017).
- Desconto confirmado pelo responsável apenas para produtos (O.S. 204); conferir a O.S. 254 para serviços.
- Nomes muito longos continuam cortados no "Total:" e no Cliente.
- Vl. Comissão segue sobre valor menos custo, que não aparece nas colunas.
- No Resumo Geral, Valor Venda não subtrai o desconto (11.062,82 contra Total Geral 10.910,87 no 5.007).
- `eh_servico` nulo conta como produto (limitação herdada).
- Runtime dos clientes não conferido (risco aceito).

## Ajuste de 2026-12-23: espaço entre vendedores

Altura de GroupFooterSection2: 286 para 626. Estrutura só muda nessa altura; texto igual antes e depois; visual conferido com dados fictícios, 4 vendedores. SHA-256 atual: `74D23DCDA16DDE3F736B60660270BEF68B5F5AD28B41F623625CE9C44B2AA3BD`.

## Conferência com dados reais (parcial, por captura de tela do responsável)

Feita sobre a versão anterior ao ajuste de espaço.

- 6 linhas e 4 totais de vendedor visíveis: Total Geral = Produtos + Serviços - Desconto.
- Título exibido: "... agrupado por vendedor - valor bruto". Nenhum nome cortado nas linhas visíveis.
- Datas do cabeçalho aparecem com o ano cortado ("23/12/202").
- % e valor de comissão aparecem 0,00 em todas as linhas.
- Ainda sem conferência: desconto sobre serviço contra o total da O.S. (T017 segue aberta).

## Correção de 2026-12-23: desconto não é mais subtraído (vale sobre os valores acima)

Total Geral = Total Produtos + Total Serviços. SHA-256 atual: `D23899DD9C8CECE810DF33BFC072A2EB58908DAEBCA4B58FD98461757B968EC3`. `pdf/bruto_C_s*.pdf` regerados.

| Verificação | Resultado |
|---|---|
| 250 / 204 / 254: 600,06 / 700,00 / 100,00 | OK |
| 5.007: 11.062,82; 47 linhas = Produtos + Serviços | OK |
| Colunas mantidas, Simplificado e Resumo Geral iguais à origem | OK |
| Total Geral do vendedor igual ao Valor Venda do Resumo Geral (4 vendedores de teste) | OK |
| Só as duas fórmulas mudaram | OK |

A dúvida sobre desconto em serviço (O.S. 254 / 267) fica encerrada pela correção do responsável. T017 passa a ser conferir a versão corrigida no sistema.
