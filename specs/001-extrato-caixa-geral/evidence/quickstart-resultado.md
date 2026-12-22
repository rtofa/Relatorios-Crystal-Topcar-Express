# Resultado da validação do quickstart (T037) — 2026-12-21

| Etapa | Resultado | Evidência |
|---|---|---|
| 0 Bitness e primeiro teste | OK (PedidoCliente abre, hash igual; 64 bits é recusado) | `first-test.md` |
| 1 Levantamento | OK: 23 elementos, 0 PENDENTE | `mapeamento.md`, `pendencias.md`, `inspect-ExtratoCaixaBanco.md` |
| 2 Confirmação | G1 dispensado; Q1 = `{@Empresa}`; Q2–Q4 padrão recomendado | `confirmacao.md` |
| 3 Backup e cópia | OK, hashes idênticos | `BACKUPS\CHANGELOG.md` |
| 4 Implementação | OK; conexão, tabelas, 17 fórmulas e 0 parâmetros iguais ao base | `implement-layout-log.md`, `validate-open.md` |
| 5.1 Abre sem erro | OK | `validate-open.md` |
| 5.2 Exporta PDF (01/12–17/12/2026, conta 2 - CAIXA) | OK (+ contas 3 e 6 sem movimento) | `pdf-validacao\` |
| 5.3 Layout vs referência (SC-004) | 0 divergências | `comparacao-layout.md` |
| 5.4 Valores vs base (SC-005) | 0 divergências | `comparacao-valores.md` |
| 5.5 Hash do base (SC-003) | inalterado (`73A59A34…D0B0D0`) | `hash-check.md` e verificação de 2026-12-21 |
| 5.6 "PENDENTE" ausente | OK | `comparacao-layout.md`, seção 5 |
| 5.7 Sem identidade AgroAr fixa (SC-006) | OK | `inspect-NOVO.md` |
| 6 Runtime dos clientes (G2) | **Não verificado**; dispensado pelo usuário | `runtime-clientes.md` |

Ressalvas: conferência visual no designer ainda não feita; modo Simplificado não validado; dados reais da aplicação não testados.
