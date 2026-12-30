---
description: "Tarefas: ComissaoOrdemServicoBruto.rpt"
---

# Tasks: Comissão O.S. por vendedor - versão "lucro bruto"

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

**Input**: documentos de `specs/006-comissao-os-bruto/`

**Testes**: validação por comparação de PDFs, pedida no critério de aceite e exigida pela constituição (VI).

## Convenções

- `REPO` = `C:\Users\mesma\Relatorios-Crystal-Topcar-Express`
- `ORIGEM` = `REPO\VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt` (só leitura; SHA-256 `30169AD804CF3B1FB0DFEA57F067B9F66E9350A4295BA641A57760EF567D9843`)
- `BRUTO` = `REPO\VENDAS\Comissao OS\ComissaoOrdemServicoBruto.rpt`
- `TOOLS` = `C:\Users\mesma\tools-relatorios`
- `WORK` = pasta de trabalho no scratchpad da sessão, fora do repositório
- PowerShell sempre x86: `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -File ...`

## Phase 1: Setup (liberação)

As três primeiras são do responsável. Sem T001 e T002 nada é implementado.

- [X] T001 (responsável) Informar o total a pagar da O.S. 204 no sistema (615,54 = desconto não embutido; 700,00 = embutido) e registrar a resposta em `specs/006-comissao-os-bruto/levantamento.md`
- [X] T002 (responsável) Confirmar a criação de `BRUTO` (segunda entrega, relatório GERAL; a lista de clientes afetados não foi levantada) e dizer se aplica a variante de layout de `specs/006-comissao-os-bruto/contracts/layout-alvo.md`; sem resposta sobre a variante, não aplicar. Registrar a resposta em `specs/006-comissao-os-bruto/plan.md`
- [X] T003 (responsável) Informar a versão do runtime dos clientes ou aceitar o risco desta entrega; registrar em `specs/006-comissao-os-bruto/plan.md` (só bloqueia T016)
- [X] T004 Fechar a regra de Total Geral conforme T001. Se não for 615,54: PARAR, confirmar a nova regra e os novos valores de aceite, e atualizar `spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/layout-alvo.md`, `quickstart.md` e este `tasks.md` em `specs/006-comissao-os-bruto/`, mais `TOOLS\bruto.cs`, `TOOLS\mkbruto.py` e a regra de conta em `TOOLS\confere.py`. Em qualquer caso: trocar o marcador do FR-004 em `spec.md` pela regra confirmada, marcar os dois itens abertos em `checklists/requirements.md` e marcar B1 resolvido em `plan.md`

## Phase 2: Foundational (pré-requisitos)

- [X] T005 Gate x86: rodar `TOOLS\inspect.ps1 -Path ORIGEM` (abre sem erro, "hash inalterado: True", seis objetos de `contracts/layout-alvo.md` presentes); conferir que `(Get-Item 'C:\Windows\Microsoft.NET\assembly\GAC_MSIL\CrystalDecisions.CrystalReports.Engine\v4.0_13.0.4000.0__692fbea5521e1304\CrystalDecisions.CrystalReports.Engine.dll').VersionInfo.FileVersion` é 13.0.33.4485; registrar o SHA-256 de todos os `.rpt` de `REPO\VENDAS\Comissao OS` em `WORK\hashes-antes.txt`. Se o hash de `ORIGEM` diferir do registrado em Convenções, PARAR
- [X] T006 Conferir que `BRUTO` não existe; se existir, PARAR sem sobrescrever
- [X] T007 Copiar `ORIGEM` para `REPO\BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO_<AAAAMMDD-HHMM>.rpt` sem sobrescrever e conferir tamanho e SHA-256 iguais

**Checkpoint**: origem conferida e com backup.

## Phase 3: User Story 1 - Total Geral no lugar de Custo e Liquido (P1) 🎯 MVP

**Goal**: `BRUTO` com a coluna Total Geral e sem Custo e Liquido no detalhado.

**Independent Test**: emitir `BRUTO` com os dados do vendedor 5.007 e conferir 599,59, 615,54, 99,00 e 10.910,87.

- [X] T008 [US1] Copiar `ORIGEM` para `BRUTO` sem sobrescrever e conferir o mesmo SHA-256
- [X] T009 [US1] Rodar `TOOLS\bruto.ps1 -Path BRUTO` (com `-Layout` só se confirmado em T002), que remove os seis objetos e cria Total Geral conforme `contracts/layout-alvo.md` e `data-model.md` "Linha de documento.total_geral" e "Total do vendedor"
- [X] T010 [US1] Em `WORK`, criar `WORK\out`, gerar `WORK\testdata-C.json` com `python -I TOOLS\mkbruto.py WORK` e exportar com `TOOLS\harness.ps1` (x86, caminhos absolutos entre aspas) as quatro saídas `WORK\out\origem_0.pdf`, `origem_1.pdf`, `proto_0.pdf`, `proto_1.pdf` (`-Simpl 0` ou `1`; `proto` é o `BRUTO`)
- [X] T011 [US1] Copiar `TOOLS\confere.py` para `WORK` e rodar, no Git Bash, `python -I confere.py` dentro de `WORK`; exigir `erros: []`, 250 = 599,59, 204 = 615,54, 254 = 99,00, 900 = -15,00, 901 = -1.234,56 e total 5.007 = 10.910,87, com o formato de `data-model.md` "Validações"

**Checkpoint**: valores de aceite conferidos.

## Phase 4: User Story 2 - Nada mais muda (P1)

**Goal**: colunas mantidas, Simplificado, Resumo Geral e origem iguais.

**Independent Test**: comparação entre as saídas de `ORIGEM` e `BRUTO` com os mesmos dados.

- [X] T012 [P] [US2] Na saída do `WORK\confere.py`, exigir `docs 47 (origem 47)`, `Resumo Geral texto igual: True` com mais de 0 linhas, `Custo/Liquido fora do resumo: []` e `simplificado texto igual: True`; as colunas mantidas e os totais são cobertos por `erros: []` (`specs/006-comissao-os-bruto/data-model.md` "Linha de documento")
- [X] T013 [P] [US2] Comparar `TOOLS\inspect.ps1` de `ORIGEM` e `BRUTO`: só os objetos e fórmulas previstos (e posições da variante, se aplicada) podem diferir; fórmulas existentes, seções e sub-relatório iguais. Comparar também, com script x86 em `WORK` e sem salvar, `ServerName`, `DatabaseName` e tipo de `Database.Tables[*].LogOnInfo.ConnectionInfo` do principal e de ResumoGeral, sem imprimir usuário nem senha
- [X] T014 [US2] Abrir os PDFs detalhado e simplificado em `WORK\out` e conferir alinhamento, zebrado e cortes de nome (o corte não aparece na extração de texto); conferir que os SHA-256 de `WORK\hashes-antes.txt` não mudaram e que o único `.rpt` novo em `REPO\VENDAS\Comissao OS` é o `BRUTO`

**Checkpoint**: qualquer diferença não prevista bloqueia a entrega.

## Phase 5: Entrega

- [X] T015 Registrar em `REPO\BACKUPS\CHANGELOG.md` (só acrescentar): data, arquivo novo (GERAL) e origem, backup, seções, objetos removidos e criados, texto das fórmulas novas, medidas alteradas, motivo, hash final e limitações (`eh_servico` nulo, cortes de nome, runtime)
- [X] T016 Se T003 informou uma versão de runtime, verificar a compatibilidade antes e, se não der para verificar ou for incompatível, PARAR e perguntar. Gravar `specs/006-comissao-os-bruto/evidence/validacao.md` (com `testdata-C.json` e os PDFs em `evidence/`) e apresentar ao responsável o arquivo, indicado como GERAL, o backup confirmado, o changelog e o resultado, sem enviar a clientes nem commitar; depende de T003
- [ ] T017 (responsável) Emitir `BRUTO` com dados reais no sistema, conferir Total Geral contra o total das O.S. (incluindo a O.S. 254, desconto sobre serviço), nomes cortados e o título exibido, e registrar em `evidence/validacao.md`

## Dependencies & Execution Order

- T001, T002 → T004 → T005 → T006 → T007 → T008 → T009 → T010 → T011 → T012/T013 → T014 → T015 → T016 → T017.
- T003 pode ser respondida a qualquer momento antes de T016.
- US2 depende do arquivo criado em US1.
- Se T009 ou uma validação falhar: não sobrescrever `BRUTO` sem backup dele (constituição IV e IX) e reportar.

## Parallel Example

T012 e T013 [P] podem rodar juntas, pois só leem. Nenhuma outra tarefa do agente é paralela.

## Implementation Strategy

MVP = US1. A entrega só acontece com US1 e US2 juntas, porque a regressão zero faz parte do critério de aceite.
