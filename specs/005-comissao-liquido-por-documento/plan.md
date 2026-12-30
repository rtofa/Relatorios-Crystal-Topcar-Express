# Implementation Plan: Comissão líquida agrupada por documento

**Branch**: `main` (diretório `005-comissao-liquido-por-documento`) | **Date**: 2026-12-23 | **Spec**: [spec.md](spec.md)

Plano registrado depois da implementação: descreve o que foi confirmado e construído.

## Summary

No modo detalhado, trocar a linha por item por uma linha por documento dentro de cada vendedor, separando Total Produtos e Total Serviços, só com campos existentes. Abordagem: grupo por `comissoes.documento`, fórmulas de soma e linha no rodapé do grupo, com Detail suprimida ([research.md](research.md)).

## Technical Context

**Language/Version**: Crystal (fórmulas); C# via PowerShell 5.1 x86 (alteração pelo SDK); Python 3 com `-I` (dados de teste e comparação)

**Primary Dependencies**: CrystalDecisions 13.0.33.4485 (Engine e ReportAppServer)

**Storage**: arquivos `.rpt`; dados de teste em JSON; sem acesso a banco

**Testing**: exportação em PDF do original e do _NOVO com os mesmos dados fictícios ([quickstart.md](quickstart.md)); `pdftotext`

**Target Platform**: Windows 11, processo x86; runtime dos clientes não informado

**Project Type**: alteração de layout de relatório

**Performance Goals**: nenhum definido

**Constraints**: original intocado; sem campo novo de dados; conexões intocadas; Retrato; Simplificado e Resumo Geral iguais

**Scale/Scope**: 1 relatório GERAL; 1 grupo, 13 fórmulas, 1 linha nova

## Constitution Check

| Princípio | Situação |
|---|---|
| I Escopo restrito | OK. Liquido e Custo só reportados |
| II Impacto | OK com ressalva: GERAL, confirmado pelo usuário; lista de clientes afetados não levantada |
| III, V Isolamento e conexões | OK |
| IV Backup | OK. Original e cada versão do _NOVO regravada |
| VI Validação | OK com dados fictícios; dados reais pendentes (T017) |
| VII Runtime | **Desvio**: x86 verificado; runtime dos clientes não conferido |
| VIII Changelog | OK |
| IX, XII Nada excluído, sem envio | OK |
| X Ferramentas fora de RELATÓRIOS | OK; scripts em `C:\Users\mesma\tools-relatorios\` |
| XI Parar e perguntar | OK. Paradas na identificação do arquivo, no motor, na confirmação e no nulo de `eh_servico` |

Revisão pós-design: sem mudança.

## Project Structure

```text
specs/005-comissao-liquido-por-documento/
├── spec.md, plan.md, research.md, data-model.md, quickstart.md, tasks.md
├── levantamento.md
├── contracts/layout-alvo.md
├── checklists/requirements.md
└── evidence/           # validacao.md, testdata-*.json, pdf/
VENDAS/Comissao OS/
├── ComissaoOrdemServicoLiquido.rpt        # original
└── ComissaoOrdemServicoLiquido_NOVO.rpt   # alterado
BACKUPS/                                   # cópias e CHANGELOG.md
```

**Structure Decision**: estrutura existente; nenhum código-fonte no repositório.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|---|---|---|
| Princípio VII: entrega sem conferir o runtime dos clientes | versão não informada; usuário aceitou o risco em 2026-12-23 | esperar a versão bloquearia a entrega |
