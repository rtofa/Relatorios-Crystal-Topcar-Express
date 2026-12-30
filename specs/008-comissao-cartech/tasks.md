# Tasks: Relatórios de comissão O.S. para o cliente CARTECH

**Input**: `specs/008-comissao-cartech/` (plan.md, spec.md, research.md, data-model.md, contracts/layout.md, quickstart.md)

**Prerequisites**: decisões de 2026-12-30 já registradas (Valor Venda menos desconto, risco do runtime aceito, origem `DocumentoBruto` no commit).

**Tests**: a validação com dados fictícios é obrigatória (FR-008, Princípio VI); não há suíte de testes à parte.

## Caminhos usados nas tarefas

- `<R>` = `C:\Users\mesma\Relatorios-Crystal-Topcar-Express`
- `<O>` = `<R>\VENDAS\Comissao OS` (origens, nunca gravar)
- `<C>` = `<R>\CARTECH`
- `<T>` = `C:\Users\mesma\tools-relatorios` (ferramentas já escritas e testadas no protótipo)
- `<W>` = pasta nova e vazia no scratchpad da sessão, fora de `<R>`, com a subpasta `out\`
- PowerShell das ferramentas: sempre `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -File ...`
- Python: `python -I`

Qualquer falha interrompe o trabalho e é reportada ao usuário (sem commit).

## Phase 1: Setup

- [X] T001 Em `<R>`, conferir branch `main`, rodar `git pull --ff-only` e `git status`. Esperado sem commit: `specs/008-comissao-cartech/`, `VENDAS/Comissao OS/ComissaoOrdemServicoDocumentoBruto.rpt` (autorizado) e `.specify/scripts/python/__pycache__/` (subproduto, não commitar). Outra alteração ou pull não fast-forward: parar. Se o pull trouxer `.rpt`, reportar e refazer os hashes de T003
- [X] T002 Confirmar o gate x86: `<T>\inspect.ps1 -Path "<O>\ComissaoOrdemServicoBruto.rpt"` abre sem erro e termina com "hash inalterado: True"

## Phase 2: Foundational (bloqueia as histórias)

- [X] T003 Calcular o SHA-256 das duas origens em `<O>` e comparar com research.md (`d23899dd…` e `0124543e…`). Se diferente, parar: o protótipo precisa ser refeito
- [X] T004 Copiar as duas origens para `<R>\BACKUPS\VENDAS\Comissao OS\<Nome>_<AAAAMMDD-HHMM>.rpt` e confirmar tamanho e hash idênticos
- [X] T005 Criar `<C>` e confirmar que não há nela arquivo com os dois nomes (se houver, parar, sem sobrescrever)
- [X] T006 Criar `<W>` e `<W>\out`; copiar as origens para `<W>\B_orig.rpt` (Bruto) e `<W>\D_orig.rpt` (DocumentoBruto); gerar os dados com `<T>\mkcartech.py <W>`

**Checkpoint**: backups confirmados e dados de teste prontos.

## Phase 3: User Story 1 - Relatório por vendedor (Priority: P1) 🎯 MVP

**Goal**: `<C>\ComissaoOrdemServicoBruto.rpt` com Total Geral = produtos brutos + serviços brutos - desconto.

**Independent Test**: linhas e totais de `B_0.pdf` iguais a `<W>\esperado-D.json`; Simplificado e Resumo Geral iguais aos da origem.

- [X] T007 [US1] Copiar `<O>\ComissaoOrdemServicoBruto.rpt` para `<C>\` e conferir o hash igual ao da origem
- [X] T008 [US1] Construir com `<T>\cartech.ps1 -Path "<C>\ComissaoOrdemServicoBruto.rpt" -Tipo Bruto` (campos `Item.valor_total_bruto`, `Item.eh_servico`, `Item.valor_desconto_item`, `Item.valor_desconto_rateio` e coluna `Documento do vendedor.Total Geral` de data-model.md)
- [X] T009 [US1] Copiar o resultado para `<W>\B.rpt` e gerar com `<T>\harness.ps1 -Rpt ... -Data <W>\testdata-D.json -Out ...` os PDFs `<W>\out\B_0.pdf`, `B_1.pdf`, `B_orig_0.pdf`, `B_orig_1.pdf` (`-Simpl 0` e `1`)
- [X] T010 [US1] Abrir `B_0.pdf` e `B_1.pdf` e conferir colunas contra contracts/layout.md, sem corte, estouro ou sobreposição; documento 250 com Total Geral 599,59 e documento 900 com -15,00

A conferência automática de `B_0` roda junto com a do relatório por documento, em T017.

**Checkpoint**: MVP visível em `B_0.pdf`.

## Phase 4: User Story 3 - Gerais inalterados (Priority: P1)

**Goal**: nenhum relatório geral muda.

**Independent Test**: hashes das duas origens iguais aos de T003.

- [X] T011 [US3] Conferir o SHA-256 das duas origens em `<O>` contra T003 e, com `git status`, que nenhum `.rpt` fora de `<C>` aparece como modificado. Repetir em T021

## Phase 5: User Story 2 - Relatório por documento (Priority: P2)

**Goal**: `<C>\ComissaoOrdemServicoDocumentoBruto.rpt` no padrão por documento, com comissão pela regra do `Liquido_NOVO` e Valor Venda menos desconto.

**Independent Test**: linhas e totais de `D_0.pdf` e `D_1.pdf` iguais ao esperado e iguais aos de `B_0.pdf`.

- [X] T012 [US2] Copiar `<O>\ComissaoOrdemServicoDocumentoBruto.rpt` para `<C>\` e conferir o hash igual ao da origem
- [X] T013 [US2] Construir com `<T>\cartech.ps1 -Path "<C>\ComissaoOrdemServicoDocumentoBruto.rpt" -Tipo Documento` (campos `Item.documento`, `Item.valor_total`, `Item.custo_informado`, `Item.preco_compra`, `Item.percentual_comissao`; colunas `Documento do vendedor.% Comissão`, `Documento do vendedor.Vl. Comissão` e `Simplificado e Resumo Geral.Valor Venda` de data-model.md)
- [X] T014 [US2] Copiar o resultado para `<W>\D.rpt` e gerar com `<T>\harness.ps1` os PDFs `<W>\out\D_0.pdf`, `D_1.pdf`, `D_orig_0.pdf`, `D_orig_1.pdf`
- [X] T015 [US2] Abrir `D_0.pdf` e conferir contra contracts/layout.md: 9 colunas, zebrado, espaço entre vendedores, Resumo Geral sem corte
- [X] T016 [US2] Abrir `D_1.pdf` e conferir o Simplificado: valores alinhados nas colunas, rodapé "Valor Total" no mesmo lugar e formato da origem
- [X] T017 [US2] Rodar `<T>\conferecartech.py <W>`: esperado `erros: []`, 67 documentos e 2 vendedores em `B_0` e `D_0`, Simplificado e Resumo Geral por vendedor iguais à origem, e nenhum 999,99

**Checkpoint**: os dois relatórios conferidos.

## Phase 6: Polish & entrega

- [X] T018 Rodar `<T>\inspect.ps1` nas duas origens (`<W>\B_orig.rpt`, `D_orig.rpt`) e nas duas cópias (`<W>\B.rpt`, `D.rpt`), salvar em `<W>` e comparar: tabelas, ligações, parâmetros, seleção, página e título iguais; diferenças só as de research.md (fórmulas, grupo por documento, totais correntes, objetos e alturas do detalhado). Diferença não explicada bloqueia a entrega
- [X] T019 Registrar o resultado de T009 a T018 em `specs/008-comissao-cartech/evidence/validacao.md`, com os hashes finais das duas cópias e dos backups
- [X] T020 Acrescentar entrada em `<R>\BACKUPS\CHANGELOG.md` (no formato das anteriores): arquivos CLIENTE criados, origens e backups com hash, fórmulas e totais correntes com valor antigo e novo, motivo, e a entrada da origem `DocumentoBruto` no git
- [X] T021 Revisão de conformidade da constituição: repetir T011, conferir backups, classificação CLIENTE (sem versão ES), changelog e validação sem divergência
- [X] T022 Commit somente por caminho: os dois `.rpt` de `<C>`, os dois backups de T004, `BACKUPS/CHANGELOG.md`, `specs/008-comissao-cartech/` e `VENDAS/Comissao OS/ComissaoOrdemServicoDocumentoBruto.rpt`; mensagem `feat: comissao O.S. CARTECH (Bruto e DocumentoBruto) (feature 008)`; `git push` na `main`. Push rejeitado: parar e informar
- [X] T023 Entregar para revisão, sem envio a clientes: os dois arquivos CLIENTE, changelog, validação, e o que fica para o responsável (emitir com dados da CARTECH e conferir, num documento com desconto, se o Total Geral é o valor cobrado; limites de research.md D7)

## Dependencies & Execution Order

- Setup → Foundational → US1 → US3 → US2 → Polish.
- US1 e US2 alteram arquivos diferentes e usam só o que a fase 2 prepara; podem ser feitas em qualquer ordem. T017 precisa das duas.
- US3 é uma conferência: roda após US1 e de novo em T021.
- T022 só depois de T021 aprovado.

## Parallel Opportunities

Nenhuma tarefa marcada [P]: são poucos passos curtos, em sequência. As fases US1 (T007 a T010) e US2 (T012 a T016) podem correr em paralelo se desejado.

## Implementation Strategy

O MVP é a US1 (relatório por vendedor). A entrega, o commit e o push são únicos, com os dois relatórios validados (Princípio XIII: trabalho parcial não é commitado).
