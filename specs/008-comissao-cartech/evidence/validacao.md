# Validação: comissão O.S. CARTECH (2026-12-30)

Dados fictícios (`mkcartech.py`), motor 13.0.33.4485 em x86. Segue o [quickstart](../quickstart.md).

## Arquivos (SHA-256)

| Arquivo | Hash |
|---|---|
| `CARTECH\ComissaoOrdemServicoBruto.rpt` | `a1810df95b78efba5a728d4705239d0b07687c9af97a20f41febf77d6d00b9fe` |
| `CARTECH\ComissaoOrdemServicoDocumentoBruto.rpt` | `76a8f3262f5e84b2450de774480fe165c368a0fbd533b827126f476ef1ee20ea` |
| Origem e backup `ComissaoOrdemServicoBruto_20261230-0922.rpt` | `d23899dd9c8cece810df33bfc072a2eb58908daebca4b58fd98461757b968ec3` |
| Origem e backup `ComissaoOrdemServicoDocumentoBruto_20261230-0922.rpt` | `0124543e7a1e3b748b16dfbe3669c503c9aef677dec4bd44a32f343a5c6ddb39` |

## Resultados

| Conferência | Resultado |
|---|---|
| Linhas e totais das duas versões contra o esperado (67 documentos, 2 vendedores) | `erros: []` |
| Linhas e totais das duas versões entre si | idênticos |
| Por vendedor: Simplificado e Resumo Geral contra a origem | idênticos |
| Por documento: Valor Venda e comissão no Simplificado, Resumo Geral e rodapé | iguais ao detalhado (11.291,23; 6.277,44; 17.568,67 / 685,30) |
| Valor gravado de comissão (999,99) nos PDFs CARTECH | não aparece |
| Visual de `B_0`, `B_1`, `D_0`, `D_1` | alinhado, sem sobreposição |
| Estrutura contra a origem (`inspect.ps1`) | tabelas, seleção, parâmetros, página e cabeçalho iguais; só as diferenças de research.md |
| Conexão contra a origem (valores não exibidos) | igual nas duas |
| Origens depois da entrega | mesmo hash |

## Observações

- Já existe na origem, não alterado: no relatório por vendedor o ano das datas do cabeçalho sai cortado ("01/12/202").
- Não verificado: dados reais da CARTECH, filtro preenchido e o runtime do cliente (risco aceito pelo responsável).

## Correção de 2026-12-30: desconto em dobro

Com dados reais, `valor_total_bruto` pode vir já descontado (O.S. 378). Os dois relatórios passaram a calcular o valor antes do desconto como `valor_total_com_rateio` + `@ValorDesconto`, o que substitui o uso de `valor_total_bruto` descrito nos demais documentos desta feature. Revalidado com dados fictícios: 68 documentos, 2 vendedores, `erros: []`; O.S. 378 = 2.575,00 + 1.500,00 - 425,00 = 3.650,00; conexão igual à da origem.
