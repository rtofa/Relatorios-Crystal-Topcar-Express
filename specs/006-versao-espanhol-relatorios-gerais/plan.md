# Implementation Plan: Versão em espanhol (_ES) dos relatórios GERAIS existentes

**Branch**: `main` (pasta da feature `006-versao-espanhol-relatorios-gerais`; sem branch própria) | **Date**: 2026-12-28 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta fase é somente documentação: nenhum `.rpt` é aberto, criado ou alterado.

## Summary

Duas entregas, com parada obrigatória entre elas.

1. **Levantamento (somente leitura)**: ler pelo SDK (x86, por cópia temporária) os 34 `.rpt` encontrados (33 GERAIS no escopo, após a decisão D-04 de que `OrdemServico_Ocean` é de cliente) e produzir (a) inventário com pasta, nome e quantidade de textos fixos; (b) classificação de cada texto (rótulo, título, legenda, parâmetro, literal de exibição em fórmula, literal de lógica, gráfico); (c) proposta de glossário único para o espanhol do **Uruguai** em `.specify/memory/glossario-es.md` (aguardando aprovação); (d) viabilidade e riscos de edição pelo motor; (e) `duvidas.md`. **PARA e aguarda a aprovação do glossário (Gate G1).** Antes do G1, um gate de viabilidade (T018) transforma toda prova "não provada" e toda contagem divergente em item obrigatório de `duvidas.md`. Depois do G1, commit e push só de documentos (glossário e entrega 1) antes de qualquer lote.
2. **Geração dos `_ES` (após aprovação)**: em lotes por módulo (ordem proposta por mim e aprovada pelo usuário, pois ele não definiu prioridade), por relatório: backup do português vigente, cópia `_ES`, aplicar só os textos do glossário, validar PT x ES com dados fictícios, conferir o hash de todos os `.rpt` em português, changelog, entrega sem envio, commit e push por lote. Falha de validação, estouro não aprovado ou termo fora do glossário PARA o lote: nada do lote é commitado (sem commit parcial por iniciativa própria). Um `_ES` com subrelatório ou gráfico em português fica PARCIAL e não conta como validado sem aprovação escrita do usuário. Exceção de moeda decidida pelo usuário: `OrdemServico` (Relatórios Padrões) e `Orcamento` (VENDAS) ganham também `<Nome>_ES_PESOS.rpt`, com símbolo e formato de moeda em pesos, sem conversão de valores; os demais `_ES` mantêm o real.

Os 34 relatórios são quase todos variações do mesmo trabalho: as 18 `OrdemServicoDocumento*` têm os mesmos 66 textos e 54 fórmulas, o que permite traduzir uma vez e reaproveitar (SC-007).

## Estado do escopo (pesquisa de 2026-12-28, somente leitura)

| Módulo / pasta | Arquivos | Observação |
|---|---|---|
| VENDAS\Comissao OS | 2 | 1 subrelatório cada |
| VENDAS\Orcamentos | 2 | `Orcamento` tem 5 subrelatórios e 4 parâmetros (ganha também `_ES_PESOS`); `OrcamentoCliente` não tem subrelatório |
| VENDAS\Ordens de Servicos | 19 | `OrdemServicoCliente` + `OrdemServicoDocumento` (base) + 17 variações (18 `OrdemServicoDocumento*`); 5 subrelatórios cada |
| VENDAS\Pedidos | 2 | `PedidoCliente` e `PedidoCliente_NOVO` (este entra; vigente = `_NOVO`, decisão do usuário) |
| FINANCEIRO | 4 | Extrato Caixa-Banco e Pagamentos, cada um com original e `_NOVO` (vigente a perguntar) |
| Relatórios Padrões | 5 | todos com subrelatórios e 1 a 8 parâmetros; `OrdemServico` ganha também `_ES_PESOS` |

Total 34 levantados (33 no escopo), 0 gráficos no relatório principal (os gráficos conhecidos vivem em subrelatórios). Cerca de 1.600 `TextObject` no principal (cerca de 650 distintos se as 18 `OrdemServicoDocumento*` forem contadas uma vez). Contagens de subrelatório e de fórmulas com literal são estimativas; a contagem definitiva é a primeira tarefa do levantamento. Os textos dentro de subrelatórios ainda não foram contados.

## Technical Context

**Language/Version**: PowerShell 5.1 x86 (SDK) e Python 3 com `-I`, como nas features 001 a 005.

**Primary Dependencies**: Motor `CrystalDecisions.CrystalReports.Engine` 13.0.33.4485, 32 bits, caminho por `-EnginePath`. Edição via RAS (`ReportClientDocument`). Leitura de subrelatórios pelo motor (`ReportDocument.Subreports`). `pypdf` para PDF. Ver [research.md](./research.md).

**Storage**: `.rpt` `_ES` ao lado do português; backups em `BACKUPS\<pasta de origem>\`; `BACKUPS\CHANGELOG.md`; evidências em `specs\006-versao-espanhol-relatorios-gerais\evidence\`; glossário em `.specify\memory\glossario-es.md`.

**Testing**: abrir o PT e o `_ES` por cópia temporária; exportar PDF com DataSet fictício; comparar PT x ES (números iguais, estrutura igual, só os textos fixos diferem); conferir hash de todos os `.rpt` contra a linha de base; medir largura do texto traduzido contra a largura do objeto em twips.

**Target Platform**: Windows 11 local, processo x86.

**Project Type**: ferramenta local de script, fora de RELATÓRIOS (Princípio X).

**Constraints**: Constituição v1.6.0 (Princípio XIV); relatórios GERAIS; nada excluído, nada enviado; sem acesso a banco; conexões intocadas. Limites conhecidos: PDF de teste sai com fontes a 75% (tamanho de fonte confere-se nas propriedades, largura em twips); `Set-Elements` não cria elementos novos; subrelatórios não têm `GetSubreportDocument` no RAS.

**Scale/Scope**: 33 arquivos GERAIS no escopo (34 levantados; `OrdemServico_Ocean` é de cliente); 30 `_ES` + 2 `_ES_PESOS`; ~650 textos distintos no principal; subrelatórios e gráficos ainda sem contagem.

## Constitution Check

| Princípio | Fase 0/1 (documentos) | Fase de implementação |
|---|---|---|
| I. Escopo restrito | PASS | Só textos fixos de exibição. Achados fora do escopo só reportados. |
| II. Impacto antes de alterar | **GATE G1** | Todos GERAIS. Classificação GERAL/CLIENTE registrada no inventário, com a lista de clientes afetados no pacote do G1. O `_ES` é arquivo novo, sem efeito até o usuário publicar; confirmação do glossário e do lote antes de gerar. |
| III. Isolamento entre clientes | PASS | Nada de pasta de cliente (ALIBERTI, RENOVACAR, BRAKE SISTEMA ANTIGO), `NAO USADO`, `BACKUPS`, `REFERENCIAS`. |
| IV. Backup | PASS | Backup do português vigente (espelhando pasta), com tamanho e hash idênticos, ANTES de cada lote e depois do pull; sem backup confirmado não gera. Ao regenerar, backup e hash do `_ES` anterior. |
| V. Conexões | PASS | Assinatura de conexão do `_ES` idêntica à do português; sem acesso a banco. |
| VI. Validação | PASS | Abrir, exportar com dados fictícios, comparar PT x ES por relatório. |
| VII. Runtime | **GATE G2** | Gate x86 antes de abrir qualquer `.rpt`. Risco de runtime dos clientes aceito pelo usuário. |
| VIII. Changelog | PASS | Uma entrada por `_ES`, com glossário aplicado e pendências. |
| IX. Nada excluído | PASS | `_ES` existente nunca é sobrescrito sem backup; regeneração só pela regra do XIV d. |
| X. Ferramentas fora | PASS | Scripts novos em `..\tools\`. |
| XI. Parar e perguntar | **GATE G3** | Parar em: literal de exibição x lógica duvidoso, texto que estoura, subrelatório sem caminho de edição provado, termo fora do glossário, par original/`_NOVO` sem vigente definido. |
| XII. Entrega sem envio | PASS | Nada enviado a clientes. |
| XIII. Controle de versão | **GATE G4** | `git pull --ff-only` com árvore sem alteração além de `specs/006-...` e do glossário `.specify/memory/glossario-es.md` (exceção do XIII(a), v1.7.0, já gravada). Pull que traga `.rpt`: reportar e refazer a linha de base. Hash de todos os `.rpt` PT conferido antes de cada commit. Commit por caminho, por lote inteiro, só com validação aprovada, sem commit parcial. Commit de documentos (glossário e entrega 1) depois do G1 e antes do primeiro lote. |
| XIV. Versão em espanhol (variante de moeda) | **CONFERÊNCIA de versão** | A v1.7.0 (já gravada) autoriza `<Nome>_ES_<MOEDA>.rpt` só para relatórios designados na spec (XIV d) e a exceção de símbolo e formato de moeda, sem conversão (XIV b e f). Designação desta feature: `OrdemServico` e `Orcamento` (FR-020). Antes de gerar qualquer `_ES_PESOS`, conferir que `constitution.md` está na v1.7.0 ou posterior. |
| XIV. Versão em espanhol | **GATE G5** | `_ES` só da versão em português vigente, final e validada na feature que a entregou (interpretação do XIV d para relatórios existentes, confirmada pelo usuário); glossário aprovado antes de usar; validação PT x ES em cada lote; largura só com aprovação; `_ES` PARCIAL (subrelatório ou gráfico em português) não conta como validado sem aprovação escrita. |

Pós-design: sem violações, com a v1.7.0 já gravada (glossário no controle de versão e variante de moeda); T022 e a geração das PESOS só conferem a versão da constituição. Gates abertos: G1 (glossário e lotes), G2 (x86, T004 e antes de abrir qualquer `.rpt`), G3 (decisões, incluindo o gate de viabilidade T018), G4 (árvore e pull), G5 (XIV, cada lote).

## Abordagem técnica (resumo; detalhes em research.md)

1. **Levantamento** por script único de sondagem (somente leitura) que, para cada `.rpt`: lista `TextObject` e seus elementos (texto, fonte, largura), fórmulas com literais de texto (Text integral), prompts de parâmetros, títulos/nomes de gráfico e, via motor, os mesmos itens de cada subrelatório. Saída padronizada por arquivo e um consolidado.
2. **Classificação** automática inicial (por tipo de origem) mais revisão humana dos literais de fórmula: literal de exibição = aparece no PDF; literal de lógica = comparação, condição ou chave. Dúvida → `duvidas.md`.
3. **Glossário**: termos únicos normalizados (ignora caixa e espaços), cada um com a tradução para o espanhol do Uruguai, a sigla e a legenda, e a lista de relatórios onde aparece.
4. **Prova de viabilidade antes do lote** (tarefa do levantamento, em cópia fora de RELATÓRIOS): provar (a) edição de `TextObject` com ñ, ¿, ¡, acentos; (b) edição de literal de texto dentro de fórmula existente (`FormulaFieldController.Modify`, Syntax = 1); (c) prompt de parâmetro; (d) acesso de edição a subrelatório via `GetSubreport`. O que não for provado vira pendência e dúvida, sem decidir sozinho.
5. **Geração**: script `implement-es.ps1` que, dado um relatório PT vigente e uma tabela de substituição aprovada (derivada do glossário), grava `<Nome>_ES.rpt` só no destino (padrão do `implement-pedido-padrao.ps1`: recusa se o destino existe, exige backup idêntico, confere conexão, campos e fórmulas inalterados exceto literais traduzidos).
6. **Validação** por script que roda PT e ES com os mesmos dados fictícios, compara os números dos PDFs e a estrutura (objetos, seções, grupos, fórmulas por nome), diferindo só nos textos, e mede o texto traduzido contra a largura do objeto.

## Project Structure

### Documentation (this feature)

```text
specs/006-versao-espanhol-relatorios-gerais/
├── plan.md  research.md  data-model.md  quickstart.md  spec.md  tasks.md
├── contracts/levantamento-es.md    # formato do inventário, classificação, glossário e duvidas.md
├── checklists/requirements.md
└── evidence/                       # criada na execução
```

### Source Code (fora de RELATÓRIOS)

```text
..\tools\
├── probe-textos-es.ps1             # (novo) sondagem somente leitura dos textos fixos, por arquivo e por subrelatório
├── build-inventario-es.py          # (novo) inventário, classificação e proposta de glossário
├── implement-es.ps1                # (novo) gera <Nome>_ES.rpt a partir de tabela de substituição aprovada
├── run-es-testdata.ps1             # (novo) executa PT e ES com os mesmos dados fictícios
└── compare-pt-es.py                # (novo) compara números e estrutura PT x ES e mede estouro de texto
```

Reaproveita `common.ps1`, `inspect-rpt.ps1`, `backup-rpt.ps1`, `create-new-report.ps1`, `export-pdf.ps1`, `run-os-testdata.ps1`, `run-pedido-testdata.ps1`, `build-os-testdata.py`, `build-pedido-testdata.py`, `validate-open.ps1` e `pdf_layout.py`.

**Structure Decision**: projeto de scripts local, sem código de aplicação; arquivos novos em `..\tools\` e documentos na pasta da feature.

## Complexity Tracking

Sem violações a justificar.

## Pendências de decisão do usuário (vão para duvidas.md)

- Vigente dos pares ExtratoCaixaBanco e PagamentosContaContabil (original ou `_NOVO`).
- Tratamento dos subrelatórios (maioria dos arquivos de Vendas e Relatórios Padrões): se a edição via motor não for provada, o `_ES` fica sem traduzir os textos dos subrelatórios ou exige trabalho no designer.
- Ordem dos lotes por módulo (proposta no levantamento).
- `OrdemServico_Ocean`: RESOLVIDO no G1: é nome de cliente, fora do escopo (Princípio XIV a).
- Versão em pesos de `OrdemServico` e `Orcamento`: símbolo exato e formato de moeda do Uruguai a propor; conversão de valores só se o usuário pedir no G1 (padrão: não converter); emenda do XIV para o nome `_ES_PESOS` e a exceção de formato já estão autorizados pelo XIV (v1.7.0); a designação de `OrdemServico` e `Orcamento` está em FR-020.
- Todo resultado "não provado" das provas de viabilidade e toda contagem de subrelatório divergente (gate T018).
- Termos fiscais brasileiros sem equivalente uruguaio (a propor no glossário).
