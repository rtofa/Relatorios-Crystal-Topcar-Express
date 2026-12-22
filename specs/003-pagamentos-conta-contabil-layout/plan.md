# Implementation Plan: Layout de referência para PagamentosContaContabil

**Branch**: `003-pagamentos-conta-contabil-layout` (sem git; nome da pasta) | **Date**: 2026-12-22 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta fase é somente documentação. Nenhum .rpt é aberto, criado ou alterado.

## Summary

Duas entregas em sequência, com parada obrigatória entre elas.

1. **Levantamento (somente leitura)**: com o gate x86 aprovado, inspecionar `PagamentosContaContabil.rpt` (seções, grupos, campos, fórmulas, parâmetros, subrelatórios) e produzir a tabela "elemento do PDF → campo equivalente ou PENDENTE", as pendências para o responsável e as respostas às quatro dúvidas (emp, ordem, formato detalhado, níveis de agrupamento). Nenhum arquivo é criado em RELATÓRIOS; só o hash do original é registrado. **PARA e aguarda a confirmação do usuário.**
2. **Implementação (após confirmação)**: backup com hash conferido → cópia `PagamentosContaContabil_NOVO.rpt` → aplicar somente os itens com campo equivalente → validar (abrir, exportar PDF com dados de teste, comparar com o original e com o PDF de referência) → changelog → entrega sem envio.

Reaproveita `..\tools\` (features 001 e 002). Só falta um script de layout próprio desta feature.

## Technical Context

**Language/Version**: PowerShell 5.1 x86 (SDK) e Python 3 com `-I` (comparação de PDF), como nas features 001/002.

**Primary Dependencies**: Designer SAP BusinessObjects Crystal Reports 2013 SP2 14.1.2.1121. Motor `CrystalDecisions.CrystalReports.Engine` 13.0.33.4485 (SP33), 32 bits, caminho passado por parâmetro. Edição via RAS (`ReportClientDocument`). Ver [research.md](./research.md).

**Storage**: `.rpt` na raiz de RELATÓRIOS; backup e `CHANGELOG.md` em `BACKUPS\`; evidências em `specs\003-pagamentos-conta-contabil-layout\evidence\`.

**Testing**: abrir o novo em somente leitura; exportar PDF com DataSet de teste; comparar layout (posições, textos, fontes) com o PDF de referência e valores com o original; hash do original e dos demais .rpt iguais ao início.

**Target Platform**: Windows 11, máquina local, processo x86.

**Project Type**: ferramenta local de script, fora de RELATÓRIOS (Princípio X).

**Performance Goals**: não aplicável.

**Constraints**: Constituição v1.2.0; relatório GERAL; nada excluído nem enviado; sem campo novo de banco; sem alterar conexão. Limitação do motor de teste: PDF exportado aqui sai com fontes a 75%, então tamanho de fonte se confere no designer/propriedades, não no PDF.

**Scale/Scope**: 1 relatório base, 1 arquivo novo, 1 PDF de referência (2 páginas).

## Constitution Check

| Princípio | Fase 0/1 (documentos) | Fase de implementação |
|---|---|---|
| I. Escopo restrito | PASS | Só layout do PDF e o rodapé pedido. Problemas fora do escopo só são reportados. |
| II. Impacto antes de alterar | **GATE G1** | Relatório GERAL (raiz). Confirmação do levantamento com lista de clientes antes da segunda entrega (FR-004). |
| III. Isolamento entre clientes | PASS | Só raiz; nada copiado de/para pasta de cliente. |
| IV. Backup | PASS | `backup-rpt.ps1`: `BACKUPS\PagamentosContaContabil_<AAAAMMDD-HHMM>.rpt` com hash conferido, antes da cópia e antes de cada alteração. |
| V. Conexões | PASS | Assinatura de conexão do novo idêntica à do original, conferida. |
| VI. Validação | PASS | Abrir, exportar com dados de teste, comparar com o backup. |
| VII. Runtime | **GATE G2** | Gate x86 antes de abrir qualquer .rpt, inclusive no levantamento (FR-008). Runtime dos clientes não informado: parar e perguntar ou aceite explícito do usuário (FR-027). |
| VIII. Changelog | PASS | Entrada por arquivo, com RGB do verde. |
| IX. Nada excluído | PASS | Colisão de nome ⇒ parar. |
| X. Ferramentas fora | PASS | Scripts em `..\tools\`. |
| XI. Parar e perguntar | **GATE G3** | Parada após o levantamento; parada também se surgir subrelatório/fonte não mencionada, ou se o Total Geral exigir cálculo novo (FR-026, FR-029). |
| XII. Entrega sem envio | PASS | Entrega indica GERAL, sem envio. |

Pós-design: sem violações. Gates abertos: G1 (confirmação), G2 (x86 e runtime), G3 (decisões do levantamento).

## Project Structure

```text
specs/003-pagamentos-conta-contabil-layout/
├── plan.md  research.md  data-model.md  quickstart.md
├── contracts/layout-alvo.md   # contrato: elementos do PDF, o que muda e o que não muda
├── evidence/                  # criada na execução (levantamento, hashes, validação)
└── tasks.md                   # /speckit-tasks
..\tools\                      # fora de RELATÓRIOS
├── (existentes) common.ps1 first-test.ps1 inspect-rpt.ps1 audit-identidade.ps1 read-pdf-reference.py
│   backup-rpt.ps1 create-new-report.ps1 validate-open.ps1 run-with-testdata.ps1 export-pdf.ps1
│   compare-pdf-structure.py compare-values.py pdf_layout.py
└── (novos) implement-pagamentos-layout.ps1, build-pagamentos-testdata.py
```

**Structure Decision**: dentro de RELATÓRIOS só entram o `.rpt` novo, o backup e o changelog (e `specs\`). Scripts novos em `..\tools\`.

## Complexity Tracking

Sem violações.
