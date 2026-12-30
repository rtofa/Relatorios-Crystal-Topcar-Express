# Implementation Plan: Relatórios de comissão O.S. para o cliente CARTECH

**Branch**: `008-comissao-cartech` (identificador da feature; o trabalho é feito na `main`, Princípio XIII) | **Date**: 2026-12-30 | **Spec**: [spec.md](./spec.md)

## Summary

Criar `CARTECH\ComissaoOrdemServicoBruto.rpt` e `CARTECH\ComissaoOrdemServicoDocumentoBruto.rpt` como cópias dos relatórios gerais e alterar somente as cópias, para que Total Geral = Total Produtos (antes do desconto) + Total Serviços (antes do desconto) - Desconto, com comissão (valor com desconto - custo) x percentual. A primeira cópia muda só quatro fórmulas; a segunda ganha as colunas e o visual do padrão por documento. As duas construções já passaram num protótipo sobre cópias fora do repositório ([research.md](./research.md)).

## Technical Context

**Language/Version**: Crystal Reports (`.rpt`); ferramentas em C# compilado por Windows PowerShell 5.1 x86 e Python 3

**Primary Dependencies**: SAP Crystal Reports runtime 13.0.33.4485 (Engine e ReportAppServer), x86; `pdftotext` (Git Bash) para conferência

**Storage**: N/A (nenhuma conexão com banco é usada ou alterada)

**Testing**: execução com dados fictícios em PDF, conferência automática contra valores calculados à parte e inspeção visual

**Target Platform**: Windows; o runtime dos clientes não foi informado

**Project Type**: relatórios Crystal

**Performance Goals**: N/A

**Constraints**: só campos existentes; sem alterar conexão, cabeçalho, logo, título, orientação ou os relatórios de origem

**Scale/Scope**: 2 relatórios novos, de um cliente

## Constitution Check

*Constituição v1.8.0.*

| Princípio | Situação antes e depois do desenho |
|---|---|
| I. Escopo restrito | OK. Só as duas cópias mudam |
| II. Classificação | OK. Os novos são de CLIENTE (`CARTECH`); as origens, GERAIS, não mudam |
| III. Isolamento | OK. Cópia de geral para cliente pedida explicitamente |
| IV. Backup | Obrigatório das duas origens em `BACKUPS\VENDAS\Comissao OS\`, com hash, antes de copiar |
| V. Conexões | OK. Nenhuma alteração; a cópia mantém a conexão da origem. Conferir no quickstart |
| VI. Validação | Comparação com a origem e com o esperado ([quickstart.md](./quickstart.md)) |
| VII. Runtime | Gate x86 obrigatório. Risco do runtime dos clientes aceito pelo responsável em 2026-12-30 |
| VIII. Changelog | Entrada em `BACKUPS\CHANGELOG.md` |
| IX. Nada excluído | OK. Se já existir arquivo de mesmo nome em `CARTECH`, parar |
| X. Ferramentas fora | OK. `C:\Users\mesma\tools-relatorios\` |
| XI. Parar e perguntar | OK. Valor Venda decidido em 2026-12-30 (research D6) |
| XII. Sem envio | OK. Publicação manual pelo responsável |
| XIII. Git | `git pull --ff-only` feito em 2026-12-30 (sem novidade). `ComissaoOrdemServicoDocumentoBruto.rpt`, fora do controle de versão, segue assim até o commit da feature, autorizado em 2026-12-30 |
| XIV. Espanhol | Não se aplica: relatórios de CLIENTE |

Sem pendências e sem violações a justificar.

## Project Structure

### Documentation (this feature)

```text
specs/008-comissao-cartech/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/layout.md
├── checklists/requirements.md
└── tasks.md              # criado por /speckit-tasks
```

### Arquivos do repositório

```text
CARTECH/                                        # pasta nova (CLIENTE)
├── ComissaoOrdemServicoBruto.rpt
└── ComissaoOrdemServicoDocumentoBruto.rpt
VENDAS/Comissao OS/                             # origens, inalteradas
BACKUPS/VENDAS/Comissao OS/                     # backups das duas origens
BACKUPS/CHANGELOG.md
```

### Ferramentas (fora do repositório)

```text
C:\Users\mesma\tools-relatorios\
├── cartech.cs, cartech.ps1     # constroem as duas cópias
├── harness.ps1                 # executa com dados fictícios
├── mkcartech.py                # dados e valores esperados
└── conferecartech.py           # confere os PDFs
```

**Structure Decision**: pasta de cliente com os mesmos nomes de arquivo das origens; a construção é reexecutável a partir de uma cópia nova.
