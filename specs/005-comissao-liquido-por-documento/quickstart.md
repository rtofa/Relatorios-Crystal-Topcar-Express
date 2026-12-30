# Quickstart: validação

Regras esperadas: [contracts/layout-alvo.md](contracts/layout-alvo.md) e [data-model.md](data-model.md).

## Pré-requisitos
- Motor 13.0.33.4485 e PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`); Python 3; `pdftotext`.
- Scripts em `C:\Users\mesma\tools-relatorios\` (fora de RELATÓRIOS): `inspect.ps1`, `modify.ps1` + `modify.cs`, `harness.ps1`, `mkdata.py`, `cmp.py`. `<scripts>` abaixo é essa pasta.

## Exportar
Para cada `.rpt` (original e _NOVO), modo (0 detalhado, 1 simplificado) e massa (A, B):

    <powershell x86> -NoProfile -ExecutionPolicy Bypass -File <scripts>\harness.ps1 -Rpt <caminho do .rpt> -Simpl <0|1> -Data <evidence>\testdata-A.json -Out <evidence>\pdf\<orig|novo>_A_s<0|1>.pdf

A massa B usa `testdata-B-sem-id.json`. Use caminhos absolutos.

## Comparar

    pdftotext -raw -enc UTF-8 <arquivo.pdf> -
    python -I <scripts>\cmp.py orig_A_s1.pdf novo_A_s1.pdf

## Resultado esperado
| Cenário | Esperado |
|---|---|
| 5.007 / 250 | 385,22; 214,84; Custo 85,39; Liquido 514,67 |
| 5.778 / 250 | 0,00; 84,94 |
| 251 (% variável) | 7,27 |
| 252 (Liquido zero, % variável) | 0,00 |
| 260, 261, 262 (B) | três linhas |
| Simplificado | só muda o horário de impressão |
| Resumo Geral | mesmo texto e valores |
| Hash do original | inalterado |

## Com dados reais (pendente, T017)
Emitir o _NOVO pelo sistema e conferir produtos x serviços e totais contra o original.

Resultados já obtidos: [evidence/validacao.md](evidence/validacao.md).
