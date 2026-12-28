# Data Model: documentos da feature 006

Sem banco de dados; entidades são documentos e registros em Markdown.

## RelatorioGeral
`id`, `modulo` (VENDAS/FINANCEIRO/Relatórios Padrões), `pasta`, `nome`, `vigente` (sim/não/a perguntar), `tem_par_novo`, `qtd_textobject`, `qtd_formulas_com_literal`, `qtd_parametros`, `qtd_subrelatorios`, `qtd_graficos`, `grupo_modelo` (ex.: OrdemServicoDocumento*), `hash_pt`.
Regra: só pastas GERAIS; `_ES` já existente nunca entra como fonte.

## TextoFixo
`relatorio`, `local` (principal / subrelatório X), `objeto` (nome), `tipo_origem` (TextObject, fórmula, parâmetro, gráfico), `classe` (rótulo, título, legenda, parâmetro, literal de exibição, literal de lógica, gráfico), `texto_pt`, `largura_twips`, `fonte`, `editavel` (provado / não provado / impossível), `traduzir` (sim/não/dúvida).
Regra: `literal de lógica` ⇒ `traduzir = não`. `dúvida` ⇒ `duvidas.md`.

## TermoGlossario
`id`, `termo_pt`, `termo_es`, `tipo` (termo, sigla), `legenda_es` (para sigla), `observacao_uruguai`, `ocorrencias` (contagem e lista de relatórios), `estado` (proposto / aprovado / rejeitado).
Regra: único por termo normalizado; só `aprovado` é usado na geração.

## Duvida
`id`, `assunto`, `contexto`, `opcoes`, `recomendacao`, `estado` (aberta / respondida), `resposta`, `impacto` (relatórios afetados).

## LoteES
`id`, `modulo`, `arquivos`, `pre_requisitos` (glossário aprovado, duvidas resolvidas), `estado` (planejado / aprovado / gerado / validado / commitado).

## ResultadoValidacaoES
`relatorio`, `hash_pt_antes`, `hash_pt_depois` (iguais), `hash_es`, `backup`, `numeros_iguais` (s/n), `estrutura_igual` (s/n), `textos_diferentes_apenas_fixos` (s/n), `estouros` (lista), `pendencias`.

## Estados do relatório ES
`levantado` → `glossário aprovado` → `backup` → `_ES gerado` → `validado` → `changelog` → `commitado`. Falha em validação = não commitado.
