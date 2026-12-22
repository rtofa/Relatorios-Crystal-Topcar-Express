# Tabela de correspondência: elemento do PDF → relatório atual (T007)

Fontes: `inspect-PagamentosContaContabil.md`, `probe-secoes.txt`, `probe-condicoes-fontes.txt`, `probe-pagina-formato.txt`, `pdf-elementos.md`.

**Como o relatório atual alterna os formatos**: a fórmula `{@Simplificado}` (valor padrão 0) suprime seções. Com `@Simplificado = 0` (**detalhado**) aparecem: cabeçalho de colunas `PageHeaderSection1`, `GroupHeaderSection1`, detalhe `TSection4`, `GroupFooterSection2`, Total Geral `TSection7`. Com `@Simplificado = 1` (**simplificado**, o do PDF) aparecem: faixa `PageHeaderSection3`, linha de grupo `GroupFooterSection1`, Total Geral `ReportFooterSection1`. Cabeçalho de página (`PageHeaderSection2`) e rodapé de página (`TSection3`) são **comuns aos dois**. Quem define o valor de `@Simplificado` em produção não consta no arquivo (provavelmente o aplicativo).

| # | Elemento do PDF | Equivalente no relatório atual | Situação |
|---|---|---|---|
| 1 | Nome da empresa (negrito; pág. 1 ao lado da logo, pág. 2 à esquerda) | `{@Empresa}` em `Empresa1` (L=2040, só pág. 1) e `Empresa2` (L=75, só pág. ≠ 1); Segoe UI 8 negrito. Valor padrão da fórmula é `""` (sem AgroAr fixo) | EQUIVALENTE, já igual ao PDF |
| 2 | Logo (só pág. 1) | `{Imagens.Logotipo}` em `Logotipo1`, suprimida quando `pagenumber <> 1` | EQUIVALENTE, já igual ao PDF. Não mexer |
| 3 | Título "Relatório de Pagamento Agrupado por Conta/Caixa" | `{@Titulo}` em `Titulo1` (pág. 1) e `Titulo2` (pág. ≠ 1). Valor padrão atual: "Relatório Demonstração" | CAMPO EXISTE; texto a decidir (D-5) |
| 4 | "Página: X de Y" | `Text5` "Página: " + `Text7` `PageNumber de TotalPageCount` | EQUIVALENTE |
| 5 | Data Inicial / Data Final | `Text3`+`Text8` `{@DataInicio}`, `Text4`+`Text9` `{@DataFim}` (valor padrão "01/01/2015", fornecido em execução) | EQUIVALENTE |
| 6 | Faixa "Relatório Simplificado/Resumido" | `Text15` em `PageHeaderSection3` (só no simplificado), com `Line3` e `Line4` | EQUIVALENTE (texto igual). Fundo cinza claro: não existe (ver P3) |
| 7 | Coluna "emp" (cabeçalho) | Não há rótulo "emp" no cabeçalho simplificado. Há "Emp." (`Text20`) só no cabeçalho do detalhado. Campo da empresa: `{lancamentos.empresa_id}` (`empresaid1`, só no detalhe); também `empresa_razao_social`, `empresa_fantasia` | PENDENTE (rótulo, P2) + decisão D-2 |
| 8 | Cabeçalho "Código - Grupo Conta Contabil" | `Text10` "Conta Contábil" em `PageHeaderSection3` | EQUIVALENTE com texto diferente (rótulo; D-7) |
| 9 | Cabeçalho "Valor Pago" | `Text2` "Valor Líquido" em `PageHeaderSection3` | EQUIVALENTE com texto diferente (rótulo; D-7) |
| 10 | "Plano de Contas: <código> - <nome>" | Nenhum objeto usa. Campos candidatos que existem: `{lancamentos.operacao_financeira_classificacao}` e `{lancamentos.operacao_financeira_nome}` (também `operacao_financeira_id`). Correspondência por nome, a confirmar | EQUIVALENTE A CONFIRMAR (D-1) |
| 11 | "Contas: <código> - <nome da conta>" | Candidatos: `{lancamentos.conta_contabil_classificacao}` e `{lancamentos.conta_contabil_nome}`. O objeto atual da linha simplificada (`Text30`) usa `conta_contabil_id` e nome, não a classificação | EQUIVALENTE A CONFIRMAR (D-1) |
| 12 | Valor pago (direita, milhar, 2 casas, negrito) | `SomadeVlLiquido2` = `Sum({@VlLiquido}, {lancamentos.conta_contabil_id})` em `GroupFooterSection1`; regular, alinhado à direita. `@VlLiquido` = `valor_liquido` (× −1 se `tipo_movimentacao = 5`). Soma por **conta**, não por Plano | EQUIVALENTE A CONFIRMAR (D-1, e se "Valor Pago" = `valor_liquido`) |
| 13 | Traço separador entre Plano e Conta | Sem equivalente (elemento gráfico/texto fixo) | PENDENTE (P3) |
| 14 | Texto em negrito itálico nas linhas | Existe a fonte (Segoe UI 8); hoje regular, sem itálico | EQUIVALENTE (propriedade de fonte) |
| 15 | Filete pontilhado sob cada linha | Sem equivalente | PENDENTE (P3) |
| 16 | Rodapé: data e hora | `Text11` `PrintDate - PrintTime` + `Line2`, em `TSection3` | EQUIVALENTE |
| 17 | Rodapé: texto central ("TopCar" → "Undercar Tecnologia", verde) | **Não existe objeto de texto central.** `@NomeAplicativo` existe ("M8 Sistemas") mas não está em nenhum objeto | PENDENTE (P1); decisão D-4 |
| 18 | Total Geral (rótulo "Total Geral -", valor, última página) | `ReportFooterSection1`: `Text18` "Total Geral :" + `Sum({@VlLiquido})` (simplificado). `TSection7` é o do detalhado | EQUIVALENTE (rótulo com ":" no lugar de "-") |
| 19 | Fundo cinza na faixa de cabeçalho | Sem equivalente | PENDENTE (P3) |
| 20 | Página A4 paisagem | O relatório está em **Retrato**, A4, margens 360 | DIFERENÇA (D-6) |
| 21 | Fonte | PDF e relatório usam Segoe UI; tamanho 8 em todos os objetos do relatório | ver nota |

Nota: o formato numérico (casas, milhar) dos totais não foi lido pela sonda (limitação do acesso); será conferido no PDF exportado. O motor de teste exporta fontes a 75% (limitação conhecida).
