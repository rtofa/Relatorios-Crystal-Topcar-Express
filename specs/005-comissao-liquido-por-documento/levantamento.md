# Levantamento (somente leitura) - ComissaoOrdemServicoLiquido.rpt

Data: 2026-12-23. Motor 13.0.33.4485, processo x86. Abertura por cópia temporária, sem salvar.
SHA-256: 7AB62D3D83E90D5BA2BB5236B8997234E740B40F90BA36A1A6143C36F369966D (inalterado).

## Estrutura

- Fonte: tabela `comissoes` (um registro por item e vendedor) e `Imagens`. Sem parâmetros, sem seleção.
- Grupo único: `funcionario_id`. Sem ordenação de registros: os itens saem na ordem em que o sistema entrega os dados.
- Seções e supressão:

| Seção | Conteúdo | Suprimida quando |
|---|---|---|
| Cabeçalhos de página | logo, empresa, título, datas, filtros | filtros: `{@Filtro} = ""` |
| PageHeaderSection1 | títulos das colunas detalhadas | `{@Simplificado} = 1` |
| PageHeaderSection3 | "Relatório Simplificado/Resumido" e títulos | `{@Simplificado} = 0` |
| GroupHeaderSection1 | "Vendedor: id - razão social" | `{@Simplificado} = 1` |
| Detail | um item por linha (zebrado) | `{@Simplificado} = 1` |
| GroupFooterSection2 | total do vendedor (detalhado) | `{@Simplificado} = 1` |
| GroupFooterSection3 | linha por vendedor (simplificado) | `{@Simplificado} = 0` |
| ReportFooter | subrelatório ResumoGeral | `{@Simplificado} = 1` |

- Fórmulas: `@ValorCusto` = custo_informado se > 0, senão preco_compra; `@ValorDesconto` = desconto do item + desconto do rateio; `@ValorTotal` (Liquido) = valor_total - @ValorCusto; `@ValorComissao` = @ValorTotal x percentual / 100, acumulando em variável compartilhada; `@TotalComissao`, `@ZeraTotalVendedor`; `@Titulo`, `@Empresa`, `@DataInicio`, `@DataFim`, `@Filtro`, `@Simplificado` (definidas pelo sistema), `@NomeAplicativo`.
- Totais por vendedor: somas de valor_total_com_rateio, @ValorCusto, @ValorDesconto, @ValorTotal; comissão por `@TotalComissao`.
- Subrelatório ResumoGeral: mesma tabela, uma linha por vendedor (Valor Venda, Custo, Desconto, Liquido, Comissão) e total geral.
- Página: Retrato, largura útil 11570 twips; colunas vão de 60 a 11010.

## Mapeamento

| Elemento desejado | Campo equivalente |
|---|---|
| Documento | `comissoes.documento` |
| Emissão | `comissoes.data_emissao` |
| Cliente | `comissoes.pessoa_razao_social` |
| Total Produtos | soma de `valor_total_com_rateio` com `eh_servico = 0` |
| Total Serviços | soma de `valor_total_com_rateio` com `eh_servico = 1` |
| Custo | soma de `@ValorCusto` |
| Desconto | soma de `@ValorDesconto` |
| Liquido | soma de `@ValorTotal` |
| % Comissão | `comissoes.percentual_comissao` (se único no documento) |
| Vl. Comissão | soma por documento de `@ValorTotal x percentual / 100` |
| Total do vendedor | resumos atuais, mais a soma de Total Serviços |

Nenhum item PENDENTE. Total Produtos, Total Serviços e as somas por documento exigem fórmulas/grupo novos sobre campos existentes (a confirmar).

## Pontos verificados

- Produto x serviço: `comissoes.eh_servico`, hoje não usado no layout. Em OrdemServicoDocumento, `RT_TotalGeral*` usam `documento.servico` (0 = produto, 1 = serviço). Que `eh_servico` siga a mesma convenção é inferência; sem dados, não confirmado.
- Cliente: OS, Orçamento e Pedido usam razão social (`cliente_razao_social` ou `pessoa_razao_social`); exceções com fantasia: OrcamentoCliente e PagamentosContaContabil.
- Vendedor: está no registro de comissão do item (`funcionario_id` junto de `documento_fiscal_item_id`), então um documento pode aparecer em vários vendedores.
- Linhas de 1,00 e "VALOR TOTAL DE SERVIÇOS": são dados (`nome_produto`), sem tratamento no relatório. Possível dupla contagem não verificável; a soma atual será mantida.
- % variável: não verificável sem dados.
- Largura: reduzir Cliente de 3075 para 1950 twips abre 1125 para Total Serviços, sem mexer nas demais colunas. Nomes longos serão cortados.
- Ordem: hoje não é garantida por documento. Agrupar por documento ordena pelo campo do grupo.

## Observado fora do escopo (não alterar)

- Liquido parte de `valor_total`, não de `valor_total_com_rateio` (o Valor Venda), e não subtrai o Desconto.
- `@ValorCusto` não multiplica por `quantidade`; conferir se os campos de custo já vêm totalizados.
- `ComissaoOrdemServicoDocumentoLiquido.rpt` tem as mesmas fórmulas; as diferenças encontradas são de posição dos objetos.

## Complemento da implementação (2026-12-23)

Atualização: o grupo passou a ser `comissoes.documento`. A observação abaixo sobre `documento_fiscal_id` nulo ou zero deixa de valer. `eh_servico` não aceita nulo no banco (conferido pelo usuário).

- Seleção de registros: vazia. O relatório não garante `documento_fiscal_id` preenchido; a garantia depende do sistema que entrega os dados.
- "Converter nulo em valor padrão" está ligado no relatório. `documento_fiscal_id` nulo vira 0, e todos os itens com 0 ou nulo de um vendedor se juntam numa só linha (testado com testdata-B: documentos 260, 261 e 262 viraram uma linha, com o número 261).
- Pelo mesmo motivo, `eh_servico` nulo vira 0 e é somado como produto. Testado também com tratamento de nulo por fórmula, sem efeito.

Largura, correção do registrado acima: além de Cliente, o rótulo "Total: vendedor" (Text24) passou de 4053 para 2928 twips. Nomes de vendedor de tamanho comum (cerca de 20 caracteres ou mais, conforme as letras) saem cortados na linha de total.
