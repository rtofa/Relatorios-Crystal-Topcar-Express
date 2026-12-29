# Feature Specification: Métricas de custo, venda e lucro no PedidoCliente_NOVO

**Feature Branch**: `main` (sem branch própria; spec em `specs/007-pedido-cliente-metricas`)

**Created**: 2026-12-29

**Status**: Draft (aguardando as decisões de `evidence/duvidas.md`)

**Input**: User description: "Acrescentar métricas ao relatório de pedido agrupado por cliente (PedidoCliente_NOVO.rpt): custo de venda, valor de venda, valor de venda total e lucro, usando o OrdemServicoCliente.rpt como modelo" (texto integral no pedido do usuário).

## Contexto

A feature 005 criou o `PedidoCliente_NOVO.rpt` no padrão do `OrdemServicoCliente.rpt`. O cliente pediu que ele mostre custo de venda, valor de venda, valor de venda total e lucro.

| Métrica pedida | Coluna do modelo |
|---|---|
| Custo de venda | V.C.U. e V.C.T. |
| Valor de venda | V.V.U. |
| Valor de venda total | V.V.T. |
| Lucro | L.B.$ |

| Papel | Arquivo | Regra |
|---|---|---|
| Modelo | `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt` | somente leitura |
| Alvo | `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` | GERAL; alterar só após confirmação, com backup e hash |
| Novo | `VENDAS\Pedidos\PedidoCliente_NOVO_ES.rpt` | gerado do português final |

O estado atual e o mapeamento campo a campo estão em [evidence/levantamento.md](evidence/levantamento.md).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Levantamento das quatro métricas, somente leitura (Priority: P1)

O usuário recebe o que o relatório já mostra, o que falta, o campo da fonte do pedido que corresponde a cada métrica, a lista PENDENTE para repassar ao pessoal responsável, a proposta de posicionamento e as dúvidas.

**Why this priority**: é a primeira entrega exigida e define se há algo a alterar no relatório.

**Independent Test**: conferir `levantamento.md` e `duvidas.md` e que todos os `.rpt` mantêm o hash.

**Acceptance Scenarios**:

1. **Given** o relatório atual, **When** o levantamento é entregue, **Then** cada métrica aparece como JÁ EXIBIDA, PODE SER ACRESCENTADA, PENDENTE (com o campo faltante) ou DEPENDE DE DECISÃO.
2. **Given** o levantamento entregue, **When** os hashes são conferidos, **Then** nenhum `.rpt` foi criado ou alterado.

---

### User Story 2 - Aplicar as métricas acordadas (Priority: P2)

Depois da confirmação, o `PedidoCliente_NOVO.rpt` mostra as métricas possíveis nos níveis acordados. Se as decisões não permitirem acrescentar nada, o arquivo não é alterado.

**Why this priority**: é o pedido do cliente, mas depende das decisões da história 1 e dos campos da fonte.

**Independent Test**: executar com dados fictícios e conferir os totais contra o cálculo manual.

**Acceptance Scenarios**:

1. **Given** as decisões registradas, **When** o relatório é alterado, **Then** cada métrica aprovada aparece nos níveis aprovados, com a mesma fórmula do modelo.
2. **Given** uma métrica sem campo na fonte, **When** o relatório é entregue, **Then** ela consta como PENDENTE, sem coluna com valor inventado, derivado ou zerado.
3. **Given** a alteração, **When** ela é feita, **Then** existe backup com hash idêntico ao do arquivo anterior e registro no changelog.

---

### User Story 3 - Versão em espanhol (Priority: P3)

O usuário recebe o `PedidoCliente_NOVO_ES.rpt`, gerado do português final, com o glossário vigente.

**Why this priority**: exigência do Princípio XIV; só pode ser feita depois do português final.

**Independent Test**: executar PT e ES com os mesmos dados fictícios e comparar números e estrutura.

**Acceptance Scenarios**:

1. **Given** o português final validado, **When** a versão ES é gerada, **Then** só os textos fixos diferem e os números são os mesmos.
2. **Given** um termo fora do glossário, **When** ele é encontrado, **Then** é proposto e só é usado após aprovação.

### Edge Cases

- Campo de custo ou desconto rateado ausente: métrica PENDENTE; nenhum outro campo é usado no lugar sem decisão.
- `valor_total` nulo: segue o tratamento do modelo na fórmula replicada.
- Lucro negativo (custo maior que a venda): exibido com o sinal, como no modelo.
- Formato detalhado e simplificado (`{@Simplificado}` = 0 e 1): as métricas são conferidas nos dois.
- Texto em espanhol que não couber no objeto: reportado; largura só muda com aprovação.
- Arquivo bloqueado, `_ES` já existente ou validação que falha: parar e perguntar.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A primeira entrega MUST ser somente leitura: levantamento e `duvidas.md`.
- **FR-002**: O levantamento MUST indicar, para cada métrica, o que o relatório já mostra, o campo da fonte do pedido e a proposta de posicionamento nos dois formatos.
- **FR-003**: Só MUST ser usados campos existentes na fonte do PedidoCliente. Métrica sem campo MUST constar como PENDENTE, na lista para o pessoal responsável.
- **FR-004**: O lucro MUST ser calculado somente se venda e custo existirem na fonte e com a fórmula do modelo (valor total do item menos custo total).
- **FR-005**: O posicionamento (detalhe, subtotal por cliente, totalizadores, detalhado e simplificado) MUST replicar o modelo, após confirmação.
- **FR-006**: O `PedidoCliente_NOVO.rpt` MUST NOT ser alterado antes da confirmação, e a alteração MUST ter backup e hash (Princípio IV).
- **FR-007**: MUST ser entregue o `PedidoCliente_NOVO_ES.rpt`, gerado do português final, na mesma pasta, com o glossário vigente (Princípio XIV).
- **FR-008**: Conexões, credenciais e servidores MUST permanecer intocados; testes somente com dados fictícios.
- **FR-009**: Todos os demais `.rpt` MUST manter o hash.
- **FR-010**: A validação MUST incluir abertura pelo motor em x86, execução com dados fictícios, cálculo manual, comparação com o backup e comparação PT x ES.
- **FR-011**: Alterações e criação MUST ser registradas em `BACKUPS\CHANGELOG.md`; entrega sem envio a clientes; commit e push só após validação (Princípios VIII, XII, XIII).

### Key Entities

- **Item de pedido**: linha do relatório; documento, produto, quantidade, valor unitário, valor total.
- **Cliente**: grupo do relatório, com subtotais.
- **Métrica**: custo, venda unitária, venda total ou lucro; cada uma com campo de origem, fórmula do modelo e situação.
- **Pendência**: métrica ou campo que a fonte do pedido não fornece.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 4 de 4 métricas aparecem nos níveis acordados ou constam como PENDENTE com o campo faltante identificado.
- **SC-002**: 100% dos totais e subtotais das métricas exibidas conferem com o cálculo manual.
- **SC-003**: PT e ES mostram os mesmos números em 100% dos campos, nos dois formatos.
- **SC-004**: 0 arquivos `.rpt` alterados além dos previstos.
- **SC-005**: 0 arquivos `.rpt` criados ou alterados antes da confirmação.

## Assumptions

- **Risco de runtime aceito pelo usuário** (2026-12-29): a versão do runtime nos clientes não está informada; a verificação usa o motor 13.0.33.4485 desta máquina, em x86.
- O relatório é GERAL: a alteração afeta todos os clientes e exige confirmação explícita.
- O nome de arquivo atual é mantido; a constituição não exige outro.
- DESC. e L.B.% não foram pedidos e ficam fora do escopo.
- Os resumos e o Resumo Geral do modelo ficam fora do escopo (não existem no relatório de pedido desde a 005).
- A feature 006 ainda não gerou o `_ES` deste relatório (lote de Vendas pendente); ver D-04.
