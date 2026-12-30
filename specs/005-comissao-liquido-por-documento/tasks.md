---
description: "Tarefas: comissão líquida agrupada por documento"
---

# Tasks: Comissão líquida agrupada por documento

**Input**: [spec.md](spec.md), [plan.md](plan.md), [levantamento.md](levantamento.md)

Gerado em 2026-12-23, **depois** da implementação: `[X]` marca o que já foi executado. Nenhum teste automatizado foi pedido; a validação é por comparação de exportações. Caminhos relativos à raiz do repositório.

## Phase 1: Setup

Gates antes de abrir ou alterar qualquer relatório.

- [X] T001 Confirmar o motor 13.0.33.4485 e processo x86 antes de abrir `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido.rpt`; registrar em `specs/005-comissao-liquido-por-documento/levantamento.md`
- [X] T002 Registrar o SHA-256 de `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido.rpt` em `specs/005-comissao-liquido-por-documento/levantamento.md`

## Phase 2: User Story 1 - Levantamento e mapeamento (P1) - MVP

**Goal**: mapear cada elemento pedido para um campo existente ou PENDENTE.
**Independent Test**: todos os elementos na tabela e hash do original inalterado.

- [X] T003 [US1] Inspecionar seções, grupos, campos, fórmulas, condições de supressão e subrelatório de `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido.rpt` em cópia temporária, sem salvar; registrar em `specs/005-comissao-liquido-por-documento/levantamento.md`
- [X] T004 [US1] Conferir o campo de cliente nos demais relatórios e a separação produto/serviço em `VENDAS\Ordens de Servicos\OrdemServicoDocumento.rpt` (somente leitura); registrar em `specs/005-comissao-liquido-por-documento/levantamento.md`
- [X] T005 [US1] Entregar a tabela de mapeamento e obter a confirmação do usuário antes de criar qualquer .rpt; decisões em `specs/005-comissao-liquido-por-documento/plan.md`

## Phase 3: User Story 2 - Uma linha por documento (P2)

**Goal**: dentro de cada vendedor, uma linha por `documento`, só no modo detalhado.
**Independent Test**: com os dados de teste, cada documento sai numa só linha, e Simplificado e Resumo Geral saem iguais aos do original.

- [X] T006 [US2] Criar backup com hash conferido em `BACKUPS\VENDAS\Comissao OS\` e a cópia `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt`
- [X] T007 [US2] Montar os dados de teste fictícios em `specs/005-comissao-liquido-por-documento/evidence/testdata-A.json` e `specs/005-comissao-liquido-por-documento/evidence/testdata-B-sem-id.json`
- [X] T008 [US2] Exportar o original nos modos detalhado e simplificado para `specs/005-comissao-liquido-por-documento/evidence/pdf/orig_*.pdf`
- [X] T009 [US2] Criar as fórmulas por item e o grupo por `comissoes.documento` dentro do vendedor em `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt`
- [X] T010 [US2] Criar a linha do documento no rodapé do grupo, suprimir Detail e ajustar as colunas e títulos em `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt`
- [X] T011 [US2] Exportar para `specs/005-comissao-liquido-por-documento/evidence/pdf/novo_*.pdf` e comparar com o original (documentos 250, 251, 252, 253 e 260 a 262; Simplificado e Resumo Geral)

## Phase 4: User Story 3 - Total por vendedor (P3)

**Goal**: total do vendedor com Total Produtos e Total Serviços.
**Independent Test**: cada total é a soma das linhas; Custo, Desconto, Liquido e Comissão iguais aos do original.

- [X] T012 [US3] Trocar a soma de Valor Venda pelas somas de Total Produtos e Total Serviços no total do vendedor e estreitar o rótulo em `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt`
- [X] T013 [US3] Conferir os totais por vendedor contra o original e registrar em `specs/005-comissao-liquido-por-documento/evidence/validacao.md`

## Phase 5: Polish e entrega

- [X] T014 Registrar alterações, limitação de `eh_servico` nulo e achados de Liquido e Custo em `BACKUPS\CHANGELOG.md`
- [X] T015 Atualizar `specs/005-comissao-liquido-por-documento/spec.md`, `specs/005-comissao-liquido-por-documento/plan.md` e `specs/005-comissao-liquido-por-documento/evidence/validacao.md` com o grupo por `documento`
- [X] T016 Copiar os scripts de inspeção, alteração, exportação e dados de teste (`inspect.ps1`, `modify.ps1`, `modify.cs`, `harness.ps1`, `mkdata.py`, `cmp.py`) de `C:\Users\mesma\AppData\Local\Temp\claude\s\285883265967\scratchpad\` para uma pasta durável fora de RELATÓRIOS, por exemplo `C:\Users\mesma\tools-relatorios\` (Princípio X)
- [ ] T017 Usuário: emitir `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt` pelo sistema com dados reais e conferir produtos x serviços (`eh_servico`), nomes de cliente e de vendedor cortados e totais contra o original; anotar o resultado em `specs/005-comissao-liquido-por-documento/evidence/validacao.md`

## Dependências

Setup → US1 (confirmação do usuário) → US2 → US3 → entrega. US3 depende do grupo criado na US2.

## Paralelismo

Sem tarefas [P]: quase todas alteram ou leem o mesmo .rpt em sequência. Resta aberta apenas a T017 (usuário).

## Estratégia

MVP: US1 (levantamento, sem alterar nada). Depois US2 e US3, validando contra o original antes de entregar.
