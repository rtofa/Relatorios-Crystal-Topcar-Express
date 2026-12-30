# Levantamento - ComissaoOrdemServicoBruto.rpt (primeira entrega, somente leitura)

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

Data: 2026-12-23. Origem: `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt`, SHA-256 `30169AD804CF3B1FB0DFEA57F067B9F66E9350A4295BA641A57760EF567D9843`. Nenhum relatório foi criado ou alterado. Não há arquivo `ComissaoOrdemServicoBruto.rpt`.

## Objetos a remover (só formato detalhado)

| Coluna | Cabeçalho (PageHeaderSection1) | Linha de documento (documentoFooterSection1) | Total do vendedor (GroupFooterSection2) |
|---|---|---|---|
| Custo | Text10 | DocCustoCampo (`@DocCusto`) | SomadeValorCusto1 |
| Liquido | Text13 | DocLiquidoCampo (`@DocLiquido`) | SomadeValorTotal1 |

`ValorCusto1` e `ValorTotal1`, na seção de itens (sempre suprimida), não aparecem na saída e ficam.

## Dependências (os cálculos são mantidos)

- `@ValorCusto` alimenta `@ValorTotal` (o Liquido), `@DocCusto` e o total de Custo do Simplificado.
- `@ValorTotal` alimenta `@ValorComissao`, `@ItemComissao`, `@DocLiquido`, `@DocPercentual` e o total de Liquido do Simplificado.
- Vl. Comissão do total do vendedor é acumulado por `ValorComissao1`, objeto da seção suprimida. Não pode ser apagado (sem ele o total some, testado em memória).
- Sem os seis objetos, comissões, totais, Simplificado e Resumo Geral saíram iguais (teste em memória com dados fictícios, sem gravar).
- Ordenação não usa Custo nem Liquido.

## Total Geral proposto

- Linha: `Sum({@ItemProduto}, documento) + Sum({@ItemServico}, documento) - Sum({@ValorDesconto}, documento)`.
- Total do vendedor: as mesmas somas por `funcionario_id`.
- Posição e formato de Liquido (L=7860, W=1020; duas casas, milhar, sinal negativo).
- Exige duas fórmulas novas sobre campos existentes; nenhum campo novo de banco.
- Com valores de 3 ou mais casas no banco, a conta com as colunas impressas pode diferir 0,01.

## Desconto: antes ou depois?

**Não é possível determinar pelos arquivos.** Resposta do responsável (2026-12-23): na O.S. 204 o total a pagar é 615,54, então o desconto não está embutido em Total Produtos e a fórmula pedida vale. A O.S. 204 não tem serviços: para Total Serviços não houve conferência separada (conferir a O.S. 254 em T017).

- Total Produtos e Total Serviços somam `valor_total_com_rateio`; Desconto soma `valor_desconto_item + valor_desconto_rateio`. Nenhuma fórmula relaciona os dois.
- Documento 250 (números informados pelo responsável): 385,22 + 214,84 - 85,39 = 514,67 = Liquido. Logo `valor_total` e `valor_total_com_rateio` somam o mesmo nesse documento, com desconto de 0,47. Isso **não** distingue valor bruto de valor com desconto.
- Indícios fracos de que o desconto já esteja embutido: o nome `com_rateio` e o fato de o relatório atual tratar o Desconto como informativo no Liquido.
- `com_rateio` pode também incluir acréscimo, frete ou seguro rateados (inferência pelo nome).
- Se já estiver embutido, a fórmula pedida subtrai duas vezes, e o total do 5.007 seria 11.062,82 em vez de 10.910,87.
- Dados de teste não resolvem: conferem a conta, não o significado do campo.

**Como decidir:** abrir no sistema a O.S. 204 (desconto 84,46). Total a pagar 615,54: os valores são antes do desconto e a fórmula pedida está certa. Total a pagar 700,00: o desconto já está embutido.

## Vl. Comissão

Base atual: `valor_total - custo` (o Liquido), por item, vezes o percentual. Nesta versão a base deixa de aparecer, e Vl. Comissão não bate com % x Total Geral. Exemplo com 5%: documento 250 tem comissão 25,73 (5% de 514,67), e 5% de 599,59 seria 29,98. Com percentuais diferentes no mesmo documento, o % mostrado é ponderado pelo Liquido.

| Opção | Base | Efeito |
|---|---|---|
| A | manter (Liquido) | como o pedido manda; nada muda |
| B | Total Geral | muda Vl. Comissão, % misto e Simplificado; o Resumo Geral tem cálculo próprio e precisaria ser alterado junto |

B contraria os itens "mesmos valores da origem" e "Simplificado e Resumo Geral idênticos".

## Custo e Liquido que continuam aparecendo

O Resumo Geral (impresso no fim do detalhado) e o Simplificado têm colunas Custo e Liquido próprias. Pelo pedido, ficam como estão.

## Título

Vem da fórmula `@Titulo`, preenchida pelo sistema (no arquivo: "Relatório Demonstração"). Não há texto fixo "valor líquido". Nada a alterar no arquivo.

## Espaço liberado (proposta confirmada e aplicada em 2026-12-23)

Custo libera 750 twips.

| Objeto | Hoje (início / largura) | Proposto |
|---|---|---|
| Cliente | 1995 / 1950 | 1995 / 2700 |
| Total Produtos | 3945 / 1125 | 4695 / 1125 |
| Total Serviços | 5070 / 1125 | 5820 / 1125 |
| Desconto | 6945 / 915 | igual |
| Total Geral | - | 7860 / 1020 |
| Rótulo "Total:" do vendedor | 1017 / 2928 | 60 / 4635 |

A origem corta nomes de vendedor na linha "Total:" (defeito aberto da 005). A cópia herda o corte. No protótipo, a largura proposta resolve os nomes de tamanho comum testados, mas nomes longos continuam cortados, tanto no "Total:" ("JOSE CARLOS DE ALBUQUERQUE FIGUEIREDO NETO JUNIOR") quanto no Cliente.
