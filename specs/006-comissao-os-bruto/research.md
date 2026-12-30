# Research - Comissão O.S. "lucro bruto" (2026-12-23)

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

Testado significa: protótipo sobre cópia da origem, fora do repositório, motor x86, dados fictícios.

## R1 - Como criar o arquivo

- **Decision**: copiar a origem com recusa de sobrescrita e editar a cópia pelo SDK (`bruto.ps1`).
- **Rationale**: preserva conexão, sub-relatório e todo o resto; testado, reaplicar em cópia nova reproduz o mesmo resultado, e uma segunda execução falha sem alterar o arquivo.
- **Alternatives**: regerar a partir do original com os scripts da 005 (duplica trabalho já validado); editar no designer (manual, sem repetição).

## R2 - Total Geral

- **Decision**: `@DocTotalGeral = {@DocTotalProdutos} + {@DocTotalServicos} - {@DocDesconto}` e `@VendedorTotalGeral = {@VendedorTotalProdutos} + {@VendedorTotalServicos} - Sum({@ValorDesconto}, {comissoes.funcionario_id})`.
- **Rationale**: é a fórmula pedida, sobre as somas já validadas. Testado: 599,59, 615,54, 99,00, 10.910,87; total de cada vendedor igual à soma das linhas; negativo com sinal.
- **Alternatives**: sem subtrair o desconto, se B1 mostrar que ele já está embutido. Mudaria as duas fórmulas e os exemplos de aceite.
- **Confirmado** em 2026-12-23: O.S. 204 = 615,54, desconto não embutido em Total Produtos. Total Serviços não teve conferência separada.

## R3 - Retirada das colunas

- **Decision**: remover só os seis objetos; nenhuma fórmula é apagada. `@DocCusto` e `@DocLiquido` ficam sem uso.
- **Rationale**: `@ValorCusto` e `@ValorTotal` alimentam comissão e Simplificado. Testado: colunas mantidas, totais, Simplificado e Resumo Geral iguais à origem.
- **Alternatives**: apagar as fórmulas sem uso (limpeza não pedida).

## R4 - Vl. Comissão

- **Decision**: não alterar.
- **Rationale**: pedido explícito. A base segue `valor_total - custo`.
- **Alternatives**: base = Total Geral; mudaria Vl. Comissão, % misto e Simplificado, e o Resumo Geral (cálculo próprio) teria de mudar junto.
- **Nota**: a comissão usa `valor_total` e o Total Geral usa `valor_total_com_rateio`; se houver acréscimo ou frete rateado, ele entra no Total Geral (inferência, não testado).

## R5 - Layout

- **Decision**: base = só o pedido; Total Geral na posição de Liquido, fica um vão onde era Custo. A variante com Cliente alargado foi confirmada em 2026-12-23 e aplicada.
- **Rationale**: o pedido manda propor sem aplicar.
- **Testado na variante**: sem sobreposição; os nomes da massa principal saem inteiros. **Nomes maiores ainda são cortados** (vistos: "JOSE CARLOS DE ALBUQUERQUE FIGUEIREDO NETO JUNIOR" no total; no Cliente, um nome de cerca de 45 caracteres cortado em "AUTO PECAS E SERVICOS SAO SEBASTIAO DO PAR"). A extração de texto do PDF não mostra o corte; só a visualização.

## R6 - Limitação herdada

`eh_servico` nulo é somado como produto (aceito na 005: a coluna não aceita nulo no banco). Vale igual aqui.
