# Feature Specification: Relatórios de comissão O.S. para o cliente CARTECH

**Feature Branch**: `008-comissao-cartech`

**Created**: 2026-12-30

**Status**: Pronta para o plano

**Input**: User description: "criar uma versão de ComissaoOrdemServicoBruto.rpt e de ComissaoOrdemServicoDocumentoBruto.rpt para o cliente CARTECH, em uma pasta própria, no padrão do ComissaoOrdemServicoLiquido_NOVO.rpt, com Total Geral = Total Produtos + Total Serviços - Desconto"

## Classificação

Os novos arquivos são de **CLIENTE** (CARTECH). As origens são relatórios **GERAIS** e não são alteradas. A cópia de geral para cliente foi pedida explicitamente. Por ser de cliente, não há versão em espanhol.

## Situação atual das origens (verificada em 2026-12-30)

| Aspecto | ComissaoOrdemServicoBruto | ComissaoOrdemServicoDocumentoBruto |
|---|---|---|
| Linha | uma por documento | uma por documento |
| Colunas | Documento, Emissão, Cliente, Total Produtos, Total Serviços, Desconto, Total Geral, % Comissão, Vl. Comissão | Documento, Emissão, Pessoa, Valor Produtos, Valor Serviços, Valor Venda, Valor Comissão |
| Produtos e serviços | valor com desconto embutido (informado pelo responsável em 2026-12-23) | valor bruto do item |
| Total | produtos + serviços | produtos + serviços |
| Comissão | (valor - custo) x percentual | valor de comissão gravado no sistema |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - CARTECH vê o total geral com o desconto subtraído, no relatório por vendedor (Priority: P1)

**Independent Test**: emitir a versão CARTECH e conferir o Total Geral de cada linha e do vendedor.

**Acceptance Scenarios**:

1. **Given** um documento com Total Produtos 385,22, Total Serviços 214,84 e Desconto 0,47, **Then** Total Geral é 599,59.
2. **Given** um vendedor com 6.150,88, 4.911,94 e Desconto 151,95, **Then** o Total Geral do vendedor é 10.910,87.
3. **Given** os mesmos dados, **Then** Documento, Emissão, Cliente, Desconto, % Comissão e Vl. Comissão são iguais aos do ComissaoOrdemServicoBruto.

### User Story 2 - CARTECH vê o mesmo padrão no relatório por documento (Priority: P2)

**Independent Test**: emitir a segunda versão CARTECH e conferir colunas e totais.

**Acceptance Scenarios**:

1. **Given** um documento com produtos, serviços e desconto, **Then** a linha mostra Total Produtos, Total Serviços, Desconto, Total Geral = produtos + serviços - desconto, % Comissão e Vl. Comissão.
2. **Given** vários documentos do vendedor, **Then** a linha de total soma as linhas.

### User Story 3 - Nada muda nos relatórios gerais (Priority: P1)

**Acceptance Scenarios**:

1. **Given** a entrega concluída, **Then** os dois relatórios de origem têm o mesmo hash de antes.

### Edge Cases

- Total Geral negativo aparece com sinal.
- Documento sem desconto: Total Geral = Total Produtos + Total Serviços.
- Já existe arquivo com o mesmo nome na pasta do cliente: parar, nunca sobrescrever.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: MUST existir a pasta de cliente `CARTECH` (constituição v1.8.0) com `ComissaoOrdemServicoBruto.rpt` e `ComissaoOrdemServicoDocumentoBruto.rpt`, criados como cópias.
- **FR-002**: Nos dois, Total Produtos e Total Serviços MUST ser valores antes do desconto, e Total Geral, por documento, Total Produtos + Total Serviços - Desconto, para o desconto entrar uma única vez. O total do vendedor é a soma das linhas.
- **FR-003**: A versão por vendedor MUST diferir da origem somente em Total Produtos, Total Serviços (passam ao valor antes do desconto) e Total Geral.
- **FR-004**: A versão por documento MUST ter as colunas Documento, Emissão, Cliente, Total Produtos, Total Serviços, Desconto, Total Geral, % Comissão e Vl. Comissão, sem Custo nem Liquido, com linha de total por vendedor no mesmo padrão.
- **FR-005**: Nas duas versões, a comissão MUST seguir o ComissaoOrdemServicoLiquido_NOVO: (valor com desconto - custo) x percentual.
- **FR-006**: Os relatórios de origem MUST continuar como estão. Nas cópias, Simplificado e Resumo Geral MUST calcular a comissão da mesma forma que o detalhado, para os totais baterem. Na versão por documento, o "Valor Venda" do Simplificado, do Resumo Geral e o rodapé "Valor Total" MUST também subtrair o desconto. No restante, ficam como na origem (decisões do responsável em 2026-12-30).
- **FR-007**: Nenhum campo novo de banco, nenhuma alteração de conexão, cabeçalho, logo, título ou orientação.
- **FR-008**: MUST haver backup com hash das origens antes de copiar, registro no changelog e validação com dados de teste.

### Key Entities

- **Documento do vendedor**: uma linha, com emissão, cliente, produtos, serviços, desconto, total geral, percentual e comissão.
- **Total do vendedor**: soma das linhas.

## Success Criteria *(mandatory)*

- **SC-001**: Os dois relatórios CARTECH abrem e exportam sem erro, detalhado e simplificado.
- **SC-002**: 100% das linhas têm Total Geral = Total Produtos + Total Serviços - Desconto.
- **SC-003**: Zero alteração nos relatórios gerais (mesmo hash).

## Assumptions

- Os nomes dos arquivos são os mesmos das origens; a pasta identifica o cliente.
- "Padrão do ComissaoOrdemServicoLiquido_NOVO" significa uma linha por vendedor e documento (agrupando pelo número do documento), mesmas colunas e mesmo visual, incluindo o alargamento do Cliente e o espaço entre vendedores do ComissaoOrdemServicoBruto. Custo e Liquido ficam de fora por ser a versão bruta.
- O valor antes do desconto é o campo de valor bruto do item, usado hoje pelo relatório por documento. Que ele seja mesmo anterior ao desconto não foi conferido com dados reais.
- `ComissaoOrdemServicoDocumentoBruto.rpt` ainda não está no controle de versão; entra no commit desta feature (autorizado em 2026-12-30).
- O responsável aceitou em 2026-12-30 o risco de entregar sem conferir o runtime dos clientes.
- Validação só com dados fictícios; a conferência com dados da CARTECH é do responsável.
