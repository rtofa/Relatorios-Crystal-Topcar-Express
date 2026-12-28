# Feature Specification: Versão em espanhol (_ES) dos relatórios GERAIS existentes

**Feature Branch**: `006-versao-espanhol-relatorios-gerais` (trabalho direto na `main`, Princípio XIII)

**Created**: 2026-12-28

**Status**: Draft

**Input**: User description: "Criar a versão em espanhol (_ES) dos relatórios GERAIS que já existem, conforme o Princípio XIV. Primeira entrega somente leitura: inventário, classificação dos textos, proposta de glossário, viabilidade de edição pelo motor e dúvidas em duvidas.md. Só gerar os _ES depois da aprovação do glossário, em lotes por módulo."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento somente leitura e proposta de glossário (Priority: P1)

O responsável pelos relatórios quer saber, antes de qualquer arquivo ser criado, quais relatórios GERAIS existem, quantos textos fixos cada um tem, de que tipo eles são, quais termos precisam de tradução e se é seguro editá-los. Recebe um inventário, uma classificação dos textos, uma proposta de glossário em espanhol e um arquivo de dúvidas.

**Why this priority**: É a primeira entrega exigida e destrava todo o resto. Sem glossário aprovado, nenhuma versão em espanhol pode ser gerada (Princípio XIV e).

**Independent Test**: Nenhum `.rpt` é criado nem alterado (hashes idênticos aos do início). O inventário lista todos os relatórios GERAIS de `VENDAS`, `FINANCEIRO` e `Relatórios Padrões`, e cada texto fixo aparece classificado em exatamente um tipo.

**Acceptance Scenarios**:

1. **Given** as pastas de módulo e `Relatórios Padrões`, **When** o inventário é feito, **Then** cada relatório GERAL aparece com pasta, nome e quantidade de textos fixos, e pastas de cliente, `NAO USADO`, `BACKUPS` e `REFERENCIAS` ficam de fora.
2. **Given** um relatório com original e `_NOVO` do mesmo nome, **When** o inventário é feito, **Then** o par é listado e a escolha do vigente a traduzir vira pergunta em `duvidas.md`, sem decisão automática.
3. **Given** os textos fixos coletados, **When** são classificados, **Then** cada um é rótulo, título, legenda, parâmetro, literal de exibição em fórmula, literal de lógica (não traduzir) ou gráfico, e o que for dúvida entre exibição e lógica vai para `duvidas.md`.
4. **Given** os textos a traduzir, **When** o glossário é proposto, **Then** cada termo ou sigla aparece uma só vez (sem repetição entre relatórios), com a sigla em espanhol e a legenda correspondente, marcado como "aguardando aprovação".

---

### User Story 2 - Gerar as versões _ES por lote de módulo (Priority: P2)

Depois de aprovar o glossário, o responsável pede os `_ES` de um módulo por vez. Cada relatório GERAL do lote ganha seu `<Nome>_ES.rpt` na mesma pasta, só com os textos fixos traduzidos pelo glossário.

**Why this priority**: É a entrega de valor (relatórios em espanhol), mas só pode começar após a aprovação do glossário e da ordem dos lotes.

**Independent Test**: Para cada relatório do lote, com dados fictícios a versão ES produz os mesmos números e a mesma estrutura (campos, fórmulas, grupos, seções) que a versão PT, diferindo só nos textos fixos. Os `.rpt` em português mantêm o hash.

**Acceptance Scenarios**:

1. **Given** glossário aprovado e lote definido, **When** o `_ES` de um relatório é gerado, **Then** ele nasce na mesma pasta da versão em português, derivado da versão em português final e já validada, com backup, hash e entrada no changelog.
2. **Given** os 18 relatórios `OrdemServicoDocumento*` (a base e as 17 variações), que repetem os mesmos textos, **When** a tradução é aplicada, **Then** a tradução é definida uma vez e reaproveitada, com validação individual em cada arquivo e tabela de diferenças por arquivo quando houver literais distintos.
3. **Given** um `_ES` já existente cuja versão em português foi alterada, **When** o `_ES` é atualizado, **Then** é regenerado a partir da nova versão em português, com backup e hash do `_ES` anterior e registro no changelog.
4. **Given** um texto traduzido que não cabe no objeto (corte ou estouro), **When** a validação roda, **Then** o caso é reportado e nenhuma largura é ajustada sem aprovação.
5. **Given** falha de validação, estouro não aprovado ou termo fora do glossário em qualquer relatório de um lote, **When** isso ocorre, **Then** o agente PARA, não commita nada do lote, reporta e pergunta; não há commit parcial por iniciativa própria.
6. **Given** o commit de um lote, **When** vai ser feito, **Then** o hash de todos os `.rpt` em português foi conferido, arquivo a arquivo, e permanece idêntico à linha de base.
7. **Given** `OrdemServico.rpt` e `Orcamento.rpt`, **When** os `_ES` são gerados, **Then** cada um ganha duas versões em espanhol, `<Nome>_ES.rpt` (real, símbolo e formato inalterados) e `<Nome>_ES_PESOS.rpt` (só o símbolo e o formato de moeda trocados, sem converter valores), ambas validadas com os mesmos dados fictícios (mesmos números; na versão PESOS só muda o símbolo).

---

### User Story 3 - Incluir PedidoCliente_NOVO (Priority: P3)

O `PedidoCliente_NOVO.rpt` (feature 005, já entregue só em português) entra no mesmo processo, no lote de Vendas.

**Why this priority**: Depende dos textos finais do português já entregues na 005; segue o mesmo fluxo dos demais.

**Independent Test**: O `_ES` do pedido é gerado a partir da versão vigente em português e valida como os demais.

**Acceptance Scenarios**:

1. **Given** o `PedidoCliente_NOVO` em português final e validado (feature 005), **When** o lote de Vendas é feito, **Then** o `PedidoCliente_NOVO_ES.rpt` é gerado dele como os demais relatórios, e o `PedidoCliente.rpt` original não é traduzido.

### Edge Cases

- Texto fixo dentro de fórmula: ser literal de exibição (traduz) ou de lógica, como comparação ou condição (não traduz). Em dúvida, parar e perguntar (Princípio XIV c).
- Texto traduzido mais longo que o português (corte ou estouro no objeto): reportar, sem ajustar largura sem aprovação.
- Texto em subrelatório ou gráfico: entra sempre no inventário; só entra na tradução se houver caminho de edição PROVADO (prova registrada em `viabilidade.md`). Sem prova, vira item obrigatório em `duvidas.md` e o lote afetado não começa sem decisão do usuário.
- Subrelatórios em seções suprimidas (que não imprimem, como "Resumo por Situação" e "SubOcultar" em `OrdemServicoDocumento`) são traduzidos com as mesmas tabelas; falha de edição NELES não marca PARCIAL: apenas reportar (decisão D-23).
- Um `_ES` com subrelatório ou gráfico ainda em português fica marcado PARCIAL e NÃO conta como validado até aprovação do usuário por escrito, registrada no changelog.
- Prova de viabilidade que falha (`ñ ¿ ¡`, literal em fórmula, parâmetro, acesso a subrelatório) ou contagem de subrelatórios divergente: item obrigatório em `duvidas.md`; o lote afetado não começa sem decisão do usuário.
- Pull que traga `.rpt` novo ou alterado: reportar e refazer a linha de base de hashes antes de continuar (Princípio XIII b).
- Nome de arquivo com possível nome de cliente: perguntar ao usuário se é nome de cliente; não decidir sozinho (Princípio XIV a). Resolvido no G1: `OrdemServico_Ocean` É nome de cliente e fica FORA do escopo (33 relatórios GERAIS).
- Texto fixo que deve ser mantido (nome da empresa, valores vindos do banco, símbolo de moeda, formatos): classificado como "manter"; a moeda fica em real em todos os `_ES`; a única exceção autorizada é a versão `_ES_PESOS` de `OrdemServico` e de `Orcamento` (FR-020).
- Relatório sem nenhum texto fixo traduzível: listado no inventário; a decisão de gerar ou não o `_ES` vai para `duvidas.md`.
- Existir `<Nome>_ES.rpt` antes de gerar: não sobrescrever; vale a regra de regeneração com backup do XIV d.
- Termo ou sigla fora do glossário aprovado: propor e aguardar aprovação antes de usar.
- Termo fiscal ou comercial brasileiro sem equivalente no Uruguai: propor no glossário e aguardar aprovação, sem traduzir literalmente.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A primeira entrega DEVE ser somente leitura: nenhum `.rpt` criado, alterado ou movido, com hashes de todos os `.rpt` conferidos ao final.
- **FR-002**: O inventário DEVE listar todos os `.rpt` GERAIS das pastas `VENDAS`, `FINANCEIRO` e `Relatórios Padrões` (e subpastas), com pasta, nome e quantidade de textos fixos de cada um, excluindo pastas de cliente, `NAO USADO`, `BACKUPS`, `REFERENCIAS`, arquivos `*_ES.rpt` já existentes e arquivos com nome de cliente no nome (Princípio XIV a). A classificação GERAL/CLIENTE de cada arquivo DEVE ser registrada no inventário, com a lista de clientes afetados para o G1 (Princípio II).
- **FR-003**: Nomes com "Cliente" como agrupamento (OrdemServicoCliente, PedidoCliente, OrdemServicoDocumento_Cliente e semelhantes) DEVEM entrar no escopo.
- **FR-004**: Quando existirem original e `_NOVO` do mesmo relatório, o levantamento DEVE perguntar qual é o vigente a traduzir; NÃO decidir sozinho.
- **FR-005**: Cada texto fixo DEVE ser classificado em exatamente um dos tipos: rótulo, título, legenda, parâmetro, literal de exibição em fórmula, literal de lógica (não traduzir), gráfico ou **manter** (nome da empresa, valores vindos do banco, símbolo de moeda e formatos; não traduzir).
- **FR-006**: A proposta de glossário DEVE conter termos únicos (sem repetição entre relatórios), siglas em espanhol com a legenda correspondente, e ficar em `.specify/memory/glossario-es.md` marcada como aguardando aprovação; nada é usado antes da aprovação do usuário.
- **FR-007**: O levantamento DEVE avaliar a viabilidade de editar os textos fixos pelo motor em x86 e registrar os riscos: texto que estoura o objeto e objetos com texto fixo dentro de fórmula.
- **FR-008**: As dúvidas DEVEM ir para `duvidas.md`, incluindo no mínimo: país do cliente (afeta orçamento, nota, impostos), ordem de prioridade dos módulos, qual relatório é o vigente nos pares original/`_NOVO`, a ordem dos lotes por módulo, o tratamento de subrelatórios e gráficos sem caminho de edição provado, todo resultado "não provado" ou contagem divergente do levantamento, se `OrdemServico_Ocean` é nome de cliente, o símbolo exato e o formato de moeda da versão em pesos (a propor para o Uruguai; decisão no G1), e se o usuário quer conversão de valores (por padrão NÃO). País e ordem de prioridade já foram respondidos (Uruguai; sem prioridade) e constam como respondidos.
- **FR-009**: NENHUMA versão `_ES` DEVE ser gerada antes da aprovação do glossário pelo usuário; a geração ocorre em lotes por módulo, na ordem aprovada.
- **FR-010**: Cada `_ES` DEVE ser `<Nome>_ES.rpt` na mesma pasta, gerado somente da versão em português vigente, final e validada na feature que a entregou (interpretação do Princípio XIV d para relatórios existentes, confirmada pelo usuário ao pedir esta feature), com destino terminando em `_ES.rpt`, diferente da origem e inexistente, e com backup, hash e changelog (Princípios IV, VIII e XIV d).
- **FR-011**: Só textos fixos DEVEM ser traduzidos. Campos de dados, nomes de campos, fórmulas, parâmetros, grupos e seções, literais de lógica, valores vindos do banco, nome da empresa, logo e conexões NÃO DEVEM ser alterados.
- **FR-012**: A validação de cada `_ES` DEVE usar dados fictícios, sem acesso a banco, e comparar PT x ES: mesmos números e mesma estrutura, diferindo só nos textos fixos; texto que estoura DEVE ser reportado, e ajuste de largura só com aprovação.
- **FR-013**: Os `.rpt` em português e os demais arquivos DEVEM manter hash idêntico; conexões e credenciais permanecem intocadas.
- **FR-014**: Siglas e legendas (por exemplo V.V.T., L.B.$) DEVEM ter a sigla em espanhol proposta junto com a legenda correspondente.
- **FR-015**: Em cada lote, falha de validação, estouro não aprovado ou termo fora do glossário DEVE parar o lote: nada do lote é commitado, o problema é reportado e o usuário é consultado; não há commit parcial por iniciativa do agente (Princípio XIII c).
- **FR-016**: Antes de cada commit, o hash de TODOS os `.rpt` em português DEVE ser conferido arquivo a arquivo (inclusive as 18 `OrdemServicoDocumento*`); se um pull trouxer `.rpt`, reportar e refazer a linha de base (Princípio XIII b). Antes de cada lote, pull `--ff-only`, árvore conforme o Princípio XIII e backup confirmado com tamanho e hash idênticos.
- **FR-017**: O glossário `.specify/memory/glossario-es.md` DEVE ser versionado conforme o Princípio XIII(a) e (d) (v1.7.0, já gravada): após a aprovação do G1, commit e push do glossário e dos documentos da entrega 1, somente documentos, antes de qualquer lote.
- **FR-018**: Toda prova de viabilidade "não provada" e toda contagem divergente (subrelatórios, gráficos) DEVEM virar item obrigatório em `duvidas.md` por um gate antes do G1; o lote afetado não começa sem decisão do usuário. Subrelatório e gráfico só entram na tradução com caminho de edição provado.
- **FR-020**: `OrdemServico.rpt` (Relatórios Padrões) e `Orcamento.rpt` (VENDAS\Orcamentos) DEVEM ter DUAS versões em espanhol: `<Nome>_ES.rpt` (real: símbolo e formato de moeda inalterados) e `<Nome>_ES_PESOS.rpt` (pesos). A versão em pesos é gerada da versão em português vigente (não do `_ES`), com a mesma tabela do glossário aprovado, trocando SOMENTE o símbolo e o formato de moeda (textos fixos e formato de moeda dos campos numéricos), SEM converter valores, SEM taxa de câmbio e SEM alterar fórmulas ou campos. Símbolo exato e formato: a propor em `duvidas.md` para decisão no G1; conversão de valores só se o usuário a pedir no G1. Esta é a única autorização para alterar formato de campo, limitada ao símbolo de moeda nesses dois relatórios. A validação PT x ES com dados fictícios vale também para a PESOS (mesmos números, só muda o símbolo). Subrelatórios desses dois relatórios seguem FR-018: sem caminho de edição provado ficam PARCIAL até aprovação escrita. O nome `_ES_PESOS` e a exceção de moeda estão autorizados pelo Princípio XIV (b, d e f) na v1.7.0, já gravada; esta spec é a DESIGNAÇÃO de `OrdemServico` e `Orcamento` como únicos relatórios com variante de moeda, feita pelo usuário (XIV d). Nenhum outro relatório ganha variante sem nova designação em spec.
- **FR-019**: A substituição de texto DEVE recusar termo cujo estado no glossário não seja `aprovado`, e DEVE conferir o texto original esperado de cada objeto antes de substituir.

### Key Entities

- **Relatório GERAL**: arquivo `.rpt` de pasta de módulo ou de `Relatórios Padrões`; atributos: pasta, nome, existência de `_NOVO`, quantidade de textos fixos.
- **Texto fixo**: texto escrito no relatório (rótulo, título, legenda, parâmetro, literal de exibição, literal de lógica ou gráfico); atributos: relatório, objeto ou fórmula de origem, tipo, traduzir ou não.
- **Termo do glossário**: termo ou sigla em português com a tradução e a legenda em espanhol, único no glossário e com status de aprovação.
- **Versão ES**: `<Nome>_ES.rpt` derivada da versão em português vigente; atributos: origem, lote, resultado da validação, hash e backup. Variante `_ES_PESOS` (só `OrdemServico` e `Orcamento`): mesma origem, com símbolo e formato de moeda em pesos.
- **Dúvida**: pergunta pendente do usuário, com proposta e decisão.
- **Lote**: conjunto de `_ES` de um módulo, com ordem aprovada, estado (planejado, aprovado, gerado, validado, commitado) e resultado da conferência de hashes; um lote só é commitado inteiro e validado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos `.rpt` GERAIS aparecem no inventário e nenhum arquivo de pasta de cliente, `NAO USADO`, `BACKUPS` ou `REFERENCIAS` aparece.
- **SC-002**: 100% dos textos fixos inventariados têm exatamente um tipo atribuído; os de dúvida entre exibição e lógica estão em `duvidas.md`.
- **SC-003**: Cada termo ou sigla proposta aparece uma única vez no glossário e 0 termos são usados antes da aprovação (a geração recusa termo não aprovado).
- **SC-004**: Ao fim da primeira entrega, 100% dos `.rpt` existentes mantêm o hash do início e nenhum `_ES` foi criado.
- **SC-005**: Para cada `_ES` gerado, com dados fictícios, 100% dos números e dos elementos de estrutura coincidem com a versão em português; só os textos fixos diferem.
- **SC-006**: 100% dos textos traduzidos que estouram ou cortam são reportados antes da entrega, e 0 larguras são ajustadas sem aprovação.
- **SC-007**: Os 18 relatórios `OrdemServicoDocumento*` (base e 17 variações) usam a mesma tradução para os textos iguais, validada em cada um dos 18 arquivos.
- **SC-008**: Antes de cada commit, 100% dos `.rpt` em português têm o hash conferido e idêntico à linha de base.
- **SC-009**: O levantamento leu 34 arquivos; 33 estão no escopo GERAL (`OrdemServico_Ocean` é de cliente e saiu). Ao fim, existem 30 `_ES` (33 menos o não vigente de cada um dos 3 pares: Pedido, Extrato e Pagamentos) mais 2 `_ES_PESOS` (OrdemServico e Orcamento), 32 arquivos em espanhol no total, e nenhum `_ES` conta como validado se estiver PARCIAL sem aprovação escrita.
- **SC-010**: 0 commits parciais de lote: cada lote é commitado inteiro depois de validado, ou nada é commitado.

## Assumptions

- A pasta de módulo `VENDAS` tem hoje subpastas como `Comissao OS`, `Orcamentos`, `Ordens de Servicos` e `Pedidos`; `FINANCEIRO` tem `Extrato Caixa-Banco` e `Pagamentos`; entram também os 5 arquivos de `Relatórios Padrões`.
- Pares original/`_NOVO` já existentes: ExtratoCaixaBanco, PagamentosContaContabil e PedidoCliente; o vigente de cada um será perguntado.
- Decisões do usuário (2026-12-28): o espanhol é o do **Uruguai** (espanhol rioplatense/uruguaio; moeda peso uruguaio e termos locais de documentos e impostos a propor no glossário); **não há ordem de prioridade entre módulos** (a ordem dos lotes será proposta no plano e aprovada por ele); o **`PedidoCliente_NOVO` entra agora**, e o vigente desse par é o `_NOVO` (o `PedidoCliente.rpt` original não é traduzido).
- O glossário não existe ainda e será criado nesta feature a partir dos textos reais; vale só depois de aprovado pelo usuário. É rastreado pelo git e commitado conforme o Princípio XIII(a) e (d), emendado na v1.7.0 (já gravada e enviada ao remoto).
- Os relatórios em português existentes foram entregues e validados em features anteriores; esta feature os trata como "versão em português vigente, final e validada" (Princípio XIV d), sem nova alteração neles.
- `OrdemServico_Ocean` (em `Relatórios Padrões`) foi levantado, mas o usuário confirmou no G1 que "Ocean" é nome de cliente: fica fora do escopo e não é traduzido nem alterado (D-04).
- O texto de garantia ("Prezado cliente, informamos que as peças…") está aprovado para geração; a revisão final do texto pelo cliente é condição para ENTREGAR a `OrdemServico_ES` a ele, registrada no changelog (D-13, rodada 5).
- O PDF `REFERENCIAS\59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf` é a saída de `OrdemServicoCliente.rpt` (D-19).
- Decisão do usuário sobre moeda: todos os `_ES` mantêm o real (símbolo e formato inalterados). Exceção: `OrdemServico` e `Orcamento` também têm `_ES_PESOS`, só com símbolo e formato de moeda trocados, sem conversão de valores (FR-020). Formatos de data e número continuam inalterados.
- Autorização no Princípio XIV (v1.7.0, gravada em 2026-12-28 e enviada ao remoto): o XIV(d) aceita a variante `<Nome>_ES_<MOEDA>.rpt` só para relatórios designados na spec da feature; o XIV(b) e o XIV(f) abrem a exceção de símbolo e formato de moeda, sem converter valores e sem alterar fórmulas, campos ou ligações. Designação desta feature, feita pelo usuário: `OrdemServico` e `Orcamento`, com a variante `_ES_PESOS`. Antes de gerar qualquer `_ES_PESOS`, conferir a versão da constituição (v1.7.0 ou posterior).
- Termos regionais (orçamento, nota, impostos, CNPJ/CPF etc.) devem seguir o uso do Uruguai e cada termo vai ao glossário para aprovação; termos fiscais brasileiros sem equivalente uruguaio vão para `duvidas.md`.
- A versão do runtime nos clientes continua como risco aceito (`TODO(RUNTIME_VERSION)` da constituição).
- Nenhum envio a clientes; a publicação é manual (Princípio XII).
