# Verificação de hash (T016) — fases 1 a 3, somente leitura

Data/hora da verificação: 2026-12-18, após a execução do levantamento.

| Arquivo | Hash SHA-256 antes das leituras | Hash SHA-256 depois | Inalterado |
|---|---|---|---|
| `RELATÓRIOS\ExtratoCaixaBanco.rpt` | 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0 | 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0 | sim |
| `RELATÓRIOS\PedidoCliente.rpt` | E587264DC5221EA90D573F7AB9F1CCF0457D988A937CB219CB8E1FEDDBD2505C | E587264DC5221EA90D573F7AB9F1CCF0457D988A937CB219CB8E1FEDDBD2505C | sim |
| `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` | DB1ECA80204C1334E8FC607D2F62A6EE42FD1F7495ECE3E7D69769047600D5A6 | DB1ECA80204C1334E8FC607D2F62A6EE42FD1F7495ECE3E7D69769047600D5A6 | sim |

Origem dos hashes "antes/depois": cada script (`first-test.ps1`, `inspect-rpt.ps1`, `read-pdf-reference.py`) calcula o hash
antes e depois da leitura e grava no próprio relatório de evidência. A verificação final desta tarefa recalculou os
hashes dos dois `.rpt` e todos coincidem.

## Outras verificações

- `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt` existe? **Não.** Nenhum `.rpt` foi criado.
- Total de `.rpt` sob `RELATÓRIOS` (todas as pastas): 13.
- Método de abertura usado nos scripts: `OpenReportByTempCopy` (cópia temporária). Nenhuma função de
  gravação de `.rpt` existe em `tools\common.ps1`.

## Observação sobre datas de modificação (não causadas por esta execução)

Dois `.rpt` têm data de modificação de hoje, mas anterior ao início desta execução (primeiro acesso às 17:09):

| Arquivo | LastWriteTime |
|---|---|
| `RELATÓRIOS\ExtratoCaixaBanco.rpt` | 2026-12-18 09:03:15 |
| `RELATÓRIOS\OrdemServico.rpt` | 2026-12-18 09:48:25 |

O `OrdemServico.rpt` não foi aberto por nenhum script desta execução. O hash do `ExtratoCaixaBanco.rpt`
é o mesmo antes e depois das leituras feitas aqui; a modificação das 09:03 é anterior. Se o arquivo foi editado
no designer hoje, o levantamento descreve a versão de 09:03.

## Arquivos criados por esta execução (fora de `specs\`)

Somente em `C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\` (fora de RELATÓRIOS, Princípio X):
`common.ps1`, `first-test.ps1`, `inspect-rpt.ps1`, `read-pdf-reference.py`.
