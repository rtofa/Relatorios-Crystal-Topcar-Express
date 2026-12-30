# Research: PedidoCliente_NOVO no padrão do OrdemServicoCliente

Fase 0. Todas as decisões abaixo vêm de leitura de documentos, do PDF de exemplo (somente estrutura) e das features 001 a 003. Nenhum `.rpt` foi aberto nesta fase. Nenhum item ficou como NEEDS CLARIFICATION.

## R1. Leitura do modelo e da base

- **Decisão**: ler os dois `.rpt` pelo SDK (motor 13.0.33.4485, x86) por cópia temporária, sem salvar e sem abrir o designer, com `inspect-rpt.ps1` (tabelas e campos, fórmulas, parâmetros, seleção de registros, grupos, totais, seções e objetos, subrelatórios). Complementar com um probe novo (`probe-modelo-pedido.ps1`) para o que o `inspect-rpt` não lista: ordenação de registros e de grupos, formato numérico por campo, gráficos, condições de supressão e o campo estranho "Verdadeiro".
- **Racional**: é o método das features 001 a 003; comprova o que o relatório faz, sem depender do PDF.
- **Alternativas**: ler só o PDF (rejeitada: PDF não mostra fórmulas, parâmetros nem filtros e pode esconder seções suprimidas); abrir no designer (rejeitada: o usuário pediu SDK).

## R2. Uso do PDF de exemplo

- **Decisão**: usar `pypdf` (`pdf_layout.py`, `compare-pdf-structure.py`) só para confirmar estrutura e formato: páginas, ordem das seções, rótulos, colunas e posições. Nunca como valor esperado.
- **Racional**: pedido do usuário (FR-018). O PDF tem dados que parecem reais, então fica fora do commit e nenhum valor dele entra nos documentos.
- **Alternativas**: renderizar páginas como imagem (rejeitada: `pdftoppm` não está instalado; a extração de texto e coordenadas basta para estrutura).

## R3. Estrutura observada no exemplo (somente forma, sem números)

Lido em 2026-12-28 do PDF informado: 5 páginas, A4 paisagem (841 x 595 pt), um cliente no grupo.

| Página | Elementos estruturais |
|---|---|
| Todas | Cabeçalho de página: nome da empresa; rótulos "Data Inicial:" e "Data Final:" com duas datas; "Página: N de M"; título fixo "Relatório de Ordem de Serviço Agrupado por Cliente"; legenda de siglas (Q.V.A., V.P.V., V.P.A., M.P.V., V.V.T., L.B.%, Q.D.S., L.B.$, DESC., V.V.U., DOC., V.C.U., V.C.T.); rodapé com data e hora de emissão |
| 1 | Marca "Relatório Completo/Detalhado"; cabeçalho de colunas (L.B.%, L.B.$, V.V.T., V.V.U., DESC., V.C.T., V.C.U., QTD., DOC., Cod. - Produto); cabeçalho do grupo "Cliente : <id> - <nome>"; linhas de detalhe; linha "Subtotal <cliente>"; linha "Totalizadores"; texto solto "Verdadeiro" |
| 2 | "RESUMO CONDIÇÃO DE PAGAMENTO" (colunas COND. DE PAGAMENTO, ID, V.V.T., DESC., V.C.T., L.B.$, L.B.%), linha Totalizadores, bloco de percentual por condição, gráfico "Ranking por Condição de Pagamento" |
| 3 | "RESUMO POR ATENDENTES" (colunas ATENDENTE, ID, Q.V.A, V.P.A, V.P.V, M.P.V, V.V.T., DESC., V.C.T., L.B.$, L.B.%) e Totalizadores |
| 4 | "RESUMO POR SITUAÇÃO" (colunas SITUAÇÃO-ID, Q.D.S, V.V.T., DESC., V.C.T., L.B.$, L.B.%), Totalizadores, gráfico "Ranking Por Situação" (eixo "Total de Venda Orçada %") |
| 5 | "RESUMO GERAL": Ticket Médio P/Lucro, Ticket Médio S/Venda, Ticket Médio S/Lucro, Lucratividade, Total Vendas, Total Veículos, Total Geral Líquido, Total Descontos, Total Geral Bruto, Total Serviços, Total Produtos, "Total Vendas Orçadas", rótulos "VALOR GERAL" e "TOTAL ORÇADO / TOTAL DE VEÍCULOS" |

Achados para o levantamento e o `duvidas.md` (não corrigidos nem decididos):

1. A legenda traz siglas além da lista do pedido: V.V.U., V.C.U. e DOC. Entram no levantamento como parte do modelo.
2. O Resumo Geral traz Ticket Médio P/Lucro, S/Venda e S/Lucro, além do que o pedido cita como "Ticket Médio" (uma só linha). O levantamento lê o `.rpt` para saber quais fórmulas existem de fato.
3. Texto "Verdadeiro" solto no fim da página 1 (campo estranho; já citado pelo usuário).
4. Separador decimal inconsistente entre campos da mesma linha (alguns valores com vírgula decimal e ponto de milhar, outros com ponto decimal e vírgula de milhar). Citado pelo usuário como exemplo; registrar quais campos e fórmulas.
5. Vocabulário de ordem de serviço e de orçamento nos textos fixos: "Ordem de Serviço" (título), "Veículo/Veiculo" (V.P.V., V.P.A., M.P.V., "Total Veículos"), "Atendente", "Venda Orçada", "Total Orçado", "Total Vendas Orçadas". Todos vão para a lista de textos fixos com proposta (FR-004); o pedido citava só quatro termos, "Orçado/Orçada" é um quinto a decidir.
6. O exemplo mostra só o formato "Relatório Completo/Detalhado". Se existir formato simplificado no `.rpt`, ele só aparece no levantamento (como em 001/003).

## R4. Mapeamento modelo → PedidoCliente

- **Decisão**: o mapeamento é feito por nome de campo e por significado, na ordem: (1) mesmo campo de banco; (2) campo com o mesmo significado documentado no próprio `.rpt` (nome, fórmula ou rótulo); (3) sem equivalente ⇒ **PENDENTE**. Fórmula do modelo só é reproduzida se TODOS os seus campos de entrada têm equivalente; caso contrário PENDENTE, com a lista de campos que faltam. Nunca derivar um dado de outro campo.
- **Racional**: regra do usuário (FR-003) e Princípio I. Quem decide equivalência duvidosa é o usuário (vai para o `duvidas.md`).
- **Alternativas**: aproximar campos parecidos (rejeitada: inventa dado).

## R5. Subrelatórios, resumos e gráficos

- **Decisão**: cada resumo do exemplo (condição de pagamento, atendente, situação) e cada gráfico de ranking é tratado como item do levantamento, com a origem de dados (subrelatório com tabela própria, como em 002, ou grupo do relatório principal). Se a base não tem a fonte de dados do resumo, PENDENTE. Não se cria fonte de dados nem conexão.
- **Racional**: o modelo (168 KB) é muito maior que a base (54 KB); na feature 002 os resumos eram subrelatórios com tabela própria. Criar subrelatório com conexão nova violaria o Princípio V.
- **Alternativas**: recriar os resumos com fórmulas sobre a tabela principal (rejeitada sem decisão do usuário: muda a lógica do modelo).

## R6. Nome da empresa e logo

- **Decisão**: verificar no modelo como são parametrizados (parâmetro, campo ou fórmula) com `audit-identidade.ps1`; reproduzir o mesmo mecanismo no novo. Se a base não tiver a fonte do nome ou do logo, PENDENTE. Nunca fixar texto nem imagem.
- **Racional**: FR-009. O exemplo mostra o nome da empresa no cabeçalho, o que prova que o modelo imprime um dado e não um texto fixo, mas a origem só o `.rpt` diz.

## R7. Dados fictícios e validação de totais

- **Decisão**: gerar dados fictícios com a estrutura da tabela do PedidoCliente (`build-pedido-testdata.py`), com 3 a 4 clientes, vários pedidos, descontos, itens de produto e serviço e situações distintas, mais casos de borda (cliente sem desconto, pedido de valor zero). Rodar com o executor `run-pedido-testdata.ps1`, que liga os dados também às tabelas dos subrelatórios (causa descoberta na feature 002). O cálculo manual dos totais vai em `evidence\calculo-manual.md`, feito a partir dos dados fictícios, não do PDF.
- **Racional**: SC-003; sem acesso a banco.
- **Alternativas**: usar o PDF como esperado (rejeitada: proibido por FR-018).

## R8. Aplicação do padrão no destino

- **Decisão**: criar o `PedidoCliente_NOVO.rpt` copiando a BASE e aplicando somente os itens com equivalente, via RAS, como em 003 (`implement-pagamentos-layout.ps1`). Não copiar objetos do modelo para a base se isso trouxer conexão, tabela ou fonte de dados do modelo (Princípio V); itens que só existem com a fonte do modelo ficam PENDENTES.
- **Racional**: manter a conexão e os campos da base intocados.
- **Alternativas**: partir do modelo e trocar a fonte de dados (rejeitada: altera conexão e muda campos de banco, proibido).

## R9. Runtime dos clientes

- **Decisão**: risco ACEITO pelo usuário (pedido de 2026-12-28), registrado na spec e em `evidence\runtime-clientes.md` na execução. Verificação só com o motor local.
- **Racional**: igual às features 001 a 003; `TODO(RUNTIME_VERSION)` da constituição não foi emendado.

## R10. Controle de versão (Princípio XIII)

- **Decisão**: `git pull --ff-only` já executado em 2026-12-28 ("Already up to date"). Na implementação: repetir o pull antes do backup; commit e push só no fim, por caminho, com o `.rpt` novo, a pasta de backup criada, o changelog e `specs\005-...\`. O PDF de `REFERENCIAS` fica de fora. Nenhum commit do levantamento é feito sem pedido, porque trabalho parcial não é commitado (regra c).
- **Pendência**: ver G4 no plano (PDF untracked).
