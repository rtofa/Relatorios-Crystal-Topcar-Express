# Feature Specification: PedidoCliente_NOVO no padrão do OrdemServicoCliente

**Feature Branch**: `main` (sem branch própria; spec em `specs/005-pedido-cliente-padrao-os`)

**Created**: 2026-12-28

**Status**: Draft

**Input**: User description: "Criar o relatório PedidoCliente_NOVO.rpt, que reproduz o padrão de design e de cálculos do relatório OrdemServicoCliente.rpt" (texto integral no pedido do usuário; resumo em Contexto abaixo).

## Contexto

Um cliente pediu que o relatório de pedidos agrupado por cliente siga o mesmo padrão do relatório de ordens de serviço agrupado por cliente.

| Papel | Arquivo | Regra |
|-------|---------|-------|
| Modelo | `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt` | SOMENTE LEITURA |
| Base | `VENDAS\Pedidos\PedidoCliente.rpt` | Relatório GERAL (Princípio II). NÃO é alterado. |
| Resultado | `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` | Arquivo novo, com backup e hash conforme o Princípio IV |
| Exemplo de saída do modelo | `REFERENCIAS\OrdemServicoCliente_exemplo.pdf` (5 páginas) | Valida SOMENTE estrutura e formato, nunca números |

O que vale como fonte do padrão é o próprio `OrdemServicoCliente.rpt`, lido pelo SDK. O PDF só confirma o que o relatório faz.

## Clarifications

### Session 2026-12-28

- Decisões do usuário no pedido: primeira entrega é SOMENTE LEITURA (levantamento e `duvidas.md`); `PedidoCliente_NOVO.rpt` só é gerado depois da confirmação do usuário; risco de versão do runtime nos clientes ACEITO pelo usuário (ver Assumptions).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento comparativo, somente leitura (Priority: P1)

O usuário recebe, antes de qualquer arquivo ser criado, uma tabela comparando o modelo com o PedidoCliente (campos, fórmulas, parâmetros, grupos, ordenação, filtros, subrelatórios, gráficos), com o equivalente de cada item do modelo na fonte de dados do PedidoCliente, e um arquivo `duvidas.md` com tudo o que depende de decisão dele.

**Why this priority**: sem o levantamento o usuário não consegue decidir o mapeamento, os textos fixos nem as inconsistências, e a criação do arquivo seria um palpite. É também a primeira entrega exigida.

**Independent Test**: conferir que a entrega contém a tabela e o `duvidas.md`, que nenhum `.rpt` foi criado nem alterado (hashes idênticos aos da linha de base) e que cada item do modelo aparece na tabela com um equivalente ou com a marca PENDENTE.

**Acceptance Scenarios**:

1. **Given** o modelo e a base existentes, **When** o levantamento é feito, **Then** toda seção, campo, fórmula, parâmetro, grupo, ordenação, filtro, subrelatório e gráfico do modelo aparece na tabela com o equivalente no PedidoCliente ou PENDENTE.
2. **Given** um item do modelo sem campo equivalente no PedidoCliente, **When** ele é listado, **Then** consta como PENDENTE, sem campo derivado de outro nem inventado.
3. **Given** textos fixos do modelo que citam "Ordem de Serviço", "O.S.", "Veículo" ou "Atendente", **When** o levantamento é entregue, **Then** cada ocorrência está listada com uma proposta e nenhuma foi trocada.
4. **Given** uma inconsistência de formatação do modelo (por exemplo, separador decimal diferente entre campos) ou um campo estranho (o texto "Verdadeiro" no fim da página 1 do PDF), **When** o levantamento é entregue, **Then** consta em `duvidas.md` e não foi corrigido nem replicado.

---

### User Story 2 - Criar PedidoCliente_NOVO.rpt no padrão do modelo (Priority: P2)

Depois da confirmação do usuário sobre o levantamento, é criado `VENDAS\Pedidos\PedidoCliente_NOVO.rpt`, que reproduz o design e os cálculos do modelo usando os dados do PedidoCliente, sem tocar no original.

**Why this priority**: é o resultado final pedido pelo cliente, mas depende das decisões da história 1.

**Independent Test**: abrir o novo relatório pelo motor (x86), executar com dados fictícios e comparar seções, colunas, resumos e totais com o modelo e com o cálculo manual.

**Acceptance Scenarios**:

1. **Given** o levantamento confirmado, **When** o novo relatório é criado, **Then** cada seção, campo e fórmula do modelo tem contrapartida nele ou consta como PENDENTE.
2. **Given** o novo relatório, **When** é aberto pelo motor x86, **Then** abre sem erro e a verificação passa.
3. **Given** dados fictícios com resultado conhecido, **When** o relatório é executado, **Then** os totais (V.C.T., V.V.T., DESC., L.B.$, L.B.%, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., Ticket Médio, Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos e Total Vendas) conferem com o cálculo manual.
4. **Given** o novo relatório, **When** o nome da empresa e o logo são verificados, **Then** não estão fixos e são parametrizáveis como no modelo.
5. **Given** o `PedidoCliente.rpt` original e todos os outros `.rpt`, **When** os hashes são comparados com a linha de base, **Then** são idênticos.

---

### User Story 3 - Registro, conformidade e entrega sem envio (Priority: P3)

O usuário recebe o pacote de entrega: o arquivo novo, o backup confirmado, o changelog, o resultado da validação e a lista do que ficou PENDENTE, para revisar e publicar manualmente.

**Why this priority**: exigência da constituição; sem isso a alteração não é considerada concluída.

**Independent Test**: conferir backup com hash idêntico ao do original, entrada no changelog e ausência de envio a clientes.

**Acceptance Scenarios**:

1. **Given** a criação aprovada, **When** o arquivo é gerado, **Then** existe backup do `PedidoCliente.rpt` com hash idêntico, no caminho de origem espelhado em `BACKUPS`.
2. **Given** a entrega, **When** o changelog é lido, **Then** registra data, arquivo (GERAL), o que foi reproduzido, os PENDENTES e os motivos.
3. **Given** a entrega, **When** ela é apresentada, **Then** nada foi enviado ou sincronizado com clientes; a publicação é manual do usuário.

### Edge Cases

- O modelo usa um campo ou fórmula sem equivalente no PedidoCliente: PENDENTE, sem inventar nem derivar de outro campo.
- O modelo tem subrelatório, gráfico ou parâmetro que o PedidoCliente não suporta ou não tem: aparece no levantamento como PENDENTE ou dúvida, não é omitido em silêncio.
- O PedidoCliente tem conceitos próprios que o modelo não tem (por exemplo, itens de pedido no lugar de veículo): reportados no levantamento; não são removidos nem adaptados sem decisão.
- O texto "Verdadeiro" no fim da página 1 do exemplo e outras inconsistências de formatação do modelo: dúvida registrada; NÃO corrigir e NÃO replicar sem decisão.
- Formatos detalhado e simplificado: reproduzidos somente se existirem no modelo; se existirem, ambos entram no levantamento.
- `PedidoCliente_NOVO.rpt` já existente: parar e perguntar, sem sobrescrever.
- Arquivo base ou modelo bloqueado (aberto no designer): parar e perguntar (Princípio XI).
- Divergência não explicada entre o novo relatório e o cálculo manual: bloqueia a entrega.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A primeira entrega MUST ser SOMENTE LEITURA: levantamento comparativo e `duvidas.md`. Nenhum `.rpt` MUST ser criado ou alterado antes da confirmação do usuário.
- **FR-002**: O levantamento MUST ser uma tabela modelo x PedidoCliente cobrindo campos, fórmulas, parâmetros, grupos, ordenação, filtros, subrelatórios e gráficos, lidos do próprio `OrdemServicoCliente.rpt` e não deduzidos do PDF.
- **FR-003**: Para cada campo e fórmula do modelo, o levantamento MUST indicar o equivalente na fonte de dados do PedidoCliente. Sem equivalente, MUST constar como PENDENTE para o usuário repassar ao pessoal responsável. É PROIBIDO inventar ou derivar dado de outro campo.
- **FR-004**: O levantamento MUST listar os textos fixos do modelo que citam "Ordem de Serviço", "O.S.", "Veículo" ou "Atendente", cada um com uma proposta. O novo relatório MUST NOT trocar esses textos sem decisão do usuário.
- **FR-005**: Inconsistências de formatação do modelo e campos estranhos (inclusive o texto "Verdadeiro" do PDF) MUST ser registrados em `duvidas.md`. MUST NOT ser corrigidos nem replicados sem decisão do usuário.
- **FR-006**: Depois da confirmação, o `PedidoCliente_NOVO.rpt` MUST reproduzir do modelo: seções, cabeçalho e rodapé de página, legenda de siglas, colunas, grupo por cliente com subtotal, totalizadores, formatos detalhado e simplificado (se existirem) e ordenação.
- **FR-007**: O novo relatório MUST reproduzir os resumos mostrados no exemplo: por condição de pagamento (com ranking), por atendente, por situação (com ranking) e resumo geral.
- **FR-008**: O novo relatório MUST reproduzir todas as fórmulas e totais do modelo: V.C.T., V.V.T., DESC., L.B.$, L.B.%, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., Ticket Médio, Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos e Total Vendas, sujeito ao mapeamento (FR-003).
- **FR-009**: Nome da empresa e logo MUST NOT ser fixos no novo relatório; MUST ser parametrizáveis como no modelo.
- **FR-010**: O `PedidoCliente.rpt` original MUST permanecer inalterado, com backup confirmado (existência, tamanho e hash idênticos) em `BACKUPS`, espelhando a pasta de origem, antes de qualquer criação (Princípio IV).
- **FR-011**: Conexões, credenciais e servidores de banco MUST permanecer intocados. Não há acesso a banco; os testes usam dados fictícios (Princípio V).
- **FR-012**: O novo arquivo MUST ser criado em `VENDAS\Pedidos\PedidoCliente_NOVO.rpt`, sem sobrescrever nada. O modelo MUST ser aberto somente leitura.
- **FR-013**: Todos os demais `.rpt` MUST manter hash idêntico ao da linha de base capturada antes do trabalho.
- **FR-014**: Validação MUST incluir: abertura pelo motor em processo x86 sem erro, execução com dados fictícios, conferência dos totais contra cálculo manual e comparação estrutural com o modelo. Divergência não explicada bloqueia a entrega (Princípio VI).
- **FR-015**: A criação MUST ser registrada em `BACKUPS\CHANGELOG.md` com arquivo (GERAL), o que foi reproduzido, os PENDENTES e as decisões do usuário (Princípio VIII).
- **FR-016**: O agente MUST PARAR e perguntar em caso de dúvida, ambiguidade, arquivo bloqueado ou validação que falha (Princípio XI).
- **FR-017**: A entrega MUST ser sem envio a clientes. O commit e o push ao repositório do projeto seguem o Princípio XIII e só ocorrem com a validação aprovada.
- **FR-018**: O exemplo em PDF MUST ser usado somente para validar estrutura e formato; números do PDF MUST NOT ser usados como valor esperado, e o PDF MUST NOT ser commitado (Princípio XIII, f).

### Key Entities

- **Modelo**: `OrdemServicoCliente.rpt`; fonte do padrão de design e de cálculos; somente leitura.
- **Base**: `PedidoCliente.rpt`; fonte de dados e de campos disponíveis; permanece inalterada.
- **Mapeamento**: relação item do modelo → equivalente no PedidoCliente, ou PENDENTE; inclui o texto da proposta quando há texto fixo envolvido.
- **Dúvida**: item que depende de decisão do usuário (texto fixo, inconsistência de formatação, campo estranho, divergência de conceito entre ordem de serviço e pedido).
- **Relatório novo**: `PedidoCliente_NOVO.rpt`; resultado criado após a confirmação.
- **Linha de base**: hashes de todos os `.rpt` antes do trabalho.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: O `PedidoCliente_NOVO.rpt` abre e a verificação com o motor (x86) passa em 100% das tentativas de validação da entrega.
- **SC-002**: 100% das seções, campos e fórmulas do modelo têm contrapartida no novo relatório ou constam como PENDENTE no levantamento; nenhum item fica sem classificação.
- **SC-003**: Com dados fictícios, 100% dos totais e subtotais listados em FR-008 conferem com o cálculo manual.
- **SC-004**: O `PedidoCliente.rpt` original e todos os outros `.rpt` mantêm hash idêntico ao da linha de base (0 arquivos alterados).
- **SC-005**: A primeira entrega contém a tabela e `duvidas.md`, e 0 arquivos `.rpt` foram criados antes da confirmação do usuário.
- **SC-006**: 100% dos textos fixos do modelo citando "Ordem de Serviço", "O.S.", "Veículo" ou "Atendente" estão listados com proposta, e 0 foram trocados sem decisão.
- **SC-007**: Nenhuma conexão, credencial ou servidor de banco aparece alterado na comparação entre o original e o novo relatório.

## Assumptions

- **Risco de runtime aceito**: a versão do runtime do Crystal usada nos clientes não está informada (`TODO(RUNTIME_VERSION)` na constituição). O usuário ACEITA o risco de o arquivo novo não abrir em algum cliente; a verificação é feita com o motor 13.0.33.4485 desta máquina, em x86.
- O relatório é GERAL: todos os clientes usam o mesmo arquivo; a revisão e a publicação são manuais do usuário.
- O padrão do modelo é lido do `.rpt` pelo SDK; o PDF de exemplo apenas confirma estrutura e formato.
- O PedidoCliente tem uma fonte de dados própria, possivelmente com campos diferentes dos do modelo; o que não tiver equivalente é PENDENTE.
- Dados de teste são fictícios, sem acesso a banco.
- **Dependência aberta**: `REFERENCIAS\OrdemServicoCliente_exemplo.pdf` não foi encontrado na pasta `REFERENCIAS` em 2026-12-28 (só há `DRE 012026 Agro AR Jardim v2.pdf` e `Impresso- ExtratoCaixaBanco.pdf`). Sem ele, a validação de estrutura e formato contra o exemplo fica pendente; o usuário precisa colocar o arquivo ou indicar outro caminho.
- **Dependência aberta**: o `OrdemServicoCliente.rpt` aparece como arquivo novo ainda não commitado no repositório (untracked). O usuário decide se ele é commitado antes ou com esta feature; não é alterado pelo agente.
- O diretório da feature é `specs/005-pedido-cliente-padrao-os`; o trabalho acontece na branch `main`.
