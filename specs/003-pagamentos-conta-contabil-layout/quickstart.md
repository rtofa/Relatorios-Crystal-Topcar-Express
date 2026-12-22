# Quickstart: validar a feature 003

Pré-requisitos: PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`), motor 13.0.33.4485 (caminho em `-EnginePath`), pypdf, `python -I`. Scripts em `..\tools\` (ver `tools\README.md`).

## Entrega 1: levantamento (nenhum arquivo em RELATÓRIOS)
1. Gate: `first-test.ps1` no original (x86, abre, hash). Registrar SHA-256 inicial de `PagamentosContaContabil.rpt` e dos demais .rpt.
2. `inspect-rpt.ps1` e `audit-identidade.ps1` no original (saída fora de RELATÓRIOS); `read-pdf-reference.py` no PDF.
3. Montar a tabela elemento → campo/PENDENTE, as pendências e as respostas às 4 dúvidas.
4. Conferir hash final = inicial. **Parar e apresentar ao usuário.**

Esperado: 100% dos elementos classificados (SC-001); 0 .rpt alterados (SC-002).

## Entrega 2: só após confirmação
1. `backup-rpt.ps1 -ReportName PagamentosContaContabil.rpt` (hash idêntico). `create-new-report.ps1` para `_NOVO`.
2. `implement-pagamentos-layout.ps1` só no `_NOVO`, só itens com campo equivalente.
3. `validate-open.ps1` (conexão/tabelas/fórmulas iguais), `build-pagamentos-testdata.py` + `run-with-testdata.ps1`/`export-pdf.ps1` no original e no novo.
4. `compare-pdf-structure.py` (novo × PDF de referência) e `compare-values.py` (novo × original).
5. Changelog (com RGB do verde) e hashes finais.

Esperado: SC-003 a SC-008; Total Geral = soma das linhas; divergência não explicada bloqueia.
