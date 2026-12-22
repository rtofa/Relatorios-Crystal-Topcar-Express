# Feature Specification: Layout de referência para Pagamentos por Conta Contábil (PagamentosContaContabil_NOVO)

**Feature Branch**: N/A (diretório não é repositório git)

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "Fazer o relatório PagamentosContaContabil.rpt ficar com o mesmo layout do PDF de referência `REFERENCIAS\DRE 012026 Agro AR Jardim v2.pdf` (Relatório de Pagamento Agrupado por Conta/Caixa, formato Simplificado/Resumido, AgroAr Jardim), por meio de uma cópia `PagamentosContaContabil_NOVO.rpt` na mesma pasta. O original não é alterado e continua em uso até a troca ser confirmada. Duas entregas: (1) levantamento somente leitura, com tabela elemento do PDF → campo equivalente ou PENDENTE; (2) implementação dos itens com campo equivalente, somente após confirmação do levantamento."

## Clarifications

### Session 2026-12-22 (resposta ao levantamento)

- Q: Como obter uma linha por Plano de Contas no simplificado sem alterar o detalhado? → A: Mapeamento confirmado (Plano = `operacao_financeira_*`, Conta = `conta_contabil_*`, "Valor Pago" = `@VlLiquido`). Testar no motor um grupo por fórmula: com `@Simplificado = 1` agrupa pelo código do Plano; com `@Simplificado = 0` mantém `conta_contabil_id` com zeros à esquerda. Detalhado idêntico ao original; qualquer diferença ou recusa do motor: parar e avisar. **Substitui "o agrupamento não muda" (FR-015) e permite uma fórmula nova de agrupamento (FR-006).**
- Q: Coluna "emp"? → A: só o rótulo, visível só no simplificado.
- Q: Título? → A: manter `{@Titulo}`.
- Q: Texto central do rodapé? → A: criar objeto "Undercar Tecnologia", verde, Segoe UI 8, só no simplificado; RGB no changelog.
- Q: Escopo das mudanças? → A: só o simplificado, por visibilidade `@Simplificado = 1` nos objetos novos; rótulos "Código - Grupo Conta Contabil" e "Valor Pago"; traço, filete pontilhado e fundo cinza criados só no simplificado.
- Q: Orientação? → A: manter Retrato. Diferença aceita em relação ao PDF (Paisagem).
- Q: Runtime dos clientes e lista de clientes? → A: risco aceito; relatório geral, publicação manual pelo usuário, sem lista de clientes.
- Validação obrigatória: exportar o detalhado do novo e do original com os mesmos dados de teste; qualquer diferença bloqueia a entrega.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento de correspondência de layout (Priority: P1)

O responsável precisa saber, antes de qualquer alteração, quais elementos do PDF de referência
já existem como campo, fórmula ou parâmetro no relatório atual `PagamentosContaContabil.rpt` e
quais estão PENDENTES. O levantamento cobre as seções, os grupos, os campos, as fórmulas e os
parâmetros do relatório atual e responde às dúvidas abertas (coluna "emp", ordem das linhas,
formato detalhado, níveis de agrupamento).

**Why this priority**: Sem esse levantamento não é possível saber o que pode ser implementado com
os dados existentes. Também evita que dados sejam inventados ou derivados de outro campo. É a
primeira entrega e o ponto de decisão do usuário.

**Independent Test**: Gerar a tabela de correspondência e conferir que todo elemento do PDF
aparece como "campo equivalente" ou "PENDENTE", que as dúvidas abertas têm resposta registrada, e
que nenhum arquivo de relatório (.rpt) foi criado, alterado ou excluído.

**Acceptance Scenarios**:

1. **Given** o PDF de referência e o `PagamentosContaContabil.rpt` atual, **When** o levantamento
   é concluído, **Then** cada elemento do PDF (cabeçalho de página, faixa, cabeçalho de colunas,
   linha de dados, rodapé, Total Geral) aparece na tabela com o campo equivalente do relatório
   atual ou como PENDENTE.
2. **Given** um elemento do PDF sem campo equivalente, **When** a tabela é gerada, **Then** o item
   aparece como PENDENTE, com nome sugerido de campo e exemplo extraído do PDF, sem substituição
   por outro dado e sem derivação de outro campo.
3. **Given** o levantamento concluído, **When** os arquivos de relatório são verificados, **Then**
   nenhum .rpt foi criado, alterado ou excluído, e o hash do `PagamentosContaContabil.rpt` é o
   mesmo do início do levantamento.
4. **Given** o relatório atual, **When** o levantamento é feito, **Then** ele informa: qual campo
   traz a empresa e se aparece nas linhas; se a ordem por `lancamentos.conta_contabil_id` produz a
   mesma sequência do PDF (ordenada pelo código do Plano de Contas); se existe formato detalhado;
   quantos níveis de agrupamento existem; e qual é a diferença de cada item para o PDF.

---

### User Story 2 - Relatório novo com o layout de referência (Priority: P2)

O usuário precisa de `PagamentosContaContabil_NOVO.rpt`, cópia do relatório atual na mesma pasta,
com o layout do PDF de referência, usando somente os campos, fórmulas e parâmetros que já existem.
O relatório atual continua em uso até o usuário confirmar a troca.

**Why this priority**: É o entregável principal, mas só pode ser implementado depois da
confirmação do levantamento, porque o relatório é geral (raiz de RELATÓRIOS) e afeta todos os
clientes que o usam.

**Independent Test**: Executar o novo relatório com a mesma faixa de datas e os mesmos dados de
teste do relatório atual e comparar o PDF exportado com o PDF de referência e com o resultado do
relatório atual.

**Acceptance Scenarios**:

1. **Given** a confirmação explícita do usuário após o levantamento, **When** o relatório novo é
   implementado, **Then** somente os itens com campo equivalente são implementados e os PENDENTES
   ficam como decidido (ver FR-005).
2. **Given** o novo relatório executado com dados de teste, **When** o PDF é exportado, **Then**
   ele tem os mesmos elementos, colunas, títulos, formato de valores, ordenação e linha de Total
   Geral do PDF de referência, exceto os itens PENDENTES, o texto do rodapé e os itens que o
   usuário decidir não reproduzir.
3. **Given** o relatório novo e o atual executados para os mesmos lançamentos, **When** os valores
   são comparados, **Then** o valor pago de cada linha é igual nos dois e o Total Geral do novo é
   a soma das linhas.
4. **Given** o novo relatório, **When** o rodapé é inspecionado, **Then** o texto central é
   "Undercar Tecnologia", em verde, com a mesma fonte, tamanho e posição do objeto que continha
   "TopCar" no PDF.

---

### User Story 3 - Identidade visual parametrizável (Priority: P3)

O nome da empresa e a logo da AgroAr não podem ficar fixos no relatório. O nome deve vir de um
campo do relatório e a logo deve ser parametrizável por cliente. Quando não houver campo ou
parâmetro para isso, o item é listado como PENDENTE.

**Why this priority**: Como o relatório é geral, dados fixos de uma empresa apareceriam para todos
os clientes. Fica após o layout porque a identidade pode ser tratada separadamente.

**Independent Test**: Inspecionar o relatório novo e confirmar que não há nome, logo ou texto de
cabeçalho da AgroAr fixo, e que nome e logo vêm de campo/parâmetro ou estão listados como PENDENTE.

**Acceptance Scenarios**:

1. **Given** o relatório novo, **When** ele é inspecionado, **Then** não há nome da empresa, logo
   nem outro dado de cabeçalho da AgroAr escrito diretamente no layout.
2. **Given** não existir campo para o nome da empresa ou parâmetro/variável para a logo, **When**
   o levantamento é feito, **Then** o item aparece como PENDENTE e nada é inventado no lugar.

---

### Edge Cases

- Elemento do PDF sem campo equivalente no relatório atual: fica PENDENTE e não é substituído nem
  derivado de outro dado.
- Coluna "emp": no PDF ela aparece só no cabeçalho, sem valores nas linhas. Se o relatório atual
  tiver um campo de empresa que apareça nas linhas, a diferença é reportada e o usuário decide.
- Ordem das linhas: se a ordem por `lancamentos.conta_contabil_id` não reproduzir a sequência do
  PDF (por código do Plano de Contas), a divergência é reportada com opções, sem aplicar nenhuma.
- Mais de um nível de agrupamento no relatório atual, ou um Plano de Contas com mais de uma conta
  (caixa/banco) no período: o PDF mostra uma conta por Plano; a diferença é reportada, sem decisão
  própria.
- O relatório atual tem formato detalhado além do simplificado: o detalhado NÃO pode ser alterado.
- Nome de plano de contas mais longo que a coluna: no PDF o texto é cortado na largura da coluna,
  sem quebra de linha ("…Manutencao de equipamentos ferramen", "…Ferramentas Com").
- Logo: no PDF aparece só na primeira página; o nome da empresa aparece nas duas.
- Período sem lançamentos: o relatório não pode quebrar; o Total Geral deve ser coerente com as
  linhas (zero linhas, total zerado ou ausente, conforme o comportamento do relatório atual).
- O relatório atual é aberto, alterado ou fica bloqueado durante o trabalho: a tarefa é
  interrompida e o usuário avisado (Princípio XI da constituição).
- O processo do motor não é x86, ou o gate de abertura não foi aprovado: a implementação não começa.
- Divergência não explicada entre os valores do novo e do atual: a entrega fica bloqueada.
- A versão de runtime dos clientes continua não informada (TODO(RUNTIME_VERSION) na constituição):
  o risco é registrado e informado na entrega.

## Requirements *(mandatory)*

### Functional Requirements

**Forma de trabalho e segurança**

- **FR-001**: Na segunda entrega (após a confirmação), o relatório `PagamentosContaContabil_NOVO.rpt` DEVE ser criado como cópia de
  `PagamentosContaContabil.rpt`, na mesma pasta (raiz de RELATÓRIOS). Todo o trabalho DEVE ser feito
  somente na cópia.
- **FR-002**: `PagamentosContaContabil.rpt` NÃO DEVE ser alterado, renomeado, sobrescrito nem
  excluído. O hash do original DEVE ser registrado antes do início e conferido ao final. Nenhum
  outro relatório (geral ou de cliente) DEVE ser criado, alterado ou excluído.
- **FR-003**: Na segunda entrega, antes de copiar e antes de cada alteração, o original DEVE ter backup em
  `BACKUPS\PagamentosContaContabil_<AAAAMMDD-HHMM>.rpt` com tamanho e hash idênticos, conferidos. Na primeira
  entrega nenhum arquivo é criado: apenas o hash do original é calculado e registrado. Sem backup confirmado, a cópia NÃO DEVE ser criada.
- **FR-004**: O relatório é GERAL (raiz de RELATÓRIOS). A implementação (segunda entrega) NÃO DEVE
  começar antes da confirmação explícita do levantamento pelo usuário. O levantamento DEVE ser
  apresentado junto com a lista de clientes que usam o relatório, quando for possível levantá-la.
  A troca do original pelo novo é uma decisão futura e separada, que esta funcionalidade não toma.
- **FR-005**: Itens PENDENTES NÃO DEVEM ser substituídos nem derivados de outro dado. No relatório
  impresso, a coluna ou o título ficam presentes e sem valor; a palavra "PENDENTE" NÃO DEVE ser
  impressa (mesma decisão da feature 001).
- **FR-006**: O relatório novo DEVE usar somente campos, fórmulas e parâmetros que já existem no
  relatório atual. NÃO DEVE criar campo novo de banco, nem alterar conexão, credenciais, servidor ou
  permissões.
- **FR-007**: Nada DEVE ser enviado, publicado ou sincronizado com clientes. A entrega é a
  apresentação ao usuário do arquivo novo, do changelog e do resultado da validação, indicando que
  o arquivo é GERAL.

**Levantamento (primeira entrega)**

- **FR-008**: Antes de abrir o relatório atual, o gate x86 DEVE ser aprovado; se o processo não for x86, a
  execução DEVE parar. O levantamento DEVE ser somente leitura e DEVE listar seções, grupos, campos,
  fórmulas e parâmetros do relatório atual.
- **FR-009**: O levantamento DEVE gerar a tabela "elemento do PDF → campo equivalente ou PENDENTE"
  cobrindo, no mínimo, os elementos abaixo, sempre comparando com o PDF de referência:
  - cabeçalho de página: nome da empresa; logo; título "Relatório de Pagamento Agrupado por
    Conta/Caixa" (texto igual ao do PDF); "Página: X de Y"; Data Inicial; Data Final;
  - faixa "Relatório Simplificado/Resumido";
  - cabeçalho de colunas: "emp", "Código - Grupo Conta Contabil", "Valor Pago";
  - linha de dados: "Plano de Contas: <código> - <nome>", traço separador, "Contas: <código> -
    <nome da conta>" e valor pago;
  - rodapé de página: data e hora da impressão e texto central;
  - linha "Total Geral" no fim da última página.
- **FR-010**: Para cada item PENDENTE, o levantamento DEVE listar, para o responsável adicionar, o
  nome sugerido do campo e um exemplo tirado do PDF.
- **FR-011**: O levantamento DEVE responder, sem decidir nem aplicar nada: (a) qual campo traz a
  empresa, se ele aparece nas linhas e a diferença para o PDF, que não mostra valores sob "emp";
  (b) se a ordem crescente por `lancamentos.conta_contabil_id` produz a mesma sequência do PDF
  (por código do Plano de Contas, por exemplo 2.1.01.02, 3.2.01.01.01, 3.2.01.01.02…) e, se não,
  quais opções existem; (c) se existe também um formato detalhado e como ele se separa do
  simplificado; (d) quantos níveis de agrupamento o relatório tem e a diferença para o PDF, que
  mostra uma conta por Plano de Contas.

**Layout (segunda entrega)**

- **FR-012**: O relatório novo DEVE reproduzir o cabeçalho de página do PDF: título "Relatório de
  Pagamento Agrupado por Conta/Caixa" (texto idêntico), "Página: X de Y", Data Inicial e Data
  Final, com nome da empresa e logo conforme FR-017 e FR-018.
- **FR-013**: O relatório novo DEVE reproduzir a faixa "Relatório Simplificado/Resumido" e o
  cabeçalho de colunas "emp", "Código - Grupo Conta Contabil" e "Valor Pago", repetido em cada
  página.
- **FR-014**: O relatório novo DEVE apresentar uma linha por Plano de Contas no formato "Plano de
  Contas: <código> - <nome>", um traço longo em coluna própria entre as duas partes de texto,
  "Contas: <código> - <nome da conta>" e valor pago alinhado à direita, com separador de milhar e
  duas casas decimais. "Plano de Contas…" e "Contas…" em negrito e itálico; o valor pago em negrito,
  sem itálico, como no PDF. O nome do plano mais longo que a sua coluna DEVE ser cortado na largura
  da coluna, sem quebra de linha. Se o agrupamento atual não produzir uma linha por Plano de
  Contas (mais de um nível, ou mais de uma conta por Plano), a diferença é reportada e a decisão
  é do usuário (FR-011d, FR-015).
- **FR-015**: O agrupamento DEVE continuar sendo por conta contábil (`lancamentos.conta_contabil_id`,
  ordem crescente) e NÃO DEVE ser alterado. Qualquer divergência de ordem em relação ao PDF DEVE ser
  reportada com opções, sem aplicar.
- **FR-016**: O relatório novo DEVE reproduzir o rodapé de página (linha acima do texto, data e hora
  da impressão no formato dd/mm/aaaa - hh:mm:ss, que varia a cada página, e texto central) e a
  linha "Total Geral -" no fim da última página, em negrito sem itálico e corpo maior que o das
  linhas, com o valor alinhado à direita no mesmo formato numérico das linhas.
- **FR-016a**: O layout geral DEVE seguir o PDF: página A4 paisagem; faixa cinza clara com linhas
  no alto e na base contendo "Relatório Simplificado/Resumido" e o cabeçalho de colunas ("Código -
  Grupo Conta Contabil" em negrito, "Valor Pago" em negrito à direita, coluna "Contas" sem título);
  "emp" em fonte regular maior, no canto inferior esquerdo da faixa; filete pontilhado sob cada
  linha de dados; nome da empresa em negrito. Qualquer um desses detalhes que o relatório atual
  não permita reproduzir sem criar campo novo DEVE ser listado como diferença.
- **FR-017**: O nome da empresa DEVE vir de campo do relatório; NÃO DEVE haver nome, logo ou dado
  de cabeçalho da AgroAr escrito fixo no layout. Se não houver campo, o item DEVE ser PENDENTE.
- **FR-018**: A logo DEVE ser parametrizável por cliente (variável ou parâmetro já existente). Se
  não houver, o item DEVE ser PENDENTE. Se existir variável de logo já posicionada, ela NÃO DEVE
  ser alterada nem reposicionada. No PDF a logo aparece apenas na primeira página e o nome da
  empresa se desloca para a margem esquerda na página 2; se a logo atual aparecer em todas as
  páginas, isso é reportado como diferença, sem alterar o objeto, e o usuário decide.
- **FR-019**: No rodapé, o texto "TopCar" DEVE ser trocado por "Undercar Tecnologia", em verde,
  mantendo fonte, tamanho e posição do objeto. Essa diferença é intencional e NÃO é divergência. O
  tom de verde usado (RGB) DEVE constar no changelog.
- **FR-020**: Se o relatório atual tiver formato detalhado, ele NÃO DEVE ser alterado. A escolha
  entre simplificado e detalhado NÃO DEVE ser modificada sem decisão do usuário.
- **FR-021**: A coluna "emp" DEVE aparecer no cabeçalho, como no PDF. O conteúdo sob ela NÃO DEVE ser
  definido sem decisão do usuário após o levantamento (FR-011a).

**Validação, registro e compatibilidade**

- **FR-022**: Antes de implementar, o gate de abertura do motor (processo x86, motor
  13.0.33.4485 instalado nesta máquina) DEVE estar aprovado. Se o processo não for x86, a
  execução DEVE ser interrompida.
- **FR-023**: O relatório novo DEVE abrir sem erro. DEVE ser executado com dados de teste e
  comparado com o relatório atual para os mesmos lançamentos e a mesma faixa de datas. Divergência
  não explicada BLOQUEIA a entrega.
- **FR-024**: O Total Geral do novo relatório DEVE ser igual à soma das linhas, e os valores de
  cada linha DEVEM bater com os do relatório atual.
- **FR-025**: A criação do arquivo novo e cada alteração DEVEM ser registradas em
  `BACKUPS\CHANGELOG.md`, por arquivo, com data, arquivo (geral), seção, fórmula ou campo, valor
  anterior, valor novo e motivo.
- **FR-026**: Em caso de ambiguidade, o agente DEVE parar e perguntar ao usuário (Princípio XI),
  sem alterar arquivo. Também DEVE parar se houver subrelatório ou fonte de dados não mencionada na
  solicitação (por exemplo, para o campo de empresa) ou se a validação falhar sem causa clara; isso
  DEVE ser um item do levantamento.
- **FR-027**: Antes da entrega, a compatibilidade com a versão de runtime dos clientes DEVE ser
  verificada. Se a versão seguir indefinida, o agente DEVE parar e perguntar, ou obter aceite
  explícito do risco pelo usuário, antes de entregar.
- **FR-028**: A comparação de validação DEVE incluir o backup (hash idêntico ao original). A entrega
  DEVE informar: classificação GERAL, backup criado e confirmado, changelog gravado e validação
  aprovada sem divergência não explicada.
- **FR-029**: Elementos de apresentação (concatenação de código e nome, total geral, número de
  página, data e hora, corte de texto) só DEVEM ser criados a partir de campos, fórmulas e
  parâmetros existentes. Se o Total Geral ou outro elemento não puder ser obtido assim, o agente
  DEVE parar e perguntar, sem criar cálculo novo.

### Key Entities

- **Relatório atual (PagamentosContaContabil.rpt)**: em uso pelos clientes. Serve de fonte de
  campos, fórmulas e parâmetros, e de base de comparação. Não é alterado.
- **Relatório novo (PagamentosContaContabil_NOVO.rpt)**: cópia na mesma pasta que recebe o layout
  de referência. Só vira substituto do atual por decisão do usuário.
- **PDF de referência**: `REFERENCIAS\DRE 012026 Agro AR Jardim v2.pdf`, 2 páginas, A4 paisagem,
  período 01/02/2026 a 28/02/2026, Total Geral 87.258,27, impresso em 14/05/2026 (16:16:12 na
  página 1 e 16:16:14 na página 2).
- **Linha de pagamento por Plano de Contas**: código e nome do Plano de Contas, código e nome da
  conta (caixa/banco) e valor pago.
- **Elemento do layout de referência**: item do cabeçalho, faixa, colunas, linha de dados, rodapé
  ou Total Geral.
- **Lista de pendências**: itens sem campo equivalente, com nome sugerido e exemplo do PDF.
- **Clientes do relatório geral**: clientes que usam o relatório; lista apresentada na
  confirmação.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos elementos do PDF de referência listados em FR-009 aparecem na tabela de
  correspondência como equivalente ou PENDENTE, e as quatro dúvidas de FR-011 têm resposta escrita.
- **SC-002**: Ao final do levantamento, 0 arquivos .rpt criados, alterados ou excluídos, e o hash
  do `PagamentosContaContabil.rpt` é idêntico ao do início.
- **SC-003**: Com a mesma faixa de datas e os mesmos dados de teste, o PDF exportado do novo
  relatório tem 100% dos elementos, colunas, títulos, formato de valores, ordenação e linha de
  Total Geral do PDF de referência, exceto: os itens PENDENTES; o rodapé ("Undercar Tecnologia", em verde); o carimbo de
  data/hora; os dados da empresa e a logo; e os pontos em aberto (ordem, conteúdo de "emp", níveis
  de agrupamento, formato detalhado) enquanto não houver decisão registrada do usuário. Cada
  exceção DEVE constar na lista de diferenças da entrega.
- **SC-004**: 0 divergências entre o valor pago de cada linha do relatório novo e o do atual para
  os mesmos lançamentos; o Total Geral é igual à soma das linhas, ao centavo.
- **SC-005**: Ao final da segunda entrega, o hash do `PagamentosContaContabil.rpt` original e o de
  todos os outros .rpt existentes são idênticos aos do início.
- **SC-006**: 0 ocorrências de nome, logo ou texto de cabeçalho da AgroAr escritos fixos no
  relatório novo.
- **SC-007**: O relatório novo abre sem erro em 100% das tentativas de abertura no gate x86.
- **SC-008**: 100% das alterações têm registro em `BACKUPS\CHANGELOG.md` (incluindo o RGB do
  verde), e o usuário consegue conferir cada diferença para o PDF sem abrir o designer.

## Assumptions

- O PDF de referência é o arquivo existente `REFERENCIAS\DRE 012026 Agro AR Jardim v2.pdf` (o
  caminho informado usa sublinhados; no disco o nome tem espaços).
- O PDF é de um período (01/02/2026 a 28/02/2026) e de um cliente (AgroAr Jardim) que não
  necessariamente coincidem com os dados de teste; a comparação é de layout, formato e coerência de
  valores, não dos números do PDF, a menos que os mesmos dados de teste estejam disponíveis.
- Não há conexão com banco para o agente. A execução usa dados de teste (como nas features 001 e
  002), e a conexão original do relatório permanece intacta.
- "sem criar nem alterar arquivo" na primeira entrega é entendido como nenhum arquivo de relatório
  (.rpt); a documentação do levantamento em `specs\003-pagamentos-conta-contabil-layout\` segue o
  fluxo normal do spec-kit.
- Scripts do SDK ficam fora de RELATÓRIOS (Princípio X); dentro de RELATÓRIOS só são gravados o
  .rpt novo, o backup e o changelog em `BACKUPS`, e a documentação do spec-kit em `specs\`.
- Itens PENDENTES seguem a decisão da feature 001 (título mantido, coluna vazia, palavra "PENDENTE"
  não impressa), adotada como padrão aqui por falta de instrução em contrário; o usuário pode mudar
  no levantamento.
- O verde do rodapé é um verde escuro de bom contraste sobre fundo branco (por padrão RGB 0, 128, 0,
  salvo outro tom pedido pelo usuário) e é registrado em RGB no changelog.
- A versão de runtime dos clientes segue não informada; vale FR-027 (parar e perguntar, ou aceite
  explícito do risco).
- O relatório é classificado como GERAL por estar na raiz de RELATÓRIOS; a lista de clientes
  afetados é levantada quando possível.
- Fora do escopo: alterar o original ou qualquer outro relatório, conexões, credenciais,
  permissões, o formato detalhado (se existir) e qualquer envio aos clientes.
- Runtime dos clientes: risco ACEITO pelo usuário em 2026-12-22 (D-9); a compatibilidade com a versão dos clientes não é verificada. Vale no lugar de FR-027 (parar e perguntar).
- Orientação Retrato mantida (D-6): diferença aceita em relação ao PDF (Paisagem), porque a orientação é comum aos dois formatos.
- Nomes de plano mais longos que a coluna são cortados na largura da coluna, que em Retrato é menor que a do PDF; diferença decorrente de D-6.
