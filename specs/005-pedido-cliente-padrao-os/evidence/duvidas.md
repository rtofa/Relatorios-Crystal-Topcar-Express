# Dúvidas para decisão do usuário (feature 005, entrega 1: somente leitura)

Origem: leitura de `OrdemServicoCliente.rpt` (modelo) e `PedidoCliente.rpt` (base) pelo SDK, em x86, em 2026-12-28. Nada foi criado, trocado, corrigido nem replicado. A coluna "Decisão do usuário" está em branco até você responder. Os IDs de linha (S, C, F, B, H, T) apontam para `levantamento.md`.

Resumo: a base tem 79 campos de banco e o modelo usa 20; 8 desses 20 não existem na base. Sem esses 8, 97 fórmulas e todos os subrelatórios e gráficos ficam PENDENTES (ver `pendencias.md`).

---

### D-01 - Divergência de conceito: grupo por `pessoa_id` no modelo, por `cliente_id` na base
Onde: G-01, O-01, F-13 (`@TotalMargemPercentual`), objetos de rodapé de grupo (`Sum(..., {documento.pessoa_id})`), cabeçalho do grupo (`Text1`).
Evidência: o modelo agrupa por `{documento.pessoa_id}` e imprime `{documento.pessoa_id} - {documento.cliente_razao_social}`. A base NÃO tem `pessoa_id`; ela já agrupa por `{documento.cliente_id}`, em ordem crescente, e imprime `cliente_id - cliente_razao_social`.
Proposta: manter o grupo da base (`cliente_id`) e usar `cliente_id` onde o modelo usa `pessoa_id` nas somas por grupo. Só se você confirmar que `pessoa_id` do modelo é o mesmo cliente. Não derivei nada.
Decisão do usuário:

### D-02 - Divergência de conceito: indicador `servico` (0 = produto, 1 = serviço) no modelo; `tipo_item` na base
Onde: F-09 a F-12, F-14, F-17, F-18, F-21, F-28, F-29, F-31, F-35, F-36, F-38, F-39 e as fórmulas equivalentes dos subrelatórios (custo unitário, código produto/serviço, Total Produtos, Total Serviços, Total Geral Bruto).
Evidência: as regras de custo e os totais de produto e serviço usam `{documento.servico}` com valores 0 e 1. A base não tem `servico`; tem `{documento.tipo_item}` (inteiro), sem dicionário de valores no `.rpt`.
Proposta: perguntar ao pessoal responsável quais valores de `tipo_item` significam produto e serviço. Enquanto isso, as fórmulas ficam PENDENTES. Não assumi equivalência.
Decisão do usuário:

### D-03 - Subrelatórios e gráficos do modelo (5 subrelatórios, 3 gráficos) não existem na base
Onde: B-01 a B-05, H-01 a H-03; resumos por condição de pagamento (com ranking), por atendente, por situação (com ranking), ticket médio por veículo e `SubOcultar`.
Evidência: o modelo tem 5 subrelatórios, cada um com tabela `documento` própria (517 campos) e a conexão do modelo, e 3 gráficos de ranking dentro deles. A base não tem subrelatório nem gráfico. A API de edição (RAS) oferece `ImportSubreport`, que importaria o subrelatório com a fonte de dados do modelo. Isso traria tabelas e conexão novas, o que o Princípio V proíbe. Criar um subrelatório novo do zero pelo SDK não foi provado nesta máquina. A API de leitura também não expõe tipo nem dados dos gráficos.
Campos que faltam na base para cada resumo: ver coluna "Campos que faltam" de B-01 a B-04 em `levantamento.md`. O Resumo por Situação precisa só de `status` e `id` para contar documentos (Q.D.S.), mas as colunas de custo, desconto e lucro ficam sem dados.
Opções:
  A) (recomendada) Resumos e gráficos ficam PENDENTES; o novo relatório sai só com o corpo principal e o Resumo Geral possível. Você ou o responsável criam os resumos no designer depois, com a fonte de dados da base.
  B) Testar, na etapa de implementação, se o SDK cria um subrelatório simples sobre a própria tabela `documento` da base (só com os campos existentes, como Situação). Só com sua aprovação e sem conexão nova.
Decisão do usuário:

### D-04 - Textos fixos do modelo com "Ordem de Serviço", "O.S.", "Veículo", "Atendente" e "Orçado/Orçada"
Onde: T-01 a T-10 (principal e subrelatórios). Nenhum foi trocado; o novo mantém o texto do modelo até a sua decisão.

| ID | Texto no modelo | Onde | Proposta |
|---|---|---|---|
| T-01 | "Relatório de Ordem de Serviço Agrupado por Cliente" | cabeçalho de página, `Text14` | "Relatório de Pedido Agrupado por Cliente" |
| T-02 | "Q.V.A. = Qtde Venda Por Atendente" | legenda, `Text54` | manter "Atendente" ou trocar por "Vendedor" (a base tem `vendedor_*`) |
| T-03 | "V.P.V. = Venda Por Veiculo / V.P.A. = Veiculo por Atendente / M.P.V. = Media Por Veiculo" | legenda, `Text50` | retirar da legenda enquanto Veículo for PENDENTE (D-10), ou manter igual |
| T-04 | "Total Vendas Orçadas:" | Resumo Geral, `Text61` | "Total de Pedidos:" |
| T-05 | "TOTAL ORÇADO" | Resumo Geral, `Text62` | "TOTAL VENDIDO" ou "TOTAL DOS PEDIDOS" |
| T-06 | "TOTAL DE VEICULOS" | Resumo Geral, `Text63` | PENDENTE (D-10) |
| T-07 | "ATENDENTE" | Resumo Atendente, `Text2` | como T-02 |
| T-08 | "RESUMO POR ATENDENTES" | Resumo Atendente, `Text1` | como T-02 |
| T-09 | "VEÍCULO - PLACA" | Resumo Ticket Médio Veículo, `Text4` | PENDENTE (D-10) |
| T-10 | "Total Veículos:" | Resumo Ticket Médio Veículo, `Text8` | PENDENTE (D-10) |

(Textos que só contêm referência a campo ou fórmula, como `{@RT_VeiculoAtendente}`, não são texto fixo e foram descartados.)
Os textos dos subrelatórios só importam se D-03 optar por criar resumos.
Além disso, a legenda de siglas e os rótulos de coluna (V.C.T., V.C.U., L.B.$, etc.) não citam esses termos, mas também só fazem sentido se as colunas existirem (ver D-09).
Decisão do usuário:

### D-05 - Campo estranho: texto "Verdadeiro" no fim da página 1
Onde: F-22 `@cabpagamento` e os objetos `cabpagamento1` (cabeçalho do formato detalhado, esquerda 15557, topo 120), `cabpagamento3` (cabeçalho do formato simplificado) e `cabpagamento2` (Resumo Geral, esquerda 120, topo 360).
Evidência (lido do `.rpt`): `@cabpagamento` é `shared booleanvar cabpagamento;` e é IMPRESSA como campo nesses 3 pontos, o que mostra "Verdadeiro" ou "Falso". O subrelatório `SubOcultar` define `shared booleanvar cabpagamento := true;`. As seções `PageHeaderSection1` e `PageHeaderSection3` são suprimidas por `... or {@cabpagamento} = true`, ou seja, a variável serve para ocultar o cabeçalho de colunas nas páginas dos resumos, e imprimi-la parece resíduo. Não corrigi nem repliquei.
Proposta: NÃO replicar os 3 objetos impressos, e, como `SubOcultar` depende de D-03, não replicar a condição `or {@cabpagamento} = true`; usar só `{@Simplificado}` nas condições de seção. Alternativa: replicar tudo como no modelo, inclusive o texto "Verdadeiro".
Decisão do usuário:

### D-06 - Itens que existem só na base (o modelo não os tem)
Onde: lista "Itens que existem só na base" em `levantamento.md`.
Evidência: colunas ICMS, COFINS e PIS no detalhe e nos subtotais e totais (`valor_icms`, `valor_cofins`, `valor_pis`); título por fórmula `{@Titulo}` com troca na página 1; seção "Filtros Utilizados" (`{@Filtro}`); coluna de código do produto (`produto_id`); rodapé do grupo com `cliente_id`.
Proposta: o novo relatório segue o modelo. Manter ICMS, COFINS e PIS só faria sentido se você quiser que o pedido continue mostrando impostos. Opções: (a) remover as colunas de imposto para seguir o modelo, (b) manter e acrescentar as colunas do modelo ao lado. Sugestão: (a).
Decisão do usuário:

### D-07 - Inconsistência de formatação numérica no modelo (separadores)
Onde: lido da API RAS (`probe-modelo-formato-ras.txt`), objetos do relatório principal.
Evidência: 33 campos usam decimal "," e milhar "."; 5 usam decimal "." e milhar "," e símbolo de moeda "$"; 9 não definem símbolos (campos de texto). Os 5 com "." e ",": `SomadeCustoTotalUnitario1` e `Somadevalortotalcomrateio2` (subtotal do grupo), `MáxdeDescontoItem1` (Totalizadores, DESC.), `SomadeDescontoItem3` (Totalizadores do formato simplificado, DESC.) e `DistinctCountdenrdocumento2` (Total Vendas Orçadas). É a mesma diferença que o PDF de exemplo mostra (valores como "4,374.00" ao lado de "1.457,66"). Também há 5 campos de margem com "%" como símbolo e 13 campos com zero à esquerda desligado.
Não corrigi nem repliquei.
Proposta: padronizar tudo em decimal "," e milhar "." no novo relatório. Alternativa: replicar o formato exato do modelo, inclusive as 5 exceções.
Decisão do usuário:

### D-08 - Formatos detalhado e simplificado existem no modelo
Onde: F-06 `@Simplificado` (valor 0), seções `PageHeaderSection1/3`, `GroupHeaderSection1`, `TSection4`, `GroupFooterSection1/2`, `TSection7` e `ReportFooterSection6`, todas com supressão por `{@Simplificado}`.
Evidência: o modelo imprime "Relatório Completo/Detalhado" quando `@Simplificado = 0` e "Relatório Simplificado/Resumido" quando `= 1`, com rodapés e totalizadores próprios para cada formato. O PDF de exemplo mostra só o detalhado. A base também tem `@Simplificado` e as seções `PageHeaderSection1/3`, `GroupFooterSection1/2`, com condições parecidas.
Proposta: reproduzir os dois formatos, com `@Simplificado = 0` por padrão como no modelo. Confirmar.
Decisão do usuário:

### D-09 - V.V.T. e as colunas de custo e lucro dependem de campos que a base não tem
Onde: F-09 a F-16, F-25 (`@ValorTotalComRateio`, a coluna V.V.T. do modelo), colunas V.C.U., V.C.T., DESC., L.B.$ e L.B.% (ver "Siglas e totais" em `levantamento.md`).
Evidência: no modelo, V.V.T. = `valor_total` menos `valor_desconto_rateio`. A base não tem `valor_desconto_rateio`, `custo_item` nem `valor_custo_ultima_compra`.
Opções:
  A) (recomendada) V.V.T., DESC., V.C.U., V.C.T., L.B.$, L.B.%, Lucratividade e os totais derivados ficam PENDENTES até a base ter os campos.
  B) Mostrar V.V.T. como o `valor_total` puro da base. Isso muda o significado do V.V.T. do modelo e não deve ser feito sem decisão.
  Colunas que existem e dá para reproduzir: Produto, QTD., V.V.U. (`valor_unitario`), DOC. (`id`).
Decisão do usuário:

### D-10 - "Veículo" não existe no pedido
Onde: C-17, C-18, F-19, F-20, B-03, T-03, T-06, T-09, T-10, R-02.
Evidência: o modelo conta e agrupa por `veiculo_placa` (Ticket Médio por veículo, Total de Veículos, V.P.V., V.P.A., M.P.V., Q.V.A.). A base não tem `veiculo_placa` nem `veiculo_modelo`.
Proposta: PENDENTE; os textos com "Veículo" não são trocados nem removidos até você decidir (D-04).
Decisão do usuário:

### D-11 - Limites da leitura pelo SDK
Evidência: (a) as condições de supressão das seções e objetos dos 5 subrelatórios não puderam ser lidas (a API de subrelatório não expõe `GetSubreportDocument`); (b) a API não expõe o tipo nem os dados dos 3 gráficos, só posição e tamanho; (c) o formato numérico por campo só foi lido para o relatório principal.
Proposta: se quiser reproduzir os gráficos (D-03), abrir o modelo no designer só para ler o tipo e os campos dos 3 gráficos. Não é necessário se a opção A de D-03 for a escolhida.
Decisão do usuário:

### D-12 - Orientação e tamanho de página
Evidência (lido do `.rpt`): o modelo é A4 paisagem (largura útil 16384, altura 11452 twips); a base é retrato, tamanho de papel padrão (largura útil 11186, altura 16118). As colunas do padrão (11 colunas até a posição 16320) não cabem em retrato.
Proposta: o novo relatório adota a página do modelo (A4 paisagem). Isso muda a orientação em relação ao PedidoCliente original. Confirmar.
Decisão do usuário:

### D-13 - Nome do aplicativo no rodapé
Onde: F-08 `@NomeAplicativo`, objeto `NomeAplicativo1` no rodapé de página (`TSection3`).
Evidência: a fórmula existe nos dois relatórios com valores diferentes: "TopCar" no modelo e "M8 Sistemas" na base. O valor vem de fórmula (não é campo de banco).
Proposta: manter o valor da base ("M8 Sistemas"), porque é o nome que os clientes do pedido já veem e o novo parte da cópia da base. Só mudar para "TopCar" se você decidir.
Decisão do usuário:
