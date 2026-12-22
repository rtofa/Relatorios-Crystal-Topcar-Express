# Implementation Plan: Variações de agrupamento do OrdemServicoDocumento

**Branch**: `002-variacoes-agrupamento-os` (sem git; nome da pasta) | **Date**: 2026-12-22 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta fase é somente documentação. Nenhum .rpt é aberto, criado ou alterado.

## Summary

Criar 17 relatórios gerais `OrdemServicoDocumento_<Agrupamento>.rpt`, cada um copiado do base, trocando só o campo do grupo #1 e `{documento.id}` dentro de `Sum(...)` nas fórmulas `TotalMargemPercentual` e `TotalMargemPorcentagemGeral` (`"daily"` extra só em `_DataEmissao` e `_EmissaoCliente`). Antes, uma etapa de levantamento somente leitura entrega ao usuário: dependências de `documento.id`, mapa agrupamento→campo (ou PENDENTE), opções para os agrupamentos compostos e de data, e parecer do cabeçalho do grupo. Só depois da aprovação do usuário as cópias são criadas e validadas. Reaproveita as ferramentas já existentes em `tools\` (feature 001).

## GATE G0 — RESOLVIDO em 2026-12-22: base informado e carregado na raiz

`OrdemServicoDocumento.rpt` **não existe** na raiz de RELATÓRIOS nem em nenhuma subpasta (busca de 2026-12-22). Existem apenas `OrdemServico.rpt`, `OrdemServicoModelo2.rpt`, `OrdemServicoOficina.rpt` (raiz), duas variantes de cliente (ALIBERTI, RENOVACAR) e `NAO USADO\OrdemServico.rpt` (intocável). O usuário deve informar o arquivo base correto (provavelmente um desses, ou um nome diferente) ou colocar o arquivo na raiz. Sem isso, nada é levantado nem criado (Princípio XI). A nomenclatura de saída segue o nome informado.

## Technical Context

**Language/Version**: PowerShell 5.1 x86 (scripts do SDK) e Python 3 com `-I` (comparações), como na feature 001.

**Primary Dependencies**: Designer SAP BusinessObjects Crystal Reports 2013 SP2 14.1.2.1121 (CR Developer). Motor `CrystalDecisions.CrystalReports.Engine` 13.0.33.4485 (SP33) no GAC, 32 bits, passado por parâmetro. Edição via RAS (`ReportClientDocument`), como no `implement-layout.ps1`. Ver [research.md](./research.md).

**Storage**: `.rpt` na raiz de RELATÓRIOS; backups e `CHANGELOG.md` em `BACKUPS\`; artefatos em `specs\002-variacoes-agrupamento-os\`.

**Testing**: abrir cada variação em modo somente leitura, ler o campo do grupo, a direção da ordem e o texto da fórmula, e comparar tudo o mais com o base (conexão, tabelas, campos, outras fórmulas, seções, objetos). Exportação com dados de teste é opcional e só se o usuário fornecer dados.

**Target Platform**: Windows 11, máquina local, processo x86.

**Project Type**: ferramenta local de script, fora de RELATÓRIOS (Princípio X).

**Performance Goals**: não aplicável.

**Constraints**: Constituição v1.2.0; nada excluído; sem envio a clientes; runtime dos clientes não verificado (G2 da feature 001 dispensado pelo usuário; vale o mesmo risco aceito, a confirmar).

**Scale/Scope**: 1 base, 17 arquivos (19 agrupamentos menos "Documento" e "Documentos/Itens").

## Constitution Check

| Princípio | Fase 0/1 (documentos) | Fase de implementação |
|---|---|---|
| I. Escopo restrito | PASS | Só grupo #1 e `Sum` em TotalMargemPercentual e TotalMargemPorcentagemGeral; nenhum texto/título/cabeçalho/subtotal muda. |
| II. Impacto antes de alterar | PASS | Arquivos novos e gerais; o base não muda. C2: usuário confirmou (todos os clientes usam o mesmo arquivo; publica manualmente). |
| III. Isolamento entre clientes | PASS | Só raiz; nada copiado de/para pastas de cliente. |
| IV. Backup | PASS | Backup do base com hash conferido antes de copiar. |
| V. Conexões | PASS | Assinatura de conexões idêntica ao base, conferida por hash. |
| VI. Validação | PASS | Abrir, ler grupo/fórmula e diferenciar do base. |
| VII. Runtime | PASS com risco aceito | x86 e gate de abertura aprovados. Runtime dos clientes não verificado: risco aceito pelo usuário em 2026-12-22 (C1). Texto da constituição não emendado. |
| VIII. Changelog | PASS | Uma entrada por arquivo criado, com o campo usado. |
| IX. Nada excluído | PASS | Nome em colisão ⇒ parar, nunca sobrescrever. |
| X. Ferramentas fora | PASS | Scripts em `tools\`. |
| XI. Parar e perguntar | **GATE G1** | Levantamento pronto (`evidence/levantamento.md`); criação aguarda suas decisões P1–P5. |
| XII. Entrega sem envio | PASS | Entrega indica GERAL; sem envio. |

Gates: G0 (base) resolvido; G1 (levantamento e campos) resolvido por decisões do usuário; G2 (abertura x86) aprovado. Bloqueio operacional atual: arquivo base aberto no designer (fechar sem salvar). `-Daily` em `_DataEmissao`/`_EmissaoCliente` aprovado (A1).

## Project Structure

```text
specs/002-variacoes-agrupamento-os/
├── plan.md  research.md  data-model.md  quickstart.md
├── contracts/variacao.md      # contrato do que muda e do que não muda
└── tasks.md                   # /speckit-tasks
tools/                         # fora de RELATÓRIOS
├── (existentes) common.ps1 first-test.ps1 inspect-rpt.ps1 backup-rpt.ps1 create-new-report.ps1 validate-open.ps1
├── (novos) create-variation.ps1, run-os-testdata.ps1, build-os-testdata.py, verify-variation.py
└── diagnostico/ probe-*.ps1 (exploratórios, movidos, nada apagado)
```

**Structure Decision**: sem código na raiz de RELATÓRIOS; só os `.rpt` novos e o changelog. Scripts novos ficam em `tools\`.

## Complexity Tracking

Sem violações.
