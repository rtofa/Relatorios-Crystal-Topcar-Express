# Referencias a caminhos de .rpt (T011) — DRY RUN, nada foi alterado

Nomes monitorados: 31 (os que tem destino no mapa proposto; os 4 "A CONFIRMAR" ficam de fora ate a decisao).
Tipos: **(a)** `RELATORIOS\<nome>.rpt` (caminho) = 9; **(b)** nome em linha que fala de "raiz" = 10; **(c)** so o nome = 93.

## Documentos do projeto (alteraveis pela excecao do Principio X)

| Arquivo | (a) caminho | (b) "raiz" | (c) so nome |
|---|---|---|---|
| `specs\001-extrato-caixa-geral\data-model.md` | 2 | 0 | 2 |
| `specs\001-extrato-caixa-geral\mapeamento.md` | 1 | 0 | 2 |
| `specs\001-extrato-caixa-geral\pendencias.md` | 0 | 0 | 2 |
| `specs\001-extrato-caixa-geral\plan.md` | 0 | 1 | 4 |
| `specs\001-extrato-caixa-geral\quickstart.md` | 2 | 0 | 7 |
| `specs\001-extrato-caixa-geral\research.md` | 0 | 0 | 5 |
| `specs\001-extrato-caixa-geral\spec.md` | 0 | 2 | 10 |
| `specs\001-extrato-caixa-geral\tasks.md` | 4 | 0 | 15 |
| `specs\002-variacoes-agrupamento-os\plan.md` | 0 | 5 | 0 |
| `specs\002-variacoes-agrupamento-os\research.md` | 0 | 0 | 2 |
| `specs\002-variacoes-agrupamento-os\spec.md` | 0 | 0 | 3 |
| `specs\002-variacoes-agrupamento-os\tasks.md` | 0 | 0 | 19 |
| `specs\003-pagamentos-conta-contabil-layout\contracts\layout-alvo.md` | 0 | 0 | 1 |
| `specs\003-pagamentos-conta-contabil-layout\plan.md` | 0 | 0 | 2 |
| `specs\003-pagamentos-conta-contabil-layout\quickstart.md` | 0 | 0 | 2 |
| `specs\003-pagamentos-conta-contabil-layout\spec.md` | 0 | 1 | 12 |
| `specs\003-pagamentos-conta-contabil-layout\tasks.md` | 0 | 1 | 5 |

## Citacoes tipo (a) e (b) — as que mudam ou pedem revisao

### `specs\001-extrato-caixa-geral\data-model.md`
- (a) linha 12: `ExtratoCaixaBanco.rpt` — `| `caminho` | texto | Caminho absoluto. Base: `RELATÓRIOS\ExtratoCaixaBanco.rpt`. Novo: `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt`. |`
- (a) linha 12: `ExtratoCaixaBanco_NOVO.rpt` — `| `caminho` | texto | Caminho absoluto. Base: `RELATÓRIOS\ExtratoCaixaBanco.rpt`. Novo: `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt`. |`

### `specs\001-extrato-caixa-geral\mapeamento.md`
- (a) linha 7: `ExtratoCaixaBanco.rpt` — `- Relatório atual: `RELATÓRIOS\ExtratoCaixaBanco.rpt`. Evidência: `evidence\inspect-ExtratoCaixaBanco.md`.`

### `specs\001-extrato-caixa-geral\plan.md`
- (b) linha 67: `PedidoCliente.rpt` — `| Técnico — Primeiro teste | PASS. Teste somente leitura com `PedidoCliente.rpt` (raiz, geral), sem salvar. | Tarefa 1 do levantamento, antes de qualquer altera`

### `specs\001-extrato-caixa-geral\quickstart.md`
- (a) linha 23: `PedidoCliente.rpt` — `2. **Primeiro teste** com `RELATÓRIOS\PedidoCliente.rpt` (arquivo geral, na raiz):`
- (a) linha 35: `ExtratoCaixaBanco.rpt` — `1. Executar `inspect-rpt.ps1` sobre `RELATÓRIOS\ExtratoCaixaBanco.rpt`.`

### `specs\001-extrato-caixa-geral\spec.md`
- (b) linha 49: `ExtratoCaixaBanco_NOVO.rpt` — `O usuário precisa de um novo relatório geral `ExtratoCaixaBanco_NOVO.rpt` na raiz de`
- (b) linha 109: `ExtratoCaixaBanco_NOVO.rpt` — `- **FR-001**: O sistema DEVE produzir o relatório `ExtratoCaixaBanco_NOVO.rpt` na raiz de`

### `specs\001-extrato-caixa-geral\tasks.md`
- (a) linha 58: `PedidoCliente.rpt` — `- [X] T007 [US1] Criar `tools\first-test.ps1`: abre `RELATÓRIOS\PedidoCliente.rpt` (arquivo geral, Relatório.tipo = geral) com `OpenReportByTempCopy`, sem salva`
- (a) linha 63: `ExtratoCaixaBanco.rpt` — `- [X] T009 [US1] Criar `tools\inspect-rpt.ps1`: lista campos, fórmulas, parâmetros, seções e a variável da logo de `RELATÓRIOS\ExtratoCaixaBanco.rpt`. Para cada`
- (a) linha 99: `ExtratoCaixaBanco.rpt` — `- [X] T018 [US2] Criar `tools\backup-rpt.ps1`: copia `RELATÓRIOS\ExtratoCaixaBanco.rpt` para `BACKUPS\ExtratoCaixaBanco_<AAAAMMDD-HHMM>.rpt` e confirma hash igu`
- (a) linha 100: `ExtratoCaixaBanco_NOVO.rpt` — `- [X] T019 [US2] Criar `tools\create-new-report.ps1`: copia o base para `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt` e confirma que o hash é igual ao do base. Campo:`

### `specs\002-variacoes-agrupamento-os\plan.md`
- (b) linha 13: `OrdemServicoDocumento.rpt` — ``OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServico`
- (b) linha 13: `OrdemServico.rpt` — ``OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServico`
- (b) linha 13: `OrdemServicoModelo2.rpt` — ``OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServico`
- (b) linha 13: `OrdemServicoOficina.rpt` — ``OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServico`
- (b) linha 13: `OrdemServico.rpt` — ``OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServico`

### `specs\003-pagamentos-conta-contabil-layout\spec.md`
- (b) linha 145: `PagamentosContaContabil.rpt` — ``PagamentosContaContabil.rpt`, na mesma pasta (raiz de RELATÓRIOS). Todo o trabalho DEVE ser feito`

### `specs\003-pagamentos-conta-contabil-layout\tasks.md`
- (b) linha 49: `PagamentosContaContabil_NOVO.rpt` — `- [X] T018 [US2] Criar `PagamentosContaContabil_NOVO.rpt` na raiz com `..\tools\create-new-report.ps1` (nome sem colisão; nunca sobrescrever)`

## Scripts em `..\tools` (FORA de RELATORIOS; NAO serao alterados)

| Script | (a) | (b) | (c) |
|---|---|---|---|
| `tools\backup-rpt.ps1` | 0 | 0 | 1 |
| `tools\build-mapa-destino.py` | 0 | 1 | 29 |
| `tools\build-testdata.py` | 0 | 0 | 1 |
| `tools\create-new-report.ps1` | 0 | 0 | 2 |
| `tools\diagnostico\verif-lote3.ps1` | 0 | 0 | 1 |
| `tools\first-test.ps1` | 1 | 0 | 0 |
| `tools\implement-pagamentos-layout.ps1` | 0 | 0 | 2 |

Observacao: estes scripts montam o caminho do relatorio por `pasta-raiz + nome`; apos a movimentacao precisarao receber o caminho novo por parametro ou ser adaptados em feature propria.
