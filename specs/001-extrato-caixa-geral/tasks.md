# Tasks: Extrato Caixa/Banco Geral (ExtratoCaixaBanco_NOVO)

**Input**: Documentos de design em `specs/001-extrato-caixa-geral/` (plan.md, spec.md, research.md, data-model.md, quickstart.md)

**Prerequisites**: plan.md (obrigatório), spec.md (obrigatório), research.md, data-model.md, quickstart.md

**Tests**: Não solicitados como testes unitários. A validação exigida pela constituição (Princípio VI) e pela spec (critérios de aceite) está em tarefas explícitas de cada fase.

**Organization**: Tarefas agrupadas por história de usuário (US1 P1, US2 P2, US3 P3).

**Caminhos**: scripts em `C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\` (fora de RELATÓRIOS, Princípio X). Evidências e artefatos em `specs\001-extrato-caixa-geral\`. Relatórios em `RELATÓRIOS\`.

## Formato: `[ID] [P?] [Story] Descrição com caminho`

- **[P]**: pode rodar em paralelo (arquivos diferentes, sem dependência)
- **[Story]**: história de usuário (US1, US2, US3)

## Gates (bloqueiam fases)

- **GATE G1 (FR-008)**: confirmação explícita do usuário com a lista de clientes que usam o relatório geral. Bloqueia TODA tarefa de implementação da Fase 4 (US2) e qualquer criação de `.rpt`.
- **GATE G2 (Princípio VII)**: versão de runtime dos clientes (TODO(RUNTIME_VERSION)). Bloqueia somente a entrega (Fase 6), não o levantamento.
- **GATE G3 (Princípio VI)**: validação com divergência zero. Bloqueia a entrega.

---

## Fase 1: Setup (infraestrutura compartilhada)

**Propósito**: criar a estrutura fora de RELATÓRIOS e as pastas de evidência.

- [X] T001 Criar a pasta `C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\` (fora de RELATÓRIOS, Princípio X)
- [X] T002 [P] Criar a pasta `specs\001-extrato-caixa-geral\evidence\` para saídas de cada execução

---

## Fase 2: Foundational (pré-requisitos bloqueantes)

**Propósito**: funções comuns que TODA execução do SDK usa. Nenhuma abertura de relatório pode ocorrer antes desta fase.

**⚠️ CRÍTICO**: nenhuma tarefa de US1 ou US2 começa antes desta fase.

- [X] T003 Criar `tools\common.ps1` com verificação de bitness: interrompe com erro se `[IntPtr]::Size -ne 4` (processo não x86). Principal: Constitution VII, bitness
- [X] T004 Em `tools\common.ps1`, adicionar carregamento do motor `CrystalDecisions.CrystalReports.Engine.dll` por caminho parametrizado (versão de motor 13.0.33.4485). O caminho NÃO fica fixo no código
- [X] T005 Em `tools\common.ps1`, adicionar função de hash SHA-256 de arquivo (usada para provar que `.rpt` não mudou). Campo: `Relatório (.rpt).hash_sha256` em `data-model.md`
- [X] T006 Em `tools\common.ps1`, adicionar função de abertura somente leitura: `ReportDocument.Load(caminho, OpenReportMethod.OpenReportByTempCopy)`. Nenhuma função de gravação (`ExportToDisk` de .rpt, `SaveAs`) é exposta. Campo: `Relatório (.rpt).caminho` em `data-model.md`

**Checkpoint**: funções comuns prontas. Fases 3 em diante podem começar.

---

## Fase 3: User Story 1 — Levantamento de correspondência (Prioridade P1) 🎯 MVP

**Objetivo**: tabela que liga cada elemento do PDF a um campo equivalente ou a PENDENTE. Sem alterar nenhum `.rpt`.

**Teste independente**: a tabela contém 100% dos elementos do PDF, e o hash de `ExtratoCaixaBanco.rpt` e `PedidoCliente.rpt` é o mesmo antes e depois.

### Primeiro teste (leitura) — primeira tarefa do levantamento

- [X] T007 [US1] Criar `tools\first-test.ps1`: abre `RELATÓRIOS\VENDAS\Pedidos\PedidoCliente.rpt` (arquivo geral, Relatório.tipo = geral) com `OpenReportByTempCopy`, sem salvar. Registra em `specs\001-extrato-caixa-geral\evidence\first-test.md`: se carrega sem erro, versão de relatório informada, e hash antes e depois. Campos: `Relatório (.rpt).tipo`, `Relatório (.rpt).hash_sha256`, `Resultado da validação.abre_sem_erro`
- [X] T008 [US1] Executar `first-test.ps1` em processo x86. Se o processo não for x86, PARAR (T003 interrompe). Resultado em `specs\001-extrato-caixa-geral\evidence\first-test.md`

### Inspeção do relatório base (somente leitura)

- [X] T009 [US1] Criar `tools\inspect-rpt.ps1`: lista campos, fórmulas, parâmetros, seções e a variável da logo de `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt`. Para cada item, registra `Campo ou fórmula do relatório base.origem` (campo_banco, formula, parametro, variavel) e `secao` (cabeçalho, grupo, detalhe, rodapé). Saída em `specs\001-extrato-caixa-geral\evidence\inspect-ExtratoCaixaBanco.md`
- [X] T010 [US1] Executar `inspect-rpt.ps1` sobre `ExtratoCaixaBanco.rpt` e verificar que o hash permanece igual antes e depois (`Relatório (.rpt).hash_sha256`)

### Leitura do PDF de referência (somente leitura, pypdf já instalado)

- [X] T011 [P] [US1] Criar `tools\read-pdf-reference.py`: extrai o texto de `RELATÓRIOS\REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` (10 páginas) para a conta "2 - CAIXA" somente. Saída em `specs\001-extrato-caixa-geral\evidence\pdf-elementos.md`, com elemento, título, agrupamento, subtotal, saldo inicial, saldo acumulado, cabeçalho, rodapé. Campo: `Linha da tabela de correspondência.elemento_pdf`
- [X] T012 [US1] Conferir visualmente na página 1 do PDF a ordem das colunas "Valor Saída" e "Valor Entrada". Registrar o resultado em `specs\001-extrato-caixa-geral\evidence\pdf-elementos.md` (a extração de texto não preserva a posição)

### Tabela de correspondência e pendências

- [X] T013 [US1] Criar `specs\001-extrato-caixa-geral\mapeamento.md` com a tabela de correspondência: uma linha por elemento do PDF, com `Linha da tabela de correspondência.elemento_pdf`, `descricao_pdf`, `exemplo_pdf`, e `campo_equivalente` (campo do base ou PENDENTE). Nenhum PENDENTE é preenchido com dado substituto ou derivado de outra coluna (FR-004)
- [X] T014 [US1] Criar `specs\001-extrato-caixa-geral\pendencias.md` com cada PENDENTE: `Linha da tabela de correspondência.nome_sugerido` e `exemplo_pdf`. Incluir o nome da empresa: sem campo no banco, fica PENDENTE (FR-007)
- [X] T015 [US1] Verificar em `mapeamento.md` que nenhum `campo_equivalente` foi derivado de outra coluna (regra de `data-model.md`)

### Verificação e checkpoint

- [X] T016 [US1] Criar `specs\001-extrato-caixa-geral\evidence\hash-check.md` com hash antes e depois de `ExtratoCaixaBanco.rpt` e `PedidoCliente.rpt` (`Relatório (.rpt).hash_sha256`). Ambos devem estar inalterados (SC-003)

**Checkpoint US1**: a tabela e as pendências estão prontas. Apresentar ao usuário e aguardar revisão. Não avançar para a Fase 4 sem G1.

---

## Fase 4: User Story 2 — Relatório geral novo com layout de referência (Prioridade P2)

**Objetivo**: criar `ExtratoCaixaBanco_NOVO.rpt` com os itens que têm campo equivalente.

**Teste independente**: PDF exportado com período 01/12/2026–17/12/2026 e conta "2 - CAIXA" tem as colunas, títulos, agrupamentos e subtotais da referência, exceto PENDENTES; valores de entrada, saída e saldo acumulado batem com o base.

**⚠️ GATE G1**: NENHUMA tarefa desta fase começa antes da confirmação.

### Confirmação (gate)

- [X] T017 [US2] GATE G1: obter confirmação explícita do usuário com a lista de clientes que usam o relatório geral. Registrar em `specs\001-extrato-caixa-geral\evidence\confirmacao.md` (data, clientes, confirmação). Sem este arquivo, as tarefas T018 em diante não rodam. Registrado em 2026-12-18: lista dispensada (todos os clientes usam o mesmo arquivo); a implementação ainda aguarda Q1–Q4 e a ordem do usuário

### Backup e criação (somente após G1)

- [X] T018 [US2] Criar `tools\backup-rpt.ps1`: copia `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt` para `BACKUPS\ExtratoCaixaBanco_<AAAAMMDD-HHMM>.rpt` e confirma hash igual. Campo: `Relatório (.rpt).hash_sha256`. Feito em 2026-12-21: `BACKUPS\ExtratoCaixaBanco_20261221-0823.rpt` (hash idêntico). Também `ExtratoCaixaBanco_NOVO_20261221-0841.rpt` antes de sobrescrever o NOVO
- [X] T019 [US2] Criar `tools\create-new-report.ps1`: copia o base para `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO.rpt` e confirma que o hash é igual ao do base. Campo: `Relatório (.rpt).tipo` = geral. Feito em 2026-12-21: cópia com hash idêntico ao base (`73A59A34…D0B0D0`)
- [X] T020 [US2] Registrar a criação no `BACKUPS\CHANGELOG.md` com data, arquivo geral, base, campos implementados, PENDENTES e motivo. Campo: `Entrada do changelog.tipo` = geral. Feito: `BACKUPS\CHANGELOG.md` (criação e alterações de layout)

### Implementação (somente após G1)

- [X] T021 [US2] Criar `tools\implement-layout.ps1`: implementa no `ExtratoCaixaBanco_NOVO.rpt` somente os elementos com `campo_equivalente` em `mapeamento.md`. Campo: `Linha da tabela de correspondência.campo_equivalente`. Feito: `tools\implement-layout.ps1` (RAS, x86). Log objeto a objeto em `evidence\implement-layout-log.md`
- [X] T022 [US2] Em `implement-layout.ps1`, manter a conexão original: nenhuma alteração de servidor, banco ou credencial. Verificar com diff antes/depois. Campo: `Relatório (.rpt).conexao` (somente leitura). Feito: assinatura de conexões/tabelas/fórmulas idêntica antes e depois (script aborta se mudar) e `evidence\validate-open.md`
- [X] T023 [US2] Em `implement-layout.ps1`, colunas PENDENTES: título mantido, coluna vazia, sem palavra "PENDENTE" impressa. Campo: `Linha da tabela de correspondência.status_impressao`. Feito: o mapeamento tem 0 itens PENDENTE, então não há coluna vazia; nenhuma palavra "PENDENTE" é impressa
- [X] T024 [US2] Em `implement-layout.ps1`, a logo vem da variável existente de cada cliente, sem mudar a posição (Clarifications, pergunta 1). Feito: `Logotipo1` ({Imagens.Logotipo}) só mudou de posição, conforme o PDF; condição "só página 1" preservada
- [X] T025 [US2] Em `implement-layout.ps1`, saldo inicial usa a mesma regra do base (FR-012, Clarifications, pergunta 3). Feito: `{@SaldoAnterior}`/`{@ValorSaldoAnterior}` sem alteração; só rótulo e fonte mudaram

### Validação (Princípio VI)

- [X] T026 [US2] Criar `tools\validate-open.ps1`: abre `ExtratoCaixaBanco_NOVO.rpt` no motor (x86) e registra se abre sem erro. Campo: `Resultado da validação.abre_sem_erro`. Feito: `tools\validate-open.ps1` → `evidence\validate-open.md` (abre sem erro; conexões, tabelas, 17 fórmulas e 0 parâmetros iguais ao base)
- [X] T027 [US2] Criar `tools\export-pdf.ps1`: exporta PDF do base e do novo com período `01/12/2026 a 17/12/2026` e conta `2 - CAIXA`. A fonte é ADO.NET (XML) e o relatório não tem parâmetros: o script monta um `DataSet` de teste com as tabelas `extrato_caixa` e `Imagens` e define as fórmulas `{@DataInicio}` e `{@DataFim}` (ver `research.md`, R8). Campos: `Parâmetro.valor_teste`, `Resultado da validação.periodo`, `Resultado da validação.conta`. Feito: `tools\export-pdf.ps1` (usa `run-with-testdata.ps1`; DataSet de teste com os 43 lançamentos da conta 2 + contas 3 e 6 sem movimento). PDFs em `evidence\pdf-validacao\`
- [X] T028 [US2] Comparar colunas, títulos, agrupamentos e subtotais do PDF novo com a referência, exceto PENDENTES. Registrar em `specs\001-extrato-caixa-geral\evidence\comparacao-layout.md` (SC-004). Feito: `tools\compare-pdf-structure.py` → `evidence\comparacao-layout.md` (0 divergências; o mesmo script aplicado ao PDF do base diverge em 15 pontos, prova de que o comparador detecta diferenças)
- [X] T029 [US2] Criar `tools\compare-values.ps1`: compara entrada, saída e saldo acumulado do novo com o base para os mesmos lançamentos. Divergência zero. Campo: `Resultado da validação.divergencias`. Saída em `specs\001-extrato-caixa-geral\evidence\comparacao-valores.md` (SC-005). Feito: `tools\compare-values.py` (Python, não PowerShell) → `evidence\comparacao-valores.md` (0 divergências em entrada, saída e saldo acumulado; subtotais/totais do base têm as colunas trocadas, risco O1 confirmado e corrigido no novo)
- [X] T030 [US2] Verificar que `ExtratoCaixaBanco.rpt` mantém o hash original após toda a fase (SC-003). Campo: `Relatório (.rpt).hash_sha256`. Feito: hash do base idêntico após toda a fase; nenhum outro arquivo do projeto mudou (conferido contra `evidence\research\baseline-files.json`)
- [X] T031 [US2] Verificar no PDF impresso que a palavra "PENDENTE" não aparece. Campo: `Linha da tabela de correspondência.status_impressao`. Feito: `PENDENTE` ausente do PDF novo (seção 5 de `comparacao-layout.md`)

**Checkpoint US2**: `ExtratoCaixaBanco_NOVO.rpt` existe, abre sem erro e tem divergência zero. Não entregar antes de G2 e G3.

---

## Fase 5: User Story 3 — Identidade visual parametrizável (Prioridade P3)

**Objetivo**: nenhum dado de cabeçalho da AgroAr fixo no novo relatório.

**Teste independente**: inspeção do `ExtratoCaixaBanco_NOVO.rpt` não encontra nome, logo ou cabeçalho da AgroAr fixo.

- [X] T032 [US3] Executar `inspect-rpt.ps1` sobre `ExtratoCaixaBanco_NOVO.rpt` e registrar em `specs\001-extrato-caixa-geral\evidence\inspect-NOVO.md`: não há texto fixo "AGROAR ASSISTENCIA TECNICA LTDA", nem imagem fixa de logo. Campo: `Campo ou fórmula do relatório base.origem` Feito: `evidence\inspect-NOVO.md`; nenhum texto ou imagem fixa de cliente
- [X] T033 [US3] Verificar que o nome da empresa vem de campo do banco. Se não houver campo, o item está em `pendencias.md` (T014) e não é impresso fixo. Campo: `Linha da tabela de correspondência.campo_equivalente` Feito com divergência: nome vem da fórmula `{@Empresa}` (padrão Q1), não de campo do banco; aguarda decisão do usuário
- [X] T034 [US3] Confirmar que a logo continua vindo da variável existente de cada cliente, com a posição preservada (T024). Registrar em `inspect-NOVO.md` Feito: `Logotipo1` em `{Imagens.Logotipo}`, só página 1, posição conforme o PDF

**Checkpoint US3**: nenhuma identidade visual fixa no novo relatório.

---

## Fase 6: Entrega e polimento (cross-cutting)

**Propósito**: entrega para revisão, sem envio aos clientes (Princípio XII).

**⚠️ GATE G2**: versão de runtime dos clientes (TODO(RUNTIME_VERSION)). Sem ela, a entrega fica bloqueada.

- [X] T035 [P] Registrar em `specs\001-extrato-caixa-geral\evidence\runtime-clientes.md` a versão de runtime dos clientes. Enquanto não informada, a entrega está bloqueada (G2). Campo: constituição, Princípio VII Registrado em `runtime-clientes.md`: não informado, G2 dispensado pelo usuário
- [X] T036 [P] Criar `tools\README.md`: como executar cada script, em processo x86, sem caminhos de instalação dentro dos princípios Feito: `tools\README.md`
- [X] T037 Executar a validação completa de `quickstart.md` (Etapas 0 a 6). Gravar resultado em `specs\001-extrato-caixa-geral\evidence\quickstart-resultado.md` Feito: `evidence\quickstart-resultado.md`
- [X] T038 Montar o pacote de entrega para revisão: `ExtratoCaixaBanco_NOVO.rpt`, entrada do changelog e resultado da validação. Indicar que é relatório geral (Princípio XII). Não enviar nada aos clientes. G3 precisa estar atendido Feito: `evidence\pacote-entrega.md` (G3 atendido; G2 dispensado)

---

## Dependências e ordem de execução

### Dependências entre fases

- **Setup (Fase 1)**: sem dependências
- **Foundational (Fase 2)**: depende de Setup. BLOQUEIA US1 e US2
- **US1 (Fase 3)**: depende de Foundational. Não depende de gates (somente leitura)
- **US2 (Fase 4)**: depende de US1 (mapeamento pronto) E do GATE G1. BLOQUEADA até confirmação
- **US3 (Fase 5)**: depende de US2 (relatório criado)
- **Polimento (Fase 6)**: depende de US2 e US3. G2 e G3 bloqueiam a entrega

### Dependências dentro de cada história

- US1: T007→T008 (primeiro teste antes de qualquer outra coisa); T009→T010; T011 e T009 em paralelo; T013 depende de T011, T012 e T009; T014 depende de T013; T016 por último
- US2: T017 (G1) antes de tudo; T018, T019, T020 antes de T021; T021→T022→T023→T024→T025; T026 antes de T027; T027 antes de T028 e T029; T030 e T031 por último

### Oportunidades de paralelismo

- T002 em paralelo com T001 (pastas diferentes)
- T003 a T006 são sequenciais: todos alteram o mesmo arquivo `tools\common.ps1`
- T011 em paralelo com T009 (arquivos diferentes)
- T035 e T036 em paralelo na Fase 6

---

## Exemplo de paralelismo: US1

```text
# Em paralelo (arquivos diferentes):
T009 inspect-rpt.ps1 sobre ExtratoCaixaBanco.rpt
T011 read-pdf-reference.py sobre o PDF de referência
```

---

## Estratégia de implementação

### MVP primeiro (somente US1)

1. Fase 1: Setup
2. Fase 2: Foundational (bitness, leitura somente)
3. Fase 3: US1, incluindo o primeiro teste em `PedidoCliente.rpt`
4. **PARAR e VALIDAR**: revisar `mapeamento.md` e `pendencias.md` com o usuário
5. Só depois, com G1, seguir para US2

### Entrega incremental

1. Setup + Foundational → base pronta
2. US1 → levantamento, sem risco (somente leitura)
3. G1 → US2 → relatório novo criado e validado
4. US3 → identidade visual verificada
5. G2 + G3 → entrega para revisão

---

## Notas

- O levantamento (US1) é somente leitura. Nenhum `.rpt` é criado ou alterado nele
- Os scripts ficam em `tools\`, fora de RELATÓRIOS. Dentro de RELATÓRIOS, só o `.rpt` novo e o changelog
- Cada tarefa que altera arquivo gera entrada no `BACKUPS\CHANGELOG.md` (Princípio VIII)
- Pare em qualquer checkpoint para validar a história de forma independente
