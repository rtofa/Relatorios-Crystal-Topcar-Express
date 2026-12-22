---
description: "Tarefas: reorganizar os .rpt da raiz em pastas por módulo e tipo"
---

# Tasks: Reorganizar os .rpt da raiz em pastas por módulo e tipo

**Input**: `specs/004-reorganizar-pastas-rpt/` (plan.md, spec.md, research.md, data-model.md, contracts/mapa-destino.md, quickstart.md)
**Escopo**: só mover `.rpt` aprovados e atualizar caminhos citados. Nenhum conteúdo, nome, conexão ou fórmula muda. Constituição v1.3.0.
**Scripts**: em `..\tools\` (fora de RELATÓRIOS); PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`); Python com `-I`. Caminho do motor por `-EnginePath`. Scripts ASCII (acentos por `[char]` ou parâmetro). Sem git; nada excluído; nada enviado.
**Convenção**: `E:` = `specs/004-reorganizar-pastas-rpt/evidence/`. Nenhum teste automatizado foi pedido; a validação é por hash, contagem e abertura.

## Phase 1: Setup e gates (entrega 1, somente leitura)

- [X] T001 Conferir os pré-requisitos e registrar em `E:prerequisitos.md`: constituição v1.3.0 gravada, `specs/003-pagamentos-conta-contabil-layout/tasks.md` sem `- [ ]`, nenhum `crw32` aberto (FR-011). Se algum falhar, PARAR (Princípio XI)
- [X] T002 Gate x86 (Princípio VII, FR-011): rodar `..\tools\first-test.ps1` em um `.rpt` da raiz; processo não x86 ou arquivo bloqueado ⇒ PARAR. Registrar motor e hash em `E:first-test.md`
- [X] T003 [P] Criar `E:baseline-reorganizacao.json` com nome, tamanho, data de modificação e SHA-256 dos 31 `.rpt` da raiz (data-model.md `Relatório (RPT)`: Origem, SHA-256 antes, Tamanho/data antes) e, à parte, SHA-256 de todos os `.rpt` de ALIBERTI, RENOVACAR, BRAKE SISTEMA ANTIGO, NAO USADO e BACKUPS (base do SC-008)

## Phase 2: Foundational — scripts (bloqueiam as fases seguintes)

- [X] T004 [P] (o mapa/certeza é montado por `..\tools\build-mapa-destino.py`, criado a mais) Criar `..\tools\survey-reorg.ps1`: abre cada `.rpt` por cópia temporária (x86, sem salvar), lê o título (research.md R2), calcula hash/tamanho/data, aplica o mapa de `contracts/mapa-destino.md` e a certeza (R3); só lê, grava em `-OutFile`
- [X] T005 [P] Criar `..\tools\update-references.py` com `--dry-run` (gera relatório de citações por arquivo e tipo a/b/c, research.md R5) e `--apply` (copia o documento para `..\tools\backup-docs-reorganizacao\`, substitui só a citação de caminho/local com contagem esperada, preserva codificação e quebras de linha; research.md R6)
- [X] T006 [P] Criar `..\tools\reorg-backup.ps1`: copia os `.rpt` da raiz para `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>\` e confere existência, tamanho e hash um a um; qualquer divergência ou pasta já existente ⇒ falha sem mover nada (FR-005, research.md R4)
- [X] T007 [P] Criar `..\tools\reorg-move.ps1 -Map <mapa-aprovado.json>`: para cada item, confere hash de origem = baseline, destino inexistente (nunca sobrescreve), cria a pasta só se for receber arquivo, `Move-Item`, confere hash/tamanho/data no destino; para na primeira divergência e informa o estado exato (FR-006, FR-007, FR-009, research.md R1)
- [X] T008 [P] Criar `..\tools\open-check-all.ps1`: abre cada arquivo movido por cópia temporária (x86, sem salvar) e registra carga OK/erro, seções e fórmulas em `-OutFile` (FR-010, research.md R8)

**Checkpoint (concluído)**: scripts T006–T008 testados só em sandbox com arquivos fictícios fora de RELATÓRIOS e em simulação (`-DryRun`) na raiz real; abertura testada em somente leitura nos 31 (0 problemas). Scripts prontos e testados em modo somente leitura (T004 e T005 `--dry-run` não alteram nada).

## Phase 3: User Story 1 — Levantamento e mapa de destino (P1) 🎯 MVP

**Goal**: tabela completa título/hash/destino/certeza e lista de referências, sem mover nada.
**Independent Test**: 31 de 31 arquivos na tabela; raiz com os mesmos 31 hashes após a entrega (SC-001).

- [X] T009 [US1] Rodar `..\tools\survey-reorg.ps1` nos 31 `.rpt` da raiz → `E:mapa-destino.md` (nome, título lido, SHA-256, destino proposto, certeza ALTA/MÉDIA/BAIXA, status) conforme `contracts/mapa-destino.md` (FR-001)
- [X] T010 [US1] Para OrdemServico, OrdemServicoModelo2, OrdemServicoOficina e EstoqueSaldoFamilia, registrar em `E:mapa-destino.md` a evidência (título, objetos/campos que indicam o módulo) e a sugestão; status "A CONFIRMAR" sem destino definitivo (FR-002)
- [X] T011 [P] [US1] Rodar `..\tools\update-references.py --dry-run` → `E:referencias.md`: arquivos de `specs`, `evidence`, changelog, baseline, `CLAUDE.md` e constituição com quantidade de citações por tipo (a caminho / b local / c só nome); scripts de `..\tools` listados à parte como "não alterados nesta feature" (FR-003, research.md R7)
- [X] T012 [P] [US1] Conferir que a raiz continua com 31 `.rpt` e os hashes iguais a `E:baseline-reorganizacao.json`, e que nada mudou em `RELATÓRIOS` fora de `specs\004-...` (SC-001, Princípio I)
- [X] T013 [US1] (apresentado em 2026-12-22; mapa aprovado pelo usuário; emenda v1.4.0 aprovada e gravada) **PARAR e apresentar o levantamento ao usuário**, pedindo: aprovação do mapa, decisão dos 4 "A CONFIRMAR", confirmação da política de referências (research.md R5) e aviso sobre os scripts de `tools`. Não prosseguir sem resposta (FR-004, Princípio XI)

**Checkpoint**: a entrega 1 termina aqui. As fases 4 e 5 só começam após aprovação registrada em `E:mapa-aprovado.json`.

## Phase 4: User Story 2 — Mover com integridade (P2)

**Goal**: todos os `.rpt` aprovados nos destinos, hash idêntico, abrindo sem erro.
**Independent Test**: 0 `.rpt` na raiz (exceto pendentes não decididos); 31 = soma dos destinos; hashes iguais; todos abrem (SC-002 a SC-005).
**Depende de**: T013 (aprovação) e do mapa aprovado.

- [X] T014 [US2] Registrar a aprovação em `E:mapa-aprovado.json` (nome → pasta destino; "pendente" para os não decididos) e reconferir: nenhum `crw32` aberto, hashes da raiz = baseline, pastas de destino ainda sem os arquivos (FR-011, FR-014). Divergência ⇒ PARAR
- [X] T015 [US2] Rodar `..\tools\reorg-backup.ps1` → `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>\` com 31 de 31 idênticos; registrar em `E:backup-reorganizacao.md`. Sem backup completo, NÃO mover (FR-005, SC-005, Princípio IV)
- [X] T016 [US2] Rodar `..\tools\reorg-move.ps1 -Map E:mapa-aprovado.json` (mover, não copiar; criar só pastas que recebem arquivo) → `E:movimentacao.md` com hash/tamanho/data antes e depois por arquivo. Divergência, colisão ou falha ⇒ interromper e reportar o estado (FR-006, FR-007, FR-009, FR-014)
- [X] T017 [US2] Reconferir por conta própria os hashes de todos os arquivos nos destinos contra `E:baseline-reorganizacao.json` e verificar invariantes: 0 `.rpt` na raiz (salvo pendentes), cada nome em exatamente 1 lugar, pastas de cliente/NAO USADO/BACKUPS antigos com os mesmos hashes (SC-002, SC-003, SC-008, FR-008)
- [X] T018 [US2] Rodar `..\tools\open-check-all.ps1` nos arquivos movidos (x86, somente leitura, sem salvar) → `E:abertura.md` com resultado por arquivo; reconferir hashes depois da abertura (FR-010, SC-004)

**Checkpoint**: arquivos no lugar e íntegros. A documentação ainda aponta para os caminhos antigos.

## Phase 5: User Story 3 — Referências e changelog (P3)

**Goal**: documentação coerente com os novos locais e changelog por arquivo movido.
**Independent Test**: 0 citações de caminho antigo nos arquivos atualizáveis; 1 entrada de changelog por arquivo (SC-006, SC-007).

- [X] T019 [US3] Rodar `..\tools\update-references.py --apply` conforme a política aprovada (cópias prévias em `..\tools\backup-docs-reorganizacao\`) → `E:referencias-atualizadas.md` (por arquivo: substituições esperadas × feitas) (FR-012, research.md R5 e R6)
- [X] T020 [US3] (feito: `path` em 001 e 003; nomes-chave em 002) Atualizar só o campo de caminho de `specs/001-extrato-caixa-geral`, `002` e `003` `evidence\baseline-*.json` (hashes intocados) e registrar o baseline novo `E:baseline-reorganizacao.json` com os destinos (research.md R5)
- [X] T021 [US3] Busca final nos arquivos atualizáveis: 0 citações de caminho/local antigo restantes; comparar cada documento atualizado com a cópia prévia para provar que só o caminho mudou (SC-006)
- [X] T022 [US3] Gravar em `BACKUPS\CHANGELOG.md` uma entrada por arquivo movido (data, origem, destino, classificação GERAL, hash antes e depois, resultado da abertura, motivo) mais a tabela origem→destino (FR-013, SC-007, Princípio VIII)

## Phase 6: Polish e entrega

- [X] T023 Reconferir hashes de todos os `.rpt` (31 movidos + clientes + NAO USADO + BACKUPS) contra `E:baseline-reorganizacao.json` e registrar o resultado (SC-003, SC-008)
- [X] T024 Montar `E:pacote-entrega.md`: mapa final, backup confirmado, movimentação, abertura por arquivo, referências atualizadas, changelog, pendentes (4 "a confirmar", se algum não decidido), scripts de `tools` que precisam de adaptação (FR-015)
- [X] T025 Entregar ao usuário para revisão, sem envio. Registrar sugestão de feature seguinte: adaptar scripts de `tools` aos novos caminhos

## Dependencies & Execution Order

- Fase 1 → Fase 2 → Fase 3 (T013 é parada obrigatória) → Fase 4 → Fase 5 → Fase 6.
- T002 (gate x86) bloqueia T004 e T009. T003 (baseline) bloqueia T007, T012, T014, T017.
- T015 (backup completo) bloqueia T016 (mover). T016 bloqueia T017, T018 e a Fase 5.
- US1 é independente e entregável sozinha. US2 depende da aprovação de US1. US3 depende de US2 (precisa dos destinos reais).

## Parallel Opportunities

- T004 ∥ T005 ∥ T006 ∥ T007 ∥ T008 (scripts diferentes).
- T011 ∥ T012 (leituras independentes).
- A movimentação (T016), a abertura (T018) e a aplicação das referências (T019) são sequenciais.

## Implementation Strategy

**MVP = User Story 1** (entrega 1): levantamento e mapa, parada para aprovação. Só depois, US2 (mover com integridade) e US3 (referências e changelog). Qualquer divergência de hash, colisão de nome, arquivo bloqueado ou item não classificado interrompe o fluxo e é reportado (Princípio XI), sem reversão automática.
