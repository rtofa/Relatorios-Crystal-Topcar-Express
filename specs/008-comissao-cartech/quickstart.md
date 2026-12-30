# Quickstart: validação

Regras em [data-model.md](./data-model.md); layout em [contracts/layout.md](./contracts/layout.md).

## Pré-requisitos

- Windows PowerShell x86 (`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`), Python 3 e `pdftotext` (usar Git Bash).
- Ferramentas em `C:\Users\mesma\tools-relatorios\`.
- Pasta de trabalho `<W>` fora do repositório, com `out\` criada.

## Passos

1. Backup das duas origens e hash conferido.
2. Copiar cada origem para `CARTECH\` (parar se já existir) e para `<W>` como `B_orig.rpt` e `D_orig.rpt`.
3. Construir: `cartech.ps1 -Path <copia em CARTECH> -Tipo Bruto` (e `-Tipo Documento`).
4. Copiar os dois resultados para `<W>` como `B.rpt` e `D.rpt`.
5. `python -I mkcartech.py <W>`
6. `harness.ps1 -Rpt <W>\<r>.rpt -Simpl <0|1> -Data <W>\testdata-D.json -Out <W>\out\<r>_<0|1>.pdf`, para `B`, `B_orig`, `D`, `D_orig`.
7. `python -I conferecartech.py <W>`

## Resultado esperado

- `erros: []`; 67 documentos e 2 vendedores em `B_0` e `D_0`.
- Simplificado e Resumo Geral por vendedor iguais aos da origem.
- Por documento, "Valor Venda" e comissão do Simplificado e do Resumo Geral iguais ao Total Geral e à comissão do detalhado.
- Nenhum `999,99`.

## Conferências manuais

- Abrir `B_0`, `B_1`, `D_0`, `D_1` e ver alinhamento, cortes e estouros.
- `inspect.ps1` nas cópias e nas origens: tabelas, ligações, parâmetros, seleção e página iguais; diferenças só as previstas em [research.md](./research.md).
- Hash das origens igual ao do início.

## Do responsável

Emitir os dois no sistema com dados da CARTECH e conferir se, em um documento com desconto, o Total Geral é o valor cobrado.
