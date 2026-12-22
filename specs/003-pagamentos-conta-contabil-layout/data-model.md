# Data Model: Layout de referência para PagamentosContaContabil

Entidades de documentação (não há banco novo).

| Entidade | Campos | Regras |
|---|---|---|
| Relatório atual | caminho, SHA-256 inicial e final, tamanho, classificação GERAL | Nunca alterado; hash final = inicial (SC-002, SC-005). |
| Relatório novo | caminho, SHA-256, backup associado | Criado só na segunda entrega, após backup confirmado. |
| Elemento do PDF | id, descrição, página, estilo (fonte, negrito, itálico, alinhamento), exemplo | Lista de FR-009 e FR-016a. |
| Correspondência | elemento, campo/fórmula/parâmetro equivalente ou PENDENTE, observação | Sem derivação de outro dado (FR-005, FR-029). |
| Pendência | elemento, nome sugerido do campo, exemplo do PDF | Para o responsável adicionar. |
| Ponto em aberto | emp, ordem, formato detalhado, níveis de agrupamento, logo em todas as páginas | Reportado; decisão do usuário (FR-011, FR-018, FR-021). |
| Linha de pagamento | código/nome do Plano, código/nome da conta, valor pago | 1 por Plano de Contas se o agrupamento permitir. |
| Registro de changelog | data, arquivo (GERAL), seção, campo, valor anterior, novo, motivo, RGB | Obrigatório por arquivo (FR-025). |

Transições: Levantamento → (confirmação do usuário) → Backup → Cópia → Layout → Validação → Changelog → Entrega.
