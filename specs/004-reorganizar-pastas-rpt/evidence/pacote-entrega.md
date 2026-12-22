# Pacote de entrega — reorganização dos .rpt (feature 004)

**Tipo**: 31 relatórios GERAIS movidos (nada alterado em conteúdo ou nome). **Nada enviado/publicado.**

| Item | Resultado |
|---|---|
| Constituição | v1.4.0 (emenda aprovada): `VENDAS`, `FINANCEIRO`, `Relatórios Padrões` = GERAL |
| Backup | `BACKUPS\reorganizacao_20261222-1608\` 31/31 idênticos (`backup-reorganizacao.md`) |
| Movimentação | 31 de 31; hash, tamanho e data iguais (`movimentacao.md`, `conferencia-pos-movimentacao.md`) |
| Raiz | 0 `.rpt` |
| Destinos | VENDAS\Ordens de Servicos 18; FINANCEIRO\Extrato Caixa-Banco 2; FINANCEIRO\Pagamentos 2; VENDAS\Orcamentos 2; VENDAS\Comissao OS 2; VENDAS\Pedidos 1; Relatórios Padrões 4 |
| Abertura (SDK x86, cópia temporária, sem salvar) | 31 de 31 OK (`abertura.md`) |
| Clientes, NAO USADO, backups antigos | 0 hashes alterados |
| Referências | 9 citações de caminho em 4 documentos de `specs\001` (8 linhas); baselines 001/002/003 (campo de caminho); busca final: 0 citações de caminho antigo nos documentos vivos (`referencias-atualizadas.md`, `referencias-vivos-final.md`) |
| Changelog | 1 entrada por arquivo + observação (`BACKUPS\CHANGELOG.md`) |

## Pontos de atenção
1. **`PagamentosContaContabil_NOVO.rpt` foi alterado por terceiros após a feature 003** (modificado em 15:22:43; hash `22D1F728…` ≠ `4F496C78…` da entrega 003). Nos testes, o detalhado segue idêntico; o simplificado perdeu o rótulo "emp" e tem deslocamentos de ~0,1 pt. Foi movido como estava. Se não foi você que alterou, vale conferir.
2. **Scripts em `tools`** que montam o caminho como `pasta-raiz + nome` (`backup-rpt.ps1`, `create-new-report.ps1` etc.) precisam de adaptação (feature própria).
3. **Evidence e entradas antigas do changelog** mantêm "raiz" no sentido de antes da reorganização (decisão do usuário). Documentos vivos ainda têm 11 menções a "raiz" (tipo b), listadas em `referencias-vivos-final.md`, não alteradas.
4. Backups antigos em `BACKUPS\` não foram movidos (Princípio IV v1.3.0).
