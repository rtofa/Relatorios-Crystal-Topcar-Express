# Glossário ES (Uruguai) - versão 5 (após as decisões do lote 2), atualizado em 2026-12-28

País: Uruguai. Moeda: real em todos os `_ES` (exceção `_ES_PESOS`, seção 10). Gerado a partir dos textos reais de 34 relatórios GERAIS.

**Regras** (Princípio XIV): traduzir só texto fixo; preservar caixa e pontuação final do original (": " e " :" ficam); marcadores `{...}` não mudam; só termos `aprovado` entram na geração; termo `proposto` espera sua aprovação; `manter` = rejeitado/manter por decisão sua; `igual` = idêntico em espanhol (conferido).

| Estado | Significado | Termos (fragmentos) | Textos de objeto |
|---|---|---|---|
| aprovado | Usado na geração | 146 | 225 |
| proposto | Volta para sua aprovação (terá nova versão do glossário) | 0 | 0 |
| manter (rejeitado) | D-03: sem tradução por enquanto | - | 32 |
| igual | Mesmo texto em espanhol | - | 73 |

**Critério de aprovação**: só termos `aprovado` entram na geração. Rodada 5: o usuário aprovou todos os que estavam propostos (termos, siglas, abreviaturas, literais de fórmula `{@Titulo}`, `{@Filtro}`, `{@GrupoLancamento}` e títulos de gráfico, com a caixa do PT preservada: "Ranking Por Asesor", "Ranking Por Situación") e rejeitou/mandou manter `{@TipoTitulo}` CX e CR e os prompts de parâmetro. **Condições**: (1) o texto de garantia está aprovado para gerar, mas a revisão do cliente é condição para ENTREGAR `OrdemServico_ES` a ele (registrar no changelog e na spec); (2) "Refer.fabricante Refer.fabricante Marca" muda de tamanho dentro de um único objeto: conferir o alinhamento das colunas na renderização do lote.

**Escopo**: 33 relatórios GERAIS (`OrdemServico_Ocean` é de cliente e saiu, D-04; ele ainda entra nas contagens de "arquivos" porque o levantamento leu 34).


## 1. Termos e frases

| # | PT | ES | Textos | Arquivos | Variantes (PT → ES) | Estado | Observação |
|---|---|---|---|---|---|---|---|
| 1 | % Comissão | % Comisión | 1 | 2 |  | aprovado |  |
| 2 | - Bairro: | - Barrio: | 3 | 4 |  | aprovado |  |
| 3 | - Cliente: | - Cliente: | 1 | 18 |  | aprovado |  |
| 4 | - Telefone Celular: | - Teléfono Celular: | 1 | 1 |  | aprovado |  |
| 5 | : : : : : : : : : : ITENS/SERVIÇOS NÃO APROVADOS : : : : : : : : : : | : : : : : : : : : : ÍTEMS/SERVICIOS NO APROBADOS : : : : : : : : : : | 1 | 3 |  | aprovado |  |
| 6 | [Classificação: | [Clasificación: | 2 | 2 |  | aprovado |  |
| 7 | ANO | AÑO | 2 | 22 | ANO → AÑO; Ano: → Año: | aprovado |  |
| 8 | Apontamentos | Registros de trabajo | 2 | 3 | Apontamentos → Registros de trabajo; APONTAMENTOS → REGISTROS DE TRABAJO | aprovado | "Apontamentos" (registros de trabalho da OS): "Anotaciones" proposto; confirmar o sentido. Idem (maiusculas). |
| 9 | Assinatura do cliente | Firma del cliente | 1 | 4 |  | aprovado |  |
| 10 | ATENDENTE | ASESOR | 3 | 5 | ATENDENTE → ASESOR; Atendente: → Asesor: | aprovado | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Aqui o campo ligado e vendedor_id. |
| 11 | AVARIAS: | DAÑOS: | 2 | 4 |  | aprovado |  |
| 12 | BAIRRO | BARRIO | 3 | 4 | BAIRRO → BARRIO; Bairro: → Barrio: | aprovado |  |
| 13 | CHASSIS | CHASIS | 1 | 4 |  | aprovado |  |
| 14 | Cod. - Cliente | Cód. - Cliente | 1 | 2 |  | aprovado |  |
| 15 | Cod. - Produto | Cód. - Producto | 1 | 2 |  | aprovado |  |
| 16 | CODIGO | CÓDIGO | 1 | 3 |  | aprovado |  |
| 17 | CONDIÇÃO PAGAMENTO | CONDICIÓN DE PAGO | 1 | 3 |  | aprovado |  |
| 18 | Condições de Pagamento: | Condiciones de Pago: | 1 | 3 |  | aprovado |  |
| 19 | Conta | Cuenta | 3 | 2 | Conta → Cuenta; Conta: → Cuenta: | aprovado |  |
| 20 | Conta Contábil | Cuenta Contable | 2 | 2 | Conta Contábil → Cuenta Contable; Conta Contábil : → Cuenta Contable : | aprovado |  |
| 21 | Contas: | Cuentas: | 1 | 1 |  | aprovado |  |
| 22 | COR | COLOR | 1 | 4 |  | aprovado |  |
| 23 | Custo | Costo | 1 | 2 |  | aprovado |  |
| 24 | Código - Grupo Conta Contabil | Código - Grupo de Cuenta Contable | 1 | 1 |  | aprovado |  |
| 25 | DADOS DO CLIENTE | DATOS DEL CLIENTE | 1 | 3 |  | aprovado |  |
| 26 | DADOS DO VEÍCULO | DATOS DEL VEHÍCULO | 1 | 4 |  | aprovado |  |
| 27 | Data | Fecha | 2 | 2 | Data → Fecha; DATA → FECHA | aprovado |  |
| 28 | DATA APROVAÇÃO | FECHA DE APROBACIÓN | 1 | 1 |  | aprovado |  |
| 29 | Data De Emissão: | Fecha de Emisión: | 1 | 2 |  | aprovado |  |
| 30 | Data e hora da impressão: PrintDate - PrintTime - Undercar Tecnologia | Fecha y hora de impresión: PrintDate - PrintTime - Undercar Tecnologia | 1 | 18 |  | aprovado |  |
| 31 | Data Final: | Fecha Final: | 2 | 29 | Data Final: → Fecha Final:; Data final: → Fecha final: | aprovado |  |
| 32 | Data Inicial: | Fecha Inicial: | 2 | 29 | Data Inicial: → Fecha Inicial:; Data inicial: → Fecha inicial: | aprovado |  |
| 33 | DEFEITOS: | DEFECTOS: | 2 | 4 |  | aprovado |  |
| 34 | Desconto | Descuento | 1 | 2 |  | aprovado |  |
| 35 | Descrição | Descripción | 1 | 1 |  | aprovado |  |
| 36 | E-mail: | E-mail: | 2 | 3 |  | aprovado |  |
| 37 | Emissão | Emisión | 2 | 7 | Emissão → Emisión; EMISSÃO → EMISIÓN | aprovado |  |
| 38 | ENDEREÇO | DIRECCIÓN | 6 | 5 | ENDEREÇO → DIRECCIÓN; Endereço: → Dirección: | aprovado |  |
| 39 | Estoque Atual | Stock Actual | 1 | 1 |  | aprovado |  |
| 40 | Família: | Familia: | 1 | 1 |  | aprovado |  |
| 41 | Faturamento de Produtos | Facturación de Productos | 1 | 18 |  | aprovado |  |
| 42 | Faturamento de Serviços | Facturación de Servicios | 1 | 18 |  | aprovado |  |
| 43 | Faturamento Geral Líquido | Facturación General Neta | 1 | 18 |  | aprovado |  |
| 44 | Faturamento Total Bruto | Facturación Total Bruta | 1 | 18 |  | aprovado |  |
| 45 | Faturamento Total Bruto (veículos) | Facturación Total Bruta (vehículos) | 1 | 18 |  | aprovado |  |
| 46 | FECHAMENTO | CIERRE | 1 | 2 |  | aprovado | D-15: aprovado. FECHAMENTO: CIERRE proposto; ver também Agrupado/Fechado (status do documento). |
| 47 | GARANTIA | GARANTÍA | 1 | 2 |  | aprovado |  |
| 48 | Histórico | Historial | 1 | 1 |  | aprovado |  |
| 49 | ITENS/SERVIÇOS NÃO APROVADOS | ÍTEMS/SERVICIOS NO APROBADOS | 1 | 2 |  | aprovado |  |
| 50 | LAUDO: | DIAGNÓSTICO: | 2 | 4 |  | aprovado | "Laudo": DIAGNÓSTICO proposto; alternativa "Informe técnico". D-15: aprovado. |
| 51 | Liquido | Neto | 1 | 2 |  | aprovado |  |
| 52 | Lucratividade | Rentabilidad | 2 | 19 | Lucratividade → Rentabilidad; Lucratividade: → Rentabilidad: | aprovado |  |
| 53 | Lucratividade (veículos) | Rentabilidad (vehículos) | 1 | 18 |  | aprovado |  |
| 54 | Marca/Modelo: | Marca/Modelo: | 1 | 18 |  | aprovado |  |
| 55 | NOME / RAZÃO SOCIAL | NOMBRE / RAZÓN SOCIAL | 1 | 3 |  | aprovado |  |
| 56 | Número(s) de Série: | Número(s) de Serie: | 1 | 1 |  | aprovado |  |
| 57 | Objeto de Manutenção: | Objeto de Mantenimiento: | 1 | 1 |  | aprovado |  |
| 58 | OBSERVAÇÕES | OBSERVACIONES | 5 | 5 | OBSERVAÇÕES → OBSERVACIONES; Observações: → Observaciones:; OBSERVAÇÕES: → OBSERVACIONES: | aprovado |  |
| 59 | ORDEM DE SERVIÇO | ORDEN DE SERVICIO | 3 | 22 | ORDEM DE SERVIÇO → ORDEN DE SERVICIO; ORDEM DE SERVIÇO: → ORDEN DE SERVICIO:; Ordem de Serviço: → Orden de Servicio: | aprovado |  |
| 60 | ORÇAMENTO | PRESUPUESTO | 1 | 1 |  | aprovado |  |
| 61 | Pagamento | Pago | 1 | 2 |  | aprovado |  |
| 62 | PARCELA | CUOTA | 1 | 3 |  | aprovado |  |
| 63 | PARCELAS FINANCEIRAS | CUOTAS FINANCIERAS | 1 | 3 |  | aprovado |  |
| 64 | PESSOA | PERSONA | 3 | 5 | PESSOA → PERSONA; Pessoa → Persona; Pessoa: → Persona: | aprovado |  |
| 65 | Placa: | Matrícula: | 3 | 23 | Placa: → Matrícula:; PLACA → MATRÍCULA | aprovado |  |
| 66 | Plano de Contas: | Plan de Cuentas: | 1 | 1 |  | aprovado |  |
| 67 | Prezado cliente, informamos que as peças aplicadas em seu veículo quando fornecidas pela nossa empresa serão dadas as garantias de fábrica. Peças adquiridas em concessionárias tem garantia de 3 meses (vide manual de garantia). Não será dado garantia nos serviços executados quando as peças aplicadas forem fornecidas pelo cliente. A garantia se estende somente para as peças trocadas nesta ordem de serviço, ficando as demais em observação. Entende-se por garantia de fábrica o prazo de validade da peça aplicada que se inicia a partir da data de sua aplicação, ou a quilometragem máxima garantida pelo fabricante ou a que ocorrer primeiro. | Estimado cliente, le informamos que los repuestos aplicados en su vehículo, cuando son suministrados por nuestra empresa, cuentan con garantía de fábrica. Los repuestos adquiridos en concesionarias tienen garantía de 3 meses (ver manual de garantía). No se otorgará garantía en los servicios realizados cuando los repuestos aplicados sean suministrados por el cliente. La garantía se extiende únicamente a los repuestos cambiados en esta orden de servicio, quedando los demás en observación. Se entiende por garantía de fábrica el plazo de validez del repuesto aplicado, que comienza a partir de la fecha de su aplicación, o el kilometraje máximo garantizado por el fabricante, lo que ocurra primero. | 1 | 2 |  | aprovado | Rodada 5: aprovado. Texto de garantia: revisar juridicamente antes de aprovar. |
| 68 | Preço de Custo | Precio de Costo | 1 | 1 |  | aprovado |  |
| 69 | Preço de Venda | Precio de Venta | 1 | 1 |  | aprovado |  |
| 70 | PRODUTO | PRODUCTO | 2 | 23 | PRODUTO → PRODUCTO; Produto → Producto | aprovado |  |
| 71 | Produto/Serviço | Producto/Servicio | 1 | 4 |  | aprovado |  |
| 72 | PRODUTOS | PRODUCTOS | 1 | 5 |  | aprovado |  |
| 73 | QUANTIDADE | CANTIDAD | 2 | 5 | QUANTIDADE → CANTIDAD; Quantidade → Cantidad | aprovado |  |
| 74 | Quantidade de atendimentos | Cantidad de atenciones | 1 | 18 |  | aprovado |  |
| 75 | Quantidade de veículos atendidos | Cantidad de vehículos atendidos | 1 | 18 |  | aprovado |  |
| 76 | Refer.fabricante Refer.fabricante Marca | Ref. fabricante Ref. fabricante Marca | 1 | 1 |  | aprovado | Provavel uma linha de cabecalhos de varias colunas num so objeto; confirmar com dado real. Rodada 5: aprovado. |
| 77 | Relatório Completo/Detalhado | Informe Completo/Detallado | 1 | 20 |  | aprovado |  |
| 78 | Relatório de Ordem de Serviço Agrupado por Cliente | Informe de Orden de Servicio Agrupado por Cliente | 1 | 1 |  | aprovado |  |
| 79 | Relatório de Ordem de Serviço Agrupado por Documento | Informe de Orden de Servicio Agrupado por Documento | 1 | 18 |  | aprovado |  |
| 80 | Relatório de Pedido Agrupado por Cliente | Informe de Pedido Agrupado por Cliente | 1 | 1 |  | aprovado |  |
| 81 | Relatório Simplificado/Resumido | Informe Simplificado/Resumido | 1 | 28 |  | aprovado |  |
| 82 | RESUMO | RESUMEN | 1 | 3 |  | aprovado |  |
| 83 | RESUMO CONDIÇÃO DE PAGAMENTO | RESUMEN CONDICIÓN DE PAGO | 1 | 19 |  | aprovado |  |
| 84 | RESUMO GERAL | RESUMEN GENERAL | 1 | 21 |  | aprovado |  |
| 85 | RESUMO POR ATENDENTES | RESUMEN POR ASESORES | 1 | 1 |  | aprovado | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). D-07: Atendente = Asesor (aprovado). |
| 86 | RESUMO POR OS COM VEICULO | RESUMEN POR OS CON VEHÍCULO | 1 | 18 |  | aprovado |  |
| 87 | RESUMO POR SITUAÇÃO | RESUMEN POR SITUACIÓN | 1 | 19 |  | aprovado |  |
| 88 | RESUMO POR VENDEDOR DA O.S. | RESUMEN POR VENDEDOR DE LA O.S. | 1 | 18 |  | aprovado | Rodada 5: aprovado. |
| 89 | RESUMO TOTAL POR DOCUMENTOS (OS) | RESUMEN TOTAL POR DOCUMENTOS (OS) | 1 | 18 |  | aprovado |  |
| 90 | Rodapé do Veiculo manutenção | Pie del Vehículo mantenimiento | 1 | 18 |  | aprovado | D-22: traduzir; confirmar na renderização do lote. Pode ser nome interno de secao; se estiver impresso, traduzir; se for oculto, nao traduzir. |
| 91 | SERVICO | SERVICIO | 1 | 2 |  | aprovado |  |
| 92 | SERVIÇO | SERVICIO | 2 | 3 | SERVIÇO → SERVICIO; Serviço → Servicio | aprovado |  |
| 93 | SERVIÇOS | SERVICIOS | 1 | 5 |  | aprovado |  |
| 94 | Site: | Sitio web: | 1 | 1 |  | aprovado |  |
| 95 | SITUAÇÃO | SITUACIÓN | 1 | 19 |  | aprovado |  |
| 96 | Subtotal Ordem de Serviço: | Subtotal Orden de Servicio: | 1 | 18 |  | aprovado |  |
| 97 | Telefone: | Teléfono: | 9 | 23 | Telefone: → Teléfono:; TELEFONE → TELÉFONO | aprovado |  |
| 98 | Telefone Celular: | Teléfono Celular: | 3 | 4 |  | aprovado |  |
| 99 | Ticket Médio P/Lucro: | Ticket Promedio P/Beneficio: | 1 | 19 |  | aprovado | "P/" e "S/": proposta manter as abreviaturas P/ e S/ (para/sobre). Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 100 | Ticket Médio S/Lucro: | Ticket Promedio S/Beneficio: | 1 | 1 |  | aprovado | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 101 | Ticket Médio S/Venda: | Ticket Promedio S/Venta: | 1 | 19 |  | aprovado |  |
| 102 | Ticket médio sobre lucro (OS) | Ticket promedio sobre beneficio (OS) | 1 | 18 |  | aprovado | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 103 | Ticket médio sobre lucro (veículos) | Ticket promedio sobre beneficio (vehículos) | 1 | 18 |  | aprovado | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 104 | Ticket médio sobre venda (OS) | Ticket promedio sobre venta (OS) | 1 | 18 |  | aprovado |  |
| 105 | Ticket médio sobre venda (veículos) | Ticket promedio sobre venta (vehículos) | 1 | 18 |  | aprovado |  |
| 106 | Tipo atendimento: | Tipo de atención: | 1 | 2 |  | aprovado |  |
| 107 | Totais : | Totales : | 1 | 1 |  | aprovado |  |
| 108 | TOTAL DE VEICULOS | TOTAL DE VEHÍCULOS | 1 | 1 |  | aprovado |  |
| 109 | Total descontos | Total descuentos | 3 | 20 | Total descontos → Total descuentos; Total Descontos: → Total Descuentos:; TOTAL DESCONTOS: → TOTAL DESCUENTOS: | aprovado |  |
| 110 | TOTAL DESCONTOS GERAL: | TOTAL DESC. GENERAL: | 1 | 3 |  | aprovado | v5, lote 2: o termo anterior ("TOTAL GENERAL DE DESCUENTOS:") estourava a largura de OrdemServico.Text48; o usuário aprovou a forma abreviada, sem alargar o objeto. |
| 111 | TOTAL GERAL | TOTAL GENERAL | 5 | 10 | TOTAL GERAL → TOTAL GENERAL; Total Geral - → Total General -; Total Geral : → Total General :; Total Geral: → Total General: | aprovado |  |
| 112 | Total Geral Bruto: | Total General Bruto: | 1 | 1 |  | aprovado |  |
| 113 | Total Geral Liquido: | Total General Neto: | 1 | 1 |  | aprovado |  |
| 114 | TOTAL ORÇADO | TOTAL PRESUPUESTADO | 1 | 1 |  | aprovado |  |
| 115 | Total Por Conta Contábil [ | Total Por Cuenta Contable [ | 1 | 2 |  | aprovado |  |
| 116 | Total Por Família [ | Total Por Familia [ | 1 | 1 |  | aprovado |  |
| 117 | Total Por Pessoa [ | Total Por Persona [ | 1 | 1 |  | aprovado |  |
| 118 | TOTAL PRODUTOS | TOTAL PRODUCTOS | 3 | 5 | TOTAL PRODUTOS → TOTAL PRODUCTOS; Total Produtos: → Total Productos:; TOTAL PRODUTOS: → TOTAL PRODUCTOS: | aprovado |  |
| 119 | TOTAL SERVIÇOS | TOTAL SERVICIOS | 3 | 5 | TOTAL SERVIÇOS → TOTAL SERVICIOS; Total Serviços: → Total Servicios:; TOTAL SERVIÇOS: → TOTAL SERVICIOS: | aprovado |  |
| 120 | Total Vendas: | Total Ventas: | 1 | 19 |  | aprovado |  |
| 121 | Total Vendas Orçadas: | Total Ventas Presupuestadas: | 1 | 1 |  | aprovado |  |
| 122 | Total Veículos: | Total Vehículos: | 1 | 19 |  | aprovado |  |
| 123 | TOTALIZADORES | TOTALES | 2 | 20 | TOTALIZADORES → TOTALES; Totalizadores: → Totales: | aprovado |  |
| 124 | Unidade | Unidad | 1 | 1 |  | aprovado |  |
| 125 | Valor Comissão | Valor Comisión | 1 | 2 |  | aprovado |  |
| 126 | Valor Entrada | Valor de Entrada | 2 | 2 | Valor Entrada → Valor de Entrada; VALOR ENTRADA → VALOR DE ENTRADA | aprovado | Contexto fluxo de caixa assumido (Extrato); confirmar. Contexto fluxo de caixa assumido; confirmar. |
| 127 | VALOR GERAL | VALOR GENERAL | 1 | 1 |  | aprovado |  |
| 128 | Valor Líquido | Valor Neto | 1 | 1 |  | aprovado |  |
| 129 | Valor Saída | Valor de Salida | 2 | 2 | Valor Saída → Valor de Salida; VALOR SAÍDA → VALOR DE SALIDA | aprovado |  |
| 130 | Valor Venda | Valor Venta | 1 | 2 |  | aprovado |  |
| 131 | VEICULO | VEHÍCULO | 1 | 4 |  | aprovado |  |
| 132 | VENCIMENTO | VENCIMIENTO | 1 | 3 |  | aprovado |  |
| 133 | VENDEDOR DA O.S. | VENDEDOR DE LA O.S. | 1 | 18 |  | aprovado | Rodada 5: aprovado. |
| 134 | VEÍCULO - PLACA | VEHÍCULO - MATRÍCULA | 1 | 19 |  | aprovado |  |
| 135 | Vl. Comissão | Vl. Comisión | 1 | 2 |  | aprovado |  |
| 136 | Vl. Desconto | Vl. Descuento | 2 | 4 | Vl. Desconto → Vl. Descuento; VL. DESCONTO → VL. DESCUENTO | aprovado |  |
| 137 | Vl. Juros | Vl. Intereses | 1 | 2 |  | aprovado |  |
| 138 | Vl. Líquido | Vl. Neto | 1 | 2 |  | aprovado |  |
| 139 | Vl. Unitário | Vl. Unitario | 2 | 4 | Vl. Unitário → Vl. Unitario; VL. UNITÁRIO → VL. UNITARIO | aprovado |  |

## 2. Termos regionais/fiscais traduzidos (D-03: UF, CEP, Cidade/Município, Estado)

| # | PT | ES | Textos | Arquivos | Variantes (PT → ES) | Estado | Observação |
|---|---|---|---|---|---|---|---|
| 1 | - CEP: | - Cód. Postal: | 4 | 4 |  | aprovado | D-03/D-12: aprovado pelo usuário. |
| 2 | - Estado: | - Departamento: | 1 | 1 |  | aprovado | D-03/D-12: aprovado pelo usuário. |
| 3 | CEP | CÓD. POSTAL | 3 | 4 | CEP → CÓD. POSTAL; CEP: → Cód. Postal: | aprovado | D-03/D-12: aprovado pelo usuário. |
| 4 | Cidade: | Ciudad: | 3 | 5 |  | aprovado | D-03/D-12: aprovado pelo usuário. |
| 5 | Cidade/UF: | Ciudad/Dpto.: | 3 | 4 |  | aprovado | D-03/D-12: aprovado pelo usuário. |
| 6 | MUNICIPIO | CIUDAD | 1 | 3 |  | aprovado | D-03/D-12: aprovado pelo usuário. |
| 7 | UF | Dpto. | 1 | 3 |  | aprovado | D-03/D-12: aprovado pelo usuário. UF (estado) = departamento no Uruguai (Dpto.). |

## 3. Siglas com legenda (a coluna "Legenda ES" é a expansão em espanhol, extraída do próprio ES)

| # | Sigla PT | Sigla ES | Expansão PT | Legenda ES | Iniciais batem | Arquivos | Estado | Observação |
|---|---|---|---|---|---|---|---|---|
| 1 | DOC. | DOC. | Documento | Documento | sim | 2 | aprovado |  |
| 2 | V.C.U. | V.C.U. | Valor Custo Unitário | Valor Costo Unitario | sim | 19 | aprovado |  |
| 3 | V.C.T. | V.C.T. | Valor Custo Total | Valor Costo Total | sim | 19 | aprovado |  |
| 4 | L.B.$ | B.B.$ | Lucro Bruto Valor | Beneficio Bruto Valor | sim | 19 | aprovado | sigla trocada: L.B.$ → B.B.$ |
| 5 | DESC. | DESC. | Desconto | Descuento | sim | 19 | aprovado |  |
| 6 | V.V.U. | V.V.U. | Valor Venda Unitario | Valor Venta Unitario | sim | 20 | aprovado |  |
| 7 | OS. | OS. | Ordem de Serviço | Orden de Servicio | sim | 18 | aprovado |  |
| 8 | Q.V.A. | C.V.A. | Qtde Venda Por Atendente | Cant. Venta Por Asesor | sim | 1 | aprovado | sigla trocada: Q.V.A. → C.V.A. |
| 9 | V.P.V. | V.P.V. | Venda Por Veiculo | Venta Por Vehículo | sim | 1 | aprovado |  |
| 10 | V.P.A. | V.P.A. | Veiculo por Atendente | Vehículo por Asesor | sim | 19 | aprovado |  |
| 11 | M.P.V. | M.P.V. | Media Por Veiculo | Media Por Vehículo | sim | 19 | aprovado |  |
| 12 | V.V.B. | V.V.B. | Valor Venda Bruto | Valor Venta Bruto | sim | 18 | aprovado |  |
| 13 | V.V.L. | V.V.N. | Valor Venda Liquido | Valor Venta Neto | sim | 18 | aprovado | sigla trocada: V.V.L. → V.V.N. |
| 14 | L.B.% | B.B.% | Lucro Bruto Percentual | Beneficio Bruto Porcentual | sim | 19 | aprovado | sigla trocada: L.B.% → B.B.% |
| 15 | Q.D.S. | C.D.S. | Qtde Doc. Por Situação | Cant. Doc. Por Situación | sim | 19 | aprovado | sigla trocada: Q.D.S. → C.D.S. |
| 16 | V.V.T. | V.V.T. | Valor Venda Total | Valor Venta Total | sim | 1 | aprovado |  |

## 4. Abreviaturas sem legenda no relatório

| # | PT | ES | Legenda ES | Arquivos | Estado | Observação |
|---|---|---|---|---|---|---|
| 1 | COND. DE PAGAMENTO | COND. DE PAGO | Condición de Pago | 19 | aprovado | rodada 5 |
| 2 | DESC GERAL | DESC GENERAL | Descuento General | 18 | aprovado | rodada 5 |
| 3 | DESC ITEM | DESC ÍTEM | Descuento del Ítem | 18 | aprovado | rodada 5 |
| 4 | DESC. ITEM | DESC. ÍTEM | Descuento del Ítem | 18 | aprovado | rodada 5 |
| 5 | Lancto. | Asto. | Asiento | 2 | aprovado | rodada 5 |
| 6 | Lcto. | Asto. | Asiento | 2 | aprovado | rodada 5 |
| 7 | QTD | CANT | Cantidad | 3 | aprovado | rodada 5 |
| 8 | QTD. | CANT. | Cantidad | 20 | aprovado | rodada 5 |
| 9 | Qtde. | Cant. | Cantidad | 2 | aprovado | rodada 5 |

## 5. Termos fiscais MANTIDOS sem tradução (D-03: ICMS, PIS, COFINS, NFE, NF, CPF, CNPJ, RG, IE, INSCRIÇÃO ESTADUAL)

| Origem | Texto | Decisão | Estado | Obs |
|---|---|---|---|---|
| 33 | CNPJ: {@MascaraCnpjEmpresa} | manter (sem tradução) | rejeitado/manter | D-03 |
| 34 | Cnpj: {@MascaraCnpjEmpresa} | manter (sem tradução) | rejeitado/manter | D-03 |
| 49 | CPF/CNPJ | manter (sem tradução) | rejeitado/manter | D-03 |
| 107 | INSCRIÇÃO ESTADUAL | manter (sem tradução) | rejeitado/manter | D-03 |
| 256 | V. Cofins | manter (sem tradução) | rejeitado/manter | D-03 |
| 257 | V. Icms | manter (sem tradução) | rejeitado/manter | D-03 |
| 258 | V. Pis | manter (sem tradução) | rejeitado/manter | D-03 |
| {@TipoTitulo} | NFE | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@TipoTitulo} | CX | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@TipoTitulo} | CR | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@TipoTitulo} | CX | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoInscricao} | RG: | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoInscricao} | IE: | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoTipoPessoa} | CPF : | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoTipoPessoa} | CNPJ : | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoInscricao} | RG: | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoInscricao} | IE: | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoTipoPessoa} | CPF : | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |
| {@DescricaoTipoPessoa} | CNPJ : | manter (sem tradução) | rejeitado/manter | D-03 (literal de exibição) |

## 6. Iguais em espanhol (conferidos; não mudam)

| Texto |
|---|
| CELULAR |
| CLIENTE |
| COD |
| Cliente : {documento.cliente_id} - {documento.cliente_razao_social} |
| Cliente : {documento.pessoa_id} - {documento.cliente_razao_social} |
| Cliente: |
| Cliente: {documento.cliente_id} - {documento.cliente_razao_social} |
| Cliente: {documento.pessoa_razao_social} |
| CÓDIGO |
| Cód. |
| Código |
| DESC DOC |
| DESC. |
| DESC. DOC |
| DESC. DOC. |
| DOC. |
| DOC. = Documento |
| DOCUMENTO |
| Documento |
| E-mail: {documento.empresa_email} |
| EMAIL |
| EMP |
| Emp |
| Emp. |
| Filtros Utilizados |
| ID |
| KM |
| M.P.V |
| MARCA |
| Marca Marca |
| Modelo: {objeto_manutencao.modelo} |
| N°{@NumeroDocumento} |
| Nº {@NumeroDocumento} |
| OS |
| Página: |
| Página:PageNumber de TotalPageCount |
| SALDO ACUMULADO |
| SALDO FINAL : |
| SALDO INICIAL : |
| Saldo |
| Saldo Acumulado |
| Saldo Anterior |
| Saldo Anterior : |
| Subtotal [{extrato_caixa.data_movimentacao}]: |
| Subtotal {documento.cliente_razao_social}: |
| Tipo |
| Total Por Cliente [ {documento.cliente_razao_social} ] : |
| Total Vendedor [ {comissoes.funcionario_razao_social} ]: |
| Total de Pedidos: |
| Total: {comissoes.funcionario_id} - {comissoes.funcionario_razao_social} |
| V.C.T. |
| V.C.U. |
| V.P.A |
| V.P.V |
| V.V.B. |
| V.V.T. |
| V.V.U. |
| VALOR |
| VALOR TOTAL: |
| VL DESC |
| VL DESC. |
| VL TOTAL |
| VL UNIT |
| VL UNIT. |
| VL. TOTAL |
| Valor Pago |
| Vendedor |
| Vendedor: {comissoes.funcionario_id} - {comissoes.funcionario_razao_social} |
| Vl. Desc. |
| Vl. Multas |
| Vl. Total |
| Vl. Título |
| Vl. Unit. |

## 7. Manter por regra (campos, nome de empresa, valores padrão)

| id | Texto | Motivo |
|---|---|---|
| 2 | - | campo(s)/nome de empresa/valor padrão: não traduzir |
| 143 | PageNumber de TotalPageCount | campo(s)/nome de empresa/valor padrão: não traduzir |
| 155 | PrintDate - PrintTime | campo(s)/nome de empresa/valor padrão: não traduzir |
| 156 | PrintDate - PrintTime - Undercar Tecnologia | campo(s)/nome de empresa/valor padrão: não traduzir |
| 254 | Undercar Tecnologia | campo(s)/nome de empresa/valor padrão: não traduzir |
| 307 | {@DataFim} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 308 | {@DataInicio} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 309 | {@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPessoa} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 311 | {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPessoa} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 312 | {@Porduto/Servico} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 313 | {@RT_GeralVeiculoAtendente} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 314 | {@RT_VeiculoAtendente} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 315 | {documento.cliente_endereco_logradouro}, {documento.cliente_endereco_numero} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 318 | {documento.cliente_razao_social} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 319 | {documento.data_emissao} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 320 | {documento.data_faturamento} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 321 | {documento.empresa_fantasia} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 322 | {documento.empresa_razao_social} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 323 | {documento.veiculo_modelo} - {documento.veiculo_placa} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 324 | {documento_manutencao.ano_fabricacao}/{documento_manutencao.ano_modelo} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 325 | {documento_manutencao.marca_modelo} {documento_manutencao.modelo} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 327 | {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 328 | {lancamentos.pessoa_id} - {lancamentos.pessoa_fantasia} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 329 | {objeto_manutencao.marca_nome}{objeto_manutencao.modelo} | campo(s)/nome de empresa/valor padrão: não traduzir |
| 330 | — | campo(s)/nome de empresa/valor padrão: não traduzir |
| - | R$ (símbolo dos campos numéricos) | Real mantido em todos os _ES (exceção _ES_PESOS, seção 10) |
| - | M8 Sistemas / Topcar / TopCar / Undercar Tecnologia | Nome de empresa/aplicativo (XIV c) |

## 8. Literais de exibição em fórmulas (traduzidos dentro da fórmula; literais de lógica nunca tocados)

| Fórmula | PT | ES | Estado | Observação |
|---|---|---|---|---|
| {@Titulo} | Relatório Demonstração | Informe de Demostración | aprovado | Valor padrão que o aplicativo hospedeiro pode sobrescrever em tempo de execução; se for sobrescrito, a tradução no arquivo não surte efeito e o título real vem  |
| {@TipoTitulo} | CP | CP | aprovado | Sigla; Contas a Pagar -> Cuentas a Pagar (sigla idêntica). |
| {@TipoTitulo} | IMP | IMP | aprovado | Sigla; Imposto -> Impuesto (sigla idêntica). |
| {@Filtro} | Código Empresa: 1 | Código de Empresa: 1 | aprovado | Texto de filtro montado pelo aplicativo em execução: a tradução do padrão só vale se não for sobrescrito. Decisão do usuário/viabilidade: o aplicativo hospedeir |
| {@Porduto/Servico} | PRODUTOS | PRODUCTOS | aprovado |  |
| {@Porduto/Servico} | SERVIÇOS | SERVICIOS | aprovado |  |
| {@NomeStatus} | Pendente | Pendiente | aprovado |  |
| {@NomeStatus} | Faturado | Facturado | aprovado |  |
| {@NomeStatus} | Cancelado | Cancelado | aprovado |  |
| {@NomeStatus} | Aprovado | Aprobado | aprovado |  |
| {@NomeStatus} | Agrupado | Agrupado | aprovado |  |
| {@NomeStatus} | Agrupado/Faturado | Agrupado/Facturado | aprovado |  |
| {@NomeStatus} | Agrupado/Faturado/NF | Agrupado/Facturado/NF | aprovado | Rodada 4: ditado pelo usuário; NF e NFE ficam sem tradução (D-03), só "Faturado" vira "Facturado". |
| {@NomeStatus} | Agrupado/Pendente | Agrupado/Pendiente | aprovado |  |
| {@NomeStatus} | Agrupado/Fechado | Agrupado/Cerrado | aprovado |  |
| {@TipoMovimentacao} | Caixa | Caja | aprovado | Sigla/palavra; cabe na coluna. |
| {@TipoMovimentacao} | CP | CP | aprovado | Sigla idêntica em ES. |
| {@TipoMovimentacao} | AN | AN | aprovado | Sigla idêntica em ES (AN = Anticipo; Adiantamento). |
| {@GrupoLancamento} | 1: Pagamentos | 1: Pagos | aprovado | D-10: chave de agrupamento cujo texto é exibido; traduzir mantendo os prefixos "1:" e "2:"; a validação deve provar mesma ordem e mesmos grupos. |
| {@GrupoLancamento} | 2: Adiantamentos | 2: Anticipos | aprovado | D-10: chave de agrupamento cujo texto é exibido; traduzir mantendo os prefixos "1:" e "2:"; a validação deve provar mesma ordem e mesmos grupos. |

## 9. Prompts de parâmetros e títulos de gráficos

| Tipo | PT | ES proposto | Estado | Observação |
|---|---|---|---|---|
| parâmetro | Pm-estoque.produto_id | (manter, sem tradução) | rejeitado/manter | rodada 5: prompt fica como está; o nome técnico não muda |
| parâmetro | Pm-documento.id | (manter, sem tradução) | rejeitado/manter | rodada 5: prompt fica como está; o nome técnico não muda |
| gráfico Title | Ranking Por Vendedor Atendente | Ranking Por Asesor | aprovado | Atendente = Asesor (D-07) |
| gráfico GroupTitle | Vendedor Atendente | Asesor | aprovado |  |
| gráfico DataTitle | Total de Venda (%) | Total de Venta (%) | aprovado |  |
| gráfico Title | Ranking por Condição de Pagamento | Ranking por Condición de Pago | aprovado |  |
| gráfico GroupTitle | Condição de Pagamento | Condición de Pago | aprovado |  |
| gráfico Title | Ranking Por Situação | Ranking Por Situación | aprovado |  |
| gráfico GroupTitle | Situação | Situación | aprovado |  |
| gráfico DataTitle | Total de Venda Orçada % | Total de Venta Presupuestada % | aprovado | "Orçada" = Presupuestada, coerente com "Total Vendas Orçadas:" |

## 10. Moeda da variante `_ES_PESOS` (OrdemServico e Orcamento)

| Item | Decisão | Estado |
|---|---|---|
| Símbolo | `$U`, antes do número | aprovado (D-05) |
| Separadores | milhar com ponto, decimal com vírgula (como no formato atual) | aprovado (D-05) |
| Conversão de valores | NÃO converter; sem taxa de câmbio (D-06) | aprovado |
| Escopo | só símbolo e formato de moeda dos campos numéricos; fórmulas e campos intocados | aprovado |

## 11. Exceções por objeto (v5, lote 2)

Valem só para o objeto indicado; os demais relatórios seguem a tabela geral.

| Relatório | Objeto | PT | ES (exceção) | ES geral | Estado | Observação |
|---|---|---|---|---|---|---|
| OrdemServico | Text7 | CEP: {documento.empresa_endereco_cep} | C.P.: {documento.empresa_endereco_cep} | Cód. Postal: | aprovado | Lote 2: "Cód. Postal:" estourava a largura (1844 twips, fonte 12). Se "C.P.: 12345-678" ainda cortar, usar "CP:" e reportar. Sem alterar a fonte nem alargar. |
| Orcamento | Text7 | CEP: {documento.empresa_endereco_cep} | C.P.: {documento.empresa_endereco_cep} | Cód. Postal: | aprovado | Lote 2 (extra), 2026-12-29: mesmo estouro do OrdemServico.Text7 (1800 twips); o usuário estendeu a exceção a este objeto. Sem alterar fonte nem largura. |
