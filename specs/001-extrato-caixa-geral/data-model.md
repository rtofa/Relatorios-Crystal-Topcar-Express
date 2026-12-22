# Data Model: Extrato Caixa/Banco Geral (ExtratoCaixaBanco_NOVO)

Este modelo descreve os dados que o levantamento e a validação produzem. Não há banco de dados novo
(FR-005).

## Entidades

### Relatório (.rpt)

| Campo | Tipo | Regra |
|---|---|---|
| `caminho` | texto | Caminho absoluto. Base: `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt`. Novo: `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO.rpt`. |
| `tipo` | enum (`geral`, `cliente`) | Relatório na raiz = `geral`. Pasta de cliente = `cliente`. |
| `hash_sha256` | texto | Calculado antes e depois de qualquer operação. Base deve manter o mesmo hash. |
| `conexao` | objeto (somente leitura) | Servidor, banco e usuário, copiados do base. Nunca alterados. |

### Campo ou fórmula do relatório base

| Campo | Tipo | Regra |
|---|---|---|
| `nome` | texto | Nome exato no `.rpt` (ex.: nome da fórmula ou do campo de banco). |
| `origem` | enum (`campo_banco`, `formula`, `parametro`, `variavel`) | Tipo do elemento no SDK. |
| `secao` | texto | Seção onde está (cabeçalho, grupo, detalhe, rodapé). |

### Parâmetro

| Campo | Tipo | Regra |
|---|---|---|
| `nome` | texto | Ex.: período inicial, período final, conta. |
| `valor_teste` | texto | Para a validação: `01/12/2026`, `17/12/2026`, `2 - CAIXA`. |

### Linha da tabela de correspondência

Saída do levantamento. Uma linha por elemento do PDF.

| Campo | Tipo | Regra |
|---|---|---|
| `elemento_pdf` | enum | Um de: `coluna`, `titulo`, `agrupamento`, `subtotal`, `saldo_inicial`, `saldo_acumulado`, `cabecalho`, `rodape`. |
| `descricao_pdf` | texto | Texto exato do PDF (ex.: título da coluna). |
| `exemplo_pdf` | texto | Valor de exemplo tirado do PDF. Obrigatório para PENDENTE. |
| `campo_equivalente` | texto ou PENDENTE | Nome do campo ou fórmula do base. PENDENTE se não houver. Nunca substituído por outro dado. |
| `nome_sugerido` | texto | Só para PENDENTE. Nome sugerido para o responsável criar no banco. |
| `status_impressao` | enum (`implementado`, `coluna_vazia`) | Conforme Clarifications: PENDENTE vira coluna vazia com título, sem a palavra "PENDENTE". |

**Regra**: não existe linha com `campo_equivalente` preenchido por derivação de outra coluna.

### Entrada do changelog

| Campo | Tipo | Regra |
|---|---|---|
| `data` | data ISO (AAAA-MM-DD) | Data da operação. |
| `arquivo` | texto | `ExtratoCaixaBanco_NOVO.rpt`. |
| `tipo` | enum | `geral`. |
| `base` | texto | `ExtratoCaixaBanco.rpt`. |
| `campos_implementados` | lista | Campos e fórmulas usados. |
| `pendentes` | lista | Elementos PENDENTES, com nome sugerido. |
| `motivo` | texto | Motivo da criação do relatório geral novo. |

### Resultado da validação

| Campo | Tipo | Regra |
|---|---|---|
| `abre_sem_erro` | booleano | Relatório carrega no SDK 14.1.2.1121. |
| `periodo` | texto | `01/12/2026 a 17/12/2026`. |
| `conta` | texto | `2 - CAIXA`. |
| `divergencias` | lista | Vazia para liberar a entrega. Qualquer item exige explicação ou bloqueia (Princípio VI). |

## Estados

Relatório novo: `não criado` → `criado a partir de cópia` → `implementado` → `validado` → `entregue para revisão`.
Qualquer falha volta para `implementado` com motivo registrado. Nenhuma etapa avança sem a anterior.
