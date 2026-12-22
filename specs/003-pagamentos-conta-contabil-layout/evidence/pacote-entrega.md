# Pacote de entrega — PagamentosContaContabil_NOVO.rpt (T036)

**Tipo**: GERAL. **Nada enviado/publicado** (publicação manual pelo usuário). Original inalterado (SHA-256 0D237C94…37DDBFC).

| Item | Resultado |
|---|---|
| Arquivo novo | `PagamentosContaContabil_NOVO.rpt` — SHA-256 4F496C78082508DE0A3829A8C8EB69054B6FBB5BBCB9483BC465C6E2DB346CF6 |
| Backups (hash idêntico) | `BACKUPS\PagamentosContaContabil_20261222-1504.rpt` (original); `BACKUPS\PagamentosContaContabil_NOVO_20261222-1514.rpt` (NOVO intermediário) |
| Changelog | `BACKUPS\CHANGELOG.md` (entrada de 2026-12-22, feature 003; verde RGB 0,128,0) |
| Gate x86 | APROVADO (`first-test.md`) |
| Abre sem erro / conexões | OK; conexões, tabelas, campos, parâmetros, subrelatórios idênticos; fórmulas 12→13 (só `@GrupoConta`) — `validate-open.md` |
| Detalhado novo × original | IDÊNTICO (0 diferenças), datasets A e B — `comparacao-detalhado-A.md`, `-B.md`; controle detalhado×simplificado difere como esperado |
| Simplificado novo × referência | APROVADO (0 falhas) — `comparacao-valores.md`: 43 linhas, ordem, valores, contas, Total Geral 87.258,27 = soma |
| Identidade visual | 0 ocorrências fixas de AgroAr/TopCar — `audit-identidade-novo.md` |
| Baseline | 36 .rpt originais com hash igual ao `baseline-rpt.json`; único arquivo novo na raiz: o NOVO |

## Diferenças em relação ao PDF de referência
1. Retrato (A4) em vez de paisagem (D-6) → simplificado cabe em 1 página (referência: 2).
2. 4 nomes de Plano longos cortados na coluna (ex.: "Manutencao de equipamentos fe…").
3. "emp": apenas rótulo, sem valores (D-2).
4. Rodapé "Undercar Tecnologia" em verde (intencional); título pelo `{@Titulo}` (D-3).
5. Text15 do cabeçalho simplificado passou a regular; `Line6` do total removida.

## Efeito do agrupamento por Plano (D-1)
Um Plano pago por mais de uma conta (ex.: 3.2.02.01.20: SICREDI 5.000,00 + SANTANDER 150,00) gera UMA linha de 5.150,00 exibindo só a conta do último registro do grupo. Somas por conta diferem do original; Total Geral igual. Estornos (tipo 5) respeitados.

## Pendências / riscos
- P1, P2, P3 resolvidos com objetos de layout autorizados (D-2, D-4, D-8); sem campo de dados pendente.
- Runtime dos clientes não verificado (aceito, D-9) — `runtime-clientes.md`.
- Formato numérico dos totais não lido direto do relatório; confirmado no PDF exportado.
- Fontes dos PDFs de teste saem a 75% (limitação do motor de teste).
