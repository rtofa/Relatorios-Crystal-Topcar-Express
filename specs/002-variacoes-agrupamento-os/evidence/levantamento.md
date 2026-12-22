# Levantamento (somente leitura) — OrdemServicoDocumento.rpt — 2026-12-22

**Base**: `RELATÓRIOS\OrdemServicoDocumento.rpt` (raiz, GERAL), SHA-256 `47190C85…11999A`, 174592 bytes. **G0 resolvido.**
**Gate de abertura (G2)**: APROVADO (x86, motor 13.0.33.4485, abre sem erro, hash inalterado). Ver `first-test.md`; inventário completo em `inspect-base.md`.
Nenhum arquivo foi criado ou alterado. Conexão: tabela `documento` (517 campos) e `Imagens`, fonte DataSet (como no extrato).

## 1. Estrutura relevante
- Grupo 1: `{documento.id}`, ordem crescente (0). Um só grupo.
- Seleção de registros: `{documento.aprovado} = 1`. **Seleção de grupos: `{documento.familia_id} > 0`** (depende de campo, não de documento.id; ver D6).
- Fórmula `TotalMargemPercentual`: 8 ocorrências de `{documento.id}` em Sum (nos ramos do if/else if).

## 2. Outras referências a documento.id (decisão sua, nada alterado)
| # | Item | Referência | Depende do agrupamento? |
|---|---|---|---|
| D1 | Fórmula `{@TotalMargemPorcentagemGeral}` | 5× `Sum(..., {documento.id})` | **Sim**, mesma lógica da TotalMargemPercentual. Hoje fica no rodapé do grupo (objeto `TotalMargemPorcentagemGeral2`). Se não for trocada, deixa de ter grupo válido na variação. |
| D2 | 7 campos de totalização (Summary) por grupo: Sum de quantidade, CustoTotalUnitario, VVB, DescontoItem, valor_desconto, MargemValorUnitario, VVT | `Sum(x, {documento.id})` | **Sim.** São ligados ao grupo 1. Ao trocar o campo do grupo, o comportamento no motor precisa ser testado (podem acompanhar o grupo ou quebrar). |
| D3 | 12 objetos nos rodapés de grupo (`SomadeVVT1`, `SomadeCustoTotalUnitario1/2`, `Somadequantidade1/2`, `SomadeMargemValorUnitario1/2`, `SomadeDescontoItem1/2`, `SomadeVVB1`, `Somadevalordesconto2/3`) | exibem os Summary de D2 | Sim, via D2. |
| D4 | `{@TicketMedioVendaOS}`, `{@TicketMedioLucroOS}` (rodapé do relatório) e Summary `DistinctCount({documento.id})` | dividem por nº de OS distintas | **Não dependem do grupo**: contam documentos no relatório inteiro. Continuam corretas. |
| D5 | Textos: cabeçalho do grupo (`Text1`: "Ordem de Serviço: {documento.id} - Cliente: … Placa … Marca/Modelo … Ano") e rodapé ("Subtotal Ordem de Serviço: {documento.id}") + objeto `id1` | campo `{documento.id}` impresso | **Sim**: com outro agrupamento imprimiriam o id de um documento qualquer do grupo. Pela clarificação 2, o texto fica igual; é só relatório (ver §4). |
| D6 | Seleção de grupos `{documento.familia_id} > 0` | não usa documento.id | Não, mas filtra grupos pelo valor do primeiro registro; reportado. |
| D7 | `{@FaltaM8_codigo_importacao}`, `{@FaltaM8_valor_desconto_item}` | usam documento.id só como "isnull" (resultado nulo/zero) | Não. |

**Risco importante**: a spec permite alterar só o grupo e a TotalMargemPercentual. Mas D1–D3 também estão amarrados ao grupo por documento.id. Se D1/D2 não forem tratados, as variações podem abrir com erro ou mostrar subtotais/Margem Geral inconsistentes. Preciso da sua decisão (§5, P1).

## 3. Mapa agrupamento → campo existente no base
(Nada derivado ou inventado; os campos abaixo existem em `documento`.)
| Agrupamento | Arquivo proposto | Campo proposto | Alternativas existentes |
|---|---|---|---|
| Cliente | `_Cliente` | `cliente_id` (Int) | `cliente_razao_social`, `cliente_fantasia` |
| Produto | `_Produto` | `produto_id` (Int) | `produto_nome` |
| Região | `_Regiao` | `regiao_id` (Int) | `regiao_nome` |
| Status | `_Status` | **a decidir** | `status` (Int), `status_lancamento_nome`, `situacao_ordem_servicos_nome`, `situacao_item_nome`, `status_aprovacao` |
| Marca | `_Marca` | **a decidir** | `marca_id`/`marca_nome` (produto), `equipamento_marca_nome`, `veiculo_montadora`, `veiculo_nome` |
| Família | `_Familia` | `familia_id` (Int) | `familia_nome` |
| UF | `_UF` | `cliente_estado_uf` (Str) | `estado_uf`, `cliente_uf_id` |
| Município | `_Municipio` | `cliente_municipio_nome` (Str) | `municipio_nome`, `cliente_municipio_id` |
| Vendedor | `_Vendedor` | `vendedor_id` (Int) | `vendedor_razao_social`, `vendedor_fantasia` |
| Revisão | `_Revisao` | `revisao_nome` (Str) | `revisao_meses`, `revisao_quilometragem` |
| Tipo Atendimento | `_TipoAtendimento` | `tipo_atendimento_id` (Int) | `tipo_atendimento_nome`, `tipo_atendimento_descricao` |
| Empresa | `_Empresa` | `empresa_id` (Int) | `empresa_razao_social` |
| Tipo Produto | `_TipoProduto` | **a decidir** | `tipo_item` (Int), `tipo_sped_nome`, `produtos_categoria_nome`, `categoria_nome` |
| Condição de Pagamentos | `_CondicaoPagamentos` | `condicao_pagamento_id` (Int) | `condicao_pagamento_nome`, `parcela_condicao_pagamento_nome` |
| Fornecedor | `_Fornecedor` | `fornecedor_id` (Int) | `fornecedor_razao_social`, `razao_social` |
| Documento | — | já é o base (sem arquivo) | |

**PENDENTES**: nenhum agrupamento está sem campo. Há 3 com mais de um candidato razoável (Status, Marca, Tipo Produto): preciso da sua escolha, não adivinhei.
Regra geral: agrupar pelo **id** mantém a ordem crescente numérica; pelo **nome** ordena alfabeticamente. Diga se prefere id ou nome (P2).

## 4. Agrupamentos compostos e de data — opções
- **Emissao/Cliente**: (A) grupo único pela data de emissão `data_emissao` com cliente só como texto; (B) dois níveis: 1º `data_emissao`, 2º `cliente_id` — **muda a estrutura (2 grupos)**, fora das "duas alterações permitidas"; (C) só `cliente_id` (igual a Cliente). Com o escopo atual (um grupo), recomendo **A**; B exigiria autorização para criar 2º grupo.
- **Documentos/Itens**: (A) `documento.id` (igual ao base; sem arquivo novo, como "Documento"); (B) grupo por `item_id`; (C) 2 níveis `id` + `item_id` (fora do escopo). Recomendo **A** se o objetivo for listar itens por documento.
- **Data Emissão**: `data_emissao` é data e hora. (A) grupo por data+hora exatas (um grupo por registro, quase sem agrupar), (B) grupo "para cada dia" (condição de data do Crystal), **recomendo B**. B usa o mesmo campo, só com a condição "diário", dentro da regra de "trocar o campo do grupo". Nas Sum, a data+hora não funciona como campo de grupo; é preciso confirmar se o motor aceita Sum com campo de data agrupado por dia.

## 5. Cabeçalho do grupo (só reportado, texto mantido)
Texto: "Ordem de Serviço: {id} - Cliente … Telefone … Placa … Marca/Modelo … Ano". Faz sentido **só** em Documento e Documentos/Itens(A). Em Cliente, o cabeçalho mostra o cliente de um registro qualquer, mas o id/placa/marca/ano são do primeiro documento do grupo, o que é enganoso. Nos demais (Produto, Região, Status, Marca, Família, UF, Município, Vendedor, Emissao/Cliente, Revisão, Tipo Atendimento, Empresa, Tipo Produto, Condição, Data Emissão, Fornecedor) o "Ordem de Serviço: n°" não representa o agrupamento. O rodapé "Subtotal Ordem de Serviço" idem.

## 6. Decisões necessárias
- **P1** D1/D2/D3: (A) trocar também `TotalMargemPorcentagemGeral` e deixar os Summary acompanharem o grupo (amplia o escopo para a fórmula D1); (B) manter só as 2 alterações e testar no motor o que acontece com D1–D3; se quebrar, parar.
- **P2** Agrupar por id ou por nome (onde existem os dois).
- **P3** Campo de Status, Marca e Tipo Produto.
- **P4** Opções de Emissao/Cliente, Documentos/Itens e Data Emissão (§4).
- **P5** Nomes dos 18 arquivos conforme a tabela (sem acentos).
