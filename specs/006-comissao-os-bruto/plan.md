# Implementation Plan: Comissão O.S. por vendedor - versão "lucro bruto"

> **Correção de 2026-12-23 (vale sobre o texto abaixo):** Total Produtos e Total Serviços já vêm com o desconto; Total Geral = Total Produtos + Total Serviços, sem subtrair o Desconto. Valores de aceite: 250 = 600,06; 204 = 700,00; 254 = 100,00; total do 5.007 = 11.062,82.

**Branch**: `main` (diretório `006-comissao-os-bruto`) | **Date**: 2026-12-23 | **Spec**: [spec.md](spec.md)

## Summary

Criar `ComissaoOrdemServicoBruto.rpt` como cópia do `_NOVO`, retirar os seis objetos de Custo e Liquido do formato detalhado e acrescentar a coluna Total Geral com duas fórmulas sobre somas que já existem. Desenho validado em protótipo sobre cópia, com dados fictícios ([research.md](research.md)).

## Bloqueios antes de implementar

| # | Falta | Efeito se ficar sem resposta |
|---|---|---|
| B1 | Resolvido: O.S. 204 = 615,54, desconto não embutido em Total Produtos | - |
| B2 | Resolvido: criação confirmada (geral, origem inalterada, publicação manual; sem lista de clientes), com a variante de layout | - |
| B3 | Resolvido: risco do runtime aceito para esta entrega | - |

Variante de layout confirmada em 2026-12-23 ([contracts/layout-alvo.md](contracts/layout-alvo.md)).

## Technical Context

**Language/Version**: fórmulas Crystal; C# via PowerShell 5.1 x86 (SDK); Python 3 com `-I` (dados de teste e comparação); `pdftotext` do Xpdf, disponível no Git Bash

**Primary Dependencies**: CrystalDecisions 13.0.33.4485 (Engine e ReportAppServer)

**Storage**: arquivos `.rpt`; dados de teste em JSON; sem acesso a banco

**Testing**: exportação em PDF da origem e do novo com os mesmos dados fictícios ([quickstart.md](quickstart.md))

**Target Platform**: Windows 11, processo x86; runtime dos clientes não informado

**Project Type**: relatório novo derivado de um existente (layout)

**Performance Goals**: nenhum definido

**Constraints**: origem intocada; nunca sobrescrever; sem campo novo de dados; conexões, cabeçalho, logo, título e Retrato intocados; Simplificado e Resumo Geral iguais

**Scale/Scope**: 1 relatório GERAL; 2 fórmulas, 3 objetos novos, 6 removidos

## Constitution Check

| Princípio | Situação |
|---|---|
| I Escopo restrito | OK. Layout opcional só com confirmação |
| II Impacto | GERAL, confirmado pelo responsável; lista de clientes afetados não levantada (arquivo novo, nenhum cliente o usa ainda - inferência) |
| III, V Isolamento e conexões | OK |
| IV Backup | Previsto: backup da origem com hash antes de copiar |
| VI Validação | Prevista com dados fictícios, comparando com a origem; dados reais ficam com o responsável |
| VII Runtime | **Desvio**: x86 verificado; runtime dos clientes não conferido, risco aceito pelo responsável em 2026-12-23 |
| VIII Changelog | Previsto |
| IX, XII Nada excluído, sem envio | OK |
| X Ferramentas fora de RELATÓRIOS | OK; scripts em `C:\Users\mesma\tools-relatorios\` |
| XI Parar e perguntar | OK: regra do Total Geral confirmada antes de implementar (B1) |

Revisão pós-design: sem mudança. B1 a B3 resolvidos em 2026-12-23.

## Project Structure

```text
specs/006-comissao-os-bruto/
├── spec.md, plan.md, research.md, data-model.md, quickstart.md
├── levantamento.md
├── contracts/layout-alvo.md
└── checklists/requirements.md
VENDAS/Comissao OS/
├── ComissaoOrdemServicoLiquido_NOVO.rpt   # origem, só leitura
└── ComissaoOrdemServicoBruto.rpt          # criado em 2026-12-23
BACKUPS/                                   # cópia da origem e CHANGELOG.md
C:\Users\mesma\tools-relatorios\           # bruto.ps1, bruto.cs, mkbruto.py, confere.py (fora do repositório)
```

**Structure Decision**: estrutura existente; nenhum código-fonte no repositório.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|---|---|---|
| Princípio VII: entrega sem conferir o runtime dos clientes | versão não informada; risco aceito pelo responsável em 2026-12-23 | esperar a versão bloquearia a entrega |
