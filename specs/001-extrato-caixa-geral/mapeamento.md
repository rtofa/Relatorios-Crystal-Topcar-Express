# Tabela de correspondência: PDF de referência → relatório atual (ExtratoCaixaBanco.rpt)

**Status**: levantamento concluído, aguardando revisão do usuário. Nenhum `.rpt` foi alterado.

**Fontes**:
- PDF: `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` (10 páginas; análise da conta 2 - CAIXA). Evidência: `evidence\pdf-elementos.md`.
- Relatório atual: `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt`. Evidência: `evidence\inspect-ExtratoCaixaBanco.md`.

**Legenda do status** (regra FR-004: nada é substituído nem derivado de outra coluna):
- **EQUIVALENTE**: o campo, fórmula ou objeto já existe no relatório atual.
- **EQUIVALENTE (CONFIRMAR)**: existe um campo candidato, mas há mais de um possível ou o valor vem da aplicação. Precisa de confirmação do usuário.
- **PENDENTE**: não existe campo equivalente. Nenhum item ficou nesse estado (ver `pendencias.md`).

## 1. Cabeçalho (página)

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| H1 | cabeçalho: título do relatório | `Relatório extrato caixa/banco` | `{@Titulo}` (objetos Titulo1 e Titulo2, seção PageHeaderSection2) | EQUIVALENTE | É fórmula com texto padrão "Relatório Demonstração". O texto real é definido pela aplicação na execução. |
| H2 | cabeçalho: nome da empresa | `AGROAR ASSISTENCIA TECNICA LTDA` | `{@Empresa}` (objetos Empresa1 e Empresa2, PageHeaderSection2). Candidato de banco: `{extrato_caixa.razao_social}` | EQUIVALENTE (CONFIRMAR) | Ver pergunta Q1 abaixo. O relatório atual NÃO tem o nome fixo (fórmula com texto padrão vazio). |
| H3 | cabeçalho: logo | imagem na página 1 | `{Imagens.Logotipo}` (objeto Logotipo1, BlobFieldObject, PageHeaderSection2) | EQUIVALENTE | Já existe e funciona por cliente. NÃO alterar a variável nem a posição (Clarifications, pergunta 1). No PDF a imagem aparece só na página 1. |
| H4 | cabeçalho: Data Inicial | `Data Inicial: 01/12/2026` | `{@DataInicio}` (Text8) com rótulo "Data Inicial: " (Text3) | EQUIVALENTE | Valor definido pela aplicação (texto padrão "01/01/2015"). |
| H5 | cabeçalho: Data Final | `Data Final: 17/12/2026` | `{@DataFim}` (Text9) com rótulo "Data Final: " (Text4) | EQUIVALENTE | Idem. |
| H6 | cabeçalho: numeração de página | `Página: 1 de 10` | campos especiais PageNumber e TotalPageCount (Text7), rótulo "Página: " (Text5) | EQUIVALENTE | — |

## 2. Colunas (título + dado)

Ordem física no PDF, da esquerda para a direita: Emp, Documento, Pessoa, Data, Valor Entrada, Valor Saída, Saldo Acumulado
(confirmada por coordenadas; ver `evidence\pdf-elementos.md`).

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| C1 | coluna: Emp (título e dado) | título `Emp`; dado `1` | título Text20 "Emp"; dado `{extrato_caixa.empresa_id}` (empresaid1) | EQUIVALENTE | — |
| C2 | coluna: Documento (título e dado) | `11778`, `COMPRAS RESMA 4 UN`, `OS 9992-9857-9919` | título Text14 "Documento"; dado `{extrato_caixa.documento}` (documento1) | EQUIVALENTE | — |
| C3 | coluna: Pessoa (título e dado: tipo + código + nome) | `CP 1.523 LEVEMAX SUPERATACADO MARACAJU` | tipo: `{@TipoTitulo}` (já no layout, TipoTitulo1). código: `{extrato_caixa.pessoa_id}`. nome: `{extrato_caixa.pessoa_razao_social}` ou `{extrato_caixa.pessoa_fantasia}` | EQUIVALENTE (CONFIRMAR) | Os campos existem na tabela, mas NÃO estão colocados no layout atual. O título "Pessoa" é um texto novo (o atual tem "Histórico"). Ver pergunta Q2. |
| C4 | coluna: Data (título e dado) | `11/12/2026` | título Text2 "Data"; dado `{extrato_caixa.data_movimentacao}` (datamovimentacao1) | EQUIVALENTE | No PDF a coluna fica antes dos valores; só muda a posição. |
| C5 | coluna: Valor Entrada (título e dado) | `1.728,00` | título Text12 "Valor Entrada"; dado `{@ValorCredito}` (ValorCredito1) | EQUIVALENTE | — |
| C6 | coluna: Valor Saída (título e dado) | `119,96` | título Text25 "Valor Saída"; dado `{@ValorDebito}` (ValorDebito1) | EQUIVALENTE | — |
| C7 | saldo acumulado (título e dado por linha) | `4.236,80` | título Text28 "Saldo Acumulado"; dado `{@ValorSaldoAtual}` (ValorSaldoAtual1) | EQUIVALENTE | Acumulado por variável compartilhada, regra do relatório atual. |

## 3. Agrupamentos

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| G1 | agrupamento por conta | `Conta : 2 - CAIXA` | grupo 1 por `{extrato_caixa.conta_contabil_id}`; texto Text18 com id e nome | EQUIVALENTE | O texto atual traz também `[Classificação: ...]`, que o PDF não mostra. É ajuste de texto. |
| G2 | agrupamento por dia | linhas agrupadas por `dd/mm/aaaa` | grupo 2 por `{extrato_caixa.data_movimentacao}` | EQUIVALENTE | O relatório atual tem também o grupo 3 por `{extrato_caixa.data_lancamento_cadastro}` (seção de altura 0). |

## 4. Saldo inicial

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| S1 | saldo inicial por conta | `SALDO INICIAL : 1.135,80` | `{@ValorSaldoAnterior}` (ValorSaldoAnterior1, GroupHeaderSection1), alimentado por `{@SaldoAnterior}` a partir de `{extrato_caixa.saldo_anterior_atual}` | EQUIVALENTE | Rótulo atual: "Saldo Anterior :". O PDF usa "SALDO INICIAL :". Só o rótulo muda. Regra de cálculo mantida (FR-012). |

## 5. Subtotal (por dia)

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| T1 | subtotal: entrada do dia | `Subtotal [11/12/2026]: 1.728,00` | `Sum({@ValorCredito}, {extrato_caixa.data_movimentacao}, "daily")` (SomadeValorCredito4, GroupFooterSection4) | EQUIVALENTE | Ver observação O1 sobre a posição. |
| T2 | subtotal: saída do dia | `530,00` | `Sum({@ValorDebito}, {extrato_caixa.data_movimentacao}, "daily")` (SomadeValorDebito4) | EQUIVALENTE | Ver observação O1. |
| T3 | subtotal: saldo acumulado do dia | `4.113,80` | `{@ValorSaldoTotal}` (ValorSaldoTotal4) | EQUIVALENTE | — |
| T4 | subtotal: rótulo com a data | `Subtotal [11/12/2026]:` | não há rótulo no relatório atual nesta seção. Campo existente para a data: `{extrato_caixa.data_movimentacao}` | EQUIVALENTE | É um texto novo com o campo de data já existente. Nenhum campo novo de banco. |

## 6. Saldo final da conta

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| F1 | rodapé de conta: total de entradas, total de saídas e saldo final | `SALDO FINAL: 6.130,65 / 1.289,65 / 5.976,80` | `Sum({@ValorCredito}, {extrato_caixa.conta_contabil_id})`, `Sum({@ValorDebito}, {extrato_caixa.conta_contabil_id})` e `{@ValorSaldoTotal}` (GroupFooterSection1) | EQUIVALENTE | Rótulo atual: "Totais :". O PDF usa "SALDO FINAL:". Ver observação O1. |

## 7. Rodapé (página)

| # | Elemento do PDF | Exemplo no PDF | Equivalente no relatório atual | Status | Observação |
|---|---|---|---|---|---|
| R1 | rodapé: data e hora de impressão | `18/12/2026 - 07:58:57` | Text11 com campos especiais PrintDate e PrintTime (TSection3) | EQUIVALENTE | — |
| R2 | rodapé: nome da aplicação | `TopCar` | `{@NomeAplicativo}` (texto padrão "M8 Sistemas") | EQUIVALENTE (CONFIRMAR) | A fórmula existe, mas NÃO está colocada no layout atual. O valor "TopCar" depende de a aplicação preencher a fórmula. Ver pergunta Q3. |

## Contagem

- Elementos do PDF avaliados: 23 (H1–H6, C1–C7, G1–G2, S1, T1–T4, F1, R1–R2).
- EQUIVALENTE: 20. EQUIVALENTE (CONFIRMAR): 3 (H2, C3, R2). PENDENTE: 0.

## Elementos do relatório atual que NÃO existem no PDF

O PDF não mostra estes itens, que existem hoje. Como o objetivo é o layout do PDF, a decisão é do usuário (pergunta Q4).

| Item no relatório atual | Onde |
|---|---|
| Bloco "Filtros Utilizados" com `{@Filtro}` | seção TSection1 |
| Coluna "Histórico" (`{extrato_caixa.historico}`) | PageHeaderSection1 e Detail |
| Texto `[Classificação: ...]` ao lado da conta | GroupHeaderSection1 |
| "Total Geral :" no fim do relatório (soma de todas as contas) | TSection7 (ReportFooter) |
| Modo "Relatório Simplificado/Resumido" (`{@Simplificado}`) | PageHeaderSection3 e GroupFooterSection3 |

## Observações e riscos

- **O1. Colunas dos totais invertidas no relatório atual (a verificar com dados).** No detalhe, "Valor Entrada" está à esquerda (esq. 7239) e "Valor Saída" à direita (esq. ~8700).
  Nas linhas de subtotal e de totais do relatório atual, o objeto `Sum({@ValorDebito}...)` está na posição esquerda (7239) e o `Sum({@ValorCredito}...)` na direita (8607).
  Ou seja, a soma de débito fica sob "Valor Entrada". No PDF, a ordem é Entrada à esquerda e Saída à direita, e a conta bate (soma do 1º valor = entradas). O levantamento só vê a geometria;
  a confirmação exige executar o relatório com dados de teste. Nenhuma fórmula foi alterada nem será alterada para corrigir isso sem pedido (Princípio I).
- **O2. Fonte de dados é ADO.NET (XML), não um banco.** As duas tabelas (`extrato_caixa`, 46 campos, e `Imagens`) são entregues pela aplicação na execução (DLL `crdb_adoplus.dll`).
  O relatório não guarda servidor, banco, usuário nem senha. "Campo do banco" significa coluna do conjunto de dados que a aplicação fornece.
  Qualquer campo novo precisaria ser fornecido pela aplicação, e não pelo relatório.
- **O3. Validação com dados de teste.** Como não há banco, executar o relatório (T027 em diante) exige montar um conjunto de dados com as tabelas `extrato_caixa` e `Imagens`.
  O PDF fornece lançamentos reais da conta 2 - CAIXA (43 linhas, saldo inicial 1.135,80) que podem servir de dados de teste, se o usuário aprovar.
- **O4. Contas sem movimento.** O PDF lista também contas sem lançamentos (por exemplo, `3 - COFRE`, com saldo inicial 971,86 e saldo final 971,86). Isso depende de a aplicação enviar uma linha para a conta; não é decisão do layout.
- **O5. Logo só na página 1 no PDF.** O relatório atual coloca `Logotipo1` no cabeçalho de página (todas as páginas). Se o novo relatório deve repetir só na primeira página, é ajuste de supressão da seção, sem campo novo.
- **O6. Modificação do arquivo base hoje.** `ExtratoCaixaBanco.rpt` tem data de modificação 2026-12-18 09:03:15, anterior a esta execução. O levantamento descreve essa versão.

## Perguntas para o usuário (necessárias antes da Fase 4)

- **Q1.** O nome da empresa no cabeçalho deve vir de qual origem? (a) `{@Empresa}`, que a aplicação já preenche; (b) o campo `{extrato_caixa.razao_social}`; (c) outro campo. O FR-007 pede "campo do banco", mas o relatório atual usa `{@Empresa}`.
- **Q2.** Na coluna "Pessoa", o nome é `pessoa_razao_social` ou `pessoa_fantasia`? E o código vem de `pessoa_id`?
- **Q3.** O rodapé deve mostrar `{@NomeAplicativo}` (hoje não está colocado no layout)?
- **Q4.** Os itens do relatório atual que não existem no PDF (Filtros Utilizados, Histórico, Classificação, Total Geral, modo Simplificado) devem ser removidos, suprimidos ou mantidos no novo relatório?
