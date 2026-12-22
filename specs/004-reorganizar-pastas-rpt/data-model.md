# Data Model: Reorganização dos .rpt

## Relatório (RPT)
| Campo | Descrição |
|---|---|
| Nome | nome do arquivo; nunca muda |
| Origem | caminho na raiz antes (`RELATÓRIOS\<Nome>.rpt`) |
| Destino | pasta aprovada (`VENDAS\<Tipo>` ou `FINANCEIRO\<Tipo>`) |
| Título | lido do conteúdo (R2) |
| SHA-256 antes / depois | devem ser iguais |
| Tamanho / data de modificação antes / depois | devem ser iguais |
| Certeza | ALTA / MÉDIA / BAIXA (R3) |
| Status | proposto → A CONFIRMAR → aprovado → movido → verificado |
| Abertura | OK / ERRO (+ mensagem) |

**Regras**: um arquivo tem exatamente um destino; Destino ∈ lista de pastas aprovadas (FR-007); Nome do destino ainda inexistente (colisão ⇒ parar); Hash depois = Hash antes (senão interrompe).
**Estados**: proposto → (aprovado | A CONFIRMAR → aprovado) → movido → hash conferido → aberto/verificado.

## Referência de caminho
Arquivo do projeto, linha, texto citado, tipo (a caminho / b local / c só nome), substituição proposta, contagem. Só (a) e (b) são alteradas.

## Backup da reorganização
Pasta `BACKUPS\reorganizacao_<data-hora>`; por arquivo: tamanho e hash de origem e de cópia (devem ser iguais).
