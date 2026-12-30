# Primeiro teste, gate x86 e abertura (T002)

Registros completos: `first-test-modelo.md` e `first-test-base.md` (`first-test.ps1`, somente leitura, 2026-12-28).

| Arquivo | Processo | Motor | Abriu sem erro | Hash antes = depois |
|---|---|---|---|---|
| `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt` (modelo) | 32 bits | 13.0.33.4485 | sim | sim (`8D125938…F84F6`) |
| `VENDAS\Pedidos\PedidoCliente.rpt` (base) | 32 bits | 13.0.33.4485 | sim | sim (`E587264D…2505C`) |

**Resultado: APROVADO.** Observação: o texto "arquivo na raiz de RELATORIOS" que `first-test.ps1` imprime em "Tipo do relatorio" é rótulo antigo da ferramenta; os arquivos estão em `VENDAS\` e são GERAIS (Princípio II, pasta de módulo).
