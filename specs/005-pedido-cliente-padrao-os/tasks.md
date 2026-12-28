---
description: "Tarefas: PedidoCliente_NOVO no padrão do OrdemServicoCliente"
---

# Tasks: PedidoCliente_NOVO no padrão do OrdemServicoCliente

**Input**: `specs/005-pedido-cliente-padrao-os/` (plan.md, spec.md, research.md, data-model.md, contracts/levantamento.md, quickstart.md)
**Escopo**: criar `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` a partir da cópia da base `PedidoCliente.rpt`, reproduzindo design e cálculos do modelo `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt`, só com o que tem equivalente na base. Modelo e base intocados.
**Scripts**: em `..\tools\` (fora de RELATÓRIOS), PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -File ...`); Python com `-I`. Caminho do motor por `-EnginePath`. Nada excluído; nada enviado a clientes.
**Convenção**: `E:` = `specs/005-pedido-cliente-padrao-os/evidence/`. `MODELO` = `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt` (SHA-256 `8d125938…f84f6`). `BASE` = `VENDAS\Pedidos\PedidoCliente.rpt` (SHA-256 `e587264d…2505c`). `EXEMPLO` = `REFERENCIAS\59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf` (SHA-256 `17f84387…92980`; nunca commitado; nenhum número nem nome dele vai para evidência).
**Git (Princípio XIII)**: o passo 0 do fluxo é T001. Commit e push só em T034, por caminho. Trabalho parcial (incluindo a primeira entrega) NÃO é commitado.
**Testes**: nenhuma tarefa de teste automatizado foi pedida; a validação é por comparação e por cálculo manual (US2).

## Phase 1: Setup e gates (entrega 1, somente leitura)

- [X] T001 Passo 0 do fluxo (Princípio XIII a): conferir `git status` (só a pasta `specs/005-...` pode estar não commitada) e rodar `git pull --ff-only` na `main`. Se houver outra alteração local, em especial o PDF EXEMPLO untracked, PARAR e perguntar (o usuário decide ignorar ou mover o PDF). Registrar a saída em `E:git-pull.md`
- [X] T002 Gate x86 e abertura (Princípio VII): rodar `..\tools\first-test.ps1` no MODELO e na BASE, em somente leitura; PARAR se o processo não for x86 ou se algum arquivo estiver bloqueado. Registrar versão do motor e SHA-256 antes e depois (iguais aos do plano) em `E:first-test.md`
- [X] T003 [P] Criar `E:baseline-rpt.json` com SHA-256 de TODOS os `.rpt` do repositório (módulos, pastas de cliente, `NAO USADO`, `BACKUPS`) antes de qualquer outra coisa (FR-013, SC-004); entidade LinhaDeBase em data-model.md
- [X] T004 [P] Registrar em `E:runtime-clientes.md` o risco de runtime dos clientes e a decisão do usuário de ACEITÁ-LO (pedido de 2026-12-28), sem emendar a constituição

## Phase 2: Foundational (bloqueia a entrega 1)

- [X] T005 Inspecionar o MODELO com `..\tools\inspect-rpt.ps1` (tabelas e campos, fórmulas, parâmetros, seleção de registros e de grupos, grupos, totais, seções e objetos, subrelatórios) → `E:inspect-modelo.md`; confirmar que usuário e senha de conexão não saem no arquivo
- [X] T006 [P] Inspecionar a BASE com `..\tools\inspect-rpt.ps1` → `E:inspect-base.md` (entidade Base em data-model.md)
- [X] T007 [P] Criar `..\tools\diagnostico\probe-modelo-pedido.ps1` (somente leitura, x86) e rodá-lo no MODELO e na BASE: ordenação de registros e de grupos, formato numérico e separador por campo e fórmula, gráficos (tipo, dados, título), condições de supressão de seções, origem do texto "Verdadeiro" → `E:probe-modelo.md`
- [X] T008 [P] Rodar `..\tools\audit-identidade.ps1` no MODELO e na BASE: como o nome da empresa e o logo são parametrizados e o que a base tem (R6 em research.md) → `E:identidade.md`
- [X] T009 [P] Extrair a estrutura do EXEMPLO com `..\tools\pdf_layout.py` (páginas, textos, posições, colunas, gráficos), SEM números nem nomes, e conferir com a tabela R3 de research.md → `E:pdf-exemplo-estrutura.md`

## Phase 3: User Story 1 - Levantamento comparativo, somente leitura (P1) 🎯 MVP

**Goal**: tabela modelo x PedidoCliente, `duvidas.md` e `pendencias.md`, sem criar nem alterar nenhum `.rpt`.
**Independent Test**: todo ItemModelo com Mapeamento ou PENDENTE (SC-002); quadro-resumo com soma conferida; nenhum `.rpt` criado (SC-005); hashes iguais à linha de base (SC-004); nenhum texto fixo trocado (SC-006).

- [X] T010 [US1] Criar `..\tools\build-levantamento.py` (`python -I`) que cruza `E:inspect-modelo.md`, `E:inspect-base.md` e `E:probe-modelo.md` e gera a tabela de `contracts/levantamento.md` (ItemModelo e Mapeamento de data-model.md; critério R4: mesmo campo, mesmo significado ou PENDENTE) → `E:levantamento.md`
- [X] T011 [US1] Revisar a tabela gerada contra o `.rpt`: seções, campos usados, TODAS as fórmulas (V.C.T., V.V.T., DESC., L.B.$, L.B.%, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., Ticket Médio P/Lucro, S/Venda e S/Lucro, Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos, Total Vendas e as demais que existirem, inclusive V.V.U., V.C.U. e DOC.), parâmetros (Data Inicial e Final), grupo por cliente, ordenação, seleção de registros e de grupos, subrelatórios (condição de pagamento, atendente, situação), gráficos de ranking, formatos detalhado e simplificado (se existirem). Fórmula só é mapeada se TODOS os campos de entrada têm equivalente; senão PENDENTE com a lista do que falta (R4). Nada derivado de outro campo (FR-003)
- [X] T012 [P] [US1] Listar em `E:duvidas.md` (formato do contrato, seção 3) cada TextoFixo do MODELO que cite "Ordem de Serviço", "O.S.", "Veículo/Veiculo", "Atendente" ou "Orçado/Orçada", com texto exato, onde aparece e proposta; nenhum é trocado (FR-004)
- [X] T013 [P] [US1] Registrar em `E:duvidas.md` as inconsistências de formatação do modelo (campo, fórmula e formato; separador decimal e de milhar misturado) e o campo estranho "Verdadeiro" (objeto, origem, seção); NÃO corrigir nem replicar (FR-005)
- [X] T014 [P] [US1] Registrar em `E:duvidas.md` as dúvidas de conceito e de fonte: formato simplificado existe ou não e como se separa do detalhado; resumo ou gráfico cuja fonte de dados não existe na BASE; conceitos sem par no pedido (veículo, atendente, situação); subrelatório ou fonte de dados não mencionada na solicitação (Princípio XI)
- [X] T015 [US1] Gerar `E:pendencias.md`: para cada PENDENTE, o item do modelo, os campos que faltam na base e nome sugerido do campo, para o usuário repassar ao pessoal responsável (FR-003)
- [X] T016 [US1] Conferir o quadro-resumo de `E:levantamento.md` (itens do modelo = mapeados + PENDENTES; com dúvida) e que NENHUM `.rpt` foi criado ou alterado: comparar todos os hashes com `E:baseline-rpt.json` e conferir que `PedidoCliente_NOVO.rpt` não existe (SC-004, SC-005)
- [X] T017 [US1] **PARAR e apresentar o levantamento ao usuário (Gate G1)**: tabela, `duvidas.md`, `pendencias.md` e os pontos pendentes (PDF untracked, se ainda estiver). Pedir: confirmação para a segunda entrega, decisão sobre cada dúvida, tratamento dos PENDENTES e dos textos fixos. NÃO prosseguir sem resposta (FR-001, Princípio XI)

**Checkpoint**: a entrega 1 termina aqui. As fases 4 e 5 só começam após a confirmação registrada em `E:confirmacao.md`.

## Phase 4: User Story 2 - Criar PedidoCliente_NOVO.rpt no padrão do modelo (P2)

**Goal**: `PedidoCliente_NOVO.rpt` com design e cálculos do modelo, somente com itens que têm equivalente e decisão do usuário.
**Independent Test**: abre em x86 (SC-001); cada item do modelo com contrapartida ou PENDENTE (SC-002); totais fictícios conferem com o cálculo manual (SC-003); hashes do original e dos demais iguais (SC-004); conexões idênticas (SC-007).

- [X] T018 [US2] Registrar a confirmação e as decisões do usuário (dúvidas D-nn, textos fixos, PENDENTES) em `E:confirmacao.md`; se qualquer decisão estiver ambígua, PARAR e perguntar
- [X] T019 [US2] Repetir o passo 0 (Princípio XIII a): `git pull --ff-only` com árvore sem alteração além de `specs/005-...`; se o pull trouxer mudança em `.rpt`, reportar quais, usar a versão puxada e refazer `E:baseline-rpt.json` (XIII b). Registrar em `E:git-pull-2.md`
- [X] T020 [US2] Backup da BASE com `..\tools\backup-rpt.ps1` espelhando a pasta: `BACKUPS\VENDAS\Pedidos\PedidoCliente_<AAAAMMDD-HHMM>.rpt`; confirmar existência, tamanho e SHA-256 idênticos ao da BASE; sem backup confirmado NÃO prosseguir (Princípio IV, FR-010)
- [X] T021 [US2] Criar `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` como cópia da BASE com `..\tools\create-new-report.ps1`; se o nome já existir, PARAR sem sobrescrever (FR-012)
- [X] T022 [P] [US2] Criar `..\tools\build-pedido-testdata.py` (JSON fictício com a estrutura da tabela da BASE, 3 a 4 clientes, vários pedidos, descontos, produtos e serviços, situações e condições de pagamento distintas, casos de borda: sem desconto, valor zero) → `E:testdata-pedido.json`; sem dado de cliente real (R7)
- [X] T023 [P] [US2] Criar `..\tools\run-pedido-testdata.ps1` com base em `run-os-testdata.ps1` (liga os dados também às tabelas dos subrelatórios, causa descoberta na feature 002) e rodar na BASE para obter o PDF de controle em `E:pdf-validacao\controle-base.pdf`
- [X] T024 [US2] Criar `..\tools\implement-pedido-padrao.ps1` (RAS, como `implement-pagamentos-layout.ps1`): aplica no destino somente os itens mapeados e aprovados (seções, colunas, cabeçalho e rodapé de página, legenda de siglas, grupo por cliente com subtotal, totalizadores, fórmulas, resumos, ordenação, formatos); recusa sobrescrever sem backup idêntico; aborta se conexão ou campos de banco mudarem; não copia fonte de dados nem conexão do modelo (R8); PENDENTES, textos fixos e inconsistências ficam como decidido
- [X] T025 [US2] Rodar `..\tools\implement-pedido-padrao.ps1` na cópia NOVO com log em `E:implement-pedido-log.md`; PARAR se qualquer passo falhar
- [X] T026 [P] [US2] Rodar `..\tools\validate-open.ps1` (BASE x NOVO) e `..\tools\first-test.ps1` no NOVO: abre em x86 sem erro; servidor, banco, tabelas e campos de banco idênticos à BASE (SC-001, SC-007) → `E:validate-open.md`
- [X] T027 [US2] Rodar `..\tools\run-pedido-testdata.ps1` no NOVO (com os subrelatórios ligados) e exportar `E:pdf-validacao\novo.pdf` com `..\tools\export-pdf.ps1`
- [X] T028 [US2] Comparar estrutura com `..\tools\compare-pdf-structure.py`: NOVO x EXEMPLO (páginas, ordem das seções, colunas, legenda, resumos, gráficos; sem números) e NOVO x MODELO executado com dados equivalentes quando possível → `E:comparacao-estrutura.md`; divergência não explicada bloqueia (Princípio VI)
- [X] T029 [US2] Calcular à mão `E:calculo-manual.md` a partir de `E:testdata-pedido.json` (nunca do EXEMPLO): V.C.T., V.V.T., DESC., L.B.$, L.B.%, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., Ticket Médio, Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos e Total Vendas (os que foram aplicados), e conferir com `..\tools\compare-values.py` contra `novo.pdf` → `E:comparacao-valores.md` (SC-003)
- [X] T030 [US2] Confirmar que nome da empresa e logo NÃO estão fixos no NOVO e que são parametrizáveis como no modelo, com `..\tools\audit-identidade.ps1` → `E:identidade-novo.md` (FR-009)

**Checkpoint**: validação aprovada, sem divergência não explicada. Falha em qualquer tarefa ⇒ PARAR e reportar.

## Phase 5: User Story 3 - Registro, conformidade e entrega sem envio (P3)

**Goal**: pacote de entrega e conformidade verificada, sem envio a clientes.
**Independent Test**: backup com hash idêntico, entrada no changelog, conformidade completa, nada enviado.

- [X] T031 [US3] Registrar em `BACKUPS\CHANGELOG.md` (Princípio VIII): data, arquivo (GERAL, caminho de origem e do backup), o que foi reproduzido, PENDENTES, textos fixos mantidos, dúvidas decididas, hash do NOVO e risco de runtime aceito
- [X] T032 [US3] Reconferir TODOS os hashes contra `E:baseline-rpt.json`: BASE, MODELO e demais `.rpt` idênticos; único arquivo novo `PedidoCliente_NOVO.rpt` e a pasta de backup (SC-004) → `E:integridade-final.md`
- [X] T033 [US3] Gerar `E:pacote-entrega.md` com a tabela final item do modelo x situação (aplicado, PENDENTE, decisão), o resultado da validação e a revisão de conformidade da Governança: pull feito, backup criado e confirmado, classificação GERAL registrada, changelog gravado, validação sem divergência. Item não conforme BLOQUEIA a entrega. Indicar explicitamente que o arquivo é GERAL e que nada foi enviado
- [X] T034 [US3] Passo 8 do fluxo (Princípio XIII c, d, e, f): com validação aprovada, `git add` POR CAMINHO de `VENDAS\Pedidos\PedidoCliente_NOVO.rpt`, `BACKUPS\VENDAS\Pedidos\<pasta do backup>`, `BACKUPS\CHANGELOG.md` e `specs\005-pedido-cliente-padrao-os\`; NUNCA `git add -A` nem `git add .`; NÃO incluir PDFs de `REFERENCIAS` nem saída de teste com dado real; commit `feat: PedidoCliente_NOVO no padrão do OrdemServicoCliente (feature 005)` e push na `main`; sem push forçado nem `--no-verify`; se o push for rejeitado, PARAR e informar. Mostrar a saída ao usuário

## Phase 6: Polish e itens transversais

- [X] T035 [P] Atualizar `..\tools\README.md` com os scripts novos (`build-levantamento.py`, `probe-modelo-pedido.ps1`, `build-pedido-testdata.py`, `run-pedido-testdata.ps1`, `implement-pedido-padrao.ps1`)
- [X] T036 Conferência final da spec: SC-001 a SC-007 atendidos e registrados em `E:pacote-entrega.md`; listar o que ficou PENDENTE para o usuário repassar

## Dependencies & Execution Order

- Phase 1 → Phase 2 → Phase 3 (entrega 1) → **Gate G1 (T017, parada)** → Phase 4 → Phase 5 → Phase 6.
- T001 vem antes de tudo (Princípio XIII a). T002 antes de qualquer abertura de `.rpt` (gate x86). T003 antes de T005.
- T010 depende de T005, T006, T007; T011 de T010; T012 a T014 dependem de T005 a T009; T015 de T011; T016 de T011 a T015; T017 de T016.
- Phase 4 só começa com `E:confirmacao.md` (T018). T019 → T020 → T021 → T024 → T025 → T026 e T027 → T028, T029, T030. T022 e T023 podem rodar antes de T025.
- T031 a T033 dependem da validação aprovada (T026 a T030). T034 é a última tarefa de alteração.

## Parallel Opportunities

- Setup: T003 e T004.
- Foundational: T006, T007, T008 e T009 (depois de T005 ou em paralelo, pois só leem).
- US1: T012, T013 e T014 em paralelo.
- US2: T022 e T023 em paralelo; T026 em paralelo com T027.

## Implementation Strategy

- **MVP = User Story 1** (entrega 1): levantamento e `duvidas.md`, sem criar arquivo. É a primeira entrega exigida; PARAR em T017.
- **Incremento 2**: US2 (arquivo novo e validação) só após a confirmação. **Incremento 3**: US3 (changelog, conformidade, commit e push).
- Em qualquer ambiguidade, arquivo bloqueado ou validação que falha: PARAR e perguntar (Princípio XI).
