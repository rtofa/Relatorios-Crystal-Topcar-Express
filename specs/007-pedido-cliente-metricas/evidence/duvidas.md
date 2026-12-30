# Dúvidas (feature 007)

Nenhum `.rpt` será alterado ou criado antes destas respostas.

## D-01 — Valor de venda total (V.V.T.)

No modelo, V.V.T. = `valor_total` − `valor_desconto_rateio`. A fonte do pedido tem `valor_total` (hoje exibido como "Vl. Total") e não tem o desconto rateado.

- **A (recomendada)**: V.V.T. fica PENDENTE; "Vl. Total" permanece como está.
- **B**: trocar o rótulo "Vl. Total" para "V.V.T.", mostrando `valor_total`. Só é correto se o responsável confirmar que o `valor_total` do pedido já vem com o desconto abatido. Se não vier, o relatório mostrará venda bruta como se fosse líquida.

**Resposta**:

## D-02 — Confirmação para relatório GERAL

`PedidoCliente_NOVO.rpt` é GERAL (afeta todos os clientes que o usarem). Com D-01 = A não há alteração no português; só é criado o `_ES`. Com D-01 = B muda o rótulo e entra a legenda. Confirma a opção e a proposta de posicionamento da seção 4 do levantamento (para quando os campos chegarem)?

**Resposta**:

## D-03 — `tipo_item` como indicador produto/serviço

A fonte do pedido tem `tipo_item`; o modelo usa `servico` (0/1). Sem o dicionário de valores, `tipo_item` não é usado. Perguntar ao responsável junto com os campos da seção 2. Não bloqueia: sem custo, a resposta não muda esta entrega.

**Resposta**:

## D-04 — Sobreposição com a feature 006

A 006 (tarefas T040, T045 e T046) ainda não gerou o `PedidoCliente_NOVO_ES.rpt`.

- **A (recomendada)**: a 007 gera o `_ES`; a 006 passa a só conferir o arquivo, sem regenerar.
- **B**: a 007 espera o lote de Vendas da 006.

**Resposta**:
