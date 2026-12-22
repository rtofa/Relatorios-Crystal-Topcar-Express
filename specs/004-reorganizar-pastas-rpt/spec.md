# Feature Specification: Reorganizar os .rpt da raiz em pastas por módulo e tipo

**Feature Branch**: `004-reorganizar-pastas-rpt`

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "Reorganizar os arquivos .rpt da raiz de RELATÓRIOS em pastas por módulo e tipo de relatório do sistema. Esta tarefa só move arquivos. Nenhum conteúdo de .rpt é alterado e nenhum arquivo é renomeado."

## Clarifications

### Session 2026-12-22

- Decisões do usuário após o levantamento: os 4 arquivos fora de VENDAS/FINANCEIRO vão para a nova pasta `Relatórios Padrões` (GERAL, via emenda v1.4.0); referências: só documentos vivos (evidence e entradas antigas do changelog ficam como registro histórico, com tabela origem→destino no changelog novo).

- Pré-requisitos conferidos: feature 003 concluída (0 tarefas pendentes); constituição v1.3.0 gravada (classificação GERAL/CLIENTE por pasta, listas explícitas, backup com estrutura de origem, exceção do Princípio X para reorganização, validação de movimentação no Princípio VI); nenhum designer aberto.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento e mapa de destino, sem mover nada (Priority: P1)

O responsável quer ver, para cada `.rpt` da raiz (31 hoje), o título do relatório, o hash, o destino proposto e o grau de certeza, mais a lista de todos os arquivos do projeto que citam caminhos de `.rpt` e precisarão ser atualizados. Só depois de aprovar o mapa algo é movido.

**Why this priority**: é a parada obrigatória antes de qualquer movimentação; um destino errado espalharia relatórios gerais em pasta errada.

**Independent Test**: após a entrega, a raiz continua com os mesmos 31 `.rpt` com os mesmos hashes e a tabela cobre 100% deles.

**Acceptance Scenarios**:

1. **Given** os `.rpt` da raiz, **When** o levantamento é feito, **Then** cada arquivo aparece com título (lido do conteúdo), hash, destino proposto e certeza (alta/média/baixa) e nada foi movido, criado ou alterado em `RELATÓRIOS`.
2. **Given** OrdemServico, OrdemServicoModelo2, OrdemServicoOficina e EstoqueSaldoFamilia, **When** o mapa é montado, **Then** eles aparecem como "A CONFIRMAR" com a evidência (título/conteúdo) e a sugestão, sem destino definitivo.
3. **Given** os arquivos do projeto, **When** o levantamento de referências é feito, **Then** cada arquivo que cita caminho de `.rpt` (specs, evidence, changelog, baseline, CLAUDE.md, constituição) é listado com a quantidade de citações.

---

### User Story 2 - Mover os relatórios aprovados com garantia de integridade (Priority: P2)

Aprovado o mapa, os `.rpt` são movidos (não copiados) para `VENDAS\...` e `FINANCEIRO\...`, com backup completo antes, hash idêntico depois e abertura de cada arquivo sem erro.

**Why this priority**: entrega o valor (pastas organizadas) mantendo a garantia de que nenhum relatório mudou.

**Independent Test**: raiz sem `.rpt`; cada arquivo em exatamente um destino; hash igual ao registrado antes; todos abrem sem erro.

**Acceptance Scenarios**:

1. **Given** o mapa aprovado, **When** a movimentação começa, **Then** existe backup de todos os `.rpt` da raiz em `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>` com hash conferido arquivo a arquivo; sem backup completo nada é movido.
2. **Given** o backup confirmado, **When** os arquivos são movidos, **Then** só são criadas as pastas que recebem arquivo e nenhum arquivo é copiado, renomeado ou apagado.
3. **Given** os arquivos movidos, **When** os hashes são conferidos, **Then** todos são idênticos aos de antes; qualquer diferença interrompe a tarefa.
4. **Given** os arquivos movidos, **When** cada um é aberto com o SDK em x86, somente leitura, sem salvar, **Then** o resultado (carrega ou não) fica registrado por arquivo.

---

### User Story 3 - Referências e changelog atualizados (Priority: P3)

Os caminhos citados em specs, evidence, changelog, baseline, CLAUDE.md e constituição passam a apontar para os novos locais, e cada arquivo movido tem entrada no changelog.

**Why this priority**: sem isso a documentação aponta para caminhos que não existem mais, mas o relatório em si já está seguro.

**Independent Test**: nenhuma citação de caminho antigo de `.rpt` sobra nos arquivos listados; changelog tem uma entrada por arquivo movido.

**Acceptance Scenarios**:

1. **Given** os arquivos do levantamento, **When** os caminhos são atualizados, **Then** só o caminho do `.rpt` muda; o restante do texto de cada arquivo permanece igual.
2. **Given** a movimentação concluída, **When** o changelog é lido, **Then** há uma entrada por arquivo com data, origem, destino, hash antes e depois, classificação GERAL e resultado da abertura.

### Edge Cases

- Arquivo da raiz que não consta no mapa do usuário: marcar "NÃO CLASSIFICADO", parar e perguntar (Princípio II).
- Hash diferente após a movimentação, ou falha ao mover: interromper, não prosseguir para os demais, reportar o estado exato (o que já foi movido).
- Arquivo bloqueado (aberto no designer) ou designer aberto na hora da movimentação: parar e pedir para fechar.
- Já existe arquivo com o mesmo nome no destino: parar; nunca sobrescrever.
- Arquivo que não abre depois de movido com hash idêntico: reportar; não é causa de reversão automática (conteúdo é idêntico ao original), a decisão é do usuário.
- Citações de caminho em scripts de `tools` (fora de `RELATÓRIOS`) que assumem os `.rpt` na raiz: reportar a lista; não alterar (a exceção do Princípio X cobre só specs, evidence, changelog e CLAUDE.md).
- Backups antigos em `BACKUPS\` e pastas de cliente, NAO USADO, REFERENCIAS: não movidos nem alterados.
- Baseline de hashes de features anteriores usa caminhos relativos da raiz: precisa de atualização de caminho sem alterar os hashes.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O levantamento DEVE listar, para cada `.rpt` da raiz, título lido do conteúdo, SHA-256, destino proposto e grau de certeza (alta/média/baixa), sem mover, criar ou alterar nada em `RELATÓRIOS`.
- **FR-002**: O mapa DEVE seguir o mapeamento proposto pelo usuário; OrdemServico, OrdemServicoModelo2, OrdemServicoOficina e EstoqueSaldoFamilia DEVEM ficar "A CONFIRMAR" com evidência, até decisão do usuário.
- **FR-003**: O levantamento DEVE listar todos os arquivos do projeto que citam caminhos de `.rpt` (specs, evidence, changelog, baseline, CLAUDE.md, constituição) e quantas citações cada um tem, e separar os que estão fora de `RELATÓRIOS` (ex.: scripts em `tools`).
- **FR-004**: A movimentação NÃO DEVE começar sem aprovação explícita do mapa pelo usuário.
- **FR-005**: Antes de mover, DEVE existir backup de todos os `.rpt` da raiz em `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>` com existência, tamanho e hash idênticos conferidos por arquivo.
- **FR-006**: Os arquivos DEVEM ser movidos (não copiados) para o destino aprovado, sem alteração de conteúdo e sem renomear.
- **FR-007**: Só DEVEM ser criadas as pastas que receberem arquivo, dentro da estrutura `VENDAS\{Orcamentos, Ordens de Servicos, Pedidos, Comissao OS}` e `FINANCEIRO\{Extrato Caixa-Banco, Pagamentos}` e `Relatórios Padrões` (para os 4 arquivos que não são de VENDAS/FINANCEIRO, decisão de 2026-12-22); nenhuma pasta por agrupamento.
- **FR-008**: ALIBERTI, RENOVACAR, BRAKE SISTEMA ANTIGO, NAO USADO, BACKUPS (backups existentes), REFERENCIAS, specs, .specify, .claude e CLAUDE.md NÃO DEVEM mudar de lugar nem de conteúdo (exceto as atualizações de caminho do FR-012).
- **FR-009**: Depois de mover, o hash de cada arquivo DEVE ser idêntico ao de antes; qualquer diferença INTERROMPE a tarefa.
- **FR-010**: Cada arquivo movido DEVE ser aberto com o SDK, em x86, somente leitura, sem salvar, e o resultado (carrega sem erro ou não) DEVE ser registrado por arquivo.
- **FR-011**: Antes de mover, DEVE ser conferido que nenhum `.rpt` está aberto no designer e que o processo do SDK é x86.
- **FR-012**: Os caminhos de `.rpt` citados em specs, evidence, changelog, baseline, CLAUDE.md e constituição DEVEM ser atualizados para os novos locais, alterando somente o caminho citado.
- **FR-013**: DEVE haver entrada no `BACKUPS\CHANGELOG.md` por arquivo movido: data, origem, destino, classificação GERAL, hash antes e depois, resultado da abertura e motivo.
- **FR-014**: Em qualquer ambiguidade, destino já existente, arquivo bloqueado ou pasta não classificada, DEVE PARAR e perguntar (Princípio XI).
- **FR-015**: NENHUM arquivo DEVE ser apagado e NADA DEVE ser enviado ou publicado para clientes.

### Key Entities

- **Relatório (.rpt)**: arquivo com nome, título interno, hash e local; o conteúdo e o nome nunca mudam.
- **Mapa de destino**: tabela arquivo → pasta de destino, com título, hash, certeza e status (confirmado / a confirmar).
- **Backup da reorganização**: cópia de todos os `.rpt` da raiz com hash conferido, em `BACKUPS\reorganizacao_<data-hora>`.
- **Referência de caminho**: citação de um `.rpt` em arquivo do projeto, a ser atualizada.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A primeira entrega cobre 100% dos `.rpt` da raiz (31) com título, hash, destino e certeza, e a raiz permanece com os mesmos 31 arquivos e hashes após essa entrega.
- **SC-002**: Ao final, 0 `.rpt` na raiz de RELATÓRIOS e cada arquivo existe em exatamente 1 destino.
- **SC-003**: 100% dos arquivos movidos têm hash idêntico ao de antes (0 divergências).
- **SC-004**: 100% dos arquivos movidos abrem sem erro no SDK x86; qualquer exceção é reportada individualmente.
- **SC-005**: Backup completo: 100% dos `.rpt` da raiz têm cópia com hash idêntico em `BACKUPS\reorganizacao_<data-hora>` antes da primeira movimentação.
- **SC-006**: 0 citações de caminho antigo de `.rpt` restam nos arquivos atualizáveis, e o restante do texto desses arquivos não muda.
- **SC-007**: O changelog tem 1 entrada por arquivo movido.
- **SC-008**: 0 arquivos em pastas de cliente, NAO USADO, REFERENCIAS ou backups antigos foram alterados ou movidos.

## Assumptions

- A pasta de módulo e a de tipo seguem os nomes exatos informados (sem acento: `Ordens de Servicos`, `Comissao OS`, `Extrato Caixa-Banco`).
- O título do relatório é lido do conteúdo do `.rpt` (propriedade de resumo/título ou cabeçalho), em modo somente leitura; quando não existir, usa-se o texto do cabeçalho da primeira página e a certeza é rebaixada.
- Todos os `.rpt` movidos são GERAIS (pastas de módulo, constituição v1.3.0); nenhum arquivo de cliente é tocado.
- Os 4 arquivos antes "a confirmar" (OrdemServico, OrdemServicoModelo2, OrdemServicoOficina, EstoqueSaldoFamilia) vão para `Relatórios Padrões` por decisão do usuário (2026-12-22); a pasta só entra em uso depois que a constituição a listar como pasta GERAL (emenda v1.4.0).
- Scripts em `tools` que referenciam caminhos antigos ficam fora do escopo de alteração (Princípio X); serão apenas listados para o usuário decidir.
- O risco de runtime dos clientes já foi aceito antes; a movimentação não muda o conteúdo dos arquivos.
- Backup em `BACKUPS\reorganizacao_<data-hora>` é plano (nomes originais), por ser cópia da raiz de antes da mudança.
