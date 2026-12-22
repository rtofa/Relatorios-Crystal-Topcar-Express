# Verificação independente (4 agentes céticos, somente leitura) — 2026-12-22

Lote 1 (Cliente, Produto, Regiao, Status, Marca, Familia), lote 2 (UF, Municipio, Vendedor, EmissaoCliente, Revisao), lote 3 (TipoAtendimento, Empresa, TipoProduto, CondicaoPagamentos, DataEmissao, Fornecedor) e integridade.
Cada verificador abriu os arquivos com o SDK x86 (cópia temporária) e comparou com o base.

- **17/17 aprovados**: campo do grupo correto; ordenação do grupo (Sort 0) crescente; `TotalMargemPercentual` (8) e `TotalMargemPorcentagemGeral` (5) sem `{documento.id}` restante, texto idêntico ao base com a troca; `DistinctCount`, `TicketMedio*`, `FaltaM8_*`, `Text1`, `Text2` e título (`Text14`) idênticos ao base.
- **Datas**: `_EmissaoCliente` e `_DataEmissao` têm `Options.DateCondition = 0` (diária) e `Sum(..., "daily")`. Nos demais, grupo comum.
- **Reflexos esperados**: SummaryFields[0..6] seguem o novo campo do grupo; Sort[1] (ordenação dos registros) continua `{documento.id}`, igual ao base.
- **Integridade**: baseline de 18 .rpt sem alteração; exatamente 17 arquivos novos com os nomes esperados; backup idêntico ao base; sem arquivos estranhos; subrelatórios (5), tabelas e servidor idênticos ao base. Os 17 hashes são distintos (inclusive `_EmissaoCliente` e `_DataEmissao`, que têm o mesmo conteúdo lógico mas bytes diferentes por causa da gravação).
- Observação de processo: os verificadores criaram scripts `verif-*.ps1` em `tools\diagnostico\`; nenhum .rpt foi gravado.
