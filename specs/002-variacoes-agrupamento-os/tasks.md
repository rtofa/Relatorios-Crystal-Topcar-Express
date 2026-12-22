---
description: "Tarefas: variações de agrupamento do OrdemServicoDocumento"
---

# Tasks: Variações de agrupamento do OrdemServicoDocumento

**Input**: `specs/002-variacoes-agrupamento-os/` (plan.md, spec.md, research.md, data-model.md, contracts/variacao.md, quickstart.md)
**Escopo final**: cada variação altera SOMENTE (a) o campo do grupo 1 e (b) `{documento.id}` como campo de agrupamento dentro de `Sum(...)` em `TotalMargemPercentual` e `TotalMargemPorcentagemGeral`. Nenhum texto, título, cabeçalho, subtotal, posição ou formato muda. Não trocar em `DistinctCount`, `TicketMedioVendaOS`, `TicketMedioLucroOS`, `FaltaM8_*`. Totais cumulativos (7) e objetos de rodapé só acompanham o grupo e são listados à parte. `"daily"` no Sum só em `_DataEmissao` e `_EmissaoCliente` (A1).
**Scripts**: em `tools\` (exploratórios em `tools\diagnostico\`), PowerShell x86. Sem git; nada excluído; nada enviado a clientes (o usuário publica).

## Phase 1: Setup e gates (concluída)

- [X] T001 Localizar e registrar o base `OrdemServicoDocumento.rpt` (G0), hash `47190C85…11999A`, em `evidence/first-test.md`
- [X] T002 Gate de abertura x86 (G2) com `tools/first-test.ps1`: APROVADO, em `evidence/first-test.md`
- [X] T003 Levantamento somente leitura em `evidence/inspect-base.md` e `evidence/levantamento.md`
- [X] T004 Decisões P1–P5, escopo final e confirmações A1, C1, C2, E1 registrados no spec (Clarifications) e nesta lista

## Phase 2: Foundational (bloqueia as variações)

- [X] T005 (provado em T008, incl. `-Daily`) Script `tools/create-variation.ps1` (grupo + Sum nas 2 fórmulas, `-Daily`, aborta se `{documento.id}` fora de Sum, nunca sobrescreve): reescrito, ainda sem execução de ponta a ponta; só marcar após T008
- [X] T006 [P] Executor de teste `tools/run-os-testdata.ps1` + `tools/build-os-testdata.py` (dados fictícios; liga também os subrelatórios) em `evidence/testdata-os-ficticio.json`
- [X] T007 (desbloqueado em 2026-12-22 após o usuário fechar o designer; hash do base reconferido `47190C85…`) — estava BLOQUEADO: o usuário abriu `OrdemServicoDocumento.rpt` no designer (arquivo travado). Aguardar fechamento sem salvar e reconferir o hash do base (`47190C85…`)
- [X] T008 Testar `create-variation.ps1` (inclusive `-Daily`) em arquivo temporário fora de RELATÓRIOS: grupo por dia e texto do Sum com `, "daily"`; então marcar T005
- [X] T009 [P] Criar `tools/verify-variation.py`: compara o `inspect-rpt` da variação com o base e exige que toda linha diferente seja só o grupo ou o campo trocado em Sum/resumo/objeto de rodapé; zero outras diferenças (FR-005, FR-011) — feito: `tools/verify-variation.py` (testado: aprova o piloto e reprova arquivo adulterado)
- [X] T010 Criar `evidence/baseline-os.json` com SHA-256 de todos os .rpt existentes (inclui pastas de cliente e `NAO USADO`), ANTES de criar qualquer variação (FR-015, SC-001)
- [X] T011 Reconferir o backup do base em `BACKUPS\OrdemServicoDocumento_20261222-0933.rpt` (existe e hash idêntico ao base); se o base mudou, parar (FR-008)

## Phase 3: User Story 1 — Levantamento e decisão (P1) 🎯

**Independent Test**: hashes dos .rpt existentes inalterados.
- [X] T012 [US1] Dependências de `documento.id` (D1–D7) em `evidence/levantamento.md`
- [X] T013 [US1] Mapa agrupamento → campo e opções em `evidence/levantamento.md`
- [X] T014 [US1] Decisões aplicadas: id onde há id e nome; Status = `status`; Marca = `marca_id`; Tipo Produto = `tipo_item` (por associação, usuário verifica depois); Emissao/Cliente e Data Emissão = `data_emissao` por dia; Documentos/Itens = Documento (sem arquivo)

## Phase 4: User Story 2 — Criar as variações (P2)

**Independent Test**: cada arquivo abre, grupo correto crescente, diferença só no escopo. Cada tarefa: nome sem colisão, log em `evidence/log-<X>.txt`, entrada no changelog (T033). Rodar em sequência (mesmo base), sem paralelismo de processos.
- [X] T015 [US2] (a ordem posterior do usuário "criar todas as restantes" substituiu a aprovação separada do piloto; revalidado em T032) `OrdemServicoDocumento_Cliente.rpt` (piloto, `documento.cliente_id`), PDF fictício em `evidence/piloto-cliente-resultado.md`; criado com a versão antiga do script, revalidar em T032
- [X] T016 [US2] `OrdemServicoDocumento_Produto.rpt`: grupo `documento.produto_id`
- [X] T017 [US2] `OrdemServicoDocumento_Regiao.rpt`: grupo `documento.regiao_id`
- [X] T018 [US2] `OrdemServicoDocumento_Status.rpt`: grupo `documento.status` (mesmo campo do subrelatório Resumo por Situação)
- [X] T019 [US2] `OrdemServicoDocumento_Marca.rpt`: grupo `documento.marca_id` (escolha por associação)
- [X] T020 [US2] `OrdemServicoDocumento_Familia.rpt`: grupo `documento.familia_id`
- [X] T021 [US2] `OrdemServicoDocumento_UF.rpt`: grupo `documento.cliente_uf_id`
- [X] T022 [US2] `OrdemServicoDocumento_Municipio.rpt`: grupo `documento.cliente_municipio_id`
- [X] T023 [US2] `OrdemServicoDocumento_Vendedor.rpt`: grupo `documento.vendedor_id`
- [X] T024 [US2] `OrdemServicoDocumento_EmissaoCliente.rpt`: grupo `documento.data_emissao` por dia, com `"daily"` no Sum (A1)
- [X] T025 [US2] `OrdemServicoDocumento_Revisao.rpt`: grupo `documento.revisao_nome`
- [X] T026 [US2] `OrdemServicoDocumento_TipoAtendimento.rpt`: grupo `documento.tipo_atendimento_id`
- [X] T027 [US2] `OrdemServicoDocumento_Empresa.rpt`: grupo `documento.empresa_id`
- [X] T028 [US2] `OrdemServicoDocumento_TipoProduto.rpt`: grupo `documento.tipo_item` (escolha por associação)
- [X] T029 [US2] `OrdemServicoDocumento_CondicaoPagamentos.rpt`: grupo `documento.condicao_pagamento_id`
- [X] T030 [US2] `OrdemServicoDocumento_DataEmissao.rpt`: grupo `documento.data_emissao` por dia, com `"daily"` no Sum (A1)
- [X] T031 [US2] `OrdemServicoDocumento_Fornecedor.rpt`: grupo `documento.fornecedor_id`
- [X] T032 [US2] Validar as 17 variações (inclui o piloto): abre (x86), `tools/verify-variation.py` sem diferença fora do escopo, exportar PDF fictício e conferir ordem crescente e subtotais; resumo em `evidence/validacao-variacoes.md`
- [X] T033 [US2] Conferir hash do base e de todos os outros .rpt contra `evidence/baseline-os.json` (T010)

## Phase 5: User Story 3 — Entrega e registro (P3)

- [X] T034 [US3] Changelog em `RELATÓRIOS/BACKUPS/CHANGELOG.md`, por arquivo: campo do grupo (antes e depois); por fórmula alterada: nome, nº de ocorrências, campo antigo e novo; totais cumulativos acompanhados; fórmulas com `documento.id` NÃO alteradas (inclui subrelatórios); nos dois arquivos de data, registrar o `"daily"` aprovado (A1); no Status, Marca e Tipo Produto, registrar o motivo da escolha
- [X] T035 [US3] `evidence/pacote-entrega.md`: tabela única arquivo × fórmulas alteradas × campo usado, lista de criados, PENDENTES (nenhum esperado), indicação GERAL, sem envio
- [X] T036 [US3] Registrar riscos: runtime dos clientes não verificado (aceito, C1); cabeçalho/título/subtotal inalterados e enganosos fora de Documento; comportamentos pré-existentes do base (familia_id=0 no detalhe, totalizadores finais); `_EmissaoCliente` e `_DataEmissao` equivalentes (E1)

## Dependências

T007 → T008 → T016–T031 → T032 → T033 → T034–T036. T009, T010 e T011 antes de T016 (T010 e T011 exigem T007). T006 e T009 independentes.

## Estratégia

Piloto feito → desbloquear arquivo → provar o script em temporário → baseline e backup → criar as 16 restantes em lote com logs → validar tudo (inclusive piloto) → changelog e tabela final. Parar e perguntar se qualquer validação falhar. `/speckit-implement` só quando o usuário mandar.
