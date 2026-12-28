# Implementation Plan: PedidoCliente_NOVO no padrão do OrdemServicoCliente

**Branch**: `main` (a pasta da feature é `005-pedido-cliente-padrao-os`; não há branch própria) | **Date**: 2026-12-28 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta fase é somente documentação. Nenhum `.rpt` é aberto, criado ou alterado nela.

## Summary

Duas entregas em sequência, com parada obrigatória entre elas.

1. **Levantamento (somente leitura)**: com o gate x86 aprovado, ler pelo SDK (sem abrir o designer) o modelo `OrdemServicoCliente.rpt` e a base `PedidoCliente.rpt`. Produzir a tabela modelo x PedidoCliente (campos, fórmulas, parâmetros, grupos, ordenação, filtros, subrelatórios, gráficos), com o equivalente de cada item ou PENDENTE, e o `duvidas.md`. Nenhum `.rpt` é criado. **PARA e aguarda a confirmação do usuário (Gate G1).**
2. **Implementação (após confirmação)**: backup da base com hash conferido, cópia `PedidoCliente_NOVO.rpt`, aplicar somente os itens com equivalente, validar (abrir, exportar PDF com dados fictícios, comparar estrutura com o modelo e com o PDF de exemplo, totais contra cálculo manual), changelog, entrega sem envio, commit e push (Princípio XIII).

Reaproveita `..\tools\` e `..\tools\diagnostico\` das features 001 a 003. Faltam só scripts próprios desta feature (ver Project Structure).

## Referências fixadas (hashes registrados em 2026-12-28)

| Papel | Caminho | Tamanho (bytes) | SHA-256 |
|---|---|---|---|
| Modelo (somente leitura; commitado pelo usuário, rastreado pelo git) | `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt` | 167936 | `8d1259386c171728c18ed1d0acc8bcacc44b86c16ab06f3395320c70640f84f6` |
| Base (NÃO será alterada) | `VENDAS\Pedidos\PedidoCliente.rpt` | 54272 | `e587264dc5221ea90d573f7ab9f1ccf0457d988a937cb219cb8e1feddbd2505c` |
| Exemplo de saída do modelo (somente estrutura e formato) | `REFERENCIAS\59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf` (5 páginas, A4 paisagem 841x595 pt) | 140502 | `17f843870a42fa7f77fef92de8eef80adabbbeaa5bd8ecef8ef46829ed492980` |

O exemplo chega com nome de arquivo diferente do citado no pedido (`OrdemServicoCliente_exemplo.pdf`); vale o caminho informado pelo usuário. O PDF contém dados que parecem reais (nome de empresa, cliente, atendente): NÃO é commitado (Princípio XIII f) e nenhum número ou nome dele vai para a spec ou para as evidências.

Estes hashes são o ponto de partida. A linha de base completa de TODOS os `.rpt` (`evidence\baseline-rpt.json`) é gerada na primeira tarefa da implementação, antes de qualquer outra coisa, e o hash do modelo e da base é conferido de novo nela.

## Technical Context

**Language/Version**: PowerShell 5.1 x86 (SDK) e Python 3 com `-I` (PDF, comparação), como nas features 001 a 003.

**Primary Dependencies**: Designer SAP BusinessObjects Crystal Reports 2013 SP2 (14.1.2.1121), usado só pelo usuário. Motor `CrystalDecisions.CrystalReports.Engine` 13.0.33.4485 (SP33), 32 bits, caminho passado por parâmetro `-EnginePath` (nunca fixo no código). Edição via RAS (`ReportClientDocument`), como em 002 e 003. `pypdf` para ler PDF. Ver [research.md](./research.md).

**Storage**: `.rpt` em `VENDAS\Pedidos\` (o novo fica ao lado da base); backup e `CHANGELOG.md` em `BACKUPS\VENDAS\Pedidos\` e `BACKUPS\CHANGELOG.md`; evidências em `specs\005-pedido-cliente-padrao-os\evidence\`.

**Testing**: abrir modelo e base por cópia temporária, sem salvar; exportar PDF com DataSet fictício; comparar estrutura (seções, colunas, resumos) com o modelo e com o PDF de exemplo; conferir totais contra cálculo manual; hash do original e dos demais `.rpt` iguais à linha de base.

**Target Platform**: Windows 11, máquina local, processo x86.

**Project Type**: ferramenta local de script, fora de RELATÓRIOS (Princípio X).

**Performance Goals**: não aplicável.

**Constraints**: Constituição v1.5.0; relatório GERAL; nada excluído nem enviado; sem campo novo de banco; sem alterar conexão; sem acesso a banco. Limitação do motor de teste: o PDF exportado aqui sai com fontes a 75%, então tamanho de fonte se confere nas propriedades, não no PDF. A fonte de dados do PedidoCliente pode não ter o mesmo esquema do modelo (esperado): o que faltar é PENDENTE.

**Scale/Scope**: 1 modelo, 1 base, 1 arquivo novo, 1 PDF de exemplo (5 páginas). O modelo (168 KB) é mais de 3 vezes maior que a base (54 KB), o que sugere subrelatórios e resumos que a base não tem.

## Constitution Check

| Princípio | Fase 0/1 (documentos) | Fase de implementação |
|---|---|---|
| I. Escopo restrito | PASS | Só reproduzir design e cálculos do modelo. Problemas fora do escopo (inconsistências, "Verdadeiro") só são reportados em `duvidas.md`. |
| II. Impacto antes de alterar | **GATE G1** | Relatório GERAL (pasta `VENDAS`). Confirmação do levantamento antes da criação. Lista de clientes afetados quando possível; para arquivo NOVO, nenhum cliente é afetado até o usuário publicar. |
| III. Isolamento entre clientes | PASS | Nada copiado de/para pasta de cliente. |
| IV. Backup | PASS | `backup-rpt.ps1` espelhando `VENDAS\Pedidos\` em `BACKUPS`, com hash conferido, antes da cópia. |
| V. Conexões | PASS | Assinatura de conexão do novo idêntica à da base, conferida. Sem acesso a banco. |
| VI. Validação | PASS | Abrir, exportar com dados fictícios, comparar com o backup e com o modelo; totais contra cálculo manual. |
| VII. Runtime | **GATE G2** | Gate x86 antes de abrir qualquer `.rpt`, inclusive no levantamento. Runtime dos clientes não informado: risco ACEITO pelo usuário (registrado em spec e em `evidence\runtime-clientes.md`). |
| VIII. Changelog | PASS | Entrada por arquivo, com PENDENTES e decisões. |
| IX. Nada excluído | PASS | Colisão de nome do NOVO ⇒ parar. |
| X. Ferramentas fora | PASS | Scripts novos em `..\tools\`. Git só nos termos do XIII. |
| XI. Parar e perguntar | **GATE G3** | Parada após o levantamento; parada se surgir subrelatório ou fonte não mencionada, texto fixo a trocar, inconsistência ou campo estranho. |
| XII. Entrega sem envio | PASS | Entrega indica GERAL. Push ao repositório não é envio a clientes. |
| XIII. Controle de versão | **GATE G4** | `git pull --ff-only` antes de começar a alterar (feito em 2026-12-28: já atualizado). Pré-condição de árvore limpa: ver pendência abaixo. Commit e push só com validação aprovada, por caminho, sem o PDF de `REFERENCIAS`. |

**Pendência do G4 (para o usuário)**: o PDF de exemplo está UNTRACKED em `REFERENCIAS\` e a regra (f) proíbe commitá-lo. Enquanto não for ignorado (`.gitignore`) ou movido, a árvore nunca ficará limpa e a regra (a) vai mandar parar a cada `git pull`. Decisão sugerida: acrescentar `REFERENCIAS/*.pdf` ao `.gitignore` (os dois PDFs antigos já estão rastreados e não mudam). O agente NÃO altera o `.gitignore` sem pedido.

Pós-design: sem violações. Gates abertos: G1 (confirmação), G2 (x86, no início da execução), G3 (decisões do levantamento), G4 (árvore limpa antes do passo 0 da implementação).

## Project Structure

### Documentation (this feature)

```text
specs/005-pedido-cliente-padrao-os/
├── plan.md  research.md  data-model.md  quickstart.md  spec.md
├── contracts/levantamento.md      # contrato: formato do levantamento, do duvidas.md e do mapeamento
├── checklists/requirements.md
├── evidence/                      # criada na execução (hashes, levantamento, duvidas.md, validação)
└── tasks.md                       # /speckit-tasks
```

### Scripts (fora de RELATÓRIOS)

```text
..\tools\
├── (existentes, reaproveitados) common.ps1 first-test.ps1 inspect-rpt.ps1 audit-identidade.ps1
│   backup-rpt.ps1 create-new-report.ps1 validate-open.ps1 export-pdf.ps1 run-os-testdata.ps1
│   compare-pdf-structure.py compare-values.py pdf_layout.py pdf-grupos.py read-pdf-reference.py
├── diagnostico\ (existentes) probe-group.ps1 probe-sub.ps1 probe-secoes-pagamentos*.ps1
│   probe-elementos-fonte.ps1 probe-formula-sintaxe.ps1 probe-pagina-formato.ps1 ...
└── (novos, na execução) probe-modelo-pedido.ps1      # parâmetros, ordenação, seleção, gráficos, formatos de campo
    build-levantamento.py                              # cruza os dois inspect-*.md e gera a tabela
    build-pedido-testdata.py, run-pedido-testdata.ps1  # dados fictícios e execução (implementação)
    implement-pedido-padrao.ps1                        # aplica o padrão no destino (implementação)
```

**Structure Decision**: dentro de RELATÓRIOS entram só o `.rpt` novo, o backup, o changelog e `specs\`. Na primeira entrega, nada além de `specs\005-...\evidence\`. Scripts novos em `..\tools\`.

## Complexity Tracking

Sem violações.
