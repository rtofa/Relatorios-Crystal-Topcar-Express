# Feature Specification: Extrato Caixa/Banco Geral (ExtratoCaixaBanco_NOVO)

**Feature Branch**: N/A (diretório não é repositório git)

**Created**: 2026-12-18

**Status**: Draft

**Input**: User description: "Criar um novo relatório geral, ExtratoCaixaBanco_NOVO.rpt, na pasta RELATÓRIOS, com o layout do PDF de referência em REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf (extrato caixa/banco da AgroAr). Não alterar ExtratoCaixaBanco.rpt."

## Clarifications

### Session 2026-12-18

- Q: Onde a logo de cada cliente deve ser informada, já que o relatório geral precisa servir a todos sem logo fixa? → A: Já existe uma variável que traz a logo de cada cliente, já posicionada corretamente no relatório. Não deve ser alterada nem reposicionada.
- Q: Quando um item do PDF estiver PENDENTE, ele deve sumir do relatório novo, aparecer como coluna vazia ou aparecer com a palavra "PENDENTE" impressa? → A: Coluna vazia, mantendo o título, para o layout ficar igual à referência. A palavra "PENDENTE" NÃO DEVE ser impressa.
- Q: No período 01/12/2026 a 17/12/2026, o saldo inicial do novo relatório deve seguir exatamente a regra do relatório atual, ou deve ser calculado de outra forma? → A: Mesma regra do relatório atual, sem regra nova.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento de correspondência de layout (Priority: P1)

O responsável precisa saber, antes de qualquer alteração, quais elementos do PDF de referência
(colunas, títulos, agrupamentos, subtotais, saldo inicial, saldo acumulado, cabeçalho e rodapé)
já existem como campo ou fórmula no relatório atual `ExtratoCaixaBanco.rpt`, e quais estão
PENDENTES.

**Why this priority**: Sem esse levantamento não é possível saber o que pode ser implementado com
os dados existentes. Também evita que dados sejam inventados ou derivados de outra coluna.

**Independent Test**: Gerar a tabela de correspondência e verificar que todo elemento do PDF
aparece como "campo equivalente" ou "PENDENTE", sem nenhum arquivo .rpt alterado.

**Acceptance Scenarios**:

1. **Given** o PDF de referência e o `ExtratoCaixaBanco.rpt` atual, **When** o levantamento é
   concluído, **Then** cada elemento do PDF aparece na tabela com um campo equivalente ou como
   PENDENTE.
2. **Given** um elemento do PDF sem campo equivalente, **When** a tabela é gerada, **Then** o
   item aparece como PENDENTE com o nome sugerido do campo e um exemplo do PDF, sem substituição
   por outro dado nem derivação de outra coluna.
3. **Given** o levantamento concluído, **When** os arquivos do projeto são verificados,
   **Then** nenhum arquivo .rpt foi criado, alterado ou excluído.

---

### User Story 2 - Relatório geral novo com layout de referência (Priority: P2)

O usuário precisa de um novo relatório geral `ExtratoCaixaBanco_NOVO.rpt` na raiz de
RELATÓRIOS, com o layout do PDF de referência, usando somente os campos já disponíveis no relatório
atual. O relatório atual continua em uso pela WR (Auto Pena) e não é alterado.

**Why this priority**: É o entregável principal, mas só pode ser implementado após o levantamento
e a confirmação do usuário, porque o relatório é geral e afeta todos os clientes.

**Independent Test**: Executar o novo relatório com período 01/12/2026 a 17/12/2026 e conta
"2 - CAIXA" e comparar o PDF exportado com a referência.

**Acceptance Scenarios**:

1. **Given** a confirmação explícita do usuário após o levantamento, **When** o relatório é
   implementado, **Then** somente os itens com campo equivalente são implementados em
   `ExtratoCaixaBanco_NOVO.rpt`.
2. **Given** o novo relatório, **When** é executado com período 01/12/2026 a 17/12/2026 e conta
   "2 - CAIXA", **Then** o PDF tem as mesmas colunas, títulos, agrupamentos e subtotais da
   referência, exceto os itens PENDENTES.
3. **Given** o novo relatório e o relatório atual executados para os mesmos lançamentos, **When**
   os valores são comparados, **Then** entrada, saída e saldo acumulado são iguais.

---

### User Story 3 - Identidade visual parametrizável (Priority: P3)

O nome da empresa e a logo não podem ficar fixos com dados da AgroAr. O nome deve vir de um campo
do banco e a logo deve ser parametrizável por cliente. Quando não houver campo ou parâmetro para
isso, o item fica PENDENTE.

**Why this priority**: Como o relatório é geral, dados fixos de uma empresa apareceriam para todos
os clientes. Esse item é segundo em importância porque a identidade pode ser tratada após o layout.

**Independent Test**: Verificar que o novo relatório não contém texto fixo de nome, logo ou cabeçalho
da AgroAr, e que o nome da empresa vem de campo do banco ou está listado como PENDENTE.

**Acceptance Scenarios**:

1. **Given** o novo relatório, **When** é inspecionado, **Then** não há nome, logo nem dado de
   cabeçalho da AgroAr fixo no layout.
2. **Given** não existe campo de banco para o nome da empresa, **When** o levantamento é feito,
   **Then** o item aparece como PENDENTE.

---

### Edge Cases

- O PDF de referência tem um elemento sem campo equivalente no relatório atual: fica PENDENTE e não
  é substituído.
- A logo ou o nome da empresa não tem campo no banco: fica PENDENTE.
- O relatório atual é aberto ou alterado durante o trabalho: a tarefa é interrompida e o usuário é
  avisado (Princípio XI da constituição).
- O relatório geral é confirmado sem a lista de clientes que o usam: a implementação não começa.
- A validação com dados de teste apresenta divergência não explicada: a entrega fica bloqueada.
- O novo relatório não abre na versão de runtime usada pelos clientes: a entrega fica bloqueada
  até que a versão seja definida (TODO(RUNTIME_VERSION) na constituição).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema DEVE produzir o relatório `ExtratoCaixaBanco_NOVO.rpt` na raiz de
  RELATÓRIOS, como relatório geral.
- **FR-002**: O sistema NÃO DEVE criar, alterar ou excluir `ExtratoCaixaBanco.rpt` nem qualquer
  outro relatório ou arquivo de cliente nesta funcionalidade.
- **FR-003**: O levantamento DEVE gerar uma tabela que relacione cada elemento do PDF de referência
  (coluna, título, agrupamento, subtotal, saldo inicial, saldo acumulado, cabeçalho, rodapé) a um
  campo equivalente do relatório atual ou a PENDENTE.
- **FR-004**: Elementos sem campo equivalente DEVEM ser listados como PENDENTE, com o nome sugerido
  do campo e um exemplo extraído do PDF. NÃO DEVEM ser substituídos por outro dado nem derivados de
  outra coluna. No relatório impresso, a coluna DEVE aparecer com o título e ficar vazia; a palavra
  "PENDENTE" NÃO DEVE ser impressa.
- **FR-005**: O novo relatório DEVE usar somente campos e fórmulas já existentes no relatório
  atual. NÃO DEVE criar campos novos de banco.
- **FR-006**: O novo relatório DEVE manter a conexão original do relatório atual. Credenciais,
  servidor e conexões NÃO DEVEM ser alterados.
- **FR-007**: O nome da empresa DEVE vir de campo do banco. A logo DEVE vir da variável já existente
  que traz a logo de cada cliente, mantida na posição atual, sem alteração. Nenhum dado de cabeçalho
  da AgroAr DEVE ficar fixo. Se não houver campo para o nome da empresa, o item DEVE ser listado
  como PENDENTE.
- **FR-008**: A implementação (segunda entrega) NÃO DEVE começar antes da confirmação explícita do
  usuário, apresentada com a lista de clientes que usam o relatório geral.
- **FR-009**: Toda criação do novo relatório DEVE ser registrada em `BACKUPS\CHANGELOG.md` com data,
  arquivo (geral), seção/campo, valor anterior, valor novo e motivo.
- **FR-010**: O novo relatório DEVE abrir sem erro na versão de runtime do SAP Crystal Reports usada
  na máquina e, quando definida, na versão dos clientes.
- **FR-011**: A validação DEVE comparar o novo relatório com o relatório atual usando o mesmo período
  e conta, e DEVE bloquear a entrega se houver divergência não explicada.
- **FR-012**: O saldo inicial do novo relatório DEVE seguir a mesma regra do relatório atual. Nenhuma
  regra nova de saldo inicial DEVE ser criada.

### Key Entities

- **Relatório geral novo (ExtratoCaixaBanco_NOVO.rpt)**: relatório com o layout de referência,
  usado por todos os clientes após confirmação.
- **Relatório base (ExtratoCaixaBanco.rpt)**: relatório atual, em uso pela WR (Auto Pena). Serve
  apenas como fonte de campos, fórmulas e para comparação. Não é alterado.
- **Elemento do layout de referência**: coluna, título, agrupamento, subtotal, saldo inicial, saldo
  acumulado, cabeçalho ou rodapé do PDF.
- **Lista de pendências**: itens PENDENTES, com nome sugerido de campo e exemplo do PDF, para o
  responsável adicionar ao banco.
- **Clientes do relatório geral**: lista de clientes que usam o relatório geral. Deve ser
  apresentada ao usuário antes da confirmação.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos elementos do PDF de referência aparecem na tabela de correspondência, como
  campo equivalente ou PENDENTE.
- **SC-002**: 0 itens PENDENTES são preenchidos com dado substituto ou derivado de outra coluna.
- **SC-003**: O relatório atual `ExtratoCaixaBanco.rpt` permanece idêntico ao original, verificado
  por hash antes e depois da tarefa.
- **SC-004**: Com período 01/12/2026 a 17/12/2026 e conta "2 - CAIXA", o PDF do novo relatório tem as
  mesmas colunas, títulos, agrupamentos e subtotais da referência, exceto os itens PENDENTES.
- **SC-005**: Entrada, saída e saldo acumulado do novo relatório são iguais aos do relatório atual
  para os mesmos lançamentos.
- **SC-006**: O novo relatório não contém nome, logo ou dado de cabeçalho da AgroAr fixo.

## Assumptions

- O PDF `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` é a referência oficial do layout.
- O `ExtratoCaixaBanco.rpt` atual tem acesso ao banco e aos campos usados nos lançamentos de caixa e
  banco. A existência de campos equivalentes será confirmada no levantamento.
- O nome da empresa pode não ter campo no banco. Nesse caso fica PENDENTE. A logo já é fornecida
  por variável existente de cada cliente (ver Clarifications).
- A conta de teste é "2 - CAIXA" e o período de teste é 01/12/2026 a 17/12/2026.
- O envio do novo relatório aos clientes é feito manualmente pelo usuário, fora deste fluxo.
- A leitura visual do PDF e a abertura do .rpt dependem de ferramentas instaladas nesta máquina
  (SDK do SAP Crystal Reports e leitor de PDF); a disponibilidade delas é verificada na execução.
