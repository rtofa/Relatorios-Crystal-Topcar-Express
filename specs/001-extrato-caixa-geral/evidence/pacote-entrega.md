# Pacote de entrega para revisão (T038) — RELATÓRIO GERAL

**Tipo**: geral (raiz de RELATÓRIOS; todos os clientes usam o mesmo arquivo). Nada foi enviado a clientes (Princípio XII).

1. Arquivo: `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt` (SHA-256 `84CFAECCAB95AEC4AB7D4FB4641921B3C12D02D77AA6DB71DADDFDF05CBE0344`).
2. Changelog: `RELATÓRIOS\BACKUPS\CHANGELOG.md` (2 entradas de 2026-12-21).
3. Backups: `BACKUPS\ExtratoCaixaBanco_20261221-0823.rpt`, `BACKUPS\ExtratoCaixaBanco_NOVO_20261221-0841.rpt`.
4. Validação: `evidence\quickstart-resultado.md`, `comparacao-layout.md`, `comparacao-valores.md`, `validate-open.md`, `inspect-NOVO.md`.
5. O `ExtratoCaixaBanco.rpt` atual não foi alterado.

**Pendências para o usuário**: abrir o novo no Crystal 2013 e conferir visualmente; testar com dados reais da aplicação (inclui tipos EV/TF/SV e `pessoa_id` nulo); testar o modo Simplificado; runtime dos clientes não verificado (G2 dispensado).
G3 (divergência zero na validação): atendido.
