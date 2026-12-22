# Implementation Plan: Reorganizar os .rpt da raiz em pastas por módulo e tipo

**Branch**: `004-reorganizar-pastas-rpt` (sem git; nome da pasta) | **Date**: 2026-12-22 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta fase é somente documentação. Nenhum `.rpt` é aberto, movido ou alterado.

## Summary

Duas entregas com parada obrigatória entre elas.

1. **Levantamento (somente leitura)**: gate x86; para cada `.rpt` da raiz (31), ler título do conteúdo (cópia temporária, sem salvar), calcular SHA-256, propor destino e certeza; listar os arquivos do projeto que citam `.rpt`, separando citações de **caminho/local** (precisam mudar) de citações só de **nome** (não mudam). Nada é criado em `RELATÓRIOS` além de `specs\004-...\evidence\`. **PARA e aguarda aprovação do mapa** (e decisão sobre os 4 "a confirmar").
2. **Movimentação (após aprovação)**: reconferir designer fechado e baseline → backup completo em `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>` com hash → criar só as pastas necessárias → mover → conferir hash e data de modificação → abrir cada arquivo no SDK x86 (cópia temporária, sem salvar) → atualizar referências (com cópia prévia dos documentos) → changelog por arquivo → entrega sem envio.

Qualquer divergência de hash, destino já existente ou falha de movimentação **interrompe** tudo; não há reversão automática (decisão do usuário após relatório do estado exato).

## Technical Context

**Language/Version**: PowerShell 5.1 x86 (SDK, abertura) e Python 3 com `-I` (varredura e atualização de referências), como nas features 001–003.

**Primary Dependencies**: motor `CrystalDecisions.CrystalReports.Engine` 13.0.33.4485 (32 bits), caminho por parâmetro; abertura por `OpenReportByTempCopy` (somente leitura, sem trava no original). Ver [research.md](./research.md).

**Storage**: `.rpt` em `VENDAS\...` e `FINANCEIRO\...`; backup em `BACKUPS\reorganizacao_<data-hora>\`; changelog em `BACKUPS\CHANGELOG.md`; evidências em `specs\004-reorganizar-pastas-rpt\evidence\`.

**Testing**: hash antes × depois; contagem 31 antes = 31 depois; raiz sem `.rpt`; abertura de cada arquivo; busca final por caminhos antigos.

**Target Platform**: Windows 11, máquina local, processo x86 para a abertura.

**Project Type**: operação de arquivos local, scripts fora de `RELATÓRIOS` (Princípio X).

**Constraints**: Constituição v1.3.0; todos GERAIS; nada excluído, copiado em lugar de mover, renomeado ou enviado; pastas de cliente, NAO USADO, REFERENCIAS e backups antigos intocados.

**Scale/Scope**: 31 `.rpt`, até 6 pastas de destino, ~105 arquivos de texto com a string `.rpt` (a maioria em `evidence` de 001/002) + changelog (30 citações) + constituição (10) + CLAUDE.md (0).

## Constitution Check (v1.3.0)

| Princípio | Resultado | Como |
|---|---|---|
| I. Escopo restrito | PASS | Só mover e atualizar caminhos. Problemas vistos no caminho são apenas reportados. |
| II. Impacto/classificação | **GATE G1** | Todos GERAIS por estar em pasta de módulo. Pasta/arquivo não classificado ⇒ parar. Aprovação explícita do mapa antes de mover (FR-004). |
| III. Isolamento | PASS | Nenhum arquivo de cliente é lido para mover, nem movido; nada entre geral e cliente. |
| IV. Backup | PASS | `BACKUPS\reorganizacao_<data-hora>\` com os 31 originais, hash conferido, antes de mover. Backups antigos não são movidos. |
| V. Conexões | PASS | Conteúdo não muda; hash idêntico prova isso. |
| VI. Validação | PASS | Para movimentação: hash idêntico + abertura x86 sem salvar (Princípio VI v1.3.0). |
| VII. Runtime | **GATE G2** | x86 conferido antes de abrir qualquer `.rpt`, inclusive no levantamento. Runtime dos clientes: risco já aceito; conteúdo idêntico. |
| VIII. Changelog | PASS | 1 entrada por arquivo movido (origem, destino, hash, abertura). |
| IX. Nada excluído | PASS | Mover não exclui; sem sobrescrita (destino existente ⇒ parar). Documentos editados têm cópia prévia fora de `RELATÓRIOS`. |
| X. Ferramentas fora | PASS | Scripts em `..\tools\`. Exceção da v1.3.0: criar pastas, mover `.rpt` aprovados, atualizar caminhos em specs/evidence/changelog/CLAUDE.md. Nada além. |
| XI. Parar e perguntar | **GATE G3** | Parada após o levantamento; também em colisão, hash divergente, arquivo bloqueado, não classificado. |
| XII. Entrega sem envio | PASS | Movimentação só por pedido explícito (este). Entrega para revisão, sem envio. |

Pós-design: sem violações. Gates abertos: G1 (aprovação do mapa), G2 (x86), G3 (4 arquivos "a confirmar" e decisões de referência).

## Project Structure

```text
specs/004-reorganizar-pastas-rpt/
├── plan.md  research.md  data-model.md  quickstart.md
├── contracts/mapa-destino.md    # contrato: mapa, regras de destino, formato das evidências
├── evidence/                    # criada na execução
└── tasks.md                     # /speckit-tasks
..\tools\                        # fora de RELATÓRIOS
├── (existentes) common.ps1 first-test.ps1 backup-rpt.ps1 ...
└── (novos) survey-reorg.ps1, reorg-backup.ps1, reorg-move.ps1, open-check-all.ps1, update-references.py
```

**Structure Decision**: dentro de `RELATÓRIOS` entram só as pastas de módulo/tipo com os `.rpt` movidos, o backup da reorganização, o changelog e `specs\004...`. Scripts novos em `..\tools\`.

## Decisões em aberto para o usuário (resolvidas no mapa, sem bloquear o plano)

1. Os 4 arquivos "a confirmar" (OrdemServico, OrdemServicoModelo2, OrdemServicoOficina, EstoqueSaldoFamilia).
2. Política de referências (ver [research.md](./research.md) R5): atualizar só citações que informam **local** (caminho, "na raiz"), manter citações só pelo nome, e registrar no changelog a tabela origem→destino. Não reescrever o histórico de entradas antigas do changelog além do local citado.
3. Scripts em `tools` que resolvem `.rpt` pela raiz (`backup-rpt.ps1`, `create-new-report.ps1`, `first-test.ps1` etc.) deixam de achar os arquivos: não serão alterados aqui; recomenda-se uma feature seguinte para adaptá-los.

## Complexity Tracking

Sem violações.
