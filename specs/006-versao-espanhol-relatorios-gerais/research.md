# Research: Versão em espanhol (_ES) dos relatórios GERAIS

Pesquisa somente leitura de 2026-12-28 (34 `.rpt` abertos em x86 por cópia temporária; hash idêntico antes e depois).

## R1. O que o motor consegue editar (RAS)

| Tipo de texto | Situação | Decisão |
|---|---|---|
| Texto fixo de TextObject (`ParagraphElements[i].Text`) | PROVADO (features 001–005, `Set-Elements`) | Usar. Mesma ordem; no máximo o mesmo nº de elementos; fonte por elemento preservada. |
| Literal de exibição em fórmula de campo | NÃO provado (`FormulaFieldController.Modify` só provado para troca de nome de campo) | Primeira prova do levantamento, em cópia fora de RELATÓRIOS. Sem prova: PENDENTE e pergunta ao usuário. |
| Fórmula de supressão/condicional | Provado (`ConditionFormulas[0].Text`) | Só mexer se houver literal de exibição; literal de lógica não se traduz. |
| Prompt de parâmetro | Só leitura provada | Provar `ParameterFieldController` em cópia; senão PENDENTE. |
| Títulos/eixos de gráfico | API expõe só posição/tamanho | Sem caminho provado. Gráficos vivem em subrelatórios. PENDENTE; opções: designer manual ou ficar em português (decisão do usuário). |
| Texto em subrelatório | `SubreportController` sem `GetSubreportDocument`; `GetSubreport(nome)` não explorado; `ImportSubreport` traria conexão (PROIBIDO, Princípio V) | Sondar `GetSubreport` em cópia. Sem prova: PENDENTE por relatório. |
| Campos especiais / formato numérico | Só leitura | Fora do escopo (não são texto fixo); registrar quando exibirem texto (ex.: "Página N de M" é objeto especial com texto fixo; verificar). |
| Caracteres `ñ ¿ ¡` | NÃO testados (acentos e ç provados) | Provar em cópia de rascunho antes do lote. |

## R2. Resultado do levantamento rápido

- 34 arquivos GERAIS: VENDAS 25, FINANCEIRO 4, Relatórios Padrões 5.
- TextObject do principal: 19 a 66 por arquivo, total cerca de 1.600; cerca de 650 distintos considerando as 18 `OrdemServicoDocumento*` como um só modelo (66 TextObject, 54 fórmulas, 5 subrelatórios cada).
- Parâmetros: Orcamento 4, EstoqueSaldoFamilia 1, OrdemServico 5, OrdemServicoModelo2 8, OrdemServicoOficina 5, OrdemServico_Ocean 5; os demais 0.
- Fórmulas com literal de texto: poucas (4 por arquivo nas OrdemServicoDocumento*; 6 em `_DataEmissao` e `_EmissaoCliente`).
- Subrelatórios: aproximadamente 27 arquivos têm; a contagem do agente era inconsistente, **recontar**. Textos dentro deles NÃO contados (total subestimado). Exemplos: Resumo Atendente, Resumo Condição de Pagamento, Resumo Ticket Médio Veículo, Resumo por Situação.
- Pares original/`_NOVO`: Pedido (vigente = `_NOVO`, decidido), Extrato e Pagamentos (A PERGUNTAR).

## R3. Glossário: variante e processo

- Decisão: espanhol rioplatense/Uruguai, forma neutra de negócio (`Presupuesto`, `Orden de Servicio`, `Pedido`, `Cliente`, `Proveedor`, etc.). Termos fiscais do Uruguai (ex.: equivalentes de NF, ICMS, PIS/COFINS, CFOP) NÃO têm correspondência direta: propor e deixar o usuário decidir (manter sigla brasileira, traduzir descritivamente ou omitir).
- Arquivo único `.specify/memory/glossario-es.md`, entrada = `termo PT | termo ES | tipo (rótulo, título, sigla…) | legenda | arquivos | estado (proposto/aprovado)`. Nada com estado ≠ aprovado é usado na geração.
- Siglas (V.V.T., L.B.$ etc.): sigla em espanhol com legenda na própria legenda do relatório, como no Princípio XIV(b).
- Normalização para unicidade: ignorar caixa, espaços extras, dois-pontos finais e pontuação; manter variantes de uso (maiúsculas/minúsculas) como atributos da entrada.

## R4. Estratégia de geração por lote

- Ordem proposta (a aprovar): 1º Financeiro (4 arquivos, poucos subrelatórios, baixo risco; valida o método), 2º Relatórios Padrões (5; parâmetros e subrelatórios), 3º Vendas: Pedidos, Comissão, Orçamentos e por último as 19 de Ordens de Serviço (traduzir uma vez, reaplicar, validar cada arquivo).
- Uma tabela de substituição por modelo; as 18 `OrdemServicoDocumento*` compartilham a tabela. A aplicação confere por nome de objeto e texto original esperado (se o texto original não bate, PARA).
- Segurança: o script recusa destino existente, exige hash do backup idêntico, e compara conexão (assinatura), campos de dados, grupos, seções, nomes de fórmulas e parâmetros entre PT e ES (só podem diferir textos aprovados).

## R5. Validação PT x ES

- Mesmo DataSet fictício (reuso de `build-os-testdata.py`, `build-pedido-testdata.py`; novos para Orçamento, Comissão, Extrato, Pagamentos, Estoque, quando necessário). Sem banco.
- Critérios: números idênticos; mesma contagem de objetos/seções/grupos; só textos fixos diferem; largura estimada do texto traduzido (metragem em twips da fonte) ≤ largura do objeto; estouro vai para relatório e só é ajustado com aprovação (XIV f).
- Limite conhecido: PDF de teste usa fontes a 75% (posições e valores confiáveis; texto medido nos twips do `.rpt`).

## R6. Riscos

| Risco | Mitigação |
|---|---|
| Espanhol é mais longo que português (estouro) | Medir antes; reportar; ajuste só com aprovação |
| Texto de classe `manter` (ex.: CPF, CNPJ, ICMS, NFE, nome da empresa) traduzido por engano | Classe `manter` (8ª) com `traduzir = não`; estado `rejeitado/manter` no glossário; teste PT x ES detecta |
| Literal de lógica traduzido por engano | Classificar toda fórmula com literal; dúvida → PARAR e perguntar; teste PT x ES detecta mudança de números |
| Subrelatórios e gráficos sem caminho de edição | PENDENTE por arquivo; nunca importar subrelatório; decisão do usuário |
| Termos fiscais sem equivalente | Vão ao glossário como proposta e a `duvidas.md` |
| Regenerar `_ES` quando o PT mudar | Regra XIV(d): backup e hash da `_ES` anterior, changelog |
| Volume (34 arquivos) | Lotes por módulo, commit por lote validado |
