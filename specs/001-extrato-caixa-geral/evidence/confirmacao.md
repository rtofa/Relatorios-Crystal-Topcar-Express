# Confirmações e decisões do usuário (T017 / gates)

Registro em 2026-12-18. Texto do usuário citado entre aspas.

## G1 — lista de clientes (FR-008)

- Decisão: "todos os clientes vão usar o mesmo arquivo ExtratoCaixaBanco, não precisa de lista".
- Efeito: a lista nominal de clientes foi **dispensada**. O impacto é entendido como **todos os clientes** (relatório geral único, na raiz de RELATÓRIOS).
- O que continua pendente antes de qualquer criação de `.rpt`: as respostas Q1 a Q4 (`pendencias.md`, seção B) e a ordem explícita do usuário para iniciar a implementação (Fase 4).

## G2 — versão de runtime dos clientes (Princípio VII)

- Decisão: "ignore".
- Efeito: o gate G2 está **dispensado pelo usuário**; a versão de runtime dos clientes não será levantada. O risco é aceito pelo usuário: o relatório novo não terá compatibilidade verificada contra o runtime dos clientes.
- Observação de governança: o texto da constituição v1.2.0 (Princípio VII e TODO(RUNTIME_VERSION)) ainda diz que a versão "DEVE ser definida antes da primeira entrega". A constituição NÃO foi alterada. Se o usuário quiser, a emenda correspondente é feita por `/speckit-constitution`.

## Dados de teste

- Decisão: "Autorizar usar os 43 lançamentos do PDF como dados de teste da validação. AUTORIZO".
- Escopo: os 43 lançamentos da conta 2 - CAIXA (período 01/12/2026 a 17/12/2026, saldo inicial 1.135,80) do PDF `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf`. Uso somente local, para validar o relatório; nenhum envio a clientes.

## Subagents

- Decisão: "Crie subagents para delegar tarefas de pesquisa e comparação".
- Execução: workflow de pesquisa e comparação somente leitura (resultados em `evidence\research\`).

## Q1 — nome da empresa (2026-12-21)

- Decisão: "Mantenha {@Empresa}". Fecha a divergência Q1 × T033: o nome da empresa vem da fórmula `{@Empresa}`, preenchida pela aplicação. Q2, Q3 e Q4 seguem como padrão recomendado, sem objeção registrada.
