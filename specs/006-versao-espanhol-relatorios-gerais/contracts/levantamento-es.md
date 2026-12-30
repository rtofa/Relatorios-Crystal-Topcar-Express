# Contrato: documentos do levantamento (primeira entrega, somente leitura)

Pasta: `specs/006-versao-espanhol-relatorios-gerais/evidence/` (exceto glossário, em `.specify/memory/`).

## inventario.md
Tabela: `Módulo | Pasta | Arquivo | Vigente | TextObject | Fórmulas com literal | Parâmetros | Subrelatórios | Gráficos | Textos em subrelatórios | Hash`. Linha de total por módulo e geral. Grupo `OrdemServicoDocumento*` com nota de modelo único.

## classificacao.md
Por arquivo (ou por modelo): linhas `Local | Objeto | Texto PT | Classe | Traduzir? | Editável? | Observação`. Classes: rótulo, título, legenda, parâmetro, literal de exibição, literal de lógica, gráfico, **manter** (oitava classe: nome da empresa, valores do banco, moeda/formatos e termos mantidos por decisão do usuário; nunca traduzida, listada para conferência). Seção final "Em dúvida".

## glossario-es.md (em `.specify/memory/`, estado PROPOSTO)
Cabeçalho: país (Uruguai), estado geral (proposto / aprovado em AAAA-MM-DD). Tabela `PT | ES | Tipo | Legenda (siglas) | Ocorrências | Arquivos | Estado`. Nada é usado antes de "aprovado".

## viabilidade.md
Tabela por tipo de texto: provado / não provado / impossível, com a evidência da prova (arquivo de rascunho fora de RELATÓRIOS e hash). Riscos: estouro (lista de textos cujo comprimento ES estimado > largura), texto fixo em fórmula, subrelatórios, gráficos, `ñ ¿ ¡`.

## duvidas.md
`D-nn | Assunto | Contexto | Opções | Recomendação | Impacto`. Mínimo: vigente em Extrato e Pagamentos; subrelatórios e gráficos; termos fiscais do Uruguai; ordem dos lotes; textos de subrelatórios; largura (estouro).

## Regras do contrato
- Nenhum `.rpt` é alterado; hashes dos 34 conferidos antes e depois.
- Sem dados de cliente em evidências: só textos fixos dos modelos.
- Gate G1: a entrega termina com o pedido de aprovação do glossário e dos lotes.
