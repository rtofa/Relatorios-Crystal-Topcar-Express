# Feature Specification: Comissão O.S. por vendedor - versão "lucro bruto"

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

**Feature Branch**: `006-comissao-os-bruto`

**Created**: 2026-12-23

**Status**: Implementado em 2026-12-23; falta a conferência com dados reais (T017)

**Input**: User description: "Criar um novo relatório, ComissaoOrdemServicoBruto.rpt, a partir do arquivo já validado ComissaoOrdemServicoLiquido_NOVO.rpt" (texto completo na conversa de 2026-12-23)

## Classificação

Relatório **GERAL** (módulo Vendas), confirmado pelo responsável.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Ver a comissão com o total bruto de cada documento (Priority: P1)

Quem confere comissões abre o novo relatório e vê, por vendedor, uma linha por documento sem as colunas Custo e Liquido, e com a coluna Total Geral (produtos mais serviços, menos desconto).

**Why this priority**: é o motivo do novo relatório.

**Independent Test**: emitir com dados de teste do vendedor 5.007 e conferir as linhas e o total.

**Acceptance Scenarios**:

1. **Given** o documento 250 (385,22; 214,84; desconto 0,47), **When** o relatório é emitido, **Then** Total Geral é 600,06.
2. **Given** o documento 204 (700,00; 0,00; desconto 84,46), **Then** Total Geral é 700,00.
3. **Given** o documento 254 (0,00; 100,00; desconto 1,00), **Then** Total Geral é 100,00.
4. **Given** o vendedor 5.007 (6.150,88; 4.911,94; desconto 151,95), **Then** o Total Geral da linha de total é 11.062,82.
5. **Given** qualquer documento, **Then** as colunas Custo e Liquido não aparecem no formato detalhado.

### User Story 2 - Nada mais muda (Priority: P1)

As colunas mantidas, o formato Simplificado, o Resumo Geral e o arquivo de origem continuam como estão.

**Why this priority**: o relatório de origem já foi validado e não pode regredir.

**Independent Test**: emitir origem e novo com os mesmos dados e comparar.

**Acceptance Scenarios**:

1. **Given** os mesmos dados, **Then** Documento, Emissão, Cliente, Total Produtos, Total Serviços, Desconto, % Comissão e Vl. Comissão são iguais nos dois relatórios.
2. **Given** os mesmos dados, **Then** as saídas Simplificado e Resumo Geral são idênticas, exceto data e hora de impressão.
3. **Given** a entrega concluída, **Then** o arquivo de origem tem o mesmo hash de antes.

### Edge Cases

- Total Geral negativo (devolução) aparece com sinal.
- O desconto não altera o Total Geral.
- Item que não é produto nem serviço não entra em Total Produtos nem em Total Serviços, como na origem, e portanto não entra em Total Geral; o desconto dele continua na coluna Desconto. Exceção herdada: tipo nulo conta como produto (a coluna não aceita nulo no banco).
- Já existe arquivo com o nome do novo relatório: parar, nunca sobrescrever.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O novo relatório MUST ser o arquivo `ComissaoOrdemServicoBruto.rpt`, na mesma pasta da origem, criado como cópia; a criação MUST parar se o nome já existir.
- **FR-002**: O arquivo de origem e todos os demais relatórios MUST permanecer inalterados.
- **FR-003**: No formato detalhado, as colunas Custo e Liquido MUST ser retiradas do cabeçalho, das linhas de documento e da linha de total por vendedor. Só os objetos exibidos são removidos; cálculos dos quais outros elementos dependem MUST ser mantidos.
- **FR-004**: A coluna Total Geral MUST ficar no lugar de Liquido e valer, por documento, Total Produtos + Total Serviços. O Desconto é só informativo, pois já está embutido nos dois totais (correção do responsável em 2026-12-23).
- **FR-005**: A linha de total do vendedor MUST mostrar a soma do Total Geral das linhas de documento.
- **FR-006**: Total Geral MUST usar o formato numérico das demais colunas (duas casas, separador de milhar, negativo com sinal).
- **FR-007**: As demais colunas MUST manter valores e comportamento da origem, inclusive Vl. Comissão e % Comissão, calculados como hoje.
- **FR-008**: Simplificado e Resumo Geral MUST ficar exatamente como na origem.
- **FR-009**: Nenhum campo novo de banco e nenhuma alteração de conexão, cabeçalho, logo, título ou orientação da página.
- **FR-010**: Título, uso do espaço liberado e base da comissão MUST ser apenas propostos, sem aplicar, até confirmação.
- **FR-011**: A primeira entrega MUST ser somente leitura em relação a relatórios; o arquivo novo só é criado após confirmação.
- **FR-012**: Antes de copiar, MUST haver backup da origem com hash conferido; a alteração MUST ser registrada no changelog; a abertura no motor x86 aprovado MUST ser testada antes de implementar.

### Key Entities

- **Documento do vendedor**: uma linha, com emissão, cliente, totais de produtos e serviços, desconto, total geral, percentual e comissão.
- **Total do vendedor**: somas das linhas de documento do vendedor.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: O relatório abre e exporta sem erro, detalhado e simplificado.
- **SC-002**: 100% das linhas têm Total Geral = Total Produtos + Total Serviços, e os quatro exemplos conferem.
- **SC-003**: Nenhuma coluna Custo ou Liquido aparece nas linhas, no cabeçalho e no total por vendedor do detalhado.
- **SC-004**: Zero diferença nos valores das colunas mantidas, no Simplificado e no Resumo Geral em relação à origem.
- **SC-005**: O hash do arquivo de origem é o mesmo antes e depois.

## Assumptions

- "Não mostra Custo nem Liquido" vale para as colunas do formato detalhado. O Resumo Geral, impresso ao final do detalhado, e o Simplificado continuam com as duas, porque o pedido manda mantê-los exatamente como estão.
- Vl. Comissão continua calculado sobre a base atual (valor menos custo), mesmo sem essa base visível.
- Os documentos e totais do exemplo são reproduzidos com dados de teste fictícios; o que não foi informado é preenchido para fechar os totais. Isso confere a fórmula, não o significado dos campos no banco.
- Sem conexão com banco: a conferência com dados reais é do responsável.
