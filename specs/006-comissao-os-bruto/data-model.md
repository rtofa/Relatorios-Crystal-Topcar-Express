# Data Model - Comissão O.S. "lucro bruto"

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

Só campos e fórmulas já existentes, mais duas fórmulas derivadas. Fonte: tabela `comissoes` (um registro por item e vendedor).

## Linha de documento (grupo `funcionario_id` > `documento`)

| Atributo | Origem | Regra |
|---|---|---|
| documento, data_emissao, pessoa_razao_social | campos | como na origem |
| total_produtos | `@DocTotalProdutos` | soma de `valor_total_com_rateio` com `eh_servico = 0` |
| total_servicos | `@DocTotalServicos` | idem com `eh_servico = 1` |
| desconto | `@DocDesconto` | soma de `valor_desconto_item + valor_desconto_rateio` de todos os itens |
| total_geral (novo) | `@DocTotalGeral` | total_produtos + total_servicos |
| percentual, comissao | `@DocPercentual`, `@DocComissao` | como na origem |

## Total do vendedor

Total Produtos, Total Serviços, Desconto e Vl. Comissão como na origem. Total Geral (`@VendedorTotalGeral`) = soma das linhas. Sem total de %.

## Validações

- Total Geral negativo é exibido com sinal; duas casas, separador de milhar.
- Item com `eh_servico` fora de 0 e 1 (não nulo) não entra em produtos nem serviços; seu desconto continua na coluna Desconto. Nulo conta como produto (limitação herdada).
- Valores com 3 ou mais casas podem gerar diferença de 0,01 entre a conta feita com as colunas impressas e o Total Geral.
