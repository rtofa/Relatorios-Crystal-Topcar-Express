# Pacote de entrega — OrdemServicoDocumento: variações de agrupamento (GERAIS)

Relatórios **GERAIS** (raiz de RELATÓRIOS), arquivos novos; base `OrdemServicoDocumento.rpt` intacto; nada enviado a clientes (o usuário publica manualmente).

| Arquivo | Fórmulas alteradas (nº de ocorrências) | Campo do grupo / usado nos Sum | A verificar |
|---|---|---|---|
| `OrdemServicoDocumento_Cliente.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.cliente_id` |  |
| `OrdemServicoDocumento_Produto.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.produto_id` |  |
| `OrdemServicoDocumento_Regiao.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.regiao_id` |  |
| `OrdemServicoDocumento_Status.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.status` | escolha por associação |
| `OrdemServicoDocumento_Marca.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.marca_id` | escolha por associação |
| `OrdemServicoDocumento_Familia.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.familia_id` |  |
| `OrdemServicoDocumento_UF.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.cliente_uf_id` |  |
| `OrdemServicoDocumento_Municipio.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.cliente_municipio_id` |  |
| `OrdemServicoDocumento_Vendedor.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.vendedor_id` |  |
| `OrdemServicoDocumento_EmissaoCliente.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.data_emissao` por dia, com `"daily"` no Sum |  |
| `OrdemServicoDocumento_Revisao.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.revisao_nome` |  |
| `OrdemServicoDocumento_TipoAtendimento.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.tipo_atendimento_id` |  |
| `OrdemServicoDocumento_Empresa.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.empresa_id` |  |
| `OrdemServicoDocumento_TipoProduto.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.tipo_item` | escolha por associação |
| `OrdemServicoDocumento_CondicaoPagamentos.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.condicao_pagamento_id` |  |
| `OrdemServicoDocumento_DataEmissao.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.data_emissao` por dia, com `"daily"` no Sum |  |
| `OrdemServicoDocumento_Fornecedor.rpt` | `TotalMargemPercentual` (8), `TotalMargemPorcentagemGeral` (5) | `documento.fornecedor_id` |  |

**PENDENTES**: nenhum. Sem arquivo: Documento (é o próprio base) e Documentos/Itens (tratado como Documento, decisão do usuário).

**Reflexos automáticos (não editados)**: 7 totais cumulativos e 12 objetos de rodapé acompanham o novo grupo em todos os arquivos. **Fórmulas com `documento.id` não alteradas**: TicketMedioVendaOS, TicketMedioLucroOS, FaltaM8_*, DistinctCount, Text1/Text2/id1 e fórmulas dos subrelatórios.

**Validação**: `validacao-variacoes.md`; changelog em `RELATÓRIOS\BACKUPS\CHANGELOG.md`; backup `BACKUPS\OrdemServicoDocumento_20261222-0933.rpt`.

**Riscos**: runtime dos clientes não verificado (aceito); cabeçalho, subtotal e título fixos enganosos fora de Documento (mantidos por decisão); dados de teste fictícios, conferência por texto/coordenadas, não visual — recomenda-se abrir alguns arquivos no designer; `_EmissaoCliente` e `_DataEmissao` idênticos (E1).
