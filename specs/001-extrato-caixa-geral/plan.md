# Implementation Plan: Extrato Caixa/Banco Geral (ExtratoCaixaBanco_NOVO)

**Branch**: `001-extrato-caixa-geral` (sem repositório git; diretório da feature) | **Date**: 2026-12-18 | **Spec**: [spec.md](./spec.md)

**Note**: Plano gerado por `/speckit-plan`. Esta primeira fase é somente leitura. Nenhum .rpt é criado
ou alterado até a confirmação do usuário com a lista de clientes (FR-008).

## Summary

Produzir um relatório geral `ExtratoCaixaBanco_NOVO.rpt` com o layout do PDF de referência, usando
apenas campos e fórmulas do `ExtratoCaixaBanco.rpt` atual. A primeira entrega é um levantamento: uma
tabela que liga cada elemento do PDF a um campo equivalente ou a PENDENTE. Na segunda entrega, após
confirmação, o novo relatório é montado a partir de uma cópia do relatório atual, sem alterar conexão
nem credenciais. A validação compara o PDF exportado e os valores de entrada, saída e saldo acumulado
com o relatório atual, para o período 01/12/2026 a 17/12/2026 e conta "2 - CAIXA".

## Technical Context

**Language/Version**: PowerShell 5.1 (Windows PowerShell, já presente no Windows 11) para o script de
leitura e validação. Alternativa: C# se PowerShell não carregar as DLLs. Ver research.md, R2.

**Primary Dependencies**: SAP BusinessObjects Crystal Reports 2013 SP2, versão 14.1.2.1121, edição
CR Developer (designer). Motor de runtime usado pelo agente: `CrystalDecisions.CrystalReports.Engine.dll`
versão 13.0.33.4485 (Service Pack 33), no GAC: `C:\Windows\Microsoft.NET\assembly\GAC_MSIL\CrystalDecisions.CrystalReports.Engine\v4.0_13.0.4000.0__692fbea5521e1304\`.
Motor de 32 bits: o agente e os scripts DEVEM rodar como processo x86. Ver research.md, R1.
Leitor de PDF para a referência: pypdf 7.0.0 instalado com autorização. Ver research.md, R4.

**Storage**: Arquivos `.rpt` em `RELATÓRIOS\` (raiz = gerais; pastas de cliente = específicas).
Backups em `BACKUPS\`. Changelog em `BACKUPS\CHANGELOG.md`. Artefatos da feature em `specs\001-extrato-caixa-geral\`.

**Testing**: Validação definida na constituição (Princípio VI): abrir o relatório com o SDK, executar
com dados de teste (período e conta da spec), exportar PDF e comparar com o relatório atual. Feita por
script de validação em `tools\`, com saída registrada no `quickstart.md`.

**Target Platform**: Windows 11 Home, máquina local. Conexão com o banco usada somente como está no
relatório original.

**Project Type**: Ferramenta local de script (fora de RELATÓRIOS, conforme Princípio X), usada para
ler, comparar e validar `.rpt`. Não há serviço, API nem interface web.

**Performance Goals**: Não aplicável. O levantamento e a validação são execuções manuais de baixa
frequência.

**Constraints**: Constituição v1.1.0. Nenhum .rpt alterado sem backup confirmado. Conexões e credenciais
intocadas. Nenhum envio a clientes. Pasta `NAO USADO` intocável. Versão de runtime dos clientes:
TODO(RUNTIME_VERSION), não informada.

**Scale/Scope**: 2 relatórios de extrato (o atual e o novo). Um relatório geral, usado por todos os
clientes após confirmação. Lista de clientes ainda não informada.

## Constitution Check

*GATE: Verificado antes da Fase 0 e depois da Fase 1.*

| Princípio | Fase 0/1 (somente leitura) | Fase 2 (implementação) |
|---|---|---|
| I. Escopo restrito | PASS. Só leitura e geração de documentos em `specs\`. | Gate: só campos equivalentes da tabela aprovada. |
| II. Impacto antes de alterar | PASS. Relatório atual é geral, mas não será alterado. | GATE BLOQUEANTE: confirmação explícita com lista de clientes (FR-008). |
| III. Isolamento entre clientes | PASS. Nenhuma cópia entre clientes. | PASS se a base for só o relatório geral atual. |
| IV. Backup obrigatório | PASS. | Novo arquivo é cópia do base. Hash da cópia deve bater com o original antes de qualquer edição. Backup do base em `BACKUPS\`. |
| V. Conexões intocadas | PASS. | Verificar hash/diff da conexão antes e depois. Nenhuma credencial alterada. |
| VI. Validação antes da entrega | PASS (não aplicável). | Gate: PDF exportado, comparação de entrada/saída/saldo acumulado, zero divergência não explicada. |
| VII. Compatibilidade de runtime | PASS para planejamento. | GATE BLOQUEANTE DE ENTREGA: TODO(RUNTIME_VERSION) (versão dos clientes) precisa ser definido. Verificar abertura no motor dos clientes. |
| VII-a. Versão do motor (constituição v1.2.0: produto 14.1.2.1121, motor 13.0.33.4485) | PASS. Emenda aprovada (opção A). Versão do produto e versão do motor são registradas separadamente. | PASS. Motor em processo x86. |
| Técnico — Bitness (x86) | PASS. Definido na constituição v1.2.0. | Gate: o script interrompe se o processo não for x86, antes de abrir qualquer relatório. |
| Técnico — Bitness | PASS. Verificação de processo x86 definida (ver abaixo). | Gate: o script interrompe se o processo não for x86, antes de abrir qualquer relatório. |
| Técnico — Primeiro teste | PASS. Teste somente leitura com `PedidoCliente.rpt` (raiz, geral), sem salvar. | Tarefa 1 do levantamento, antes de qualquer alteração. |
| VIII. Changelog | PASS. Entrada prevista. | Entrada em `BACKUPS\CHANGELOG.md` para a criação do novo relatório. |
| IX. Nada é excluído | PASS. | PASS. |
| X. Separação ferramentas/relatórios | PASS. Script previsto em `C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\`. | PASS. Dentro de RELATÓRIOS só o .rpt novo e o changelog. |
| XI. Parar e perguntar | PASS. Perguntas já respondidas (3 de 5). | Parar se campo equivalente não for encontrado ou se a validação divergir. |
| XII. Entrega sem envio | PASS. | PASS. Entrega é o .rpt, changelog e resultado da validação para revisão. |

**Resultado**: nenhuma violação na Fase 0/1. A leitura somente pode começar, com o primeiro teste.

**Gates que bloqueiam a implementação (Fase 2) e a entrega:**
1. **Divergência de versão do motor (VII-a)**: RESOLVIDA pela emenda v1.2.0 (opção A).
2. **Confirmação com a lista de clientes (II, FR-008)**: lista ainda não informada.
3. **Versão de runtime dos clientes (VII, TODO(RUNTIME_VERSION))**: não informada. Bloqueia a entrega.
4. **Validação com divergência zero (VI)**: só aplicável após a implementação.

**Não bloqueia o levantamento**: primeiro teste (leitura), bitness x86 e pypdf (instalado, com autorização).

Não há violação que exija justificativa em Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/001-extrato-caixa-geral/
├── plan.md              # Este arquivo (/speckit-plan)
├── research.md          # Fase 0 (/speckit-plan)
├── data-model.md        # Fase 1 (/speckit-plan)
├── quickstart.md        # Fase 1 (/speckit-plan)
├── spec.md              # Especificação (/speckit-specify, /speckit-clarify)
├── checklists/
│   └── requirements.md
└── tasks.md             # Fase 2 (/speckit-tasks) — NÃO criado por /speckit-plan
```

Contracts: não criado. O projeto é ferramenta interna de script, sem interface externa para usuários
ou outros sistemas. A saída do levantamento é tabela em Markdown, descrita em data-model.md.

### Source Code (fora de RELATÓRIOS, conforme Princípio X)

```text
C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\
├── inspect-rpt.ps1        # Lista campos, fórmulas, parâmetros e seções do .rpt (somente leitura)
├── export-pdf.ps1         # Exporta PDF com período e conta de teste (somente leitura do .rpt)
├── compare-values.ps1     # Compara entrada, saída e saldo acumulado entre dois relatórios
└── README.md              # Como executar, sem caminhos de instalação nos princípios
```

```text
C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\
├── ExtratoCaixaBanco.rpt        # Relatório atual. NÃO ALTERAR.
├── ExtratoCaixaBanco_NOVO.rpt   # Criado na Fase 2, após confirmação.
├── REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf   # Referência de layout
└── BACKUPS\
    ├── ExtratoCaixaBanco_<AAAAMMDD-HHMM>.rpt     # Backup do base antes da cópia
    └── CHANGELOG.md
```

**Structure Decision**: script de leitura e validação em `tools\`, fora de RELATÓRIOS, conforme o
Princípio X. Artefatos de planejamento em `specs\001-extrato-caixa-geral\`. Dentro de RELATÓRIOS só
o `.rpt` novo e o changelog.

## Complexity Tracking

Sem violações de Constitution Check. Nenhuma justificativa necessária.
