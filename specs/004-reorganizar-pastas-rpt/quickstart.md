# Quickstart: validar a reorganização

Pré-requisitos: constituição v1.3.0; feature 003 sem tarefas pendentes; designer fechado; PowerShell x86 em `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`.

## Entrega 1 (somente leitura)
1. Gate x86 (`first-test.ps1`) → APROVADO.
2. `survey-reorg.ps1` → título, hash, tamanho, data e destino proposto por arquivo → `evidence\mapa-destino.md` e `baseline-reorganizacao.json`.
3. `update-references.py --dry-run` → `evidence\referencias.md` (citações por arquivo e tipo a/b/c; scripts de `tools` listados à parte).
4. Conferir: raiz continua com 31 `.rpt` e os mesmos hashes. Parar e apresentar.

## Entrega 2 (após aprovação)
1. Reconferir designer fechado e hashes = baseline.
2. `reorg-backup.ps1` → `BACKUPS\reorganizacao_<data-hora>\`, 31 de 31 idênticos.
3. `reorg-move.ps1 -Map evidence\mapa-aprovado.json` → move um a um; hash/tamanho/data iguais; para na primeira divergência.
4. `open-check-all.ps1` (x86, cópia temporária, sem salvar) → `evidence\abertura.md`: todos carregam.
5. `update-references.py --apply` (cópias em `tools\backup-docs-reorganizacao\`) → `evidence\referencias-atualizadas.md`; busca final: 0 caminhos antigos.
6. Changelog: 1 entrada por arquivo.
7. Esperado: 0 `.rpt` na raiz (salvo pendentes), 31 destinos únicos, hashes idênticos, backup 31/31.
