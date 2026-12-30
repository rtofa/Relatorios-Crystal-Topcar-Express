# Pacote de entrega: PedidoCliente_NOVO.rpt (feature 005)

Arquivo: `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` (**GERAL**, pasta de módulo VENDAS). SHA-256 `ABB66BF070F1B594E3540098E6215CC154FDA8C34E2C0D95EB6A55FAEDA71520`. **Nada foi enviado a clientes**; a publicação é manual (Princípio XII).

## Item do modelo x situação

| Item do modelo | Situação no NOVO | Decisão / observação |
|---|---|---|
| Página A4 paisagem, margens | APLICADO | D-12 |
| Cabeçalho: logo e empresa parametrizáveis, Data Inicial/Final, página | APLICADO | `{@Empresa}`, `Imagens.Logotipo` (FR-009, `identidade-novo.md`) |
| Título | APLICADO (texto trocado) | T-01 "Relatório de Pedido Agrupado por Cliente" |
| Legenda de siglas | APLICADO parcial | só DOC. e V.V.U.; demais siglas dependem de itens PENDENTES |
| Colunas Cod. - Produto, DOC., QTD., V.V.U. | APLICADO | campos `produto_id`, `nome_produto`, `id`, `quantidade`, `valor_unitario` |
| Coluna Vl. Total | MANTIDA da base | com o rótulo da base; NÃO é o V.V.T. (D-09 opção A) |
| Grupo por cliente, subtotal, Totalizadores (QTD., Vl. Total) | APLICADO | grupo `cliente_id` (D-01) |
| Total Vendas | APLICADO como "Total de Pedidos" | T-04; `DistinctCount(id)` |
| Formatos detalhado e simplificado | APLICADO | D-08, `@Simplificado = 0` padrão |
| Rodapé: data/hora e nome do aplicativo | APLICADO | "M8 Sistemas" (D-13) |
| Colunas ICMS/COFINS/PIS da base | REMOVIDAS no NOVO | D-06a |
| "Verdadeiro" (`@cabpagamento`) | NÃO replicado | D-05 |
| Separadores numéricos | padrão "," decimal e "." milhar | D-07 |
| V.C.U., V.C.T., DESC., V.V.T., L.B.$, L.B.%, Lucratividade, Ticket Médio, Total Produtos/Serviços/Geral Bruto/Líquido/Descontos, Total de Veículos, Q.V.A., V.P.A., V.P.V., M.P.V. | PENDENTE | campos ausentes (`pendencias.md`, D-02, D-09, D-10) |
| Resumos (condição de pagamento, atendente, situação, veículo), gráficos e SubOcultar | PENDENTE | D-03 opção A, D-11 |

## Validação (SC-001 a SC-007)

| Critério | Resultado | Evidência |
|---|---|---|
| SC-001 abre em x86 | APROVADO | `first-test-novo.md`, `validate-open.md` |
| SC-002 cada item com contrapartida ou PENDENTE | APROVADO | tabela acima, `levantamento.md`, `pendencias.md` |
| SC-003 totais conferem (os aplicados) | APROVADO | `calculo-manual.md`, `comparacao-valores.md` (detalhado e simplificado; idêntico ao controle da base) |
| SC-004 demais `.rpt` com hash idêntico | APROVADO | `integridade-final.md` |
| SC-005 estrutura x exemplo (somente rótulos e posições) | APROVADO com observações | `comparacao-estrutura.md`: rótulos presentes coincidem em posição e tamanho; ausentes só os de itens PENDENTES; legenda e título diferem por decisão |
| SC-007 conexões idênticas | APROVADO | `validate-open.md`: conexão, tabelas, campos e fórmulas iguais à base |

Observação de risco: o PDF de exemplo foi usado só para rótulos e posições; nenhum número ou nome dele foi gravado.

## Revisão de conformidade (Governança)

- Pull feito antes de alterar (`git-pull.md`, `git-pull-2.md`): sim.
- Classificação GERAL registrada; original não alterado: sim.
- Backup criado e confirmado (tamanho e SHA-256 idênticos): `BACKUPS\VENDAS\Pedidos\PedidoCliente_20261228-1106.rpt`.
- Conexões e credenciais intocadas; scripts do SDK fora de RELATÓRIOS (pasta `tools`): sim.
- Changelog gravado em `BACKUPS\CHANGELOG.md`: sim.
- Validação sem divergência não explicada: sim.
- Entrega sem envio a clientes: sim. Risco de runtime: aceito pelo usuário.
- Push: ver passo 8 (T034).
