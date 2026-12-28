# Classificação dos textos fixos (levantamento somente leitura, feature 006)

Fonte: `evidence/raw/*.json` (principal e subrelatórios) → 330 textos únicos (normalizados por espaços) → classificados por agentes e revisados por dois revisores independentes; ids = `derivado/textos-unicos.json`. Tabela completa em `derivado/traducao-por-texto.json`.

## Resumo

| Classe | Textos únicos |
|---|---|
| rotulo | 251 |
| titulo | 33 |
| legenda | 10 |
| parametro | 4 |
| literal_exibicao | 0 |
| literal_logica | 0 |
| grafico | 0 |
| manter | 32 |

(Literais de fórmula, parâmetros e gráficos estão nas seções 2 a 4; cada um tem exatamente uma classe.)

Tradução: sim 225 | não (igual ou manter) 105 | em dúvida 0.

## 1. Textos de objetos de texto (TextObject)

| id | Classe | Traduzir | Estado | Texto PT | Proposta ES | Arquivos | Editável | Observação |
|---|---|---|---|---|---|---|---|---|
| 1 | rotulo | sim | aprovado | % Comissão | % Comisión | 2 (principal) | provado (principal e subrelatório) |  |
| 2 | manter | nao | manter | - | (igual) | 20 (principal,sub) | - |  |
| 3 | titulo | sim | aprovado | : : : : : : : : : : ITENS/SERVIÇOS NÃO APROVADOS : : : : : : : : : : | : : : : : : : : : : ÍTEMS/SERVICIOS NO APROBADOS : : : : : : : : : : | 3 (sub) | provado (principal e subrelatório) |  |
| 4 | rotulo | sim | aprovado | ANO | AÑO | 4 (sub) | provado (principal e subrelatório) |  |
| 5 | rotulo | sim | aprovado | Apontamentos | Registros de trabajo | 2 (sub) | provado (principal e subrelatório) | "Apontamentos" (registros de trabalho da OS): "Anotaciones" proposto; confirmar o sentido. Rodada 2: aprovado. Texto mais longo: se estourar, aplicar D-14 (alargar só o próprio objeto) e reportar. |
| 6 | rotulo | sim | aprovado | APONTAMENTOS | REGISTROS DE TRABAJO | 1 (sub) | provado (principal e subrelatório) | Idem (maiusculas). Rodada 2: aprovado. Texto mais longo: se estourar, aplicar D-14 (alargar só o próprio objeto) e reportar. |
| 7 | rotulo | sim | aprovado | Assinatura do cliente | Firma del cliente | 4 (principal) | provado (principal e subrelatório) |  |
| 8 | rotulo | sim | aprovado | ATENDENTE | ASESOR | 1 (sub) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). D-07: Atendente = Asesor (aprovado). |
| 9 | rotulo | sim | aprovado | Atendente: {documento.atendente_id} - {documento.atendente_razao_social} | Asesor: {documento.atendente_id} - {documento.atendente_razao_social} | 1 (principal) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). D-07: Atendente = Asesor (aprovado). |
| 10 | rotulo | sim | aprovado | Atendente: {documento.vendedor_id} - {documento.vendedor_razao_social} | Asesor: {documento.vendedor_id} - {documento.vendedor_razao_social} | 3 (principal) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Aqui o campo ligado e vendedor_id. D-07: Atendente = Asesor (aprovado). Inconsistência do relatório em português: |
| 11 | rotulo | sim | aprovado | AVARIAS: {documento_manutencao.avarias} | DAÑOS: {documento_manutencao.avarias} | 3 (sub) | provado (principal e subrelatório) |  |
| 12 | rotulo | sim | aprovado | AVARIAS: {objeto_manutencao.avarias} | DAÑOS: {objeto_manutencao.avarias} | 1 (sub) | provado (principal e subrelatório) |  |
| 13 | rotulo | sim | aprovado | BAIRRO | BARRIO | 3 (principal) | provado (principal e subrelatório) |  |
| 14 | rotulo | sim | aprovado | Bairro: {documento.empresa_bairro_nome} | Barrio: {documento.empresa_bairro_nome} | 1 (principal) | provado (principal e subrelatório) |  |
| 15 | rotulo | sim | aprovado | Bairro: {empresa_bairro} | Barrio: {empresa_bairro} | 1 (principal) | provado (principal e subrelatório) |  |
| 16 | rotulo | nao | igual | CELULAR | (igual) | 3 (principal) | provado (principal e subrelatório) |  |
| 17 | rotulo | sim F | aprovado | CEP | CÓD. POSTAL | 3 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 18 | rotulo | sim F | aprovado | CEP: {@MascaraCepEmpresa} | Cód. Postal: {@MascaraCepEmpresa} | 1 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 19 | rotulo | sim F | aprovado | CEP: {documento.empresa_endereco_cep} | Cód. Postal: {documento.empresa_endereco_cep} | 3 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 20 | rotulo | sim | aprovado | CHASSIS | CHASIS | 4 (sub) | provado (principal e subrelatório) |  |
| 21 | rotulo | sim F | aprovado | Cidade/UF: | Ciudad/Dpto.: | 2 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 22 | rotulo | sim F | aprovado | Cidade/UF: {documento.pessoa_municipio} / {documento.pessoa_uf} - CEP: {@MascaraCepPessoa} | Ciudad/Dpto.: {documento.pessoa_municipio} / {documento.pessoa_uf} - Cód. Postal: {@MascaraCepPessoa} | 2 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 23 | rotulo | sim F | aprovado | Cidade/UF: {documento.pessoa_municipio} / {documento.pessoa_uf} - CEP: {documento.pessoa_cep} | Ciudad/Dpto.: {documento.pessoa_municipio} / {documento.pessoa_uf} - Cód. Postal: {documento.pessoa_cep} | 1 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 24 | rotulo | sim F | aprovado | Cidade: {documento.empresa_municipio} - Estado: {documento.empresa_uf} - CEP: {@MascaraCepEmpresa} | Ciudad: {documento.empresa_municipio} - Departamento: {documento.empresa_uf} - Cód. Postal: {@MascaraCepEmpresa} | 1 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 25 | rotulo | sim F | aprovado | Cidade: {documento.empresa_municipio} / {documento.empresa_uf} | Ciudad: {documento.empresa_municipio} / {documento.empresa_uf} | 1 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 26 | rotulo | sim F | aprovado | Cidade: {documento.empresa_municipio}/{documento.empresa_estado_uf} | Ciudad: {documento.empresa_municipio}/{documento.empresa_estado_uf} | 3 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 27 | rotulo | nao | igual | CLIENTE | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 28 | rotulo | nao | igual | Cliente : {documento.cliente_id} - {documento.cliente_razao_social} | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 29 | rotulo | nao | igual | Cliente : {documento.pessoa_id} - {documento.cliente_razao_social} | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 30 | rotulo | nao | igual | Cliente: | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 31 | rotulo | nao | igual | Cliente: {documento.cliente_id} - {documento.cliente_razao_social} | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 32 | rotulo | nao | igual | Cliente: {documento.pessoa_razao_social} | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 33 | manter | nao F | manter | CNPJ: {@MascaraCnpjEmpresa} | (igual) | 4 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 34 | manter | nao F | manter | Cnpj: {@MascaraCnpjEmpresa} | (igual) | 1 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 35 | rotulo | nao | igual | COD | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 36 | rotulo | sim | aprovado | Cod. - Cliente | Cód. - Cliente | 2 (principal) | provado (principal e subrelatório) |  |
| 37 | rotulo | sim | aprovado | Cod. - Produto | Cód. - Producto | 2 (principal) | provado (principal e subrelatório) |  |
| 38 | rotulo | sim | aprovado | CODIGO | CÓDIGO | 3 (sub) | provado (principal e subrelatório) |  |
| 39 | rotulo | sim | aprovado | COND. DE PAGAMENTO | COND. DE PAGO | 19 (sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 40 | rotulo | sim | aprovado | CONDIÇÃO PAGAMENTO | CONDICIÓN DE PAGO | 3 (sub) | provado (principal e subrelatório) |  |
| 41 | rotulo | sim | aprovado | Condições de Pagamento: {documento_parcela.condicao_pagamento_nome} | Condiciones de Pago: {documento_parcela.condicao_pagamento_nome} | 3 (sub) | provado (principal e subrelatório) |  |
| 42 | rotulo | sim | aprovado | Conta | Cuenta | 2 (principal) | provado (principal e subrelatório) |  |
| 43 | rotulo | sim | aprovado | Conta Contábil | Cuenta Contable | 1 (principal) | provado (principal e subrelatório) |  |
| 44 | rotulo | sim | aprovado | Conta Contábil : {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | Cuenta Contable : {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | 2 (principal) | provado (principal e subrelatório) |  |
| 45 | rotulo | sim | aprovado | Conta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} | Cuenta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} | 1 (principal) | provado (principal e subrelatório) |  |
| 46 | rotulo | sim | aprovado | Conta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} [Classificação: {extrato_caixa.conta_contabil_classificacao}] | Cuenta: {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} [Clasificación: {extrato_caixa.conta_contabil_classificacao}] | 1 (principal) | provado (principal e subrelatório) |  |
| 47 | rotulo | sim | aprovado | Contas: {lancamentos.conta_contabil_classificacao} - {lancamentos.conta_contabil_nome} | Cuentas: {lancamentos.conta_contabil_classificacao} - {lancamentos.conta_contabil_nome} | 1 (principal) | provado (principal e subrelatório) |  |
| 48 | rotulo | sim | aprovado | COR | COLOR | 4 (sub) | provado (principal e subrelatório) |  |
| 49 | manter | nao F | manter | CPF/CNPJ | (igual) | 3 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 50 | rotulo | sim | aprovado | Custo | Costo | 2 (principal,sub) | provado (principal e subrelatório) |  |
| 51 | rotulo | nao | igual | Cód. | (igual) | 3 (sub) | provado (principal e subrelatório) |  |
| 52 | rotulo | nao | igual | Código | (igual) | 5 (principal) | provado (principal e subrelatório) |  |
| 53 | rotulo | nao | igual | CÓDIGO | (igual) | 2 (sub) | provado (principal e subrelatório) |  |
| 54 | rotulo | sim | aprovado | Código - Grupo Conta Contabil | Código - Grupo de Cuenta Contable | 1 (principal) | provado (principal e subrelatório) |  |
| 55 | titulo | sim | aprovado | DADOS DO CLIENTE | DATOS DEL CLIENTE | 3 (principal) | provado (principal e subrelatório) |  |
| 56 | titulo | sim | aprovado | DADOS DO VEÍCULO | DATOS DEL VEHÍCULO | 4 (sub) | provado (principal e subrelatório) |  |
| 57 | rotulo | sim | aprovado | Data | Fecha | 1 (principal) | provado (principal e subrelatório) |  |
| 58 | rotulo | sim | aprovado | DATA | FECHA | 1 (principal) | provado (principal e subrelatório) |  |
| 59 | rotulo | sim | aprovado | DATA APROVAÇÃO | FECHA DE APROBACIÓN | 1 (principal) | provado (principal e subrelatório) |  |
| 60 | rotulo | sim | aprovado | Data De Emissão: | Fecha de Emisión: | 2 (principal) | provado (principal e subrelatório) |  |
| 61 | rotulo | sim | aprovado | Data e hora da impressão: PrintDate - PrintTime - Undercar Tecnologia | Fecha y hora de impresión: PrintDate - PrintTime - Undercar Tecnologia | 18 (principal) | provado (principal e subrelatório) |  |
| 62 | parametro | sim | aprovado | Data Final: | Fecha Final: | 11 (principal) | provado (principal e subrelatório) |  |
| 63 | parametro | sim | aprovado | Data final: {@DataFim} | Fecha final: {@DataFim} | 18 (principal) | provado (principal e subrelatório) |  |
| 64 | parametro | sim | aprovado | Data Inicial: | Fecha Inicial: | 11 (principal) | provado (principal e subrelatório) |  |
| 65 | parametro | sim | aprovado | Data inicial: {@DataInicio} | Fecha inicial: {@DataInicio} | 18 (principal) | provado (principal e subrelatório) |  |
| 66 | rotulo | sim | aprovado | DEFEITOS: {documento_manutencao.defeitos_apontados} | DEFECTOS: {documento_manutencao.defeitos_apontados} | 3 (sub) | provado (principal e subrelatório) |  |
| 67 | rotulo | sim | aprovado | DEFEITOS: {objeto_manutencao.defeitos_apontados} | DEFECTOS: {objeto_manutencao.defeitos_apontados} | 1 (sub) | provado (principal e subrelatório) |  |
| 68 | rotulo | nao | igual | DESC DOC | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 69 | rotulo | sim | aprovado | DESC GERAL | DESC GENERAL | 18 (sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 70 | rotulo | sim | aprovado | DESC ITEM | DESC ÍTEM | 18 (principal,sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 71 | rotulo | nao | igual | DESC. | (igual) | 19 (principal,sub) | provado (principal e subrelatório) |  |
| 72 | rotulo | nao | igual | DESC. DOC | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 73 | rotulo | nao | igual | DESC. DOC. | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 74 | rotulo | sim | aprovado | DESC. ITEM | DESC. ÍTEM | 18 (principal,sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 75 | rotulo | sim | aprovado | Desconto | Descuento | 2 (principal,sub) | provado (principal e subrelatório) |  |
| 76 | rotulo | sim | aprovado | Descrição | Descripción | 1 (principal) | provado (principal e subrelatório) |  |
| 77 | rotulo | nao | igual | DOC. | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 78 | legenda | nao | igual | DOC. = Documento | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 79 | legenda | sim | aprovado | DOC. = Documento V.C.U. = Valor Custo Unitário V.C.T. = Valor Custo Total | DOC. = Documento V.C.U. = Valor Costo Unitario V.C.T. = Valor Costo Total | 1 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 80 | rotulo | nao | igual | Documento | (igual) | 5 (principal) | provado (principal e subrelatório) |  |
| 81 | rotulo | nao | igual | DOCUMENTO | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 82 | rotulo | nao | igual | E-mail: {documento.empresa_email} | (igual) | 4 (principal) | provado (principal e subrelatório) |  |
| 83 | rotulo | nao | igual | EMAIL | (igual) | 3 (principal) | provado (principal e subrelatório) |  |
| 84 | rotulo | sim | aprovado | Emissão | Emisión | 4 (principal) | provado (principal e subrelatório) |  |
| 85 | rotulo | sim | aprovado | EMISSÃO | EMISIÓN | 3 (principal) | provado (principal e subrelatório) |  |
| 86 | rotulo | nao | igual | Emp | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 87 | rotulo | nao | igual | EMP | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 88 | rotulo | nao | igual | Emp. | (igual) | 3 (principal) | provado (principal e subrelatório) |  |
| 89 | rotulo | sim | aprovado | ENDEREÇO | DIRECCIÓN | 3 (principal) | provado (principal e subrelatório) |  |
| 90 | rotulo | sim | aprovado | Endereço: | Dirección: | 2 (principal) | provado (principal e subrelatório) |  |
| 91 | rotulo | sim | aprovado | Endereço: {documento.empresa_endereco_logradouro}, {documento.empresa_endereco_numero} {documento.empresa_endereco_complemento} | Dirección: {documento.empresa_endereco_logradouro}, {documento.empresa_endereco_numero} {documento.empresa_endereco_complemento} | 3 (principal) | provado (principal e subrelatório) |  |
| 92 | rotulo | sim | aprovado | Endereço: {documento.empresa_logradouro}, {documento.empresa_numero}, {documento.empresa_complemento} | Dirección: {documento.empresa_logradouro}, {documento.empresa_numero}, {documento.empresa_complemento} | 1 (principal) | provado (principal e subrelatório) |  |
| 93 | rotulo | sim | aprovado | Endereço: {documento.empresa_logradouro}, {documento.empresa_numero}, {documento.empresa_letra}, {documento.empresa_complemento} - Bairro: {documento.empresa_bairro} | Dirección: {documento.empresa_logradouro}, {documento.empresa_numero}, {documento.empresa_letra}, {documento.empresa_complemento} - Barrio: {documento.empresa_bairro} | 1 (principal) | provado (principal e subrelatório) |  |
| 94 | rotulo | sim | aprovado | Endereço: {documento.pessoa_logradouro}, {documento.pessoa_numero}, {documento.pessoa_letra}, {documento.pessoa_complemento} - Bairro: {documento.pessoa_bairro} | Dirección: {documento.pessoa_logradouro}, {documento.pessoa_numero}, {documento.pessoa_letra}, {documento.pessoa_complemento} - Barrio: {documento.pessoa_bairro} | 2 (principal) | provado (principal e subrelatório) |  |
| 95 | rotulo | sim | aprovado | Estoque Atual | Stock Actual | 1 (principal) | provado (principal e subrelatório) |  |
| 96 | rotulo | sim | aprovado | Família: {estoque.familia_id} - {estoque.familia_nome} | Familia: {estoque.familia_id} - {estoque.familia_nome} | 1 (principal) | provado (principal e subrelatório) |  |
| 97 | titulo | sim | aprovado | Faturamento de Produtos | Facturación de Productos | 18 (principal) | provado (principal e subrelatório) |  |
| 98 | titulo | sim | aprovado | Faturamento de Serviços | Facturación de Servicios | 18 (principal) | provado (principal e subrelatório) |  |
| 99 | titulo | sim | aprovado | Faturamento Geral Líquido | Facturación General Neta | 18 (principal) | provado (principal e subrelatório) |  |
| 100 | titulo | sim | aprovado | Faturamento Total Bruto | Facturación Total Bruta | 18 (principal) | provado (principal e subrelatório) |  |
| 101 | titulo | sim | aprovado | Faturamento Total Bruto (veículos) | Facturación Total Bruta (vehículos) | 18 (principal) | provado (principal e subrelatório) |  |
| 102 | rotulo | sim | aprovado | FECHAMENTO | CIERRE | 2 (principal) | provado (principal e subrelatório) | FECHAMENTO: CIERRE proposto; ver também Agrupado/Fechado (status do documento). D-15: aprovado. |
| 103 | titulo | nao | igual | Filtros Utilizados | (igual) | 10 (principal) | provado (principal e subrelatório) | Igual em espanhol; sem traducao. |
| 104 | titulo | sim | aprovado | GARANTIA | GARANTÍA | 2 (principal) | provado (principal e subrelatório) |  |
| 105 | rotulo | sim | aprovado | Histórico | Historial | 1 (principal) | provado (principal e subrelatório) |  |
| 106 | rotulo | nao | igual | ID | (igual) | 19 (sub) | provado (principal e subrelatório) |  |
| 107 | manter | nao F | manter | INSCRIÇÃO ESTADUAL | (igual) | 3 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 108 | titulo | sim | aprovado | ITENS/SERVIÇOS NÃO APROVADOS | ÍTEMS/SERVICIOS NO APROBADOS | 2 (sub) | provado (principal e subrelatório) |  |
| 109 | rotulo | nao | igual | KM | (igual) | 4 (sub) | provado (principal e subrelatório) |  |
| 110 | rotulo | sim | aprovado | L.B. % | B.B. % | 19 (principal,sub) | provado (principal e subrelatório) | Rodada 2: sigla aprovada (B.B. / V.V.N. / Media Por Vehículo). Rodada 3: L.B. -> B.B. (Beneficio Bruto), D-18 revisada. |
| 111 | rotulo | sim D | aprovado | L.B.$ | B.B.$ | 19 (principal,sub) | provado (principal e subrelatório) | Sigla L.B.$ (Lucro Bruto) (historico: proposta inicial Ganancia; decisao final: Beneficio Bruto, B.B.). Rodada 2: sigla aprovada (B.B. / V.V.N. / Media Por Vehículo). Rodada 3: L.B. -> B.B. (Beneficio |
| 112 | legenda | sim | aprovado | L.B.$ = Lucro Bruto Valor DESC. = Desconto V.V.U. = Valor Venda Unitario | B.B.$ = Beneficio Bruto Valor DESC. = Descuento V.V.U. = Valor Venta Unitario | 19 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 113 | rotulo | sim | aprovado | Lancto. | Asto. | 2 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 114 | rotulo | sim | aprovado | LAUDO: {documento_manutencao.diagnostico} | DIAGNÓSTICO: {documento_manutencao.diagnostico} | 3 (sub) | provado (principal e subrelatório) | "Laudo": DIAGNÓSTICO proposto; alternativa "Informe técnico". D-15: aprovado. |
| 115 | rotulo | sim | aprovado | LAUDO: {objeto_manutencao.diagnostico} | DIAGNÓSTICO: {objeto_manutencao.diagnostico} | 1 (sub) | provado (principal e subrelatório) | "Laudo": DIAGNÓSTICO proposto; alternativa "Informe técnico". D-15: aprovado. |
| 116 | rotulo | sim | aprovado | Lcto. | Asto. | 2 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 117 | rotulo | sim | aprovado | Liquido | Neto | 2 (principal,sub) | provado (principal e subrelatório) |  |
| 118 | titulo | sim | aprovado | Lucratividade | Rentabilidad | 18 (principal) | provado (principal e subrelatório) |  |
| 119 | titulo | sim | aprovado | Lucratividade (veículos) | Rentabilidad (vehículos) | 18 (principal) | provado (principal e subrelatório) |  |
| 120 | rotulo | sim | aprovado | Lucratividade: | Rentabilidad: | 19 (principal,sub) | provado (principal e subrelatório) |  |
| 121 | rotulo | nao | igual | M.P.V | (igual) | 19 (sub) | provado (principal e subrelatório) | Legenda proposta: Promedio por Vehículo (vem das frases V.P.V. = ... M.P.V. = ...). Rodada 2: sigla aprovada (B.B. / V.V.N. / Media Por Vehículo). |
| 122 | rotulo | nao | igual | MARCA | (igual) | 3 (sub) | provado (principal e subrelatório) |  |
| 123 | rotulo | nao D | igual | Marca Marca | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 124 | rotulo | nao | igual | Modelo: {objeto_manutencao.modelo} | (igual) | 1 (sub) | provado (principal e subrelatório) |  |
| 125 | rotulo | sim F | aprovado | MUNICIPIO | CIUDAD | 3 (principal) | provado (principal e subrelatório) | Revisor: "Localidad" tem outro sentido; "Municipio" existe no Uruguai. Proposta CIUDAD, coerente com os rotulos Ciudad (D-12). D-03/D-12: aprovado pelo usuário. |
| 126 | rotulo | sim | aprovado | NOME / RAZÃO SOCIAL | NOMBRE / RAZÓN SOCIAL | 3 (principal) | provado (principal e subrelatório) |  |
| 127 | rotulo | nao | igual | N°{@NumeroDocumento} | (igual) | 2 (principal) | provado (principal e subrelatório) | Preserva o caractere original (o/grau) do rotulo. |
| 128 | rotulo | nao | igual | Nº {@NumeroDocumento} | (igual) | 2 (principal) | provado (principal e subrelatório) | Preserva o caractere original (o/grau) do rotulo. |
| 129 | rotulo | sim | aprovado | Número(s) de Série: | Número(s) de Serie: | 1 (sub) | provado (principal e subrelatório) |  |
| 130 | rotulo | sim | aprovado | Objeto de Manutenção: | Objeto de Mantenimiento: | 1 (sub) | provado (principal e subrelatório) |  |
| 131 | titulo | sim | aprovado | OBSERVAÇÕES | OBSERVACIONES | 4 (principal) | provado (principal e subrelatório) |  |
| 132 | rotulo | sim | aprovado | Observações: | Observaciones: | 1 (principal) | provado (principal e subrelatório) |  |
| 133 | rotulo | sim | aprovado | OBSERVAÇÕES: {documento_manutencao.observacoes} | OBSERVACIONES: {documento_manutencao.observacoes} | 3 (sub) | provado (principal e subrelatório) |  |
| 134 | rotulo | sim | aprovado | Observações: {objeto_manutencao.observacoes} | Observaciones: {objeto_manutencao.observacoes} | 1 (sub) | provado (principal e subrelatório) |  |
| 135 | rotulo | sim | aprovado | OBSERVAÇÕES: {objeto_manutencao.observacoes} | OBSERVACIONES: {objeto_manutencao.observacoes} | 1 (sub) | provado (principal e subrelatório) |  |
| 136 | titulo | sim | aprovado | ORDEM DE SERVIÇO | ORDEN DE SERVICIO | 3 (principal) | provado (principal e subrelatório) |  |
| 137 | titulo | sim | aprovado | ORDEM DE SERVIÇO: {@NumeroDocumento} | ORDEN DE SERVICIO: {@NumeroDocumento} | 1 (principal) | provado (principal e subrelatório) |  |
| 138 | rotulo | sim | aprovado | Ordem de Serviço: {documento.id} - Cliente: {documento.cliente_id} - {documento.cliente_razao_social} Telefone: {@Telefones} Placa: {documento.veiculo_placa} Marca/Modelo: {documento.veiculo_nome} Ano: {documento.veiculo_ano_fabricacao}/{documento.veiculo_ano_modelo} | Orden de Servicio: {documento.id} - Cliente: {documento.cliente_id} - {documento.cliente_razao_social} Teléfono: {@Telefones} Matrícula: {documento.veiculo_placa} Marca/Modelo: {documento.veiculo_nome} Año: {documento.veiculo_ano_fabricacao}/{documento.veiculo_ano_modelo} | 18 (principal) | provado (principal e subrelatório) |  |
| 139 | titulo | sim | aprovado | ORÇAMENTO | PRESUPUESTO | 1 (principal) | provado (principal e subrelatório) |  |
| 140 | rotulo | nao | igual | OS | (igual) | 18 (principal) | provado (principal e subrelatório) |  |
| 141 | legenda | sim | aprovado | OS. = Ordem de Serviço V.C.U. = Valor Custo Unitário V.C.T. = Valor Custo Total | OS. = Orden de Servicio V.C.U. = Valor Costo Unitario V.C.T. = Valor Costo Total | 18 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 142 | rotulo | sim | aprovado | Pagamento | Pago | 2 (principal) | provado (principal e subrelatório) |  |
| 143 | manter | nao | manter | PageNumber de TotalPageCount | (igual) | 11 (principal) | - |  |
| 144 | rotulo | sim | aprovado | PARCELA | CUOTA | 3 (sub) | provado (principal e subrelatório) |  |
| 145 | titulo | sim | aprovado | PARCELAS FINANCEIRAS | CUOTAS FINANCIERAS | 3 (sub) | provado (principal e subrelatório) |  |
| 146 | rotulo | sim | aprovado | PESSOA | PERSONA | 1 (principal) | provado (principal e subrelatório) |  |
| 147 | rotulo | sim | aprovado | Pessoa | Persona | 4 (principal) | provado (principal e subrelatório) |  |
| 148 | rotulo | sim | aprovado | Pessoa: {documento.pessoa_id} - {documento.pessoa_fantasia} | Persona: {documento.pessoa_id} - {documento.pessoa_fantasia} | 1 (principal) | provado (principal e subrelatório) |  |
| 149 | rotulo | sim | aprovado | PLACA | MATRÍCULA | 22 (principal,sub) | provado (principal e subrelatório) |  |
| 150 | rotulo | sim | aprovado | Placa: {objeto_manutencao.placa} | Matrícula: {objeto_manutencao.placa} | 1 (sub) | provado (principal e subrelatório) |  |
| 151 | rotulo | sim | aprovado | Plano de Contas: {lancamentos.operacao_financeira_classificacao} - {lancamentos.operacao_financeira_nome} | Plan de Cuentas: {lancamentos.operacao_financeira_classificacao} - {lancamentos.operacao_financeira_nome} | 1 (principal) | provado (principal e subrelatório) |  |
| 152 | rotulo | sim | aprovado | Prezado cliente, informamos que as peças aplicadas em seu veículo quando fornecidas pela nossa empresa serão dadas as garantias de fábrica. Peças adquiridas em concessionárias tem garantia de 3 meses (vide manual de garantia). Não será dado garantia nos serviços executados quando as peças aplicadas forem fornecidas pelo cliente. A garantia se estende somente para as peças trocadas nesta ordem de serviço, ficando as demais em observação. Entende-se por garantia de fábrica o prazo de validade da peça aplicada que se inicia a partir da data de sua aplicação, ou a quilometragem máxima garantida pelo fabricante ou a que ocorrer primeiro. | Estimado cliente, le informamos que los repuestos aplicados en su vehículo, cuando son suministrados por nuestra empresa, cuentan con garantía de fábrica. Los repuestos adquiridos en concesionarias tienen garantía de 3 meses (ver manual de garantía). No se otorgará garantía en los servicios realizados cuando los repuestos aplicados sean suministrados por el cliente. La garantía se extiende únicamente a los repuestos cambiados en esta orden de servicio, quedando los demás en observación. Se entiende por garantía de fábrica el plazo de validez del repuesto aplicado, que comienza a partir de la fecha de su aplicación, o el kilometraje máximo garantizado por el fabricante, lo que ocurra primero. | 2 (principal) | provado (principal e subrelatório) | Texto de garantia: revisar juridicamente antes de aprovar. Rodada 5: aprovado. |
| 153 | rotulo | sim | aprovado | Preço de Custo | Precio de Costo | 1 (principal) | provado (principal e subrelatório) |  |
| 154 | rotulo | sim | aprovado | Preço de Venda | Precio de Venta | 1 (principal) | provado (principal e subrelatório) |  |
| 155 | manter | nao | manter | PrintDate - PrintTime | (igual) | 11 (principal) | - |  |
| 156 | manter | nao | manter | PrintDate - PrintTime - Undercar Tecnologia | (igual) | 5 (principal) | - |  |
| 157 | rotulo | sim | aprovado | PRODUTO | PRODUCTO | 22 (principal,sub) | provado (principal e subrelatório) |  |
| 158 | rotulo | sim | aprovado | Produto | Producto | 3 (sub) | provado (principal e subrelatório) |  |
| 159 | rotulo | sim | aprovado | Produto/Serviço | Producto/Servicio | 4 (principal) | provado (principal e subrelatório) |  |
| 160 | titulo | sim | aprovado | PRODUTOS | PRODUCTOS | 5 (sub) | provado (principal e subrelatório) |  |
| 161 | rotulo | nao | igual | Página: | (igual) | 11 (principal) | provado (principal e subrelatório) | Igual em espanhol; sem traducao. |
| 162 | rotulo | nao | igual | Página:PageNumber de TotalPageCount | (igual) | 18 (principal) | provado (principal e subrelatório) | Igual em espanhol; sem traducao. |
| 163 | rotulo | sim | aprovado | Q.D.S | C.D.S | 19 (sub) | provado (principal e subrelatório) | Sigla Q.D.S. (Qtde Doc. Por Situacao) proposta como C.D.S.; a legenda no relatorio traz a mesma troca. Rodada 5: aprovado. |
| 164 | rotulo | sim | aprovado | Q.V.A | C.V.A | 19 (sub) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Sigla Q.V.A. proposta como C.V.A. Rodada 5: aprovado. |
| 165 | legenda | sim | aprovado | Q.V.A. = Qtde Venda Por Atendente | C.V.A. = Cant. Venta Por Asesor | 1 (principal) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Rodada 5: aprovado. |
| 166 | rotulo | sim | aprovado | QTD | CANT | 3 (sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 167 | rotulo | sim | aprovado | QTD. | CANT. | 20 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 168 | rotulo | sim | aprovado | Qtde. | Cant. | 2 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 169 | rotulo | sim | aprovado | QUANTIDADE | CANTIDAD | 2 (sub) | provado (principal e subrelatório) |  |
| 170 | rotulo | sim | aprovado | Quantidade | Cantidad | 3 (sub) | provado (principal e subrelatório) |  |
| 171 | rotulo | sim | aprovado | Quantidade de atendimentos | Cantidad de atenciones | 18 (principal) | provado (principal e subrelatório) |  |
| 172 | rotulo | sim | aprovado | Quantidade de veículos atendidos | Cantidad de vehículos atendidos | 18 (principal) | provado (principal e subrelatório) |  |
| 173 | rotulo | sim | aprovado | Refer.fabricante Refer.fabricante Marca | Ref. fabricante Ref. fabricante Marca | 1 (principal) | provado (principal e subrelatório) | Provavel uma linha de cabecalhos de varias colunas num so objeto; confirmar com dado real. Rodada 5: aprovado. |
| 174 | titulo | sim | aprovado | Relatório Completo/Detalhado | Informe Completo/Detallado | 20 (principal) | provado (principal e subrelatório) |  |
| 175 | titulo | sim | aprovado | Relatório de Ordem de Serviço Agrupado por Cliente | Informe de Orden de Servicio Agrupado por Cliente | 1 (principal) | provado (principal e subrelatório) |  |
| 176 | titulo | sim | aprovado | Relatório de Ordem de Serviço Agrupado por Documento | Informe de Orden de Servicio Agrupado por Documento | 18 (principal) | provado (principal e subrelatório) |  |
| 177 | titulo | sim | aprovado | Relatório de Pedido Agrupado por Cliente | Informe de Pedido Agrupado por Cliente | 1 (principal) | provado (principal e subrelatório) |  |
| 178 | titulo | sim | aprovado | Relatório Simplificado/Resumido | Informe Simplificado/Resumido | 28 (principal) | provado (principal e subrelatório) |  |
| 179 | titulo | sim | aprovado | RESUMO | RESUMEN | 3 (principal) | provado (principal e subrelatório) |  |
| 180 | titulo | sim | aprovado | RESUMO CONDIÇÃO DE PAGAMENTO | RESUMEN CONDICIÓN DE PAGO | 19 (sub) | provado (principal e subrelatório) |  |
| 181 | titulo | sim | aprovado | RESUMO GERAL | RESUMEN GENERAL | 21 (sub) | provado (principal e subrelatório) |  |
| 182 | titulo | sim | aprovado | RESUMO POR ATENDENTES | RESUMEN POR ASESORES | 1 (sub) | provado (principal e subrelatório) | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). D-07: Atendente = Asesor (aprovado). |
| 183 | titulo | sim | aprovado | RESUMO POR OS COM VEICULO | RESUMEN POR OS CON VEHÍCULO | 18 (principal) | provado (principal e subrelatório) |  |
| 184 | titulo | sim | aprovado | RESUMO POR SITUAÇÃO | RESUMEN POR SITUACIÓN | 19 (sub) | provado (principal e subrelatório) |  |
| 185 | titulo | sim | aprovado | RESUMO POR VENDEDOR DA O.S. | RESUMEN POR VENDEDOR DE LA O.S. | 18 (sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 186 | titulo | sim | aprovado | RESUMO TOTAL POR DOCUMENTOS (OS) | RESUMEN TOTAL POR DOCUMENTOS (OS) | 18 (principal) | provado (principal e subrelatório) |  |
| 187 | rotulo | sim | aprovado | Rodapé do Veiculo manutenção | Pie del Vehículo mantenimiento | 18 (sub) | provado (principal e subrelatório) | Pode ser nome interno de secao; se estiver impresso, traduzir; se for oculto, nao traduzir. D-22: traduzir; confirmar na renderização do lote. |
| 188 | rotulo | nao | igual | Saldo | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 189 | rotulo | nao | igual | Saldo Acumulado | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 190 | rotulo | nao | igual | SALDO ACUMULADO | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 191 | rotulo | nao | igual | Saldo Anterior | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 192 | rotulo | nao | igual | Saldo Anterior : | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 193 | rotulo | nao | igual | SALDO FINAL : | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 194 | rotulo | nao | igual | SALDO INICIAL : | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 195 | rotulo | sim | aprovado | SERVICO | SERVICIO | 2 (sub) | provado (principal e subrelatório) |  |
| 196 | rotulo | sim | aprovado | SERVIÇO | SERVICIO | 2 (sub) | provado (principal e subrelatório) |  |
| 197 | rotulo | sim | aprovado | Serviço | Servicio | 1 (sub) | provado (principal e subrelatório) |  |
| 198 | rotulo | sim | aprovado | SERVIÇOS | SERVICIOS | 5 (sub) | provado (principal e subrelatório) |  |
| 199 | rotulo | sim | aprovado | Site: {documento.empresa_site} | Sitio web: {documento.empresa_site} | 1 (principal) | provado (principal e subrelatório) |  |
| 200 | rotulo | sim | aprovado | SITUAÇÃO | SITUACIÓN | 19 (sub) | provado (principal e subrelatório) |  |
| 201 | rotulo | nao | igual | Subtotal [{extrato_caixa.data_movimentacao}]: | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 202 | rotulo | sim | aprovado | Subtotal Ordem de Serviço: {documento.id} | Subtotal Orden de Servicio: {documento.id} | 18 (principal) | provado (principal e subrelatório) |  |
| 203 | rotulo | nao | igual | Subtotal {documento.cliente_razao_social}: | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 204 | rotulo | sim | aprovado | TELEFONE | TELÉFONO | 3 (principal) | provado (principal e subrelatório) |  |
| 205 | rotulo | sim | aprovado | Telefone: | Teléfono: | 2 (principal) | provado (principal e subrelatório) |  |
| 206 | rotulo | sim | aprovado | Telefone: {@MascaraTelefoneEmpresa} | Teléfono: {@MascaraTelefoneEmpresa} | 1 (principal) | provado (principal e subrelatório) |  |
| 207 | rotulo | sim | aprovado | Telefone: {@MascaraTelefonePessoa} Telefone Celular: {@MascaraCelularPessoa} | Teléfono: {@MascaraTelefonePessoa} Teléfono Celular: {@MascaraCelularPessoa} | 1 (principal) | provado (principal e subrelatório) |  |
| 208 | rotulo | sim | aprovado | Telefone: {@MascaraTelefonePessoa} Telefone Celular: {@MascaraCelularPessoa} E-mail: {documento.pessoa_email} | Teléfono: {@MascaraTelefonePessoa} Teléfono Celular: {@MascaraCelularPessoa} E-mail: {documento.pessoa_email} | 1 (principal) | provado (principal e subrelatório) |  |
| 209 | rotulo | sim | aprovado | Telefone: {documento.empresa_celular} | Teléfono: {documento.empresa_celular} | 1 (principal) | provado (principal e subrelatório) |  |
| 210 | rotulo | sim | aprovado | Telefone: {documento.empresa_telefone} {documento.empresa_telefone_adicional} {documento.empresa_telefone_extra} | Teléfono: {documento.empresa_telefone} {documento.empresa_telefone_adicional} {documento.empresa_telefone_extra} | 3 (principal) | provado (principal e subrelatório) |  |
| 211 | rotulo | sim | aprovado | Telefone: {documento.pessoa_telefone} - Telefone Celular: {documento.pessoa_celular} | Teléfono: {documento.pessoa_telefone} - Teléfono Celular: {documento.pessoa_celular} | 1 (principal) | provado (principal e subrelatório) |  |
| 212 | rotulo | sim | aprovado | Ticket Médio P/Lucro: | Ticket Promedio P/Beneficio: | 19 (sub) | provado (principal e subrelatório) | "P/" e "S/": proposta manter as abreviaturas P/ e S/ (para/sobre). Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 213 | rotulo | sim | aprovado | Ticket Médio S/Lucro: | Ticket Promedio S/Beneficio: | 1 (principal) | provado (principal e subrelatório) | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 214 | rotulo | sim | aprovado | Ticket Médio S/Venda: | Ticket Promedio S/Venta: | 19 (principal,sub) | provado (principal e subrelatório) |  |
| 215 | rotulo | sim | aprovado | Ticket médio sobre lucro (OS) | Ticket promedio sobre beneficio (OS) | 18 (principal) | provado (principal e subrelatório) | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 216 | rotulo | sim | aprovado | Ticket médio sobre lucro (veículos) | Ticket promedio sobre beneficio (vehículos) | 18 (principal) | provado (principal e subrelatório) | Rodada 3: D-18 revisada (Beneficio Bruto / Beneficio), aprovado. |
| 217 | rotulo | sim | aprovado | Ticket médio sobre venda (OS) | Ticket promedio sobre venta (OS) | 18 (principal) | provado (principal e subrelatório) |  |
| 218 | rotulo | sim | aprovado | Ticket médio sobre venda (veículos) | Ticket promedio sobre venta (vehículos) | 18 (principal) | provado (principal e subrelatório) |  |
| 219 | rotulo | nao | igual | Tipo | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 220 | rotulo | sim | aprovado | Tipo atendimento: {documento.tipo_atendimento_descricao} | Tipo de atención: {documento.tipo_atendimento_descricao} | 2 (principal) | provado (principal e subrelatório) |  |
| 221 | rotulo | sim | aprovado | Totais : | Totales : | 1 (principal) | provado (principal e subrelatório) |  |
| 222 | rotulo | nao | igual | Total de Pedidos: | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 223 | rotulo | sim | aprovado | TOTAL DE VEICULOS | TOTAL DE VEHÍCULOS | 1 (principal) | provado (principal e subrelatório) |  |
| 224 | rotulo | sim | aprovado | Total descontos | Total descuentos | 18 (principal) | provado (principal e subrelatório) |  |
| 225 | rotulo | sim | aprovado | TOTAL DESCONTOS GERAL: | TOTAL GENERAL DE DESCUENTOS: | 3 (principal) | provado (principal e subrelatório) |  |
| 226 | rotulo | sim | aprovado | Total Descontos: | Total Descuentos: | 1 (principal) | provado (principal e subrelatório) |  |
| 227 | rotulo | sim | aprovado | TOTAL DESCONTOS: {documento.valor_total_geral_desconto} | TOTAL DESCUENTOS: {documento.valor_total_geral_desconto} | 1 (principal) | provado (principal e subrelatório) |  |
| 228 | rotulo | sim | aprovado | TOTAL GERAL | TOTAL GENERAL | 3 (principal) | provado (principal e subrelatório) |  |
| 229 | rotulo | sim | aprovado | Total Geral - | Total General - | 1 (principal) | provado (principal e subrelatório) |  |
| 230 | rotulo | sim | aprovado | Total Geral : | Total General : | 4 (principal) | provado (principal e subrelatório) |  |
| 231 | rotulo | sim | aprovado | Total Geral Bruto: | Total General Bruto: | 1 (principal) | provado (principal e subrelatório) |  |
| 232 | rotulo | sim | aprovado | Total Geral Liquido: | Total General Neto: | 1 (principal) | provado (principal e subrelatório) |  |
| 233 | rotulo | sim | aprovado | Total Geral: | Total General: | 2 (principal) | provado (principal e subrelatório) |  |
| 234 | rotulo | sim | aprovado | TOTAL GERAL: {documento.valor_total_geral} | TOTAL GENERAL: {documento.valor_total_geral} | 1 (principal) | provado (principal e subrelatório) |  |
| 235 | rotulo | sim | aprovado | TOTAL ORÇADO | TOTAL PRESUPUESTADO | 1 (principal) | provado (principal e subrelatório) |  |
| 236 | rotulo | nao | igual | Total Por Cliente [ {documento.cliente_razao_social} ] : | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 237 | rotulo | sim | aprovado | Total Por Conta Contábil [ {lancamentos.conta_contabil_nome} ] : | Total Por Cuenta Contable [ {lancamentos.conta_contabil_nome} ] : | 2 (principal) | provado (principal e subrelatório) |  |
| 238 | rotulo | sim | aprovado | Total Por Família [ {estoque.familia_nome} ] : | Total Por Familia [ {estoque.familia_nome} ] : | 1 (principal) | provado (principal e subrelatório) |  |
| 239 | rotulo | sim | aprovado | Total Por Pessoa [ {documento.pessoa_fantasia} ] : | Total Por Persona [ {documento.pessoa_fantasia} ] : | 1 (principal) | provado (principal e subrelatório) |  |
| 240 | rotulo | sim | aprovado | TOTAL PRODUTOS | TOTAL PRODUCTOS | 3 (principal) | provado (principal e subrelatório) |  |
| 241 | rotulo | sim | aprovado | Total Produtos: | Total Productos: | 1 (principal) | provado (principal e subrelatório) |  |
| 242 | rotulo | sim | aprovado | TOTAL PRODUTOS: {documento.valor_total_geral_produtos} | TOTAL PRODUCTOS: {documento.valor_total_geral_produtos} | 1 (principal) | provado (principal e subrelatório) |  |
| 243 | rotulo | sim | aprovado | TOTAL SERVIÇOS | TOTAL SERVICIOS | 3 (principal) | provado (principal e subrelatório) |  |
| 244 | rotulo | sim | aprovado | Total Serviços: | Total Servicios: | 1 (principal) | provado (principal e subrelatório) |  |
| 245 | rotulo | sim | aprovado | TOTAL SERVIÇOS: {documento.valor_total_geral_servicos} | TOTAL SERVICIOS: {documento.valor_total_geral_servicos} | 1 (principal) | provado (principal e subrelatório) |  |
| 246 | rotulo | sim | aprovado | Total Vendas Orçadas: | Total Ventas Presupuestadas: | 1 (principal) | provado (principal e subrelatório) |  |
| 247 | rotulo | sim | aprovado | Total Vendas: | Total Ventas: | 19 (sub) | provado (principal e subrelatório) |  |
| 248 | rotulo | nao | igual | Total Vendedor [ {comissoes.funcionario_razao_social} ]: | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 249 | rotulo | sim | aprovado | Total Veículos: | Total Vehículos: | 19 (sub) | provado (principal e subrelatório) |  |
| 250 | rotulo | nao | igual | Total: {comissoes.funcionario_id} - {comissoes.funcionario_razao_social} | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 251 | titulo | sim | aprovado | TOTALIZADORES | TOTALES | 18 (principal,sub) | provado (principal e subrelatório) |  |
| 252 | rotulo | sim | aprovado | Totalizadores: | Totales: | 20 (principal,sub) | provado (principal e subrelatório) |  |
| 253 | rotulo | sim F | aprovado | UF | Dpto. | 3 (principal) | provado (principal e subrelatório) | UF (estado) = departamento no Uruguai (Dpto.). D-03/D-12: aprovado pelo usuário. |
| 254 | manter | nao | manter | Undercar Tecnologia | (igual) | 1 (principal) | - |  |
| 255 | rotulo | sim | aprovado | Unidade | Unidad | 1 (principal) | provado (principal e subrelatório) |  |
| 256 | manter | nao F | manter | V. Cofins | (igual) | 2 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 257 | manter | nao F | manter | V. Icms | (igual) | 2 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 258 | manter | nao F | manter | V. Pis | (igual) | 2 (principal) | - | D-03: manter sem tradução (rejeitado/manter); reavaliar quando o cliente confirmar como preenche o campo. |
| 259 | rotulo | nao D | igual | V.C.T. | (igual) | 19 (principal,sub) | provado (principal e subrelatório) |  |
| 260 | rotulo | nao D | igual | V.C.U. | (igual) | 19 (principal) | provado (principal e subrelatório) |  |
| 261 | rotulo | nao | igual | V.P.A | (igual) | 19 (sub) | provado (principal e subrelatório) |  |
| 262 | rotulo | nao | igual | V.P.V | (igual) | 19 (sub) | provado (principal e subrelatório) |  |
| 263 | legenda | sim | aprovado | V.P.V. = Venda Por Veiculo V.P.A. = Veiculo por Atendente M.P.V. = Media Por Veiculo | V.P.V. = Venta Por Vehículo V.P.A. = Vehículo por Asesor M.P.V. = Media Por Vehículo | 1 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 264 | rotulo | nao | igual | V.V.B. | (igual) | 18 (principal,sub) | provado (principal e subrelatório) |  |
| 265 | legenda | sim | aprovado | V.V.B. = Valor Venda Bruto V.P.A. = Veiculo por Atendente M.P.V. = Media Por Veiculo | V.V.B. = Valor Venta Bruto V.P.A. = Vehículo por Asesor M.P.V. = Media Por Vehículo | 18 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 266 | rotulo | sim | aprovado | V.V.L. | V.V.N. | 18 (principal,sub) | provado (principal e subrelatório) | V.V.L. só aparece em texto fixo (rótulo 266 e legenda 267); sigla ES V.V.N. = Valor Venta Neto. Rodada 2: sigla aprovada (B.B. / V.V.N. / Media Por Vehículo). |
| 267 | legenda | sim | aprovado | V.V.L. = Valor Venda Liquido L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. Por Situação | V.V.N. = Valor Venta Neto B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc. Por Situación | 18 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 268 | rotulo | nao | igual | V.V.T. | (igual) | 19 (principal,sub) | provado (principal e subrelatório) |  |
| 269 | legenda | sim | aprovado | V.V.T. = Valor Venda Total L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. Por Situação | V.V.T. = Valor Venta Total B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc. Por Situación | 1 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 270 | rotulo | nao | igual | V.V.U. | (igual) | 20 (principal) | provado (principal e subrelatório) |  |
| 271 | legenda | sim | aprovado | V.V.U. = Valor Venda Unitario | V.V.U. = Valor Venta Unitario | 1 (principal) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 272 | rotulo | nao | igual | VALOR | (igual) | 3 (sub) | provado (principal e subrelatório) |  |
| 273 | rotulo | sim | aprovado | Valor Comissão | Valor Comisión | 2 (principal,sub) | provado (principal e subrelatório) |  |
| 274 | rotulo | sim | aprovado | Valor Entrada | Valor de Entrada | 2 (principal) | provado (principal e subrelatório) | Contexto fluxo de caixa assumido (Extrato); confirmar. Rodada 5: aprovado. |
| 275 | rotulo | sim | aprovado | VALOR ENTRADA | VALOR DE ENTRADA | 1 (principal) | provado (principal e subrelatório) | Contexto fluxo de caixa assumido; confirmar. Rodada 5: aprovado. |
| 276 | rotulo | sim | aprovado | VALOR GERAL | VALOR GENERAL | 1 (principal) | provado (principal e subrelatório) | Revisor A: "GERAL" nao existe em espanhol. |
| 277 | rotulo | sim | aprovado | Valor Líquido | Valor Neto | 1 (principal) | provado (principal e subrelatório) |  |
| 278 | rotulo | nao | igual | Valor Pago | (igual) | 1 (principal) | provado (principal e subrelatório) |  |
| 279 | rotulo | sim | aprovado | Valor Saída | Valor de Salida | 2 (principal) | provado (principal e subrelatório) |  |
| 280 | rotulo | sim | aprovado | VALOR SAÍDA | VALOR DE SALIDA | 1 (principal) | provado (principal e subrelatório) |  |
| 281 | rotulo | nao | igual | VALOR TOTAL: | (igual) | 2 (sub) | provado (principal e subrelatório) |  |
| 282 | rotulo | sim | aprovado | Valor Venda | Valor Venta | 2 (principal,sub) | provado (principal e subrelatório) |  |
| 283 | rotulo | sim | aprovado | VEICULO | VEHÍCULO | 4 (sub) | provado (principal e subrelatório) |  |
| 284 | rotulo | sim | aprovado | VENCIMENTO | VENCIMIENTO | 3 (sub) | provado (principal e subrelatório) |  |
| 285 | rotulo | nao | igual | Vendedor | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 286 | rotulo | sim | aprovado | VENDEDOR DA O.S. | VENDEDOR DE LA O.S. | 18 (sub) | provado (principal e subrelatório) | Rodada 5: aprovado. |
| 287 | rotulo | nao | igual | Vendedor: {comissoes.funcionario_id} - {comissoes.funcionario_razao_social} | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 288 | rotulo | sim | aprovado | VEÍCULO - PLACA | VEHÍCULO - MATRÍCULA | 19 (sub) | provado (principal e subrelatório) |  |
| 289 | rotulo | nao | igual | VL DESC | (igual) | 3 (sub) | provado (principal e subrelatório) |  |
| 290 | rotulo | nao | igual | VL DESC. | (igual) | 2 (sub) | provado (principal e subrelatório) |  |
| 291 | rotulo | nao | igual | VL TOTAL | (igual) | 3 (sub) | provado (principal e subrelatório) |  |
| 292 | rotulo | nao | igual | VL UNIT | (igual) | 2 (sub) | provado (principal e subrelatório) |  |
| 293 | rotulo | nao | igual | VL UNIT. | (igual) | 2 (sub) | provado (principal e subrelatório) |  |
| 294 | rotulo | sim | aprovado | Vl. Comissão | Vl. Comisión | 2 (principal) | provado (principal e subrelatório) |  |
| 295 | rotulo | nao | igual | Vl. Desc. | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 296 | rotulo | sim | aprovado | Vl. Desconto | Vl. Descuento | 4 (sub) | provado (principal e subrelatório) |  |
| 297 | rotulo | sim | aprovado | VL. DESCONTO | VL. DESCUENTO | 1 (sub) | provado (principal e subrelatório) |  |
| 298 | rotulo | sim | aprovado | Vl. Juros | Vl. Intereses | 2 (principal) | provado (principal e subrelatório) |  |
| 299 | rotulo | sim | aprovado | Vl. Líquido | Vl. Neto | 2 (principal) | provado (principal e subrelatório) |  |
| 300 | rotulo | nao | igual | Vl. Multas | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 301 | rotulo | nao | igual | Vl. Total | (igual) | 7 (principal,sub) | provado (principal e subrelatório) |  |
| 302 | rotulo | nao | igual | VL. TOTAL | (igual) | 1 (sub) | provado (principal e subrelatório) |  |
| 303 | rotulo | nao | igual | Vl. Título | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 304 | rotulo | nao | igual | Vl. Unit. | (igual) | 2 (principal) | provado (principal e subrelatório) |  |
| 305 | rotulo | sim | aprovado | Vl. Unitário | Vl. Unitario | 4 (sub) | provado (principal e subrelatório) |  |
| 306 | rotulo | sim | aprovado | VL. UNITÁRIO | VL. UNITARIO | 1 (sub) | provado (principal e subrelatório) |  |
| 307 | manter | nao | manter | {@DataFim} | (igual) | 11 (principal) | - |  |
| 308 | manter | nao | manter | {@DataInicio} | (igual) | 11 (principal) | - |  |
| 309 | manter | nao | manter | {@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPessoa} | (igual) | 2 (principal) | - |  |
| 310 | rotulo | sim | aprovado | {@MascaraTelefonePessoa} Telefone Celular: {@MascaraCelularPessoa} E-mail: {documento.cliente_email} | {@MascaraTelefonePessoa} Teléfono Celular: {@MascaraCelularPessoa} E-mail: {documento.cliente_email} | 2 (principal) | provado (principal e subrelatório) |  |
| 311 | manter | nao | manter | {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPessoa} | (igual) | 2 (principal) | - |  |
| 312 | manter | nao | manter | {@Porduto/Servico} | (igual) | 1 (sub) | - |  |
| 313 | manter | nao | manter | {@RT_GeralVeiculoAtendente} | (igual) | 19 (sub) | - |  |
| 314 | manter | nao | manter | {@RT_VeiculoAtendente} | (igual) | 19 (sub) | - |  |
| 315 | manter | nao | manter | {documento.cliente_endereco_logradouro}, {documento.cliente_endereco_numero} | (igual) | 3 (principal) | - |  |
| 316 | rotulo | sim | aprovado | {documento.cliente_endereco_logradouro}, {documento.cliente_endereco_numero}, {documento.cliente_endereco_letra}, {documento.cliente_endereco_complemento} - Bairro: {documento.cliente_bairro_nome} | {documento.cliente_endereco_logradouro}, {documento.cliente_endereco_numero}, {documento.cliente_endereco_letra}, {documento.cliente_endereco_complemento} - Barrio: {documento.cliente_bairro_nome} | 2 (principal) | provado (principal e subrelatório) |  |
| 317 | rotulo | sim | aprovado | {documento.cliente_municipio_nome} / {documento.cliente_estado_uf} - CEP: {@MascaraCepPessoa} | {documento.cliente_municipio_nome} / {documento.cliente_estado_uf} - Cód. Postal: {@MascaraCepPessoa} | 2 (principal) | provado (principal e subrelatório) | D-03/D-12: aprovado pelo usuário. |
| 318 | manter | nao | manter | {documento.cliente_razao_social} | (igual) | 3 (principal) | - |  |
| 319 | manter | nao | manter | {documento.data_emissao} | (igual) | 5 (principal) | - |  |
| 320 | manter | nao | manter | {documento.data_faturamento} | (igual) | 2 (principal) | - |  |
| 321 | manter | nao | manter | {documento.empresa_fantasia} | (igual) | 4 (principal) | - |  |
| 322 | manter | nao | manter | {documento.empresa_razao_social} | (igual) | 4 (principal) | - |  |
| 323 | manter | nao | manter | {documento.veiculo_modelo} - {documento.veiculo_placa} | (igual) | 19 (sub) | - |  |
| 324 | manter | nao | manter | {documento_manutencao.ano_fabricacao}/{documento_manutencao.ano_modelo} | (igual) | 3 (sub) | - |  |
| 325 | manter | nao | manter | {documento_manutencao.marca_modelo} {documento_manutencao.modelo} | (igual) | 2 (sub) | - |  |
| 326 | rotulo | sim | aprovado | {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} [Classificação: {extrato_caixa.conta_contabil_classificacao}] | {extrato_caixa.conta_contabil_id} - {extrato_caixa.conta_contabil_nome} [Clasificación: {extrato_caixa.conta_contabil_classificacao}] | 2 (principal) | provado (principal e subrelatório) |  |
| 327 | manter | nao | manter | {lancamentos.conta_contabil_id} - {lancamentos.conta_contabil_nome} | (igual) | 1 (principal) | - |  |
| 328 | manter | nao | manter | {lancamentos.pessoa_id} - {lancamentos.pessoa_fantasia} | (igual) | 2 (principal) | - |  |
| 329 | manter | nao | manter | {objeto_manutencao.marca_nome}{objeto_manutencao.modelo} | (igual) | 1 (sub) | - |  |
| 330 | manter | nao | manter | — | (igual) | 1 (principal) | - |  |

## 2. Literais de texto em fórmulas

| Fórmula | Literal | Classe | Traduzir | Proposta ES | Dúvida | Uso (resumo) |
|---|---|---|---|---|---|---|
| {@Titulo} | Relatório Demonstração | literal_exibicao | True | Informe de Demostración | não | Exibida no cabeçalho de página (PageHeaderSection2, objetos Titulo1/Titulo2) em 17 relatórios; nenhuma fórmula ou seleção compara o resultado. O literal é só va |
| {@DataInicio} | 01/01/2015 | manter | True |  | não | Valor padrão de teste (data); exibida ao lado dos rótulos 'Data inicial:'/'Data final:' (textos com marcador {@DataInicio}/{@DataFim}); nenhuma fórmula a compar |
| {@DataFim} | 01/01/2015 | manter | True |  | não | Valor padrão de teste (data); exibida ao lado dos rótulos 'Data inicial:'/'Data final:' (textos com marcador {@DataInicio}/{@DataFim}); nenhuma fórmula a compar |
| {@NomeAplicativo} | M8 Sistemas | manter | True |  | não | Nome do aplicativo/empresa exibido em TSection3 (NomeAplicativo1) no rodapé; nenhuma fórmula o compara. Pode ser sobrescrito pelo aplicativo hospedeiro. |
| {@TipoTitulo} | NFE | literal_exibicao | False | NFE | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | CP | literal_exibicao | True | CP | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | CX | literal_exibicao | False | CX | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | CR | literal_exibicao | False | CR | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | CX | literal_exibicao | False | CX | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | IMP | literal_exibicao | True | IMP | não | Exibida na coluna estreita (largura 403 twips) do detalhe (TSection4, objeto TipoTitulo1) de ExtratoCaixaBanco e ExtratoCaixaBanco_NOVO. Nenhuma fórmula/seleção |
| {@TipoTitulo} | // saida / // entrada (comentários) | manter | False |  | não | Comentários de código dentro da fórmula; não exibidos. |
| {@Filtro} | Código Empresa: 1 | literal_exibicao | True | Código de Empresa: 1 | não | Exibida em TSection1 (Filtro1) sob o título 'Filtros Utilizados' em 15 relatórios; nenhuma fórmula a compara. Valor padrão de teste que o aplicativo hospedeiro  |
| {@NomeAplicativo} | Topcar | manter | True |  | não | Nome do aplicativo/empresa exibido em TSection3 (NomeAplicativo1) no rodapé; nenhuma fórmula o compara. Pode ser sobrescrito pelo aplicativo hospedeiro. |
| {@NumeroDocumento} | "0" | literal_logica | False |  | não | Máscara de formato numérico de totext(); usado em texto com marcador (número do documento). |
| {@DescricaoInscricao} | RG: | literal_exibicao | False | RG: | não | Prefixo do documento de identidade da pessoa; entra em texto com marcadores ('{@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPess |
| {@DescricaoInscricao} | IE: | literal_exibicao | False | IE: | não | Prefixo do documento de identidade da pessoa; entra em texto com marcadores ('{@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPess |
| {@DescricaoInscricao} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores usados só para limpar a string (Replace): lógica. |
| {@NumeroInscricao} | "" (vazio) | literal_logica | False |  | não | Valor vazio devolvido quando não há dado; o resultado é o número do RG/IE vindo do banco (texto com marcador). |
| {@NumeroInscricao} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores para Replace: lógica. |
| {@DescricaoTipoPessoa} | CPF : | literal_exibicao | False | CPF : | não | Rótulo do documento fiscal em texto com marcadores ('...{@DescricaoTipoPessoa} {@NumeroTipoPessoa}') em OrdemServico/_Ocean/Modelo2/Oficina/Orcamento; resultado |
| {@DescricaoTipoPessoa} | CNPJ : | literal_exibicao | False | CNPJ : | não | Rótulo do documento fiscal em texto com marcadores ('...{@DescricaoTipoPessoa} {@NumeroTipoPessoa}') em OrdemServico/_Ocean/Modelo2/Oficina/Orcamento; resultado |
| {@DescricaoTipoPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores para Replace: lógica. |
| {@NumeroTipoPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | True |  | não | Máscara CNPJ 00.000.000/0000-00 e CPF 000.000.000-00 aplicada a dado do banco; exibida em texto com marcador/campo do cabeçalho. Tamanho 14/11 escolhe o ramo (l |
| {@MascaraCnpjEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | True |  | não | Máscara CNPJ 00.000.000/0000-00 e CPF 000.000.000-00 aplicada a dado do banco; exibida em texto com marcador/campo do cabeçalho. Tamanho 14/11 escolhe o ramo (l |
| {@MascaraTelefoneEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCepEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCepPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraTelefonePessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCelularPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@Porduto/Servico} | PRODUTOS | literal_exibicao | True | PRODUCTOS | não | Exibida no cabeçalho de grupo (GroupHeaderSection1, objeto Text14, texto '{@Porduto/Servico}') de Orcamento; escolhida por {documento.servico}=0/1 (código do ba |
| {@Porduto/Servico} | SERVIÇOS | literal_exibicao | True | SERVICIOS | não | Exibida no cabeçalho de grupo (GroupHeaderSection1, objeto Text14, texto '{@Porduto/Servico}') de Orcamento; escolhida por {documento.servico}=0/1 (código do ba |
| {@NumeroInscricao} | "" (vazio) | literal_logica | False |  | não | Valor vazio devolvido quando não há dado; o resultado é o número do RG/IE vindo do banco (texto com marcador). |
| {@NumeroInscricao} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores para Replace: lógica. |
| {@CodigoProdutoOuServico} | "0" | literal_logica | False |  | não | Máscara de TOTEXT; campo exibido na coluna de código (CodigoProdServ1 em TSection4 em 19 relatórios; CodigoProdutoOuServico1 em DetailSection1 do subrelatório I |
| {@NomeAplicativo} | TopCar | manter | True |  | não | Nome do aplicativo/empresa exibido em TSection3 (NomeAplicativo1) no rodapé; nenhuma fórmula o compara. Pode ser sobrescrito pelo aplicativo hospedeiro. |
| {@CodigoProdServ} | "0" | literal_logica | False |  | não | Máscara de TOTEXT; campo exibido na coluna de código (CodigoProdServ1 em TSection4 em 19 relatórios; CodigoProdutoOuServico1 em DetailSection1 do subrelatório I |
| {@CodigoProdServ} | '' (vazio) | literal_logica | False |  | não | Comparação {@FaltaM8_codigo_importacao} <> '' decide o ramo. |
| {@RTF_VeiculoAtendente} | ' ' e '' | literal_logica | False |  | não | Comparação com {documento.veiculo_placa}; usada como base em campos de total acumulado {@RT_...} (RunningTotal) em 19 relatórios. Não exibida. |
| {@RTF_ValorVendaPorVeiculo} | ' ' e '' | literal_logica | False |  | não | Comparação com {documento.veiculo_placa}; usada como base em campos de total acumulado {@RT_...} (RunningTotal) em 19 relatórios. Não exibida. |
| {@RTF_GeralValorVendaPorVeiculo} | ' ' e '' | literal_logica | False |  | não | Comparação com {documento.veiculo_placa}; usada como base em campos de total acumulado {@RT_...} (RunningTotal) em 19 relatórios. Não exibida. |
| {@RTF_GeralVeiculoAtendente} | ' ' e '' | literal_logica | False |  | não | Comparação com {documento.veiculo_placa}; usada como base em campos de total acumulado {@RT_...} (RunningTotal) em 19 relatórios. Não exibida. |
| {@NomeStatus} | Pendente | literal_exibicao | True | Pendiente | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Faturado | literal_exibicao | True | Facturado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Cancelado | literal_exibicao | True | Cancelado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Aprovado | literal_exibicao | True | Aprobado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Agrupado | literal_exibicao | True | Agrupado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Agrupado/Faturado | literal_exibicao | True | Agrupado/Facturado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Agrupado/Faturado/NF | literal_exibicao | True | Agrupado/Facturado/NF | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Agrupado/Pendente | literal_exibicao | True | Agrupado/Pendiente | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@NomeStatus} | Agrupado/Fechado | literal_exibicao | True | Agrupado/Cerrado | não | Exibida em GroupFooterSection1 (objeto NomeStatus1) do subrelatório 'Resumo por Situação' em 19 relatórios. As chaves do 'select' são os códigos de {documento.s |
| {@Telefones} | " / " | manter | False |  | não | Separador entre telefones (Join); resultado exibido no texto 'Ordem de Serviço: ... Telefone: {@Telefones} Placa: ...' (18 relatórios). |
| {@Telefones} | (DDD) 99999-9999 e demais máscaras | literal_logica | False |  | não | Máscaras de telefone brasileiro; tamanho dos dígitos (8/9/10/11) escolhe o ramo. |
| {@TotalMargemPercentual} | "daily" | literal_logica | False |  | não | Argumento de período da função Sum(..., {documento.data_emissao}, "daily"); campos exibidos em GroupFooterSection/ReportFooter. |
| {@TotalMargemPorcentagemGeral} | "daily" | literal_logica | False |  | não | Argumento de período da função Sum(..., {documento.data_emissao}, "daily"); campos exibidos em GroupFooterSection/ReportFooter. |
| {@NumeroDocumento} | "0" | literal_logica | False |  | não | Máscara de formato numérico de totext(); usado em texto com marcador (número do documento). |
| {@DescricaoInscricao} | RG: | literal_exibicao | False | RG: | não | Prefixo do documento de identidade da pessoa; entra em texto com marcadores ('{@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPess |
| {@DescricaoInscricao} | IE: | literal_exibicao | False | IE: | não | Prefixo do documento de identidade da pessoa; entra em texto com marcadores ('{@DescricaoInscricao} {@NumeroInscricao} - {@DescricaoTipoPessoa} {@NumeroTipoPess |
| {@DescricaoInscricao} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores usados só para limpar a string (Replace): lógica. |
| {@DescricaoTipoPessoa} | CPF : | literal_exibicao | False | CPF : | não | Rótulo do documento fiscal em texto com marcadores ('...{@DescricaoTipoPessoa} {@NumeroTipoPessoa}') em OrdemServico/_Ocean/Modelo2/Oficina/Orcamento; resultado |
| {@DescricaoTipoPessoa} | CNPJ : | literal_exibicao | False | CNPJ : | não | Rótulo do documento fiscal em texto com marcadores ('...{@DescricaoTipoPessoa} {@NumeroTipoPessoa}') em OrdemServico/_Ocean/Modelo2/Oficina/Orcamento; resultado |
| {@DescricaoTipoPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Separadores para Replace: lógica. |
| {@NumeroTipoPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | True |  | não | Máscara CNPJ 00.000.000/0000-00 e CPF 000.000.000-00 aplicada a dado do banco; exibida em texto com marcador/campo do cabeçalho. Tamanho 14/11 escolhe o ramo (l |
| {@MascaraCepEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraTelefoneEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCnpjEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | True |  | não | Máscara CNPJ 00.000.000/0000-00 e CPF 000.000.000-00 aplicada a dado do banco; exibida em texto com marcador/campo do cabeçalho. Tamanho 14/11 escolhe o ramo (l |
| {@MascaraCepPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraTelefonePessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCelularPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCepEmpresa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCepPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@MascaraCelularPessoa} | separadores/máscara de formatação ('.', '-', '/', '(', ')', ' ') | literal_logica | False |  | não | Máscara de CEP/telefone/celular brasileiro aplicada a dado do banco; exibida em texto com marcador ou campo de cabeçalho/detalhe (ex.: MascaraTelefonePessoa1 em |
| {@TipoMovimentacao} | Caixa | literal_exibicao | True | Caja | não | Exibida em TSection4 (objeto TipoMovimentacao1, largura 561 twips), coluna com cabeçalho 'Tipo' (Text28), em PagamentosContaContabil e _NOVO. As chaves do 'sele |
| {@TipoMovimentacao} | CP | literal_exibicao | True | CP | não | Exibida em TSection4 (objeto TipoMovimentacao1, largura 561 twips), coluna com cabeçalho 'Tipo' (Text28), em PagamentosContaContabil e _NOVO. As chaves do 'sele |
| {@TipoMovimentacao} | AN | literal_exibicao | True | AN | não | Exibida em TSection4 (objeto TipoMovimentacao1, largura 561 twips), coluna com cabeçalho 'Tipo' (Text28), em PagamentosContaContabil e _NOVO. As chaves do 'sele |
| {@GrupoLancamento} | 1: Pagamentos | literal_exibicao | True | 1: Pagos | não | Fórmula usada como chave de grupo/ordenação (prefixos '1:' e '2:' garantem a ordem); não aparece em nenhum campo ou texto do JSON e nenhuma outra fórmula a refe |
| {@GrupoLancamento} | 2: Adiantamentos | literal_exibicao | True | 2: Anticipos | não | Idem; ramo else de {lancamentos.tipo_titulo} <> 99. |
| {@GrupoConta} | "0000000000" | literal_logica | False |  | não | Preenchimento com zeros (Right(...,10)) para chave de grupo; usada em Sum({@VlLiquido}, {@GrupoConta}) nos rodapés de grupo de PagamentosContaContabil_NOVO. |
| {@GrupoConta} | ""  | literal_logica | False |  | não | Argumento de ToText. |

## 3. Prompts de parâmetros

| Parâmetro (nome técnico, NÃO muda) | Prompt PT | Proposta ES | Relatórios | Observação |
|---|---|---|---|---|
| Pm-estoque.produto_id | Pm-estoque.produto_id | Pm-estoque.produto_id | EstoqueSaldoFamilia | O texto do prompt é idêntico ao nome técnico do parâmetro (tabela.campo). Traduzir só o prompt visível; o NOME do parâmetro não muda. Se o prompt técnico for o desejado, manter. Decisão do usuário. |
| Pm-documento.id | Pm-documento.id | Pm-documento.id | Orcamento, OrdemServico, OrdemServicoModelo2, OrdemServicoOficina, OrdemServico_Ocean | Prompt idêntico ao nome técnico do parâmetro. Candidato: 'Documento (ID)' em Orcamento ('Presupuesto (ID)') e Orden de Servicio nos demais. Decisão do usuário. |

## 4. Gráficos

Objeto `Ranking_Atendentes` (ChartObject) em 3 subrelatórios (Resumo Atendente, Resumo Condição de Pagamento, Resumo por Situação) de 19 relatórios (57 ocorrências). Títulos lidos pelo motor (sonda somente leitura, OrdemServicoCliente e OrdemServicoDocumento, idênticos): Title/GroupTitle/DataTitle = "Ranking Por Vendedor Atendente" / "Vendedor Atendente" / "Total de Venda (%)"; "Ranking por Condição de Pagamento" / "Condição de Pagamento" / "Total de Venda (%)"; "Ranking Por Situação" / "Situação" / "Total de Venda Orçada %". Propostas ES no glossário, seção 9. Em OrdemServicoDocumento o subrelatório "Resumo por Situação" está numa seção suprimida (não imprime). Subtitle, Footnote e SeriesTitle são vazios.

