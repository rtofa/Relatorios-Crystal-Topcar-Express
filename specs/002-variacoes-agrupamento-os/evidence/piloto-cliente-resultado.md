# Piloto Cliente — resultado (2026-12-22)

Arquivo: `OrdemServicoDocumento_Cliente.rpt` (GERAL), SHA-256 `E9DD1541…AC23D5`. Base inalterado (`47190C85…11999A`).
Dados: **fictícios** (`testdata-os-ficticio.json`, 9 linhas, 5 documentos aprovados em 3 clientes + 1 documento não aprovado + 1 documento com familia_id=0 em todos os registros). PDFs: `pdf-piloto\base.pdf`, `pdf-piloto\cliente.pdf` (4 páginas cada). Texto extraído: `piloto-pdf-texto.txt`. Conferência por texto/coordenadas, não visual.

Causa do erro de exportação (corrigida em `tools\run-os-testdata.ps1`): o relatório tem 5 subrelatórios com tabela `documento` própria; é preciso ligar os dados também neles.

| Verificação | Resultado |
|---|---|
| Abre sem erro (x86) | OK |
| Grupo por `cliente_id`, crescente | OK: ordem 3, 7, 9 |
| Subtotal por cliente | OK: cliente 3 = 3 un / VVB 320 / margem 56,25%; cliente 7 = 6 un / 340 / 61,76%; cliente 9 = 2 un / 150 |
| TotalMargemPercentual por grupo | OK: 180/320 = 56,25%; 210/340 = 61,76% |
| Documento não aprovado (106) | fora, como no base |
| Selecão de grupos `familia_id > 0` | cliente 2 (todos os registros com familia 0) fora, como no base. Cliente 9 (1º registro familia 0, 2º familia 5) aparece, igual ao base (doc 105) |
| Cabeçalho do grupo (texto mantido) | imprime o documento/placa/modelo do **primeiro** registro do cliente (ex.: cliente 3 → "OS 102"), e o subtotal imprime o id do **último** (104). Enganoso, como previsto |
| Título fixo "Relatório de Ordem de Serviço Agrupado por Documento" | continua igual na variação (texto fixo `Text14` no cabeçalho de página, não alterado) |

Comportamentos que já existem no base (mesmos no piloto, não são da variação):
- Registro com familia_id=0 dentro de grupo aprovado: some da linha de detalhe e do V.V.L., mas entra em V.V.B./custo do subtotal.
- Os TOTALIZADORES finais (V.V.B. 1.310; V.C.T. 430) incluem o documento 107 cujo grupo foi excluído pela seleção de grupos.
