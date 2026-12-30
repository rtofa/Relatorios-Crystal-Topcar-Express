---

description: "Tarefas da feature 006: versão em espanhol (_ES) dos relatórios GERAIS"

---

# Tasks: Versão em espanhol (_ES) dos relatórios GERAIS existentes

**Input**: `specs/006-versao-espanhol-relatorios-gerais/` (plan.md, spec.md, research.md, data-model.md, contracts/levantamento-es.md, quickstart.md)
**Constituição**: v1.7.0 em vigor (glossário no controle de versão, XIII a e d; variante de moeda, XIV b, d e f). T022 e as `_ES_PESOS` conferem a versão. Princípios IV, V, VI, VII, VIII, XI, XIII, XIV.
**Tests**: não há testes automatizados; a validação PT x ES (Princípios VI e XIV f) é parte de cada lote.
**Revisão**: ajustada após `/speckit-analyze` (C1, H1 a H3, M1 a M8, L1 a L7), aprovada pelo usuário.

## Formato: `[ID] [P?] [Story] Descrição com caminho`

- **[P]**: pode rodar em paralelo (arquivos diferentes, sem dependência aberta).
- Scripts ficam em `..\tools\` (fora de RELATÓRIOS, não commitados; Princípio X). Evidências em `specs/006-versao-espanhol-relatorios-gerais/evidence/`.
- Scripts `.ps1` são ASCII puro; caminhos com acento entram por parâmetro; todo processo roda em PowerShell x86 com `-EnginePath` (Princípio VII).
- Entidades de `data-model.md` são citadas como `Entidade.campo` (ex.: `RelatorioGeral.hash_pt`, `RelatorioGeral.vigente`, `TextoFixo.classe`, `TermoGlossario.estado`, `Duvida.estado`, `LoteES.estado`).

## Gates de parada (nenhum é opcional)

- **G1** (T020): aprovação do glossário, das respostas de `duvidas.md` e da ordem dos lotes. Nenhum `_ES` antes disso (FR-009).
- **G2** (T004): processo x86 e motor 13.0.33.4485 antes de abrir qualquer `.rpt` (Princípio VII).
- **Conferência de versão (moeda)**: antes de gerar qualquer `_ES_PESOS` (T034, T040), conferir que `constitution.md` está na v1.7.0 ou posterior e que a spec designa o relatório (FR-020: só `OrdemServico` e `Orcamento`); se não, PARAR. A variante é gerada do português vigente, nunca do `_ES`.
- **G3**: ambiguidade em qualquer tarefa (literal de exibição x lógica, estouro, termo fora do glossário, subrelatório ou gráfico sem caminho provado, vigente indefinido, nome de cliente no arquivo) PARA e pergunta (Princípio XI). Inclui o gate de viabilidade T018.
- **G4** (T001, T022, T026, T032, T038): pull `--ff-only`, árvore conforme o XIII(a) (só `specs/006-...` e o glossário em edição), backup confirmado. Pull que traga `.rpt`: reportar e refazer a linha de base (XIII b).
- **G5** (validação de cada lote): XIV f. Falha de validação, estouro não aprovado ou termo fora do glossário ⇒ PARAR, não commitar NADA do lote, reportar e perguntar. Sem commit parcial por iniciativa própria (FR-015).


**Decisões do usuário no G1 (rodadas 1 e 2)** (valem para todos os lotes):
- Escopo: 33 relatórios GERAIS (`OrdemServico_Ocean` é de cliente e fica fora, D-04); 30 `_ES` + 2 `_ES_PESOS`. Vigentes: `ExtratoCaixaBanco_NOVO`, `PedidoCliente_NOVO`; `PagamentosContaContabil_NOVO` é gerado POR ÚLTIMO e só depois de o usuário confirmar que está definitivo (D-02).
- D-14: pode alargar o PRÓPRIO objeto de texto até o espaço livre, sem sobrepor outro objeto nem passar da margem da página; qualquer outra solução (fonte menor, mexer em objeto vizinho): perguntar. Reportar todo alargamento (ex.: "REGISTROS DE TRABAJO").
- D-23: subrelatórios em seções suprimidas também são traduzidos com as mesmas tabelas; falha de edição neles NÃO marca PARCIAL: apenas reportar.
- D-22: traduzir "Rodapé do Veiculo manutenção" e confirmar na renderização do lote. D-09/D-21: verificar na renderização se `{@Titulo}` e `{@Filtro}` são sobrescritos pelo aplicativo e reportar.
- D-17 ("Verdadeiro", campo booleano `{@cabpagamento}`): NÃO traduzir nem alterar o formato do campo; D-17 e D-20 vão para uma feature de português (`evidence/achados-pt.md`).
- Rodada 5 (glossário v4, tudo aprovado): `{@TipoTitulo}` CX, CR, CP, IMP e NFE ficam SEM tradução (códigos técnicos); prompts de parâmetro (`Pm-estoque.produto_id`, `Pm-documento.id`) ficam SEM tradução; títulos de gráfico traduzidos preservando a caixa do PT ("Ranking Por Asesor", "Ranking Por Situación", "Ranking por Condición de Pago").
- Condição do texto de garantia: aprovado para gerar; a revisão do cliente é condição para ENTREGAR `OrdemServico_ES` (e `OrdemServico_ES_PESOS`, `Orcamento`, e qualquer `_ES` que o contenha) a ele; registrar no changelog (T030, T036, T043) e na spec.
- Condição "Refer.fabricante Refer.fabricante Marca": o texto muda de tamanho dentro de um único objeto; na validação do lote conferir na renderização o alinhamento das colunas e reportar.
- D-10: `{@GrupoLancamento}` traduzido mantendo os prefixos "1:" e "2:"; a validação prova mesma ordem e mesmos grupos.

---

## Phase 1: Setup

- [X] T001 Verificar o Princípio XIII: remoto `origin`, branch `main`, `git status` só com `specs/006-versao-espanhol-relatorios-gerais/`; `git pull --ff-only`; se trouxer `.rpt` mudado, reportar. Anotar a versão da constituição em `evidence/git-inicio.md`; deve ser v1.7.0 ou posterior; se for anterior, PARAR e avisar o usuário.
- [X] T002 Listar os `.rpt` GERAIS de `VENDAS`, `FINANCEIRO` e `Relatórios Padrões` (com subpastas), excluindo ALIBERTI, RENOVACAR, BRAKE SISTEMA ANTIGO, NAO USADO, BACKUPS, REFERENCIAS, arquivos `*_ES.rpt` e arquivos com nome de cliente no nome (XIV a; casos duvidosos como `OrdemServico_Ocean` vão para T017, sem decidir). Verificar pasta de primeiro nível não classificada (parar e perguntar). Gravar SHA-256 de cada um em `evidence/hash-antes.txt` (`RelatorioGeral.hash_pt`; FR-001, FR-002, FR-013, SC-001).
- [X] T003 [P] Gravar em `evidence/hash-antes-todos.txt` o hash de TODOS os `.rpt` do repositório, para provar que nenhum outro muda (SC-004, SC-008).
- [X] T004 [P] Conferir o ambiente x86 (Gate G2): motor 13.0.33.4485 no GAC, `..\tools\common.ps1` (`Open-ReportReadOnly`), `..\tools\README.md`; registrar o `-EnginePath` em `evidence/ambiente.md`.

## Phase 2: Foundational (bloqueia as histórias)

- [X] T005 Criar `..\tools\probe-textos-es.ps1` (somente leitura, x86, por cópia temporária): por arquivo, listar TextObject e elementos (nome, texto, fonte, tamanho, largura em twips), fórmulas com literais de texto (texto integral e uso: exibição ou lógica), prompts de parâmetros, objetos de gráfico, campos especiais com texto fixo e os mesmos itens de cada subrelatório (`Subreports`); saída JSON por arquivo em `evidence/raw/` (`TextoFixo.local`, `TextoFixo.tipo_origem`, `TextoFixo.largura_twips`; FR-005, FR-007).
- [X] T006 [P] Criar `..\tools\build-inventario-es.py` (Python com `-I`) que lê `evidence/raw/*.json` e gera `inventario.md`, `classificacao.md`, a proposta de glossário e a lista de dúvidas conforme `contracts/levantamento-es.md`, com normalização para unicidade (`TermoGlossario.termo_pt`; FR-006).
- [X] T007 [P] Criar `..\tools\diagnostico\probe-es-viabilidade.ps1`, que opera SOMENTE em cópia de rascunho em `..\tools\rascunho-es\` (fora de RELATÓRIOS; a cópia é feita por `Copy-Item` da origem, que fica intocada, e o rascunho não é apagado, Princípio IX). Provas: (a) `ñ ¿ ¡` em TextObject, (b) literal de texto em fórmula via `FormulaFieldController.Modify` (Syntax=1), (c) prompt de parâmetro, (d) `GetSubreport(nome)` para ler e editar texto de subrelatório, (e) trocar SÓ o símbolo e o formato de moeda de um campo numérico (somente em rascunho de `OrdemServico` e `Orcamento`). Sem acesso a banco; sem tocar conexões (Princípio V).
- [X] T008 Atualizar `..\tools\README.md` com os novos scripts (probe-textos-es, build-inventario-es, probe-es-viabilidade).

**Checkpoint**: sondagem e gerador de documentos prontos; rascunhos fora de RELATÓRIOS.

---

## Phase 3: User Story 1 — Levantamento somente leitura e proposta de glossário (P1) 🎯 MVP

**Objetivo**: inventário, classificação, glossário proposto, viabilidade e `duvidas.md`, sem alterar nenhum `.rpt`.
**Teste independente**: 34 arquivos no inventário (33 no escopo após D-04); todo texto com exatamente uma classe; glossário sem repetições; hashes idênticos à linha de base; nenhum `_ES` criado (SC-001 a SC-004).

- [X] T009 [US1] Rodar `probe-textos-es.ps1` em x86 nos arquivos de VENDAS (Comissao OS, Orcamentos, Ordens de Servicos, Pedidos incluindo `PedidoCliente_NOVO.rpt`) gravando `evidence/raw/` (FR-002, FR-003).
- [X] T010 [P] [US1] Rodar a sondagem em FINANCEIRO (ExtratoCaixaBanco e `_NOVO`, PagamentosContaContabil e `_NOVO`) e em Relatórios Padrões (EstoqueSaldoFamilia, OrdemServico, OrdemServicoModelo2, OrdemServicoOficina, OrdemServico_Ocean) gravando `evidence/raw/`.
- [X] T011 [US1] Recontar subrelatórios e gráficos por arquivo (a contagem anterior era inconsistente) e confirmar, por hash do conjunto de textos e fórmulas, que as 18 `OrdemServicoDocumento*` são idênticas ou listar as diferenças por arquivo (ex.: `_DataEmissao` e `_EmissaoCliente` com 6 literais contra 4); registrar em `evidence/subrelatorios.md` (`RelatorioGeral.qtd_subrelatorios`, `RelatorioGeral.grupo_modelo`). Qualquer divergência entra no gate T018.
- [X] T012 [US1] Gerar `evidence/inventario.md` com pasta, nome, classificação GERAL/CLIENTE, lista de clientes afetados (por relatório, para o G1), vigente (`RelatorioGeral.vigente`: a perguntar em Extrato e Pagamentos; `_NOVO` em Pedido), contagens e totais por módulo. Total esperado: 34 arquivos, 30 `_ES` e 2 `_ES_PESOS` ao fim (33 em espanhol; 34 menos o não vigente dos 3 pares, mais as 2 variantes em pesos). Confirmar que nenhum `*_ES.rpt` existe (FR-002, SC-001, SC-009; Princípio II).
- [X] T013 [US1] Gerar `evidence/classificacao.md`: uma das 8 classes por texto (rótulo, título, legenda, parâmetro, literal de exibição, literal de lógica, gráfico, **manter**: nome da empresa, valores do banco, símbolo de moeda e formatos; a moeda continua em real, exceto nas variantes `_ES_PESOS` de `OrdemServico` e `Orcamento`, FR-020); todo literal de fórmula analisado pelo uso real (aparece no PDF ou participa de condição ou chave); dúvidas marcadas (`TextoFixo.classe`, `TextoFixo.traduzir`; FR-005, SC-002).
- [X] T014 [US1] Executar as provas de T007 em rascunho e registrar resultado e hash do rascunho em `evidence/viabilidade.md`: provado, não provado ou impossível por tipo (`TextoFixo.editavel`; FR-007). O resultado "não provado" NÃO é tratado aqui: vai ao gate T018.
- [X] T015 [US1] Estimar estouro: comprimento aproximado do texto em espanhol contra a largura de cada objeto (twips); listar candidatos em `evidence/viabilidade.md` (FR-007, SC-006).
- [X] T016 [US1] Propor `.specify/memory/glossario-es.md` (país Uruguai, estado PROPOSTO): termos únicos, siglas em espanhol com legenda (V.V.T., L.B.$ e as demais), termos fiscais sem equivalente marcados como dúvida; entradas "manter" listadas à parte; moeda em real em todos os `_ES`; para `OrdemServico` e `Orcamento` propor também a tabela de moeda da versão em pesos (`TermoGlossario.estado = proposto`; FR-006, FR-014, SC-003).
- [X] T017 [US1] Escrever `evidence/duvidas.md` (`Duvida.estado`: aberta ou respondida): vigente em Extrato e Pagamentos; **`OrdemServico_Ocean`: "Ocean" é nome de cliente?** (não decidir); **versão em pesos de `OrdemServico` e `Orcamento`**: símbolo exato e formato de moeda do Uruguai (propor, por exemplo, "$U" ou "$" e separadores; a decisão é do usuário), se quer conversão de valores (padrão: NÃO; sem taxa de câmbio) (o nome `_ES_PESOS` e a exceção de moeda já estão autorizados pelo XIV, v1.7.0); formatos de data e número inalterados; termos fiscais do Uruguai; tratamento de subrelatórios e gráficos; ordem dos lotes (proposta: Financeiro, Padrões, Vendas); estouros; literais em dúvida. País (Uruguai) e ordem de prioridade (não há) registrados como respondidos (FR-004, FR-008).
- [X] T018 [US1] **Gate de viabilidade (G3)**: consolidar T011 e T014. Toda prova "não provada" (`ñ ¿ ¡`, literal em fórmula, prompt de parâmetro, `GetSubreport`, troca de símbolo e formato de moeda) e toda contagem divergente viram item OBRIGATÓRIO em `evidence/duvidas.md`, com os relatórios e lotes afetados e a recomendação. Declarar por escrito que o lote afetado NÃO começa sem decisão do usuário. Subrelatório e gráfico só entram na tradução se houver caminho de edição PROVADO; sem prova, o `_ES` fica PARCIAL e não conta como validado até aprovação por escrita do usuário (registrada no changelog) (FR-018).
- [X] T019 [US1] Conferir hashes pós-levantamento contra `evidence/hash-antes.txt` e `hash-antes-todos.txt` (todos idênticos), confirmar que nenhum `*_ES.rpt` existe e que `git status` mostra só `specs/006-...` e o glossário proposto; gravar `evidence/hash-depois.txt` (SC-004, FR-013). Antes do commit, rever `evidence/raw/` para não incluir literais de empresa ou cliente (XIII f).
- [X] T020 [US1] Montar `evidence/pacote-levantamento.md` (os 5 itens da primeira entrega, a lista de clientes afetados e o resultado do gate T018) e **PARAR (Gate G1)**: aguardar aprovação do glossário, respostas de `duvidas.md` e ordem dos lotes. Não avançar sem a resposta.

**Checkpoint G1**: a Fase 4 só começa com o glossário `aprovado` e `duvidas.md` respondido nos itens que afetam o primeiro lote.

---

## Phase 4: User Story 2 — Gerar as versões _ES por lote de módulo (P2)

**Objetivo**: `<Nome>_ES.rpt` na mesma pasta do português vigente, validado PT x ES, em lotes aprovados, cada lote commitado inteiro ou nada.
**Teste independente**: por lote, hashes PT idênticos; `_ES` abre em x86; números e estrutura iguais ao PT com dados fictícios; só textos fixos diferem; estouros reportados (SC-005 a SC-010).

### Preparação (uma vez)

- [X] T021 [US2] Atualizar `.specify/memory/glossario-es.md` com o estado `aprovado` conforme a resposta do usuário (só termos aprovados; registrar a data) e derivar as tabelas de substituição por modelo e por arquivo em `evidence/substituicoes/` (mais, para `OrdemServico` e `Orcamento`, a tabela de moeda `<modelo>.pesos.json` com SÓ símbolo e formato, assim que o usuário decidir no G1) (`<modelo>.json` mais `<arquivo>.delta.json` onde os literais diferirem, como nas variações de `OrdemServicoDocumento`) (`TermoGlossario.estado = aprovado`; FR-009).
- [X] T022 [US2] Commit e push, SÓ de documentos, do glossário e dos documentos da entrega 1 (`.specify/memory/glossario-es.md` e `specs/006-versao-espanhol-relatorios-gerais/`), por caminho, antes do primeiro lote. Pré-requisito: constituição na v1.7.0 ou posterior (conferir `**Version**` em `.specify/memory/constitution.md`); se não estiver, PARAR e avisar o usuário. Hash dos `.rpt` conferido antes; mensagem `docs: glossário ES aprovado e levantamento da entrega 1 (feature 006)` com o trailer exigido (XIII a, c, d; FR-017).
- [X] T023 [US2] Criar `..\tools\implement-es.ps1` (x86): lê o PT vigente, exige backup confirmado, recusa destino que não termine em `_ES.rpt`, que seja igual à origem ou que já exista; cria o `_ES` por cópia, aplica a tabela de substituição por objeto conferindo o texto original esperado (se divergir, PARA), RECUSA termo cujo estado não seja `aprovado`, aceita o modo `-Moeda Pesos` SOMENTE para `OrdemServico` e `Orcamento`, com destino `<Nome>_ES_PESOS.rpt` e alteração limitada ao símbolo e ao formato de moeda dos campos numéricos (sem conversão, sem tocar fórmulas ou campos), e só depois da conferência de versão (v1.7.0 ou posterior); preserva fonte por elemento e grava por `SaveAs` em temp + `Move-Item` sem `-Force`; nunca toca conexão, campos de dados, fórmulas fora dos literais de exibição aprovados, grupos, seções e parâmetros (FR-010, FR-011, FR-019; Princípios V e XIV).
- [X] T024 [P] [US2] Criar `..\tools\run-es-testdata.ps1` e `..\tools\compare-pt-es.py`: exportam PT e `_ES` com o mesmo DataSet fictício (reuso de `build-os-testdata.py`, `build-pagamentos-testdata.py`, `build-pedido-testdata.py`, `build-testdata.py`, `export-pdf.ps1`, `pdf_layout.py`), comparam números e estrutura (objetos, seções, grupos, nomes de fórmulas e parâmetros) e medem estouro em twips; no modo PESOS exigem números idênticos e só o símbolo e o formato de moeda diferentes; saída `ResultadoValidacaoES` (FR-012, SC-005, SC-006).
- [X] T025 [US2] Provar `implement-es.ps1` e `compare-pt-es.py` em rascunho em `..\tools\rascunho-es\`: conferir recusa de destino existente, de destino sem `_ES.rpt`, de termo não aprovado e de texto original divergente.

### Lote 1: FINANCEIRO (vigentes conforme `duvidas.md`)

> Executado em 2026-12-28 só para `ExtratoCaixaBanco_NOVO_ES` (aprovado, ver `evidence/lote-financeiro.md`). `PagamentosContaContabil_NOVO_ES` ficou de fora e é gerado por último, depois de o usuário confirmar que o `_NOVO` está definitivo (D-02); ao gerá-lo, repetir T026 a T031 para ele. Ajuste de largura (D-14) declarado na tabela em `ajustes_largura`.


- [X] T026 [US2] Gate G4 do lote: `git pull --ff-only`, árvore conforme o XIII(a), se o pull trouxer `.rpt` reportar e refazer a linha de base; backup do PT vigente de cada arquivo com `..\tools\backup-rpt.ps1` (espelha `BACKUPS\FINANCEIRO\`), tamanho e hash idênticos; sem backup confirmado não há geração (Princípio IV). Confirmar que o gate T018 não bloqueia este lote.
- [X] T027 [US2] Preparar dados fictícios do lote (Extrato Caixa-Banco e Pagamentos; reutilizar `build-pagamentos-testdata.py` e `build-testdata.py`; criar o que faltar) em `..\tools\` (sem dados reais de cliente).
- [X] T028 [US2] Gerar os `_ES` de FINANCEIRO (os vigentes) com `implement-es.ps1`; texto fora do glossário ou literal em dúvida: PARAR e perguntar (G3); não commitar nada.
- [X] T029 [US2] Validar o lote (G5) com `run-es-testdata.ps1` e `compare-pt-es.py`; `evidence/lote-financeiro.md` com estouros e pendências; conferir, arquivo a arquivo, o hash de TODOS os `.rpt` em português contra a linha de base (SC-008). Falha de validação, estouro não aprovado, termo fora do glossário ou PT alterado ⇒ PARAR, não commitar nada, reportar e perguntar. `_ES` com subrelatório ou gráfico em português: PARCIAL, não validado, aguardando aprovação escrita.
- [X] T030 [US2] Registrar em `BACKUPS\CHANGELOG.md` uma entrada por `_ES` (origem, hash PT, hash `_ES`, backup, classificação GERAL, glossário aplicado, pendências, e a aprovação escrita se PARCIAL) (Princípio VIII); revisão de conformidade I a XIV; entregar sem envio (XII).
- [X] T031 [US2] Commit e push do lote INTEIRO, por caminho, somente se T029 foi aprovado sem pendência (`_ES`, pasta de backup, changelog, documentos da spec e, se alterado, o glossário); mensagem `feat: versão em espanhol dos relatórios de Financeiro (feature 006)` com o trailer exigido; nunca `git add -A` (XIII d).

### Lote 2: Relatórios Padrões (inclui `OrdemServico_ES_PESOS`)

> Em 2026-12-28: ferramentas estendidas (multilinha/multi-parágrafo, corridas com vários elementos, `-Moeda Pesos`, harness genérico de dados fictícios por tabela). Rascunho: Estoque, Modelo2 e Oficina APROVADOS; `OrdemServico_ES` Os 2 estouros foram resolvidos por decisão do usuário ("C.P.:" e "TOTAL DESC. GENERAL:", glossário v5); lote aprovado e commitado, ver `evidence/lote-padroes.md`.


- [X] T032 [US2] Gate G4 e backup do PT vigente dos 4 arquivos (EstoqueSaldoFamilia, OrdemServico, OrdemServicoModelo2, OrdemServicoOficina; `OrdemServico_Ocean` é de cliente e está FORA, D-04) em `BACKUPS\Relatórios Padrões\`, com as mesmas verificações de T026 (pull `--ff-only`, árvore, rebaseline se o pull trouxer `.rpt`, tamanho e hash idênticos, sem backup não gera).
- [X] T033 [US2] Preparar dados fictícios do lote (EstoqueSaldoFamilia e as 3 variantes de OrdemServico (OrdemServico, Modelo2, Oficina); reutilizar `build-os-testdata.py` e criar o que faltar).
- [X] T034 [US2] Gerar os `_ES` (parâmetros só se a prova T014 permitir; senão registrar PENDENTE e perguntar; subrelatórios conforme a decisão de `duvidas.md`; sem commit). Gerar também `OrdemServico_ES_PESOS.rpt` do PT vigente (não do `_ES`), com a decisão de moeda do G1, SOMENTE depois de conferir a versão da constituição (v1.7.0 ou posterior); se a prova T014 (e) não passou, PARAR e perguntar. `OrdemServico.rpt` fica em Relatórios Padrões, portanto a PESOS é gerada neste lote e não no de Vendas.
- [X] T035 [US2] Validar PT x ES do lote (G5) com dados fictícios, incluindo `OrdemServico_ES_PESOS` (mesmos números, só o símbolo e o formato de moeda mudam), conferir o hash de todos os `.rpt` PT e gravar `evidence/lote-padroes.md`; mesma regra de parada e de PARCIAL de T029.
- [X] T036 [US2] Changelog (uma entrada por `_ES`), conformidade, entrega sem envio.
- [X] T037 [US2] Commit e push do lote inteiro (somente se T035 aprovado sem pendência): `feat: versão em espanhol dos Relatórios Padrões (feature 006)`.

### Lote 3: VENDAS

- [ ] T038 [US2] Gate G4 e backup do PT vigente de VENDAS (Comissao OS 2, Orcamentos 2, Pedidos: `PedidoCliente_NOVO` vigente, Ordens de Servicos 19) em `BACKUPS\VENDAS\<subpasta>\`, com as mesmas verificações de T026.
- [ ] T039 [US2] Preparar dados fictícios do lote: Orçamento, Comissão e Orçamento de cliente (criar; não existem), Pedido (`build-pedido-testdata.py`), Ordens de Serviço (`build-os-testdata.py`).
- [ ] T040 [US2] Gerar os `_ES` de Pedidos (`PedidoCliente_NOVO_ES.rpt`), Comissao OS e Orcamentos; sem commit. Gerar também `Orcamento_ES_PESOS.rpt` do PT vigente (não do `_ES`), com a decisão de moeda do G1, SOMENTE depois de conferir a versão da constituição (v1.7.0 ou posterior); se a prova T014 (e) não passou, PARAR e perguntar.
- [ ] T041 [US2] Gerar `OrdemServicoDocumento_ES.rpt` (base) e validar PT x ES; só depois reaplicar a mesma tabela às 17 variações e a `OrdemServicoCliente`, com a tabela de diferenças de T021 onde os literais divergirem, validando CADA arquivo e conferindo o hash do PT de cada um, um a um (SC-007, SC-008). Nomes `OrdemServicoDocumento_<Agrupamento>_ES.rpt` na mesma pasta.
- [ ] T042 [US2] Validar o lote de Vendas (G5), incluindo `Orcamento_ES_PESOS` (mesmos números, só o símbolo e o formato de moeda mudam; subrelatórios sem caminho provado: PARCIAL até aprovação escrita): `evidence/lote-vendas.md`, hash de TODOS os `.rpt` PT conferido, regra de parada e de PARCIAL de T029 (as OS têm 5 subrelatórios cada; sem caminho provado ficam PARCIAL e o lote só avança com aprovação escrita).
- [ ] T043 [US2] Changelog (uma entrada por `_ES`), conformidade I a XIV, entrega sem envio.
- [ ] T044 [US2] Commit e push do lote INTEIRO de Vendas, somente depois de T042 aprovado para todos os arquivos; pode ser em 2 commits (Pedidos, Comissão e Orçamentos; Ordens de Serviço), ambos somente após a validação completa do lote, por caminho e com o trailer.

---

## Phase 5: User Story 3 — Incluir PedidoCliente_NOVO (P3)

**Objetivo**: `PedidoCliente_NOVO` (feature 005, só em português) recebe o `_ES`; o original `PedidoCliente.rpt` não é traduzido.
**Dependência**: gerado em T040 (lote de Vendas); esta fase só confirma. Não é independente do lote (L1).

- [ ] T045 [US3] Confirmar que `PedidoCliente_NOVO.rpt` está no inventário e na classificação (T009, T012, T013) e que os campos pendentes de `005/evidence/pendencias.md` (ausentes na base) não entram na tradução; "M8 Sistemas" no rodapé é classificado como "manter".
- [ ] T046 [US3] Confirmar que `PedidoCliente_NOVO_ES.rpt` (T040) foi validado com `run-pedido-testdata.ps1` (mesmos números e estrutura) e que o `PedidoCliente_NOVO.rpt` (hash `ABB66BF0…1520`) e o `PedidoCliente.rpt` original (hash `E587264D…2505C`) estão com hash intacto; registrar em `evidence/pedido-novo-es.md` (FR-003, SC-005, SC-008).

---

## Phase 6: Polish e encerramento

- [ ] T047 Revisão de conformidade final (Princípios I a XIV) em `evidence/conformidade.md`, incluindo "versão em espanhol gerada e validada" para todos os GERAIS (30 `_ES` e 2 `_ES_PESOS`; PARCIAL só com aprovação escrita; confirmar que a constituição estava na v1.7.0 ou posterior antes das PESOS) e verificação de que nenhum `.rpt` de cliente, NAO USADO ou REFERENCIAS foi tocado (SC-009).
- [ ] T048 Conferir o hash de todos os `.rpt` PT contra a linha de base (só os `_ES` novos aparecem) e gravar `evidence/hash-depois-final.txt`.
- [ ] T049 [P] Atualizar `..\tools\README.md` e `.specify/memory/glossario-es.md` (versão final aprovada e termos adicionados por aprovação durante os lotes).
- [ ] T050 Commit e push finais dos documentos da spec e do glossário por caminho (`docs: spec, plano, tarefas e evidências da feature 006 (feature 006)`; sem PDFs de dados reais).
- [ ] T051 Registrar pendências remanescentes (subrelatórios, gráficos, parâmetros não traduzidos, `_ES` PARCIAL) em `evidence/pendencias.md` e informar o usuário.

---

## Dependências e ordem

- Setup (1) → Foundational (2) → US1 (3) → **Gate G1 (T020)** → US2 (4) → US3 (5, confirmação) → Polish (6).
- Em US1: T011 e T014 alimentam o gate T018; T019 depois; T020 pára. Em US2: T021 → T022 (confere a v1.7.0) → ferramentas (T023 a T025) → Lote 1 → Lote 2 → Lote 3 (ordem sujeita à aprovação).
- Dentro de cada lote: G4 e backup → dados → gerar → validar (G5) → changelog → commit do lote inteiro. Nenhum commit antes de G5 aprovado.
- US1 é entregável sozinha (MVP). US3 depende de T040.

## Paralelismo

- Fase 1: T003 e T004. Fase 2: T006 e T007 (T005 antes de T006 rodar com dados reais). US1: T009 e T010. US2: T023 e T024.
- Geração dentro de um lote é sequencial por arquivo (mesmos `BACKUPS` e changelog).

## Estratégia

- **MVP = US1** (levantamento somente leitura e proposta de glossário), com parada obrigatória em G1.
- Entrega incremental: um lote por vez; commit e push só com validação aprovada e hashes conferidos (XIII); falha de validação NÃO é commitada e nada do lote é commitado parcialmente.
