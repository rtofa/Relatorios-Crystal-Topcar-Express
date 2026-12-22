# Contrato da variação

**Muda (somente)**: (1) campo do Grupo #1, direção Ascendente; (2) `{documento.id}` dentro de `Sum(...)` em `TotalMargemPercentual` e `TotalMargemPorcentagemGeral`, trocado pelo mesmo campo (em `_DataEmissao`/`_EmissaoCliente`: `{documento.data_emissao}, "daily"` e grupo por dia). Reflexos automáticos (7 totais cumulativos, 12 objetos de rodapé, ordenação do grupo) são listados, não editados.
**Não muda**: `DistinctCount`, `TicketMedioVendaOS`, `TicketMedioLucroOS`, `FaltaM8_*`, ordenação dos registros por `documento.id`, subrelatórios, título fixo, cabeçalho e subtotal; conexões, credenciais, tabelas, campos, demais fórmulas, seções, objetos, textos (inclusive cabeçalho do grupo), layout, parâmetros.
**Verificações por arquivo**: abre sem erro; grupo = campo aprovado e Ascendente; 0 `{documento.id}` no grupo e na fórmula; diferença total com o base = 2 pontos; hash das conexões igual; entrada de changelog.
**Nome**: `OrdemServicoDocumento_<Agrupamento>.rpt`, na raiz; se existir, parar.
