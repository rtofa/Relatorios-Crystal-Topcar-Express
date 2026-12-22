# C - Convencoes dos outros relatorios (pesquisa para Q1 e Q3)

Data: 2026-12-18. Metodo: `tools/inspect-rpt.ps1` (x86, somente leitura, copia temporaria) em 11 relatorios.
Saidas brutas (fora de RELATORIOS): `C:/Users/conta/AppData/Local/Temp/claude/s/024485367127/scratchpad/C-inspect/<nome>.md`.
Os 11 relatorios abriram sem falha; o hash SHA-256 de cada .rpt ficou inalterado (campo "Inalterado: True" em todas as execucoes).
Excluidos conforme regra: OrdemServico.rpt (travado), NAO USADO, BACKUPS, BRAKE SISTEMA ANTIGO (fora do escopo pedido), specs, REFERENCIAS.

## 1. Tabela por relatorio

Legenda: "Fonte" = tabela principal + tabela Imagens (todas sem servidor/banco/credenciais, 2 tabelas: dados + `Imagens` com Logotipo/Barras, ou seja, fonte ADO.NET/XML preenchida pela aplicacao).

| Relatorio | Pasta | Fonte de dados | Nome da empresa no cabecalho | Logo (`Imagens.Logotipo`) | `{@NomeAplicativo}` (valor padrao) | Rodape de pagina (texto no layout) | Parametros | Texto fixo de empresa/cliente |
|---|---|---|---|---|---|---|---|---|
| ExtratoCaixaBanco (referencia) | raiz | ADO.NET: extrato_caixa (46) + Imagens | formula `{@Empresa}` (padrao `""`), objetos Empresa1/Empresa2 | objeto Logotipo1 no cabecalho | definida, "M8 Sistemas"; NAO usada em nenhum objeto | `PrintDate - PrintTime` | 0 | nenhum |
| PedidoCliente (referencia) | raiz | ADO.NET: documento (79) + Imagens | `{@Empresa}` (Empresa1/Empresa2), embora a tabela tenha empresa_razao_social/empresa_fantasia | Logotipo1 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime` | 0 | nenhum |
| ComissoesLiquido | raiz | ADO.NET: comissoes (51) + Imagens | `{@Empresa}` (Empresa2), embora a tabela tenha empresa_razao_social/fantasia | NAO ha objeto de logo no layout (so o campo na tabela) | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime` | 0 | nenhum |
| EstoqueSaldoFamilia | raiz | ADO.NET: estoque (40) + Imagens | `{@Empresa}` (Empresa1/Empresa2) | Logotipo1 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime` | 1 (Pm-estoque.produto_id) | nenhum |
| OrcamentoCliente | raiz | ADO.NET: documento (206) + Imagens | `{@Empresa}` (Empresa1/Empresa2) | Logotipo1 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime` | 0 | nenhum |
| OrdemServicoDocumento | raiz | ADO.NET (CrystalReports.DataSet): documento (517) + Imagens | `{@Empresa}` (Empresa1) | Logotipo1 | definida, "TopCar"; nao usada | `Data e hora da impressão: PrintDate - PrintTime - Undercar Tecnologia` (texto fixo) | 0 | "Undercar Tecnologia" fixo no rodape |
| Orcamento | raiz | ADO.NET (CrystalReports.DataSet): documento (230) + Imagens | NAO usa `{@Empresa}`: papel timbrado com campos da tabela (`documento.empresa_fantasia`, CNPJ, endereco, etc.) | Logotipo3 | definida, "Topcar"; nao usada | `PrintDate - PrintTime - Undercar Tecnologia` (texto fixo) | 4 (Pm-documento.id) | "Undercar Tecnologia" fixo no rodape |
| OrdemServicoModelo2 | raiz | ADO.NET: documento (94) + Imagens | campos da tabela (`documento.empresa_razao_social`, CNPJ, endereco, site) | Logotipo3 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime` | 8 (Pm-documento.id) | nenhum |
| OrdemServicoOficina | raiz | ADO.NET: documento (94) + Imagens | campos da tabela (papel timbrado) | Logotipo3 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime - Undercar Tecnologia` (texto fixo) | 5 | "Undercar Tecnologia" fixo no rodape |
| OrdemServicoOficinaAliberti | ALIBERTI (especifico de cliente) | ADO.NET: documento (94) + Imagens | campos da tabela (papel timbrado) | Logotipo3 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime - Undercar Tecnologia` (texto fixo) | 2 | nome "Aliberti" so no nome do arquivo; nao ha texto fixo no layout |
| OrdemServicoOficinaRenovacar | RENOVACAR (especifico de cliente) | ADO.NET: documento (94) + Imagens | campos da tabela (papel timbrado) | Logotipo3 | definida, "M8 Sistemas"; nao usada | `PrintDate - PrintTime - Undercar Tecnologia` (texto fixo) | 5 | nome "Renovacar" so no nome do arquivo; nao ha texto fixo no layout |

Formulas padrao identicas em TODOS os 11 relatorios (mesmo nome e mesmo valor padrao): `{@Titulo}` = "Relatório Demonstração"; `{@Empresa}` = `""`; `{@DataInicio}` = "01/01/2015"; `{@DataFim}` = "01/01/2015"; `{@Filtro}` = `""` (ou "Código Empresa: 1" em Orcamento, OrdemServicoModelo2, OrdemServicoOficina e as duas variantes de cliente); `{@Simplificado}` = 0; `{@NomeAplicativo}` = texto.
Isso mostra que a aplicacao injeta esse conjunto de formulas em qualquer relatorio, e os valores padrao do arquivo sao apenas "demonstracao" substituidos em tempo de execucao.

### Titulo / periodo / filtro (relatorios de listagem)
Padrao de cabecalho repetido em Extrato, PedidoCliente, EstoqueSaldoFamilia, OrcamentoCliente (e parcialmente ComissoesLiquido): `{@Titulo}` e `{@Empresa}` em dois objetos cada (Titulo1/Titulo2, Empresa1/Empresa2, aparentemente um com logo e outro sem, para alternar a posicao conforme houver logo), rotulos "Data Inicial:" / "Data Final:" com `{@DataInicio}` / `{@DataFim}`, e secao "Filtros Utilizados" com `{@Filtro}`. Relatorios de documento (Orcamento, OS Modelo2/Oficina/variantes) usam so `{@Filtro}` e dados do documento.

### Uso de `{@Simplificado}`
Definida em todos (padrao 0). Nesta inspecao nao aparece em nenhum objeto visivel; so o ExtratoCaixaBanco tem texto fixo "Relatório Simplificado/Resumido" (Text15). A inspecao NAO lista condicoes de supressao de secao/objeto, portanto NAO foi possivel verificar se `{@Simplificado}` controla a supressao de secoes (o uso e provavel, mas nao confirmado aqui).

## 2. Achados-chave

1. `{@Empresa}` e a convencao dominante para relatorios de listagem/gerenciais: 6 de 11 (Extrato, Pedido, Comissoes, Estoque, OrcamentoCliente, OrdemServicoDocumento). Mesmo quando a tabela traz empresa_razao_social/empresa_fantasia (PedidoCliente, ComissoesLiquido), o cabecalho usa `{@Empresa}` e nao o campo. Valor padrao `""` em todos => preenchida pela aplicacao.
2. Os outros 5 (Orcamento, OS Modelo2, OS Oficina e as duas variantes de cliente) sao documentos de papel timbrado e usam campos `documento.empresa_*` da tabela (nome, CNPJ, endereco, telefone). Isso e outra convencao, ligada a tipo "documento" com dados cadastrais completos; nao se aplica ao Extrato (a tabela `extrato_caixa` so tem `empresa_id` e `razao_social`; nao ha campos cadastrais da empresa).
3. Logo: sempre `{Imagens.Logotipo}` (tabela Imagens preenchida pela aplicacao), objeto no cabecalho em 10 de 11 (ComissoesLiquido nao tem objeto de logo). Nenhum relatorio usa logo embutida como figura fixa.
4. `{@NomeAplicativo}`: existe em 11 de 11, mas NAO e referenciada por nenhum objeto do layout em nenhum relatorio (so aparece a propria definicao). O rodape de pagina e sempre um objeto Text11 com `PrintDate - PrintTime`; em 5 relatorios de documento (Orcamento, OS Documento, OS Oficina e as duas variantes de cliente) ha o texto FIXO "- Undercar Tecnologia" anexado; nos demais nao ha nome de aplicativo/fabricante.
5. Valor padrao de `{@NomeAplicativo}` varia ("M8 Sistemas" em 8, "TopCar"/"Topcar" em 2): reforca que o valor e substituido pela aplicacao em tempo de execucao.
6. O PDF de referencia do Extrato mostra rodape `data - hora TopCar`, enquanto o layout atual do ExtratoCaixaBanco.rpt tem so `PrintDate - PrintTime` (sem `{@NomeAplicativo}` nem texto fixo). Portanto o "TopCar" do PDF NAO vem do layout atual por nenhum objeto detectavel: ou o PDF foi gerado por outra versao do .rpt, ou a aplicacao anexa/substitui o texto. NAO foi possivel verificar qual. Isto e uma inconsistencia a registrar nas pendencias (nao decidir por inferencia).
7. Texto fixo de cliente (AgroAr/Aliberti/Renovacar) nao existe em nenhum layout inspecionado. As variantes ALIBERTI/RENOVACAR diferem so em dimensoes/posicoes, parametros e rodape; o nome do cliente aparece apenas no nome do arquivo. Texto fixo de fabricante: apenas "Undercar Tecnologia" no rodape de 5 relatorios (Orcamento, OSDocumento, OSOficina, Aliberti, Renovacar).

## 3. Recomendacoes

### Q1 - De onde vem o nome da empresa no cabecalho?
Recomendacao: manter `{@Empresa}` (formula com padrao `""`), preenchida pela aplicacao em tempo de execucao, exatamente como no ExtratoCaixaBanco.rpt atual e na convencao dominante. Nao ler de campo da tabela e nao usar texto fixo.
Fundamentacao:
- 6 de 11 relatorios, incluindo todos os de listagem com o mesmo padrao de cabecalho (Titulo/Empresa/Datas/Filtro), usam `{@Empresa}`, inclusive onde a tabela ja teria empresa_razao_social/fantasia (PedidoCliente, ComissoesLiquido).
- A tabela `extrato_caixa` nao tem campo de nome fantasia/razao da empresa emitente (apenas `empresa_id` e `razao_social`, cuja semantica nao foi confirmada); usar campo exigiria alterar a consulta da aplicacao.
- Consistente com a decisao do usuario (G1: todos os clientes usam o mesmo arquivo ExtratoCaixaBanco): um unico layout sem texto fixo de cliente, nome vindo da aplicacao.
- Ressalva: o padrao dos relatorios de papel timbrado (campos `documento.empresa_*`) so serve se o dataset incluir esses campos; nao e o caso do Extrato.

### Q3 - O rodape deve mostrar `{@NomeAplicativo}`?
Recomendacao: nao e a convencao do projeto; nenhum dos 11 relatorios usa `{@NomeAplicativo}` no layout, embora todos a definam. A convencao dominante e rodape com `PrintDate - PrintTime` apenas (6 de 11), e 5 relatorios acrescentam texto fixo "Undercar Tecnologia".
Opcoes para o usuario decidir:
a) (mais conservadora, alinhada ao layout atual) nao mostrar nome do aplicativo no rodape; manter `PrintDate - PrintTime`.
b) (se quiser reproduzir o PDF de referencia, que mostra "TopCar" apos data/hora) incluir `{@NomeAplicativo}` apos `PrintTime`. Como a formula ja existe no arquivo e e preenchida pela aplicacao, nao exige nova formula nem texto fixo, e evita "Undercar Tecnologia" fixo (que nao se aplicaria a um unico arquivo usado por todos os clientes).
Evitar: texto fixo de fabricante/cliente no rodape, pois contraria G1 (arquivo unico para todos os clientes).
Observacao de honestidade: como o "TopCar" do PDF nao tem origem identificavel no layout atual (achado 6), a opcao (b) e uma escolha de conformidade com o PDF, nao uma convencao existente; so sera validada se a aplicacao realmente preencher `{@NomeAplicativo}` com "TopCar" na impressao.

## 4. Limites desta pesquisa
- Inspecao estatica: nao imprime com dados reais; valores "em tempo de execucao" sao inferidos pelos padroes de demonstracao.
- Condicoes de supressao e formatacao condicional nao sao listadas pelo inspect; uso de `{@Simplificado}` nao confirmado.
- Nenhuma credencial foi lida ou gravada; nenhum .rpt/PDF foi alterado.
