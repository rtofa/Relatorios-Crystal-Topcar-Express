# Feature Specification: Variações de agrupamento do OrdemServicoDocumento

**Feature Branch**: `002-variacoes-agrupamento-os` (sem git neste projeto; apenas o nome da pasta)

**Created**: 2026-12-22

**Status**: Draft

**Input**: User description: "Criar variações do relatório geral OrdemServicoDocumento.rpt, uma para cada agrupamento da lista do sistema (campo Agrupamento/Modelo), a partir de cópia do base, alterando somente o grupo #1 e a fórmula TotalMargemPercentual."

## Clarifications

### Session 2026-12-22

- Q: A lista de agrupamentos está completa? → A: Sim, a lista atual (19 itens) está completa; "Documento" não gera arquivo.
- Q: O texto do cabeçalho do grupo muda nas variações? → A: Não; mantém o texto atual em todas nesta entrega, e divergências são só reportadas no levantamento.
- Q: Qual campo usar em Emissao/Cliente, Documentos/Itens e Data Emissão? → A: Decidir após o levantamento; a IA propõe opções com base nos campos disponíveis e o usuário escolhe.
- Q: O que fazer com outras referências a documento.id? → A: Listar no levantamento, sem alterar; o usuário decide caso a caso.

### Session 2026-12-22 (decisões finais, substituem as anteriores no que divergirem)

- Escopo de cada variação: SOMENTE o campo do grupo 1 e `{documento.id}` usado como campo de agrupamento dentro de `Sum(..., {documento.id})` em `TotalMargemPercentual` e `TotalMargemPorcentagemGeral`. Nenhum texto, título, cabeçalho, subtotal, posição ou formato é alterado (inclui o cabeçalho do grupo e o título fixo "Agrupado por Documento").
- NÃO trocar `documento.id` em `DistinctCount`, `TicketMedioVendaOS`, `TicketMedioLucroOS`, `FaltaM8_*`, nos textos do cabeçalho e do subtotal, na ordenação dos registros nem nos subrelatórios.
- Escolha de campos: id onde existir id e nome. Status = `status` (mesmo campo do subrelatório "Resumo por Situação"); Marca = `marca_id`; Tipo Produto = `tipo_item` (decididos por associação; o usuário verifica depois). Emissao/Cliente = `data_emissao` por dia; Data Emissão = `data_emissao` por dia; Documentos/Itens tratado como Documento (sem arquivo).
- A1: o argumento `"daily"` no `Sum` é aprovado SOMENTE em `_DataEmissao` e `_EmissaoCliente` (`Sum(..., {documento.data_emissao}, "daily")`), com grupo "para cada dia". Registrar no changelog.
- C1: o usuário aceita o risco da versão de runtime dos clientes (não verificada).
- C2: relatório GERAL, arquivos novos, o base não muda; o usuário publica manualmente.
- E1: `_EmissaoCliente` e `_DataEmissao` são mantidos como dois arquivos, mesmo idênticos.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento somente leitura e decisão (Priority: P1)

O responsável recebe um levantamento do OrdemServicoDocumento.rpt, sem nenhuma alteração: (a) todas as fórmulas, totais, seções e resumos que referenciam documento.id além do grupo e da TotalMargemPercentual; (b) para cada agrupamento da lista, o campo equivalente já existente no relatório base, ou PENDENTE quando não existir; (c) proposta de campo/combinação para os agrupamentos compostos (Emissao/Cliente, Documentos/Itens) e de data (Data Emissão); (d) parecer sobre se o texto do cabeçalho do grupo (Ordem de Serviço, Cliente, Telefone, Placa, Marca/Modelo, Ano) faz sentido em cada agrupamento.

**Why this priority**: Nenhum arquivo pode ser criado antes das decisões do usuário; é a base de todo o resto.

**Independent Test**: Entregar o documento de levantamento e confirmar que o hash do base e de todos os .rpt existentes permanece igual.

**Acceptance Scenarios**:

1. **Given** o base aberto somente leitura, **When** o levantamento roda, **Then** lista cada item que usa documento.id e marca quais dependem do agrupamento, sem alterá-los.
2. **Given** a lista de agrupamentos, **When** o levantamento roda, **Then** cada um tem campo equivalente identificado ou está marcado PENDENTE, sem campo derivado ou inventado.
3. **Given** agrupamentos compostos ou de data, **When** o levantamento roda, **Then** há uma proposta explícita aguardando confirmação do usuário.

---

### User Story 2 - Criar as variações aprovadas (Priority: P2)

Para cada agrupamento aprovado e com campo equivalente, é criado `OrdemServicoDocumento_<Agrupamento>.rpt` na raiz de RELATÓRIOS, copiado do base, trocando somente o campo do grupo #1 (ordem crescente) e as ocorrências de {documento.id} nas funções Sum da TotalMargemPercentual.

**Why this priority**: Entrega o valor principal, mas depende das decisões da história 1.

**Independent Test**: Abrir cada arquivo no SDK, conferir o campo do grupo, a ordem e que a comparação com o base difere só nos dois pontos.

**Acceptance Scenarios**:

1. **Given** backup do base com hash confirmado e gate de abertura aprovado, **When** a variação é criada, **Then** o arquivo abre sem erro e agrupa pelo campo correto em ordem crescente.
2. **Given** a variação criada, **When** comparada ao base, **Then** a diferença é só o grupo e a TotalMargemPercentual, sem documento.id restante nesses dois itens e com a lógica da fórmula intacta.
3. **Given** um nome já existente na raiz, **When** a criação é tentada, **Then** para sem sobrescrever e pergunta.

---

### User Story 3 - Entrega e registro (Priority: P3)

O usuário recebe a lista de arquivos criados, a lista de PENDENTES e o changelog com o campo de agrupamento de cada arquivo, para revisar e enviar manualmente aos clientes.

**Why this priority**: Fecha a rastreabilidade; nada é enviado ao cliente pelo agente.

**Independent Test**: Conferir uma entrada de changelog por arquivo criado, com campo usado e hash.

**Acceptance Scenarios**:

1. **Given** variações criadas, **When** a entrega é montada, **Then** cada uma tem entrada no changelog com o campo de agrupamento.
2. **Given** agrupamentos PENDENTES, **When** a entrega é montada, **Then** estão listados e não geraram arquivo.

### Edge Cases

- Campo de agrupamento com valores nulos ou vazios: reportar como risco no levantamento.
- Campo de tipo diferente de número (texto, data): a ordem crescente segue o tipo; reportar.
- Agrupamento composto sem campo único: não criar até confirmação.
- Fórmulas além da TotalMargemPercentual que usam documento.id: listar, nunca alterar sem decisão do usuário.
- Falha de validação em qualquer variação: parar e perguntar.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O levantamento MUST ser somente leitura e concluído antes de qualquer criação de arquivo.
- **FR-002**: O levantamento MUST listar todo item (fórmula, total, seção, resumo) que referencia documento.id, sem alterar; o usuário decide caso a caso.
- **FR-003**: Cada agrupamento MUST ter campo equivalente existente no base ou ser marcado PENDENTE; campos nunca são derivados nem inventados.
- **FR-004**: Para Emissao/Cliente, Documentos/Itens e Data Emissão, o levantamento apresentou opções e o usuário escolheu: Emissao/Cliente e Data Emissão = `data_emissao` por dia; Documentos/Itens = Documento (sem arquivo).
- **FR-005**: O texto do cabeçalho do grupo MUST permanecer igual ao base em todas as variações; o levantamento MUST apenas reportar onde ele não faz sentido.
- **FR-006**: "Documento" (e Documentos/Itens) MUST NOT gerar arquivo novo.
- **FR-007**: O escopo é a lista de 19 agrupamentos, confirmada completa pelo usuário. "Documento" e "Documentos/Itens" não geram arquivo; resultam 17 arquivos (piloto Cliente + 16). Status, Marca e Tipo Produto usam campo escolhido por associação, registrado com o motivo, para verificação posterior do usuário.
- **FR-008**: Antes de copiar, MUST existir backup do base em BACKUPS com hash confirmado.
- **FR-009**: Cada variação MUST ser um arquivo novo `OrdemServicoDocumento_<Agrupamento>.rpt` na raiz, sem acentos nem barras, sem sobrescrever nada.
- **FR-010**: Cada variação MUST alterar somente (a) o campo do grupo #1, em ordem crescente, e (b) as ocorrências de `{documento.id}` usadas como campo de agrupamento dentro de `Sum(...)` nas fórmulas `TotalMargemPercentual` e `TotalMargemPorcentagemGeral`, mantendo a lógica. A criação MUST abortar se houver `{documento.id}` nessas fórmulas fora de um `Sum`.
- **FR-011**: Conexão, credenciais, campos de banco, layout, textos (inclusive cabeçalho do grupo, título e subtotal), demais fórmulas, ordenação dos registros e subrelatórios MUST permanecer idênticos ao base. Totais cumulativos (7 campos) e objetos de rodapé que acompanham o grupo automaticamente MUST ser apenas listados, não editados.
- **FR-012**: O teste de abertura somente leitura (motor 13.0.33.4485, processo x86) MUST estar aprovado antes de implementar.
- **FR-013**: Cada variação MUST ser validada: abre sem erro, agrupa pelo campo correto em ordem crescente, sem documento.id nos dois itens alterados, diferença só nesses pontos.
- **FR-014**: Cada arquivo criado MUST ter entrada no changelog com o campo de agrupamento usado.
- **FR-015**: O base e todos os outros .rpt MUST permanecer inalterados (hash conferido); nada é copiado entre pastas de clientes nem enviado a clientes.
- **FR-017**: Em `_DataEmissao` e `_EmissaoCliente`, o grupo MUST ser "para cada dia" e o `Sum` MUST usar `{documento.data_emissao}, "daily"` (aprovado pelo usuário; único caso com argumento adicional).
- **FR-016**: Ambiguidade ou falha de validação MUST parar o processo e perguntar.

### Key Entities

- **Relatório base**: OrdemServicoDocumento.rpt, agrupado por documento.id; fonte das cópias; nunca alterado.
- **Variação**: cópia do base com outro campo de grupo e a TotalMargemPercentual ajustada.
- **Agrupamento**: opção da lista "Agrupamento/Modelo" do sistema, com campo equivalente, PENDENTE, ou composto/data a confirmar.
- **Levantamento**: documento somente leitura com dependências de documento.id, mapa agrupamento→campo e parecer do cabeçalho.
- **Entrada de changelog**: registro por arquivo criado (campo usado, backup, hash).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos arquivos .rpt existentes mantêm o hash original após o trabalho.
- **SC-002**: 100% das variações criadas abrem sem erro e agrupam pelo campo correto em ordem crescente.
- **SC-003**: 0 ocorrências de documento.id no grupo e nas duas fórmulas alteradas de cada variação.
- **SC-004**: A comparação com o base mostra diferença somente no grupo, nas 2 fórmulas e nos reflexos automáticos (7 totais cumulativos e 12 objetos de rodapé); nenhuma outra.
- **SC-005**: 100% dos agrupamentos da lista aparecem como arquivo criado, PENDENTE ou sem arquivo ("Documento" e "Documentos/Itens").
- **SC-006**: Existe 1 entrada de changelog por arquivo criado, com o campo de agrupamento.
- **SC-007**: Nenhum arquivo é criado antes da aprovação do levantamento pelo usuário.

## Assumptions

- Os agrupamentos são os 19 da lista confirmada; "Documento" não gera arquivo (18 candidatos).
- O nome do agrupamento no arquivo segue a lista, sem acentos e barras (ex.: Regiao, EmissaoCliente, TipoAtendimento, CondicaoPagamentos, DataEmissao).
- O levantamento usa o SDK local x86 em modo somente leitura, como no ExtratoCaixaBanco_NOVO.
- Os arquivos ficam na raiz como relatórios gerais; a revisão e o envio são do usuário.
- Relatório GERAL na raiz; todos os clientes usam o mesmo arquivo; arquivos novos, o base não muda; o usuário publica manualmente (C2).
- Risco aceito pelo usuário: versão de runtime dos clientes não verificada (C1, Princípio VII; mesmo aceite da feature 001).
- Fora do escopo e apenas reportados: ordenação dos registros por `documento.id` dentro do grupo, fórmulas dos 5 subrelatórios que usam `documento.id`, título fixo "Agrupado por Documento", cabeçalho e subtotal "Ordem de Serviço".
- Dados de teste são fictícios (não são dados reais); a validação em PDF é por texto e coordenadas.
- `_EmissaoCliente` e `_DataEmissao` ficam equivalentes (mesmo conteúdo lógico) e são mantidos como dois arquivos (E1).
