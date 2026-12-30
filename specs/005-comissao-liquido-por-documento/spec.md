# Feature Specification: Comissão líquida agrupada por documento

**Feature Branch**: `005-comissao-liquido-por-documento`

**Created**: 2026-12-23

**Status**: Implementada no _NOVO; em revisão

**Input**: User description: "Alterar o layout do relatório 'Relatório de comissão O.S. agrupado por vendedor - valor líquido': dentro de cada vendedor, uma linha por documento, com Cliente, Total Produtos, Total Serviços, Custo, Desconto, Liquido, % Comissão e Vl. Comissão. Trabalhar só em uma cópia <NomeOriginal>_NOVO.rpt. Primeira entrega somente leitura (levantamento e mapeamento); implementação só após confirmação." (pedido completo na conversa de 2026-12-23; as regras dele estão refletidas abaixo)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento e mapeamento, somente leitura (Priority: P1)

O responsável recebe o levantamento do relatório atual (grupos, seções, campos, fórmulas, totais) e a tabela "elemento desejado -> campo equivalente ou PENDENTE", com as respostas aos pontos a verificar.

**Why this priority**: sem isso não há confirmação, e nada pode ser implementado.

**Independent Test**: todos os elementos desejados aparecem na tabela e nenhum relatório mudou (hash igual antes e depois).

**Acceptance Scenarios**:

1. **Given** o relatório alvo identificado sem dúvida, **When** o levantamento é feito, **Then** cada coluna desejada tem um campo existente ou PENDENTE, sem substituto derivado de outro dado.
2. **Given** dúvida entre os dois relatórios de comissão, **When** a identificação falha, **Then** o trabalho para e o responsável escolhe.

---

### User Story 2 - Uma linha por documento dentro do vendedor (Priority: P2)

Quem confere comissões vê, em cada vendedor, uma linha por documento com os totais daquele documento.

**Why this priority**: é o resultado pedido; depende da confirmação da história 1.

**Independent Test**: com dados de teste que reproduzam o exemplo, cada documento aparece em uma só linha e os valores batem com o relatório atual.

**Acceptance Scenarios**:

1. **Given** vendedor 5.007 e documento 250, **When** o relatório é emitido, **Then** há uma linha com Total Produtos 385,22, Total Serviços 214,84, Custo 85,39 e Liquido 514,67.
2. **Given** vendedor 5.778 e documento 250, **When** o relatório é emitido, **Then** a linha mostra Total Produtos 0,00 e Total Serviços 84,94.
3. **Given** o mesmo cliente nos documentos 250 e 251 com o mesmo vendedor, **When** o relatório é emitido, **Then** há duas linhas, uma por documento, em ordem crescente de número.

---

### User Story 3 - Total por vendedor com Total Serviços (Priority: P3)

A linha de total de cada vendedor soma as linhas de documento, incluindo Total Serviços.

**Why this priority**: fecha a conferência, sobre as linhas da história 2.

**Independent Test**: comparar cada total do vendedor com a soma das linhas e com o total atual.

**Acceptance Scenarios**:

1. **Given** um vendedor com vários documentos, **When** o relatório é emitido, **Then** cada total é a soma das linhas, e Total Produtos + Total Serviços é igual ao Valor Venda atual.

### Edge Cases

- Documento presente em mais de um vendedor (o exemplo mostra o documento 250 em 5.007 e em 5.778): cada linha soma só os itens daquele vendedor.
- % Comissão diferente entre itens do mesmo documento: não somar; mostrar Vl. Comissão / Liquido, ou 0,00 se o Liquido for zero.
- Documento só com produtos ou só com serviços: a outra coluna mostra 0,00.
- Itens de serviço de 1,00 além da linha "VALOR TOTAL DE SERVIÇOS": manter a soma atual e reportar possível dupla contagem.
- O relatório original não ordena os itens; o _NOVO ordena os documentos por número.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O alvo é `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido.rpt`, informado pelo usuário em 2026-12-23.
- **FR-002**: Antes de abrir qualquer relatório, o gate x86 do motor aprovado MUST passar (passou em 2026-12-23, motor 13.0.33.4485).
- **FR-003**: A primeira entrega MUST NOT criar nem alterar nenhum relatório.
- **FR-004**: A implementação MUST começar só após confirmação explícita do levantamento. Classificação: GERAL (módulo Vendas), confirmada pelo usuário.
- **FR-005**: Antes de criar a cópia, MUST existir backup do original com hash conferido.
- **FR-006**: O trabalho MUST ocorrer só em `<NomeOriginal>_NOVO.rpt`, na mesma pasta; o original e os demais relatórios ficam intactos.
- **FR-007**: Cada vendedor MUST mostrar uma linha por documento, com a soma sempre por documento e nunca por cliente.
- **FR-007a**: O documento MUST ser identificado pelo campo `documento`, o mesmo da coluna Documento (decisão do usuário em 2026-12-23; substitui `documento_fiscal_id`). Ordem crescente por número.
- **FR-007b**: Só o modo detalhado muda; Simplificado e Resumo Geral MUST sair iguais aos atuais.
- **FR-007c**: `eh_servico` 0 é produto e 1 é serviço; outro valor não é somado em nenhuma das colunas. Limitação aceita para nulo (o campo não aceita nulo no banco, conferido pelo usuário).
- **FR-008**: Colunas: Documento, Emissão, Cliente (no lugar de Produto/Serviço), Total Produtos (no lugar de Valor Venda), Total Serviços (nova, após Total Produtos), Custo, Desconto, Liquido, % Comissão, Vl. Comissão.
- **FR-009**: % Comissão MUST aparecer uma vez por documento e nunca somada; se variar, mostrar Vl. Comissão / Liquido, ou 0,00 quando o Liquido for zero.
- **FR-010**: A linha de total do vendedor MUST continuar e incluir Total Serviços.
- **FR-011**: Só campos, fórmulas e parâmetros já existentes; nenhum campo novo de dados e nenhuma mudança de conexão. Item sem campo fica PENDENTE e não é implementado.
- **FR-012**: O campo de cliente (razão social ou fantasia) MUST seguir o uso dos outros relatórios.
- **FR-013**: Cabeçalho, título, logo, conexões e orientação (Retrato) MUST permanecer. Ajustes de largura de coluna necessários MUST ser informados no levantamento.
- **FR-014**: A alteração MUST ser registrada no changelog. Nada é enviado aos clientes.

### Key Entities

- **Vendedor**: agrupa as linhas e recebe o total.
- **Documento**: número, emissão e cliente; uma linha por vendedor.
- **Item**: produto ou serviço, com venda, custo, desconto, líquido, % e valor de comissão.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% dos elementos desejados constam na tabela de mapeamento.
- **SC-002**: Cada par vendedor e documento aparece em exatamente uma linha, sem erro de abertura.
- **SC-003**: Total Produtos + Total Serviços é igual ao Valor Venda atual em 100% dos documentos cujos itens têm `eh_servico` 0 ou 1 (diferença 0,00).
- **SC-004**: Custo, Desconto, Liquido e Vl. Comissão batem com os totais atuais (diferença 0,00).
- **SC-005**: O relatório original tem o mesmo hash antes e depois.

## Assumptions

- "Sem criar nem alterar arquivo" na primeira entrega refere-se aos relatórios; os documentos desta especificação são criados normalmente.
- Os dados de teste são montados localmente a partir do exemplo; não há acesso a banco.
- Levantamento do alvo: [levantamento.md](levantamento.md).
- A versão de runtime dos clientes continua não informada (constituição, Princípio VII) e precisa ser definida ou aceita antes da entrega.
- O subrelatório ResumoGeral e o modo Simplificado não foram citados no pedido; ficam como estão, salvo decisão em contrário.
