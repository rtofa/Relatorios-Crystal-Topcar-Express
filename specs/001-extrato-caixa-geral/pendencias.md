# Pendências do levantamento (US1)

**Resultado**: nenhum elemento do PDF ficou **PENDENTE por falta de campo**. Todos os 23 elementos avaliados têm campo,
fórmula ou objeto equivalente no `ExtratoCaixaBanco.rpt` (ver `mapeamento.md`). Nada foi substituído nem derivado de outra coluna.

Esta lista cobre (A) o que o responsável teria que adicionar e (B) o que o usuário precisa decidir ou confirmar.

## A. Itens para o responsável adicionar à fonte de dados

Nenhum item é obrigatório hoje. Há um item **condicional**:

| Id | Condição | Nome sugerido do campo | Exemplo extraído do PDF | Observação |
|---|---|---|---|---|
| P1 | Só se a resposta à pergunta Q1 for que o nome da empresa NÃO pode vir de `{@Empresa}` nem de `{extrato_caixa.razao_social}` | `empresa_razao_social` (coluna da tabela `extrato_caixa`, fornecida pela aplicação) | `AGROAR ASSISTENCIA TECNICA LTDA` | A fonte de dados é ADO.NET (XML): o relatório recebe as tabelas da aplicação. Qualquer coluna nova precisa ser fornecida pela aplicação (ver `mapeamento.md`, O2). |

## B. Decisões e confirmações do usuário (bloqueiam a Fase 4)

| Id | Pergunta | Opções | Impacto |
|---|---|---|---|
| Q1 | De onde vem o nome da empresa no cabeçalho? | (a) `{@Empresa}`, já usada no relatório atual e preenchida pela aplicação; (b) `{extrato_caixa.razao_social}`; (c) outro campo | FR-007 pede "campo do banco". Define H2. |
| Q2 | Na coluna "Pessoa", qual nome usar e de onde vem o código? | `pessoa_razao_social` ou `pessoa_fantasia`; código `pessoa_id` | Define C3. Os campos existem na tabela, mas não estão no layout atual. |
| Q3 | O rodapé deve mostrar `{@NomeAplicativo}`? | sim / não | Define R2. A fórmula existe (texto padrão "M8 Sistemas") mas não está no layout. O PDF mostra "TopCar". |
| Q4 | O que fazer com o que o relatório atual tem e o PDF não tem? (Filtros Utilizados, coluna Histórico, `[Classificação: ...]`, Total Geral, modo Simplificado/Resumido) | remover, suprimir ou manter, item a item | Define o layout final. Sem resposta, o novo relatório seguiria somente o PDF. |

### Decisões aplicadas em 2026-12-21 (padrão recomendado; aguardam confirmação do usuário)

O usuário pediu para executar US1 e US2 sem responder Q1–Q4. Foi aplicado o padrão recomendado de cada uma. Qualquer mudança pede novo backup e nova entrada no changelog.

| # | Padrão aplicado no `ExtratoCaixaBanco_NOVO.rpt` | Como reverter |
|---|---|---|
| Q1 | Nome da empresa continua em `{@Empresa}` (preenchida pela aplicação). Sem texto fixo "AGROAR…". Convenção dos 6 relatórios de listagem (`evidence\research\C-other-reports.md`). | Trocar a fonte do objeto `Empresa1`/`Empresa2` |
| Q2 | Pessoa: código `{extrato_caixa.pessoa_id}` (objeto novo `pessoaid1`) e nome `{extrato_caixa.pessoa_razao_social}` (objeto `pessoarazaosocial1`, no lugar de `{extrato_caixa.historico}`). | Trocar para `pessoa_fantasia` ou voltar ao histórico |
| Q3 | Rodapé mostra `{@NomeAplicativo}` (objeto `NomeAplicativo1`); o texto "TopCar" do PDF só aparece se a aplicação gravar esse valor na fórmula. | Remover `NomeAplicativo1` |
| Q4 | Seguem o PDF: "Filtros Utilizados" continua suprimido com `{@Filtro}` vazio (condição do base mantida); coluna "Histórico" virou "Pessoa"; `[Classificação: ...]` removido do cabeçalho da conta; "Total Geral" continua suprimido (como no base). **Modo Simplificado/Resumido: seções mantidas, mas NÃO validado** (o PDF não mostra esse modo e o layout das seções foi alterado). Zebrado do detalhe removido (o PDF não tem; as linhas têm separador pontilhado). | — |

Itens novos que dependem do dado real da aplicação (não testáveis com o PDF): linha de lançamento do tipo `EV`/`TF`/`SV` (sem `case` em `{@TipoTitulo}`; imprime tipo vazio, igual ao base) e `pessoa_id` nulo ou zero (imprime 0).


## C. Riscos a validar na Fase 4 (não são pendência de campo)

- **O1**: nos subtotais e totais do relatório atual, a soma de débito fica na posição da coluna "Valor Entrada" e a de crédito na de "Valor Saída" (inverso do detalhe).
  Confirmar com dados de teste antes de posicionar os totais no novo relatório.
- **O3**: sem banco, a validação com dados de teste exige montar um conjunto de dados (tabelas `extrato_caixa` e `Imagens`). O PDF fornece 43 lançamentos da conta 2 - CAIXA que podem servir.
- **O4**: contas sem lançamento (como `3 - COFRE` no PDF) dependem de a aplicação enviar uma linha para a conta.
- **O5**: no PDF a logo aparece só na página 1; no relatório atual, `Logotipo1` está no cabeçalho de todas as páginas.

## D. Gates que continuam abertos (de `tasks.md`)

- **G1 (FR-008)**: lista de clientes que usam o relatório geral e confirmação explícita.
- **G2 (Princípio VII)**: versão de runtime dos clientes (TODO(RUNTIME_VERSION)).
- **G3 (Princípio VI)**: validação com divergência zero, após a implementação.
