# Research: Variações de agrupamento

## R1 — Arquivo base
- **Decision**: parar; o `OrdemServicoDocumento.rpt` não está no disco. O usuário informa o base.
- **Rationale**: Princípio XI; não adivinhar entre OrdemServico, Modelo2 e Oficina.
- **Alternatives**: usar `OrdemServico.rpt` por semelhança de nome (rejeitado: seria suposição).

## R2 — Como ler grupo e fórmula
- **Decision**: reutilizar `common.ps1`/`inspect-rpt.ps1` (abertura por cópia temporária) e estender para listar grupos (`DataDefinition.Groups`, campo e direção) e o texto de `TotalMargemPercentual`. Busca binária por texto não serve: o conteúdo do .rpt não é legível por grep.
- **Alternatives**: leitura binária (rejeitada).

## R3 — Como editar
- **Decision**: RAS `ReportClientDocument` (`DataDefController.GroupController.Modify` para o campo do grupo; `DataDefinition.FormulaFieldController.Modify` para o texto da fórmula), gravando com `SaveAs` em arquivo temporário e `Move-Item`, como na feature 001. A direção Ascendente é conferida depois.
- **Risco**: o RAS pode recusar trocar o campo de um grupo com campos de tipo diferente (texto, data). Se recusar, parar e reportar (não improvisar).

## R4 — Troca de texto da fórmula
- **Decision**: substituição exata de `{documento.id}` pelo campo novo, apenas dentro de `Sum(...)` do grupo, com contagem de ocorrências antes/depois; diferença de texto = só essas trocas. Ocorrências de `{documento.id}` fora das Sum são listadas, não trocadas.

## R5 — Campos candidatos por agrupamento
- **Decision**: levantados na execução, a partir dos campos reais do base (tabelas e fórmulas existentes). Nada é suposto agora. Regras: campo existente ⇒ proposto; sem campo ⇒ PENDENTE; compostos e de data ⇒ opções A/B para o usuário escolher.
- **Observação**: tipo do campo afeta a ordenação (ex.: Status por código vs. descrição); o levantamento informa o tipo.

## R6 — Nomenclatura
- **Decision**: `OrdemServicoDocumento_<Agrupamento>.rpt`, sem acentos e barras (Regiao, EmissaoCliente, DocumentosItens, TipoAtendimento, TipoProduto, CondicaoPagamentos, DataEmissao...). Os nomes finais vão para aprovação com o levantamento.

## R7 — Runtime dos clientes
- **Decision**: não verificado; registrar como risco aceito na feature 001. Pedir ao usuário que confirme a extensão desse aceite.
