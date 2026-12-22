---
description: "Tarefas: layout de referência para PagamentosContaContabil"
---

# Tasks: Layout de referência para PagamentosContaContabil

**Input**: `specs/003-pagamentos-conta-contabil-layout/` (plan.md, spec.md, research.md, data-model.md, contracts/layout-alvo.md, quickstart.md)
**Escopo**: layout do PDF `REFERENCIAS\DRE 012026 Agro AR Jardim v2.pdf` em `PagamentosContaContabil_NOVO.rpt`, só com campos/fórmulas/parâmetros existentes. Original intocado.
**Scripts**: em `..\tools\` (fora de RELATÓRIOS), PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`); Python com `-I`. Caminho do motor por `-EnginePath`. Sem git; nada excluído; nada enviado a clientes.
**Convenção**: `E:` = `specs/003-pagamentos-conta-contabil-layout/evidence/`. Nenhuma tarefa de teste automatizado foi pedida; a validação é por comparação (US2).

## Phase 1: Setup e gates (entrega 1, somente leitura)

- [X] T001 (1ª tentativa REPROVADA: arquivo aberto no designer; 2ª APROVADA após o usuário fechar) Gate x86 e abertura (FR-008, Princípio VII): rodar `..\tools\first-test.ps1` em `PagamentosContaContabil.rpt`; se o processo não for x86 ou o arquivo estiver bloqueado, PARAR. Registrar versão do motor e SHA-256 inicial em `E:first-test.md`
- [X] T002 [P] Criar `E:baseline-rpt.json` com SHA-256 de todos os .rpt existentes (raiz, pastas de cliente, `NAO USADO`, `BACKUPS`) antes de qualquer outra coisa (FR-002, SC-005)
- [X] T003 [P] Extrair o conteúdo do PDF de referência com `..\tools\read-pdf-reference.py` para `E:pdf-elementos.md` (textos, posições, fontes, negrito/itálico, A4 paisagem, 2 páginas, Total Geral 87.258,27)

## Phase 2: Foundational (bloqueia a entrega 1)

- [X] T004 Inspecionar o original com `..\tools\inspect-rpt.ps1` (seções, grupos, campos, fórmulas, parâmetros, subrelatórios, objetos) → `E:inspect-PagamentosContaContabil.md`
- [X] T005 [P] Rodar `..\tools\audit-identidade.ps1` no original (texto/imagem fixos da AgroAr, candidatos a nome da empresa e logo) → `E:audit-identidade.md`
- [X] T006 [P] Classificar o arquivo como GERAL (raiz) e levantar a lista de clientes que o usam, quando possível (pastas de cliente, nomes citados), em `E:clientes-geral.md` (Princípio II, FR-004)

## Phase 3: User Story 1 — Levantamento e correspondência (P1) 🎯 MVP

**Goal**: tabela "elemento do PDF → campo ou PENDENTE", pendências e respostas às quatro dúvidas, sem alterar nada.
**Independent Test**: todo elemento de FR-009/FR-016a classificado (SC-001); hash do original e dos demais .rpt idênticos ao início (SC-002); nenhum .rpt criado.

- [X] T007 [US1] Gerar a tabela de correspondência em `E:correspondencia.md` cobrindo cada elemento de FR-009 e FR-016a (cabeçalho de página, faixa, cabeçalho de colunas, linha de dados, rodapé, Total Geral, estilos), com campo/fórmula/parâmetro equivalente ou PENDENTE; nada derivado de outro dado (FR-005, FR-029)
- [X] T008 [US1] Lista de pendências em `E:pendencias.md`: para cada PENDENTE, nome sugerido do campo e exemplo do PDF (FR-010)
- [X] T009 [P] [US1] Responder FR-011(a) em `E:duvidas.md`: qual campo traz a empresa, se aparece nas linhas, e a diferença para o PDF (sem valores sob "emp"); sem decidir
- [X] T010 [P] [US1] Responder FR-011(b): a ordem crescente por `lancamentos.conta_contabil_id` reproduz a sequência do PDF (código do Plano: 2.1.01.02, 3.2.01.01.01, 3.2.01.01.02…)? Se não, propor opções, sem aplicar (FR-015). Em `E:duvidas.md`
- [X] T011 [P] [US1] Responder FR-011(c): existe formato detalhado? Como se separa do simplificado (parâmetro, seção, subrelatório)? Detalhado não pode mudar (FR-020). Em `E:duvidas.md`
- [X] T012 [P] [US1] Responder FR-011(d): quantos níveis de agrupamento; um Plano pode ter mais de uma conta; diferença para o PDF (FR-014). Em `E:duvidas.md`
- [X] T013 [US1] Verificar também: existência de Total Geral, "Página X de Y", data/hora de impressão, texto "TopCar" do rodapé (objeto, fonte, tamanho, posição), variável de logo e se ela aparece em todas as páginas (FR-018); subrelatório ou fonte de dados fora da solicitação (FR-026). Em `E:duvidas.md`
- [X] T014 [US1] Reconferir hash final do original e de todos os .rpt contra `E:baseline-rpt.json` (SC-002) e consolidar `E:levantamento.md` (tabela + pendências + dúvidas + clientes + risco de runtime, FR-027)
- [X] T015 [US1] (apresentado e respondido em 2026-12-22: D-1..D-9) **PARAR e apresentar o levantamento ao usuário**, pedindo: confirmação para a segunda entrega, decisão sobre "emp", ordem, níveis, formato detalhado, logo, tratamento dos PENDENTES e aceite do risco de runtime dos clientes. Não prosseguir sem resposta (FR-004, Princípio XI)

**Checkpoint**: a entrega 1 termina aqui. As fases 4 a 6 só começam após a confirmação registrada em `E:confirmacao.md`.

## Phase 4: User Story 2 — Relatório novo com o layout (P2)

**Goal**: `PagamentosContaContabil_NOVO.rpt` com o layout, só com itens que têm campo equivalente.
**Independent Test**: PDF exportado com dados de teste tem os mesmos elementos, colunas, títulos, formato, ordenação e Total Geral do PDF de referência, exceto as exceções listadas (SC-003); valores iguais ao original e Total = soma (SC-004).
**Depende de**: T015 (confirmação) e decisões registradas.

- [X] T016 [US2] Registrar a confirmação e as decisões do usuário em `E:confirmacao.md`; reconferir hash do original contra `E:baseline-rpt.json` (se mudou, parar)
- [X] T017 [US2] Backup do original com `..\tools\backup-rpt.ps1 -ReportName PagamentosContaContabil.rpt` → `BACKUPS\PagamentosContaContabil_<AAAAMMDD-HHMM>.rpt`, tamanho e hash idênticos (FR-003, Princípio IV). Sem backup confirmado, não criar a cópia
- [X] T018 [US2] Criar `PagamentosContaContabil_NOVO.rpt` na raiz com `..\tools\create-new-report.ps1` (nome sem colisão; nunca sobrescrever)
- [X] T019 [P] [US2] Criar `..\tools\implement-pagamentos-layout.ps1` (base em `implement-layout.ps1` da 001): lê a origem por cópia temporária, grava só em `-OutPath`, recusa sobrescrever sem backup idêntico, aborta se conexão/tabelas/fórmulas existentes mudarem
- [X] T020 [P] [US2] Criar `..\tools\build-pagamentos-testdata.py`: DataSet fictício com as linhas do PDF (Plano, conta, valor) em `E:testdata-pagamentos.json`, na estrutura de tabelas do relatório
- [X] T021 [US2] Cabeçalho de página no `_NOVO`: título "Relatório de Pagamento Agrupado por Conta/Caixa", "Página: X de Y", Data Inicial, Data Final, posições do PDF (FR-012), usando só itens existentes; os PENDENTES ficam vazios com título (FR-005)
- [X] T022 [US2] Faixa "Relatório Simplificado/Resumido" e cabeçalho de colunas "emp", "Código - Grupo Conta Contabil", "Valor Pago", repetido por página (FR-013, FR-016a); conteúdo sob "emp" só como decidido (FR-021)
- [X] T023 [US2] Linha de dados: "Plano de Contas: <cód> - <nome>" (negrito itálico, cortado na coluna), traço em coluna própria, "Contas: <cód> - <nome>", valor pago em negrito à direita com milhar e 2 casas, filete pontilhado (FR-014). Agrupamento e ordem inalterados (FR-015)
- [X] T024 [US2] Rodapé e Total Geral: linha acima do rodapé, data/hora `dd/mm/aaaa - hh:mm:ss`, linha "Total Geral -" na última página, negrito, corpo maior (FR-016). Se o Total Geral não existir e exigir cálculo novo, PARAR e perguntar (FR-029)
- [X] T025 [US2] Rodapé: trocar o texto "TopCar" por "Undercar Tecnologia" em verde RGB 0,128,0, mantendo fonte, tamanho e posição do objeto (FR-019)
- [X] T026 [US2] Validar abertura e escopo com `..\tools\validate-open.ps1` (novo × original: conexão, tabelas, fórmulas idênticas; diferença só em layout) e hash do original = inicial (FR-006, FR-023)
- [X] T027 [US2] Exportar PDF do original e do novo com `..\tools\run-with-testdata.ps1`/`export-pdf.ps1` e `E:testdata-pagamentos.json`; salvar em `E:pdf-validacao\`
- [X] T028 [P] [US2] Comparar layout novo × PDF de referência com `..\tools\compare-pdf-structure.py` → `E:comparacao-layout.md` (diferenças só nas exceções listadas; fontes a 75% é limitação do motor de teste)
- [X] T029 [P] [US2] Comparar valores novo × original com `..\tools\compare-values.py` → `E:comparacao-valores.md`; conferir Total Geral = soma das linhas ao centavo (FR-024, SC-004). Divergência não explicada BLOQUEIA

## Phase 5: User Story 3 — Identidade visual parametrizável (P3)

**Goal**: nenhum dado da AgroAr fixo; nome da empresa de campo; logo parametrizável.
**Independent Test**: 0 ocorrências de nome/logo/texto da AgroAr fixos no novo (SC-006).

- [X] T030 [US3] Aplicar no `_NOVO` o nome da empresa vindo do campo identificado em T005/T007 (negrito, posição do PDF nas páginas 1 e 2); se não houver campo, manter PENDENTE (FR-017)
- [X] T031 [US3] Logo: usar a variável/parâmetro existente sem alterar nem reposicionar; se aparecer em todas as páginas, apenas reportar (FR-018). Sem variável, PENDENTE
- [X] T032 [US3] Rodar `..\tools\audit-identidade.ps1` no `_NOVO` → `E:audit-identidade-novo.md`: confirmar 0 texto/imagem fixos da AgroAr (SC-006)

## Phase 6: Polish e entrega

- [X] T033 Registrar o runtime dos clientes em `E:runtime-clientes.md`: parar e perguntar ou aceite explícito do usuário (FR-027)
- [X] T034 Gravar `BACKUPS\CHANGELOG.md` com entrada para `PagamentosContaContabil_NOVO.rpt` (GERAL): data, arquivo, seção, campo/fórmula, valor anterior, novo, motivo e RGB do verde (FR-025)
- [X] T035 Reconferir hashes: original e todos os demais .rpt iguais ao `E:baseline-rpt.json` (SC-005); backup idêntico (FR-028)
- [X] T036 Montar `E:pacote-entrega.md`: arquivo novo (GERAL), changelog, resultado da validação, lista de diferenças e exceções, pendências, backup confirmado, risco de runtime; sem envio (FR-007, FR-028)
- [X] T037 Entregar ao usuário para revisão. A troca do original pelo novo é decisão futura e separada

## Dependencies & Execution Order

- Fase 1 → Fase 2 → Fase 3 (T015 é parada obrigatória) → Fases 4, 5 → Fase 6.
- T001 (gate x86) bloqueia T004 e T005. T017 (backup) bloqueia T018. T018 bloqueia T021 a T025 e T030 a T031.
- Fase 5 depende do arquivo criado em T018; T030–T032 vêm após T021–T025 (mesmo arquivo, sem paralelismo de processos).
- US1 é independente e entregável sozinha. US2 depende da confirmação de US1. US3 depende de US2.

## Parallel Opportunities

- T002 ∥ T003 (após T001). T005 ∥ T006 (após T004).
- T009 ∥ T010 ∥ T011 ∥ T012 (leituras do mesmo levantamento).
- T019 ∥ T020 (scripts diferentes). T028 ∥ T029 (comparações independentes).
- Tarefas que gravam o `_NOVO` (T021–T025, T030–T031) são sequenciais.

## Implementation Strategy

**MVP = User Story 1** (entrega 1): levantamento completo e parada para decisão. Só depois, US2 e US3 em incremento, com validação a cada etapa. Qualquer falha em um passo interrompe o fluxo e é reportada (Fluxo Obrigatório da constituição).
