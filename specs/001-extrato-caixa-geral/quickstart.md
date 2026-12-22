# Quickstart: Validação do Extrato Caixa/Banco Geral

Guia de execução para validar a feature. Não contém código de implementação. Os scripts ficam em
`C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\tools\` (fora de RELATÓRIOS, Princípio X).

## Pré-requisitos

1. Designer SAP BusinessObjects Crystal Reports 2013 SP2, versão 14.1.2.1121 (CR Developer), instalado nesta máquina.
2. Motor do agente: `CrystalDecisions.CrystalReports.Engine.dll` versão 13.0.33.4485, no GAC
   (`C:\Windows\Microsoft.NET\assembly\GAC_MSIL\CrystalDecisions.CrystalReports.Engine\v4.0_13.0.4000.0__692fbea5521e1304\`).
   Conforme constituição v1.2.0: versão do produto 14.1.2.1121 e versão do motor 13.0.33.4485 são distintas.
3. Processo x86 (32 bits) para todos os scripts (Etapa 0).
4. pypdf 7.0.0 instalado com autorização do usuário (research.md, R4).
5. Confirmação explícita do usuário com a lista de clientes que usam o relatório geral (FR-008).
   Sem ela, não execute as etapas 4 a 7 de implementação.

## Etapa 0 — Verificação de bitness e primeiro teste (somente leitura, primeira tarefa)

1. **Verificação de bitness** (obrigatória antes de abrir qualquer relatório):
   - O script verifica se o processo é x86 (`[IntPtr]::Size -eq 4`).
   - Se o processo não for x86, o script INTERROMPE com mensagem de erro e não abre nenhum relatório.
   - Executar o script com `powershell.exe` x86, por exemplo `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`.
2. **Primeiro teste** com `RELATÓRIOS\VENDAS\Pedidos\PedidoCliente.rpt` (arquivo geral, na raiz):
   - Abrir com `ReportDocument.Load(caminho, OpenReportMethod.OpenReportByTempCopy)`.
   - NÃO salvar. Nenhum método de gravação é chamado.
   - Registrar: se carrega sem erro e a versão de relatório informada pelo SDK/arquivo.
   - Verificar que o hash de `PedidoCliente.rpt` é igual antes e depois.
3. O resultado do primeiro teste vai para a saída do levantamento. Não há entrada no
   `BACKUPS\CHANGELOG.md`, porque leitura não altera arquivos.

**Critério**: carrega sem erro, versão registrada, hash inalterado. Se falhar, PARAR (Princípio XI).

## Etapa 1 — Levantamento (somente leitura, Fase 1)

1. Executar `inspect-rpt.ps1` sobre `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt`.
   - Saída esperada: lista de campos, fórmulas, parâmetros, seções e a variável da logo.
   - Verificar que o hash do arquivo permanece igual antes e depois.
2. Ler o PDF `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf`.
   - Pré-condição atendida: pypdf instalado com autorização. A extração de texto é válida, mas a ordem
     das colunas de valor (Saída/Entrada) deve ser conferida visualmente.
   - Saída esperada: lista dos elementos do PDF (coluna, título, agrupamento, subtotal, saldo inicial,
     saldo acumulado, cabeçalho, rodapé), com exemplo de cada um.
3. Montar a tabela de correspondência (data-model.md, "Linha da tabela de correspondência").
   - Cada linha tem campo equivalente ou PENDENTE com nome sugerido e exemplo.
   - Entregar a tabela ao usuário para revisão.

**Critério**: 100% dos elementos do PDF aparecem na tabela (spec SC-001).

## Etapa 2 — Confirmação (gate)

Apresentar ao usuário: a tabela, a lista de PENDENTES e a lista de clientes que usam o relatório geral.
Aguardar confirmação explícita. Nenhum .rpt é criado antes disso.

## Etapa 3 — Backup e cópia (somente após confirmação)

1. Copiar `ExtratoCaixaBanco.rpt` para `BACKUPS\ExtratoCaixaBanco_<AAAAMMDD-HHMM>.rpt` e confirmar o hash.
2. Criar `ExtratoCaixaBanco_NOVO.rpt` como cópia do base e confirmar que o hash é igual ao do base.
3. Registrar no `BACKUPS\CHANGELOG.md` (data, arquivo geral, base, campos, PENDENTES, motivo).

## Etapa 4 — Implementação (somente após confirmação)

No `ExtratoCaixaBanco_NOVO.rpt`, implementar somente os elementos com campo equivalente. Colunas
PENDENTES ficam vazias, com título (Clarifications, pergunta 2). Logo pela variável existente, sem
mudar posição (Clarifications, pergunta 1). Saldo inicial pela regra atual (Clarifications, pergunta 3).
Conexão e credenciais: verificar que são iguais às do base.

**Critério**: diff da conexão entre base e novo é vazio (Princípio V).

## Etapa 5 — Validação

1. Verificar que `ExtratoCaixaBanco_NOVO.rpt` abre no motor 13.0.33.4485 (processo x86) sem erro.
   Conforme constituição v1.2.0 (processo x86).
2. Exportar PDF do base e do novo com período `01/12/2026 a 17/12/2026` e conta `2 - CAIXA`
   (`export-pdf.ps1`).
3. Comparar colunas, títulos, agrupamentos e subtotais com a referência, exceto PENDENTES (SC-004).
4. Comparar entrada, saída e saldo acumulado do novo com o base (`compare-values.ps1`). Divergência
   zero (SC-005).
5. Verificar que `ExtratoCaixaBanco.rpt` mantém o hash original (SC-003).
6. Verificar que a palavra "PENDENTE" não aparece no PDF impresso (Clarifications, pergunta 2).
7. Verificar que o nome da AgroAr não aparece fixo no layout (SC-006).

**Critério de bloqueio**: qualquer divergência não explicada bloqueia a entrega (Princípio VI).

## Etapa 6 — Compatibilidade de runtime (gate de entrega)

Verificar que o novo relatório abre na versão de runtime dos clientes. Essa versão ainda é
TODO(RUNTIME_VERSION). Sem ela, a entrega fica bloqueada (Princípio VII). A versão da máquina de
desenvolvimento (motor 13.0.33.4485, designer 14.1.2.1121) já está registrada, mas não substitui a dos clientes.

## Etapa 7 — Entrega para revisão

Entregar ao usuário: `ExtratoCaixaBanco_NOVO.rpt`, a entrada do changelog e o resultado da validação,
indicando que é relatório geral. Nenhum envio aos clientes é feito pelo agente (Princípio XII).
