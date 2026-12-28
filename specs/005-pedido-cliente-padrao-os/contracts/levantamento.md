# Contrato: formato da primeira entrega (levantamento e duvidas.md)

Interface da feature com o usuário. Fixa o que a primeira entrega contém, para que o usuário possa decidir e para que a implementação seja verificável.

## 1. Arquivos da primeira entrega (todos em `specs\005-pedido-cliente-padrao-os\evidence\`)

| Arquivo | Conteúdo |
|---|---|
| `baseline-rpt.json` | SHA-256 de todos os `.rpt` antes do trabalho |
| `first-test.md` | abertura somente leitura do modelo e da base (gate x86, versão do motor, hash antes e depois) |
| `inspect-modelo.md`, `inspect-base.md` | saída crua do `inspect-rpt.ps1` (sem usuário nem senha de conexão) |
| `probe-modelo.md` | ordenação, formato por campo, gráficos, supressões, campo "Verdadeiro" |
| `identidade.md` | como o modelo parametriza nome da empresa e logo, e o que a base tem |
| `pdf-exemplo-estrutura.md` | estrutura do PDF de exemplo (sem números, sem nomes) |
| `levantamento.md` | tabela modelo x PedidoCliente (seção 2) |
| `duvidas.md` | dúvidas para decisão (seção 3) |
| `pendencias.md` | itens PENDENTES para o usuário repassar ao pessoal responsável |

Nenhum `.rpt` é criado em RELATÓRIOS na primeira entrega.

## 2. `levantamento.md`: tabela modelo x PedidoCliente

Uma linha por ItemModelo. Colunas fixas:

| Coluna | Significado |
|---|---|
| ID | `S/C/F/P/G/O/R/B/H/T-nn` (ver data-model) |
| Tipo | seção, campo, fórmula, parâmetro, grupo, ordenação, filtro, subrelatório, gráfico, texto fixo |
| Item no modelo | nome e definição lidos do `.rpt` (fórmula na íntegra, sem credenciais) |
| Equivalente em PedidoCliente | campo, fórmula, parâmetro ou posição correspondente, ou **PENDENTE** |
| Critério | mesmo campo / mesmo significado / sem equivalente |
| Campos que faltam | só para PENDENTE em fórmula |
| Dúvida | `D-nn` quando depende de decisão |
| Observação | seção de origem, siglas da legenda |

Cobertura mínima de tipos: seções (cabeçalho de relatório e de página, cabeçalho e rodapé de grupo, detalhe, rodapé de página e de relatório, seções de subrelatório), campos usados, TODAS as fórmulas (incluindo V.C.T., V.V.T., DESC., L.B.$, L.B.%, Q.V.A., V.P.A., V.P.V., M.P.V., Q.D.S., Ticket Médio, Lucratividade, Total Produtos, Total Serviços, Total Geral Bruto, Total Geral Líquido, Total Descontos, Total de Veículos, Total Vendas, e as demais que o `.rpt` tiver), parâmetros (inclui Data Inicial e Data Final), grupos e ordenação, seleção de registros e de grupos, subrelatórios, gráficos, formatos detalhado e simplificado (se existirem).

Fecha com um quadro-resumo: itens do modelo, mapeados, PENDENTES, com dúvida (a soma confere com o total).

## 3. `duvidas.md`

Uma entrada por dúvida:

```text
### D-nn - <categoria>: <título curto>
Onde: <seção/objeto/fórmula do modelo>
Evidência: <o que o .rpt ou a estrutura do PDF mostra, sem números nem nomes reais>
Proposta: <o que o agente faria>
Decisão do usuário: <em branco>
```

Categorias obrigatórias a conferir: textos fixos com "Ordem de Serviço", "O.S.", "Veículo", "Atendente" e também "Orçado/Orçada" (propostas, sem troca); inconsistência de formatação (separador decimal entre campos, listando campo e formato); campo estranho "Verdadeiro"; formato simplificado existente ou não; fonte de dados ausente na base para algum resumo ou gráfico; conceito do modelo que não existe no pedido (veículo, atendente, situação).

## 4. Regras do contrato

- O levantamento lê o `.rpt`; o PDF só confirma estrutura e formato (FR-002, FR-018). Nenhum número ou nome do PDF aparece nos arquivos.
- Nada é corrigido, trocado nem replicado por conta própria (FR-004, FR-005).
- Ao final da primeira entrega o agente PARA e pergunta (Gate G1). Só após a confirmação escrita do usuário, registrada em `evidence\confirmacao.md`, começa a segunda entrega.

## 5. Segunda entrega (após a confirmação)

`PedidoCliente_NOVO.rpt` + backup + changelog + `validacao.md` (abertura x86, estrutura x modelo, estrutura x exemplo, totais x cálculo manual, hashes) + `pacote-entrega.md` com a tabela final item x situação (aplicado, PENDENTE, decisão). Entrega sem envio.
