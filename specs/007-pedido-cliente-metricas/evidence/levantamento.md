# Levantamento das quatro métricas (somente leitura, 2026-12-29)

Fontes: `inspect-novo.md` (leitura de hoje, x86; hash antes e depois `ABB66BF0…1520`) e, para o modelo, `005/evidence/inspect-modelo.md` e `probe-modelo.txt` (modelo com o mesmo hash `8D125938…F6` hoje). Nenhum `.rpt` foi criado ou alterado.

## 1. Situação por métrica

| Métrica | Coluna | Fórmula no modelo | Campo na fonte do pedido | No NOVO hoje | Situação |
|---|---|---|---|---|---|
| Custo unitário | V.C.U. | `@CustoUnitario` (por `servico`: `custo_item` ou `valor_custo_ultima_compra`) | nenhum | não | **PENDENTE** |
| Custo total | V.C.T. | `@CustoUnitario` × `quantidade` | só `quantidade` | não | **PENDENTE** |
| Valor de venda | V.V.U. | campo `valor_unitario` | `valor_unitario` | **sim**, coluna V.V.U. no detalhe | JÁ EXIBIDA |
| Valor de venda total | V.V.T. | `valor_total` − `valor_desconto_rateio` | `valor_total`; desconto rateado não existe | coluna **"Vl. Total"** com `valor_total`, sem desconto | **PENDENTE** como V.V.T. (D-01) |
| Lucro | L.B.$ | `valor_total` − custo total | `valor_total`; custo não existe | não | **PENDENTE** |

A fonte do pedido tem 79 campos; nenhum é de custo, de desconto ou indicador `servico`. `tipo_item` existe, mas o significado dos valores não é conhecido (D-03).

## 2. Pendências para o pessoal responsável

| Campo a incluir na fonte do pedido | O que é | Destrava |
|---|---|---|
| `custo_item` | custo unitário do item | V.C.U., V.C.T., L.B.$ |
| `valor_custo_ultima_compra` | custo da última compra (serviço sem custo informado) | V.C.U., V.C.T., L.B.$ |
| `servico` | 0 = produto, 1 = serviço (ou o dicionário de `tipo_item`) | V.C.U., V.C.T., L.B.$ |
| `valor_desconto_rateio` | desconto rateado do item | V.V.T. |
| `valor_total_com_rateio` | total do item com rateio (o modelo soma este campo na linha do formato simplificado) | V.V.T. no simplificado |

Confirmar também: o `valor_total` do pedido já vem com o desconto abatido? (D-01)

## 3. Pendências que ficaram da 005 ligadas a estas métricas

V.C.U., V.C.T., V.V.T. e L.B.$ constam como PENDENTE em `005/evidence/pendencias.md`, pelos mesmos campos. Nada mudou: a fonte do pedido continua com os mesmos 79 campos.

## 4. Proposta de posicionamento (réplica do modelo)

Posições em twips, já reservadas na 005.

### Formato detalhado

| Métrica | Posição | Linha de detalhe | Subtotal por cliente | Totalizadores |
|---|---|---|---|---|
| V.C.U. | 6840 | sim | não | não |
| V.C.T. | 8160 | sim | soma | soma |
| V.V.U. | 10800 | sim (já existe) | não | não |
| V.V.T. | 12240 | sim | soma | soma |
| L.B.$ | 13680 | sim | soma | soma |

### Formato simplificado (uma linha por cliente)

| Métrica | Posição | Linha do cliente | Totalizadores |
|---|---|---|---|
| V.C.T. | 9480 | soma | soma |
| V.V.T. | 12240 | soma | soma |
| L.B.$ | 13680 | soma | soma |

V.C.U. e V.V.U. não aparecem no simplificado.

Quando uma coluna entrar, entram junto o cabeçalho e a legenda da sigla (`V.C.U. = Valor Custo Unitário`, `V.C.T. = Valor Custo Total`, `V.V.T. = Valor Venda Total`, `L.B.$ = Lucro Bruto Valor`).

## 5. O que dá para acrescentar agora

**Nada**, sem novos campos ou sem a decisão D-01. O `PedidoCliente_NOVO.rpt` ficaria inalterado e a entrega possível seria a lista da seção 2 e o `PedidoCliente_NOVO_ES.rpt`.

"Vl. Total" (`valor_total`) já aparece nos mesmos níveis em que o modelo mostra o V.V.T.: detalhe, subtotal por cliente, linha do simplificado e totalizadores.

## 6. Observações sobre o modelo (só relato; nada a corrigir)

- `L.B.$` usa `valor_total`, sem abater o desconto rateado, mas `L.B.%` divide por `V.V.T.`, que abate. Com desconto, L.B.$ fica maior que `V.V.T. − V.C.T.`.
- No simplificado, a linha do cliente soma `documento.valor_total_com_rateio`; o detalhado soma a fórmula `valor_total − valor_desconto_rateio`. As duas só coincidem se os dados forem coerentes.

## 7. Versão em espanhol

As siglas já estão aprovadas no glossário: V.C.U., V.C.T., V.V.U., V.V.T. sem mudança; L.B.$ → B.B.$ (Beneficio Bruto Valor). Os textos atuais do NOVO constam no glossário. Se surgir texto novo na geração, será proposto antes de usar.
