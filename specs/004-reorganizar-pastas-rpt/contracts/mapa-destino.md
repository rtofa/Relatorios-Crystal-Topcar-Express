# Contrato: mapa de destino e evidências

## Pastas permitidas (criadas só se receberem arquivo)
`VENDAS\Orcamentos`, `VENDAS\Ordens de Servicos`, `VENDAS\Pedidos`, `VENDAS\Comissao OS`, `FINANCEIRO\Extrato Caixa-Banco`, `FINANCEIRO\Pagamentos`, `Relatórios Padrões` (decisão do usuário em 2026-12-22; condicionada à emenda v1.4.0 da constituição). Nenhuma outra pasta é criada.

## Mapa proposto
| Arquivos | Destino | Status |
|---|---|---|
| OrdemServicoDocumento.rpt e OrdemServicoDocumento_*.rpt (base + 17 variações = 18) | VENDAS\Ordens de Servicos | proposto |
| ExtratoCaixaBanco.rpt, ExtratoCaixaBanco_NOVO.rpt | FINANCEIRO\Extrato Caixa-Banco | proposto |
| PagamentosContaContabil.rpt, PagamentosContaContabil_NOVO.rpt | FINANCEIRO\Pagamentos | proposto |
| ComissaoOrdemServicoDocumentoLiquido.rpt, ComissoesLiquido.rpt | VENDAS\Comissao OS | proposto |
| Orcamento.rpt, OrcamentoCliente.rpt | VENDAS\Orcamentos | proposto |
| PedidoCliente.rpt | VENDAS\Pedidos | proposto |
| OrdemServico.rpt, OrdemServicoModelo2.rpt, OrdemServicoOficina.rpt, EstoqueSaldoFamilia.rpt | Relatórios Padrões (decisão do usuário) | decidido, aguarda emenda v1.4.0 |

Cada linha só se confirma pelo título e conteúdo lidos (R2); divergência rebaixa para A CONFIRMAR.

## Evidências (em `specs\004-reorganizar-pastas-rpt\evidence\`)
`baseline-reorganizacao.json` (nome, tamanho, mtime, SHA-256 antes), `mapa-destino.md` (tabela da entrega 1), `referencias.md` (citações por arquivo e tipo), `backup-reorganizacao.md`, `movimentacao.md` (hash antes/depois por arquivo), `abertura.md` (carga por arquivo), `referencias-atualizadas.md`, `pacote-entrega.md`.

## Invariantes
- Antes da aprovação: 0 mudanças em `RELATÓRIOS` fora de `specs\004...`.
- Depois: 0 `.rpt` na raiz (exceto os que o usuário mantiver na raiz como "a confirmar" sem decisão); 31 = soma dos destinos; hashes iguais.
- Nunca: copiar em vez de mover, renomear, apagar, sobrescrever.
