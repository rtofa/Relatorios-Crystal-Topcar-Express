# Dúvidas e decisões (feature 006) - atualizado após as respostas do G1 (rodadas 1 e 2)

Estados: **respondida** (decisão do usuário registrada), **aberta** (precisa de você). Nada de `_ES` é gerado antes do seu aviso.

## A. Respostas recebidas no G1

| ID | Decisão | Estado |
|---|---|---|
| D-01 | ExtratoCaixaBanco: vigente = `ExtratoCaixaBanco_NOVO` (o original não é traduzido) | respondida |
| D-02 | PagamentosContaContabil: vigente = `PagamentosContaContabil_NOVO`, gerado POR ÚLTIMO e só depois de você confirmar que o `_NOVO` está definitivo | respondida (com condição: aguardar sua confirmação) |
| D-03 | Traduzir UF→Dpto., CEP→Cód. Postal, Cidade/Município→Ciudad, Estado→Departamento. MANTER sem tradução: ICMS, PIS, COFINS, NFE, NF, CPF, CNPJ, RG, IE, INSCRIÇÃO ESTADUAL, inclusive nos literais de `{@TipoTitulo}`, `{@NomeStatus}`, `{@DescricaoInscricao}`, `{@DescricaoTipoPessoa}` (glossário seção 5: rejeitado/manter). Reavaliar quando você confirmar como o cliente preenche esses campos | respondida |
| D-04 | `OrdemServico_Ocean`: nome de cliente (fora) ou não (entra)? Você não escolheu | respondida (rodada 2): É nome de cliente, FORA do escopo. 33 relatórios GERAIS; 30 `_ES` + 2 `_ES_PESOS` |
| D-05 | `_ES_PESOS`: símbolo `$U` antes do número, milhar com ponto, decimal com vírgula (como no formato atual) | respondida |
| D-06 | Não converter valores | respondida |
| D-07 | Atendente = **Asesor**; o texto 10 ("Atendente: {vendedor_id}…") também vira "Asesor" | respondida; ver D-20 |
| D-08 | Ordem: 1 Financeiro, 2 Relatórios Padrões, 3 Vendas | respondida |
| D-09 | Traduzir só os valores padrão; verificar se o aplicativo sobrescreve | respondida; sem ação agora: verificar `{@Titulo}` e `{@Filtro}` na renderização (D-21) |
| D-10 | `{@GrupoLancamento}`: traduzir mantendo os prefixos "1:" e "2:" ("1: Pagos", "2: Anticipos", propostos); a validação deve provar mesma ordem e mesmos grupos | respondida |
| D-11 | Traduzir subrelatórios e gráficos; `_ES` com subrelatório em português é PARCIAL e exige sua aprovação escrita | respondida |
| D-12 | Município → Ciudad | respondida |
| D-13 | Texto de garantia: tradução ok; revisão final é do cliente | respondida |
| D-14 | Autorizado alargar o PRÓPRIO objeto de texto até o espaço livre, sem sobrepor outro objeto nem passar da margem da página. Qualquer outra solução (fonte menor, mexer em objeto vizinho): perguntar | respondida |
| D-15 | Laudo → DIAGNÓSTICO; Fechamento → Cierre. "Apontamentos": você não escolheu entre "Anotaciones" e "Registros de trabajo" | respondida (rodada 2): Apontamentos = "Registros de trabajo" (APONTAMENTOS → REGISTROS DE TRABAJO); se estourar, D-14 e reportar |
| D-16 | Siglas sem legenda: propor sigla e legenda (feito, seção 3/3b/4 do glossário) | respondida |
| D-18 | Lucro Bruto: **decisão revisada (rodada 3): "Beneficio Bruto", sigla B.B.** (substitui Ganancia/G.B.). L.B.$ → B.B.$ ("Beneficio Bruto Valor"), L.B.% e "L.B. %" → B.B.% ("Beneficio Bruto Porcentual"); toda "Ganancia" → "Beneficio" (Ticket Promedio P/Beneficio:, S/Beneficio:, sobre beneficio (OS) e (vehículos)); "Lucratividade" segue "Rentabilidad" | respondida (rodada 3) |

## B. Novas dúvidas

| ID | Pergunta | Evidência / proposta | Estado |
|---|---|---|---|
| D-17 | "Verdadeiro" impresso no OrdemServicoCliente (e em outros 33) não é texto fixo: é o valor do campo booleano `{@cabpagamento}`. Quer que o ES mostre "Verdadero", suprima o campo ou mantenha? (mudar exige alterar o formato do campo, hoje proibido pelo XIV(b) fora da moeda) | `shared booleanvar cabpagamento;` em 3 objetos; 94 ocorrências. Proposta: manter e registrar como achado do PT | respondida (rodada 2): é valor de campo booleano; NÃO traduzir nem alterar formato; registrado em `achados-pt.md` para uma feature de português (ocultar o campo) |
| D-19 | O arquivo `REFERENCIAS\OrdemServicoCliente_exemplo.pdf` não existe (o exemplo é o PDF `59821d30-….pdf`, saída de `OrdemServicoCliente.rpt`). O PDF `59821d30-…pdf` é o exemplo (cobertura feita nele)? Tem PDF de OrdemServicoDocumento, OrdemServico, Orcamento? | ver `cobertura-referencia.md` | respondida (rodada 2): `59821d30-cbfa-4399-9e4d-fd9c046d9c63.pdf` é a saída de `OrdemServicoCliente.rpt` |
| D-20 | Inconsistência do relatório em PT (texto 10): rótulo "Atendente:" ligado a `vendedor_id`. Corrigir numa feature de PT (fora desta) | registrada; nada a fazer nesta feature | respondida (registro em `achados-pt.md`) |
| D-21 | D-09: o aplicativo sobrescreve os valores padrão? Evidência no PDF de OrdemServicoCliente: datas impressas 28/12/2026 (padrão do relatório é 01/01/2015), empresa impressa diferente do padrão (padrão "Topcar"/"M8 Sistemas") e "Relatório Demonstração" não aparece: ao menos datas e empresa SÃO sobrescritas. `{@Titulo}` e `{@Filtro}` não se vê impressos nesse PDF. Não consigo verificar pelo relatório; o aplicativo é externo | traduzir só o padrão não tem efeito visível onde sobrescrito | sem ação agora; verificar `{@Titulo}` e `{@Filtro}` na renderização do lote |
| D-22 | "Rodapé do Veiculo manutenção" (subrelatório Resumo Ticket Médio Veículo): imprime? A sonda mostra seção e objeto NÃO suprimidos; sem PDF para confirmar. Regra sua: se não imprime, não traduzir | proposta: traduzir "Pie del Vehículo mantenimiento" só se confirmar | respondida (rodada 2): traduzir "Rodapé do Veiculo manutenção" ("Pie del Vehículo mantenimiento"); confirmar na renderização do lote |
| D-23 | OrdemServicoDocumento: o subrelatório "Resumo por Situação" (com gráfico e `{@NomeStatus}`) e o "SubOcultar" estão em seções SUPRIMIDAS: não imprimem. Traduzir mesmo assim (proposta) ou excluir do escopo? | edição independe de imprimir | respondida (rodada 2): traduzir também os subrelatórios em seções suprimidas, mesmas tabelas; falha neles NÃO marca PARCIAL, só reportar |
| D-24 | M.P.V.: seguiu sua instrução "Media por Vehículo" (com "por" minúsculo), diferente da caixa "Por" do PT ("Media Por Veiculo"). Ok? | exceção à regra de preservar caixa | respondida (rodada 2): preservar a caixa do PT: "Media Por Vehículo" |
| D-25 | Sigla V.V.L. → V.V.N. (Valor Venta Neto): conferido, só existe em texto fixo (rótulo 266 e legenda 267) | feito; aprovar a sigla | respondida (rodada 2): V.V.N. aprovado |

## C. Textos de objetos ainda não aprovados (estado proposto)

Lista curta em `pendentes-aprovacao.md`.

| id | PT | ES proposto | Motivo |
|---|---|---|---|
| 39 | COND. DE PAGAMENTO | COND. DE PAGO |  |
| 69 | DESC GERAL | DESC GENERAL |  |
| 70 | DESC ITEM | DESC ÍTEM |  |
| 74 | DESC. ITEM | DESC. ÍTEM |  |
| 79 | DOC. = Documento V.C.U. = Valor Custo Unitário V.C.T. = Valor Custo Total | DOC. = Documento V.C.U. = Valor Costo Unitario V.C.T. = Valor Costo Total |  |
| 112 | L.B.$ = Lucro Bruto Valor DESC. = Desconto V.V.U. = Valor Venda Unitario | B.B.$ = Beneficio Bruto Valor DESC. = Descuento V.V.U. = Valor Venta Unitario |  |
| 113 | Lancto. | Asto. |  |
| 116 | Lcto. | Asto. |  |
| 141 | OS. = Ordem de Serviço V.C.U. = Valor Custo Unitário V.C.T. = Valor Custo Total | OS. = Orden de Servicio V.C.U. = Valor Costo Unitario V.C.T. = Valor Costo Total |  |
| 152 | Prezado cliente, informamos que as peças aplicadas em seu veículo quando fornecidas pela n | Estimado cliente, le informamos que los repuestos aplicados en su vehículo, cuando son sum | Texto de garantia: revisar juridicamente antes de aprovar. |
| 163 | Q.D.S | C.D.S | Sigla Q.D.S. (Qtde Doc. Por Situacao) proposta como C.D.S.; a legenda no relatorio traz a mesma troca. |
| 164 | Q.V.A | C.V.A | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). Sigla Q.V.A. proposta como C.V.A. |
| 165 | Q.V.A. = Qtde Venda Por Atendente | C.V.A. = Cant. Venta Por Asesor | Atendente do PT: "Asesor" proposto; alternativa "Vendedor" (decisao do usuario, D-07). |
| 166 | QTD | CANT |  |
| 167 | QTD. | CANT. |  |
| 168 | Qtde. | Cant. |  |
| 173 | Refer.fabricante Refer.fabricante Marca | Ref. fabricante Ref. fabricante Marca | Provavel uma linha de cabecalhos de varias colunas num so objeto; confirmar com dado real. |
| 185 | RESUMO POR VENDEDOR DA O.S. | RESUMEN POR VENDEDOR DE LA O.S. |  |
| 263 | V.P.V. = Venda Por Veiculo V.P.A. = Veiculo por Atendente M.P.V. = Media Por Veiculo | V.P.V. = Venta Por Vehículo V.P.A. = Vehículo por Asesor M.P.V. = Media Por Vehículo |  |
| 265 | V.V.B. = Valor Venda Bruto V.P.A. = Veiculo por Atendente M.P.V. = Media Por Veiculo | V.V.B. = Valor Venta Bruto V.P.A. = Vehículo por Asesor M.P.V. = Media Por Vehículo |  |
| 267 | V.V.L. = Valor Venda Liquido L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. Por Situaçã | V.V.N. = Valor Venta Neto B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc. Por Situa |  |
| 269 | V.V.T. = Valor Venda Total L.B.% = Lucro Bruto Percentual Q.D.S. = Qtde Doc. Por Situação | V.V.T. = Valor Venta Total B.B.% = Beneficio Bruto Porcentual C.D.S. = Cant. Doc. Por Situ |  |
| 271 | V.V.U. = Valor Venda Unitario | V.V.U. = Valor Venta Unitario |  |
| 274 | Valor Entrada | Valor de Entrada | Contexto fluxo de caixa assumido (Extrato); confirmar. |
| 275 | VALOR ENTRADA | VALOR DE ENTRADA | Contexto fluxo de caixa assumido; confirmar. |
| 286 | VENDEDOR DA O.S. | VENDEDOR DE LA O.S. |  |

## E. Rodada 4

- `{@NomeStatus}` "Agrupado/Faturado/NF" → "Agrupado/Facturado/NF" (D-03: NF e NFE sem tradução): respondida, aprovado. `{@TipoTitulo}` mantém "NFE" (conferido; não há "CFE" em nenhuma tabela).
- `{@TipoTitulo}` "CX" → "CJ" e "CR" → "CC" (siglas trocadas) voltaram para `proposto` (CR pode ser Cuenta Corriente ou Cuentas por Cobrar): aberta.

## F. Rodada 5 (aprovação do glossário v4)

- Aprovados: itens 67, 76, 88, 126 e 133 da seção 1; todas as siglas e abreviaturas; `{@Titulo}`, `{@Filtro}`, `{@GrupoLancamento}`; títulos de gráfico (caixa do PT preservada).
- Rejeitado/manter: `{@TipoTitulo}` CX e CR (como CP, IMP e NFE) e os prompts de parâmetro.
- Condições: revisão do cliente sobre o texto de garantia antes de ENTREGAR `OrdemServico_ES`; conferir o alinhamento das colunas de "Refer.fabricante" na renderização do lote.
- Pendentes de aprovação: nenhum. Lote 1 (Financeiro) liberado, aguardando o seu comando.
