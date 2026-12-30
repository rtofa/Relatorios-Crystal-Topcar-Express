# Quickstart - validação

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

B1 a B3 foram resolvidos em 2026-12-23 ([plan.md](plan.md)). Ferramentas em `C:\Users\mesma\tools-relatorios\`. PowerShell sempre x86: `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -File ...`

## Passos

1. Gate: abrir a origem com `inspect.ps1 -Path` (x86, sem salvar).
2. Backup da origem em `BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO_<AAAAMMDD-HHMM>.rpt`; hashes iguais.
3. Copiar a origem para `ComissaoOrdemServicoBruto.rpt`; parar se já existir.
4. `bruto.ps1 -Path <Bruto>` (acrescentar `-Layout` só se a variante for confirmada).
5. No Git Bash, em uma pasta de trabalho fora do repositório: criar a subpasta `out`; `python -I C:/Users/mesma/tools-relatorios/mkbruto.py <pasta>` gera `testdata-C.json`; rodar `harness.ps1` (caminho completo, x86) quatro vezes: `-Rpt <origem> -Simpl 0|1 -Data testdata-C.json -Out out/origem_0|1.pdf` e `-Rpt <Bruto> ... -Out out/proto_0|1.pdf` (no Git Bash, usar barra `/` ou aspas, senão a barra invertida se perde). O Bruto sai como `proto_*`, com ou sem `-Layout`.
6. Copiar `confere.py` para a pasta de trabalho e rodar `python -I confere.py` no Git Bash (usa o `pdftotext` do Xpdf, fora do PATH do PowerShell). Esperado: `erros: []`.
7. Ver os PDFs: o corte de nomes não aparece na extração de texto.
8. Conferir o hash da origem e registrar no changelog.

## Resultado esperado

| Verificação | Esperado |
|---|---|
| 250 / 204 / 254 | 599,59 / 615,54 / 99,00 |
| Total do 5.007 | 6.150,88; 4.911,94; 151,95; 10.910,87 |
| Custo e Liquido | só no Resumo Geral e no Simplificado |
| Colunas mantidas | iguais à origem |
| Simplificado e Resumo Geral | iguais à origem (só data e hora) |
| Origem | SHA-256 `30169AD8...D9843` |

Com dados reais (responsável): abrir no sistema, conferir Total Geral contra o total da O.S. e procurar nomes cortados.
