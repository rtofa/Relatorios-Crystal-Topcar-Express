# CHANGELOG de relatórios Crystal

Formato (Constituição, Princípio VIII): data, arquivo (geral/cliente), seção/fórmula/campo, valor antigo, valor novo, motivo.

## 2026-12-21 — Criação de ExtratoCaixaBanco_NOVO.rpt (cópia do base)

- **Arquivo**: `ExtratoCaixaBanco_NOVO.rpt` — **GERAL** (raiz de RELATÓRIOS; serve todos os clientes)
- **Base**: `ExtratoCaixaBanco.rpt` — não alterado (continua em uso por WR/Auto Pena)
- **Backup do base**: `BACKUPS\ExtratoCaixaBanco_20261221-0823.rpt`
- **Seção/fórmula/campo**: nenhum ainda (cópia byte a byte)
- **Valor antigo**: (arquivo não existia)
- **Valor novo**: cópia idêntica ao base. SHA-256 = `73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0` (igual ao base e ao backup)
- **Motivo**: ponto de partida para o novo relatório com o layout do PDF de referência `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` (spec `specs\001-extrato-caixa-geral`). Autorização do usuário: G1 dispensada (todos os clientes usam o mesmo arquivo).
- **Conexão de banco**: não tocada.

## 2026-12-21 — ExtratoCaixaBanco_NOVO.rpt: layout do PDF de referência aplicado

- **Arquivo**: `ExtratoCaixaBanco_NOVO.rpt` — **GERAL** (raiz de RELATÓRIOS; serve todos os clientes). O base `ExtratoCaixaBanco.rpt` NÃO foi alterado (hash `73A59A34…D0B0D0` antes e depois).
- **Backup antes de sobrescrever o NOVO**: `BACKUPS\ExtratoCaixaBanco_NOVO_20261221-0841.rpt` (cópia idêntica do base). Backup do base: `BACKUPS\ExtratoCaixaBanco_20261221-0823.rpt`.
- **Como**: `tools\implement-layout.ps1` (SDK, processo x86, motor 13.0.33.4485). Lista objeto a objeto, com valor antigo e novo: `specs\001-extrato-caixa-geral\evidence\implement-layout-log.md`.
- **Conexão de banco**: não tocada. Conexões, 2 tabelas (46 + 2 campos), 17 fórmulas, 0 parâmetros e 0 subrelatórios idênticos ao base (`evidence\validate-open.md`). Nenhuma fórmula nova, nenhum campo novo na fonte de dados.
- **Resumo por seção (valor antigo → valor novo)**:
  - Cabeçalho de página (`PageHeaderSection2`): logo/título/empresa/rótulos/valores reposicionados como no PDF (`Logotipo1` continua em `{Imagens.Logotipo}`, só página 1); valores `Página`, `{@DataInicio}`, `{@DataFim}` centralizados; altura 1883 → 1999.
  - Títulos de coluna (`PageHeaderSection1`): colunas reposicionadas; "Histórico" → "Pessoa"; "Saldo Acumulado" com largura 1011 → 1400 (não cabia); altura 339 → 331. A faixa cinza já existia no base.
  - Cabeçalho da conta (`GroupHeaderSection1`): caixa 195/7515 → 67/11088 de largura útil; "Conta: id - nome" sem "[Classificação: ...]"; "Saldo Anterior :" → "SALDO INICIAL :" (9 pt); valor do saldo inicial 10 → 11 pt; altura 1102 → 573.
  - Detalhe (`TSection4`): colunas reposicionadas; altura 337 → 240; **zebrado removido** (fórmula de cor `if remainder(recordnumber,2)=0 then color(240,240,240)` e cor de fundo Silver); linha pontilhada sob cada lançamento (nova); código da pessoa `{extrato_caixa.pessoa_id}` (novo objeto); nome da pessoa `{extrato_caixa.pessoa_razao_social}` no lugar de `{extrato_caixa.historico}`; tipo `{@TipoTitulo}` centralizado, Segoe UI 8 (antes Arial 10 negrito); Saldo Acumulado 8 → 9 pt.
  - Subtotal do dia (`GroupFooterSection4`): **Entrada (Σ crédito) agora sob "Valor Entrada" e Saída (Σ débito) sob "Valor Saída"** (no base estavam invertidas, risco O1 confirmado); rótulo novo "Subtotal [dd/mm/aaaa]:" (texto + campo `{extrato_caixa.data_movimentacao}`); linha tracejada nova; fonte 8 → 9 pt, Entrada verde e Saída vermelha; altura 264 → 360.
  - Rodapé da conta (`GroupFooterSection1`): "Totais :" → "SALDO FINAL :"; Σ crédito/débito nas colunas certas; saldo final 11 pt azul; linha `Line5` removida (não existe no PDF); **condição de supressão `{@Simplificado} = 1 or data_movimentacao = 01/01/1900` → `{@Simplificado} = 1`** (conta sem movimento passa a imprimir SALDO FINAL, como no PDF); altura 340 → 626.
  - Rodapé de página (`TSection3`): linha e texto reposicionados; novo campo `{@NomeAplicativo}` (fórmula já existente; o PDF mostra "TopCar"); altura 354 → 395.
- **Motivo**: entregar relatório geral novo com o layout de `REFERENCIAS\Impresso- ExtratoCaixaBanco.pdf` (spec `specs\001-extrato-caixa-geral`), sem mexer no relatório em uso por WR/Auto Pena.
- **Validação (Princípio VI)**: abre sem erro; PDF exportado pelo motor x86 com os 43 lançamentos da conta 2 (período 01/12/2026–17/12/2026) e as contas 3 e 6 sem movimento: layout vs referência 0 divergências (`evidence\comparacao-layout.md`); entrada, saída e saldo acumulado vs base e vs valor esperado 0 divergências (`evidence\comparacao-valores.md`).
- **Decisões aplicadas sem resposta do usuário (padrões recomendados, ver `pendencias.md`, B)**: Q1 nome da empresa continua `{@Empresa}`; Q2 nome da pessoa = `pessoa_razao_social`, código = `pessoa_id`; Q3 `{@NomeAplicativo}` mostrado no rodapé; Q4 itens que o PDF não tem seguem o PDF (ver `pendencias.md`).

## 2026-12-22 — OrdemServicoDocumento_Cliente.rpt (PILOTO, feature 002): variação de agrupamento por Cliente

- **Arquivo**: `OrdemServicoDocumento_Cliente.rpt` — **GERAL** (raiz de RELATÓRIOS). Base `OrdemServicoDocumento.rpt` NÃO alterado (SHA-256 `47190C85…11999A` antes e depois).
- **Backup do base**: `BACKUPS\OrdemServicoDocumento_20261222-0933.rpt` (hash idêntico). Arquivo novo (não existia), nada sobrescrito.
- **Como**: `tools\create-variation.ps1` (SDK, x86, motor 13.0.33.4485). Log: `specs\002-variacoes-agrupamento-os\evidence\piloto-cliente-log.txt`.
- **Campo de agrupamento usado**: `{documento.cliente_id}`, ordem crescente.
- **Alterado (valor anterior → novo)**: Grupo 1 `{documento.id}` → `{documento.cliente_id}` (ordenação do grupo acompanhou, crescente); fórmula `TotalMargemPercentual`: 8 ocorrências de `{documento.id}` → `{documento.cliente_id}`; fórmula `TotalMargemPorcentagemGeral` (autorizada pelo usuário em P1): 5 ocorrências, mesma troca; lógica inalterada.
- **Efeito automático (não editado por nós)**: os 7 campos de totalização (Summary) presos ao grupo e os 12 objetos dos rodapés acompanharam o novo grupo. Reportado ao usuário, sem edição manual.
- **Não alterado**: conexão/credenciais, tabelas, demais fórmulas, layout, textos (inclusive cabeçalho do grupo), seleção de registros e de grupos (`familia_id > 0`), ordenação de registros por `{documento.id}` (Sort 2).
- **Validação**: abre sem erro (x86); diferença vs base = só grupo, 2 fórmulas e seus reflexos (`evidence\diff-base-piloto-cliente.txt`). PDF exportado com dados fictícios (base e piloto): grupos 3/7/9 crescentes, subtotais e margem por cliente conferidos; resultado em `evidence\piloto-cliente-resultado.md`.
- **Motivo**: piloto de variação "Cliente" do campo Agrupamento/Modelo; as demais só após aprovação do usuário.

## 2026-12-22 — OrdemServicoDocumento: 17 variações de agrupamento (feature 002) — GERAIS

- **Base**: `OrdemServicoDocumento.rpt` NÃO alterado (SHA-256 `47190C85…11999A` antes e depois; conferido contra `evidence\baseline-os.json`: nenhum dos 18 .rpt existentes mudou). **Backup**: `BACKUPS\OrdemServicoDocumento_20261222-0933.rpt` (hash idêntico).
- **Tipo**: GERAIS (raiz de RELATÓRIOS; todos os clientes usam o mesmo arquivo; o usuário publica manualmente; nada enviado). Arquivos novos, nada sobrescrito. Conexões e tabelas idênticas ao base.
- **Como**: `tools\create-variation.ps1` (SDK, x86, motor 13.0.33.4485). Logs por arquivo em `specs\002-variacoes-agrupamento-os\evidence\logs\`. Validação: `evidence\validacao-variacoes.md` (abre; diferença vs base somente no escopo; PDF com dados FICTÍCIOS com grupos em ordem crescente).
- **Escopo alterado em cada arquivo (somente)**: campo do Grupo 1 (ordem crescente; a ordenação do grupo acompanha) e `{documento.id}` dentro de `Sum(...)` em `TotalMargemPercentual` (8 ocorrências) e `TotalMargemPorcentagemGeral` (5 ocorrências). Lógica das fórmulas inalterada. Nenhum texto, título, cabeçalho, subtotal, posição ou formato alterado.
- **Reflexos automáticos (NÃO editados; listados à parte)** em todos os arquivos: 7 campos de totalização (Summary) presos ao grupo (`Sum` de quantidade, `@CustoTotalUnitario`, `@VVB`, `@DescontoItem`, `valor_desconto`, `@MargemValorUnitario`, `@VVT`) e 12 objetos de rodapé de grupo que os exibem (`SomadeMargemValorUnitario1/2`, `SomadeCustoTotalUnitario1/2`, `Somadequantidade1/2`, `SomadeDescontoItem1/2`, `Somadevalordesconto2/3`, `SomadeVVB1`, `SomadeVVT1`) passaram a acompanhar o novo campo do grupo. Ordenação por grupo (Sort 1) acompanhou; a ordenação dos registros por `{documento.id}` (Sort 2) ficou igual.
- **Fórmulas que usam `documento.id` e NÃO foram alteradas** (em todos): `TicketMedioVendaOS`, `TicketMedioLucroOS`, `FaltaM8_codigo_importacao`, `FaltaM8_valor_desconto_item`; `DistinctCount({documento.id})` (resumo); textos `Text1` (cabeçalho) e `Text2` (subtotal) e objeto `id1`; fórmulas dos 5 subrelatórios (Resumo Atendente, Resumo Condição de Pagamento, Resumo Ticket Médio Veículo, Resumo por Situação, SubOcultar).
- **Riscos aceitos/registrados**: runtime dos clientes não verificado (aceito pelo usuário); com agrupamento diferente de Documento, o cabeçalho "Ordem de Serviço: n°… Placa… Marca/Modelo…", o subtotal "Subtotal Ordem de Serviço: n°" e o título "Agrupado por Documento" continuam iguais ao base e ficam enganosos (decisão do usuário: não alterar); comportamentos já existentes no base repetidos: registro com `familia_id = 0` some do detalhe mas entra nos subtotais; totalizadores finais incluem grupos excluídos pela seleção de grupos.

### Por arquivo

- **`OrdemServicoDocumento_Cliente.rpt`** (SHA-256 `E9DD1541…AC23D5`): grupo 1 `{documento.id}` → `{documento.cliente_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.cliente_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Produto.rpt`** (SHA-256 `8A77FC2C…4E0785`): grupo 1 `{documento.id}` → `{documento.produto_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.produto_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Regiao.rpt`** (SHA-256 `AC866E9B…EECE60`): grupo 1 `{documento.id}` → `{documento.regiao_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.regiao_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Status.rpt`** (SHA-256 `862DE510…3CB6CC`): grupo 1 `{documento.id}` → `{documento.status}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.status}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático). Motivo da escolha: mesmo campo que o subrelatório "Resumo por Situação" usa no grupo dele (escolha por associação; usuário verifica depois).
- **`OrdemServicoDocumento_Marca.rpt`** (SHA-256 `491177A2…53149D`): grupo 1 `{documento.id}` → `{documento.marca_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.marca_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático). Motivo da escolha: `marca_id` por instrução do usuário (associação com o id da marca do produto; existem também `equipamento_marca_id` e `veiculo_montadora`; usuário verifica depois).
- **`OrdemServicoDocumento_Familia.rpt`** (SHA-256 `DC564304…3FF4B3`): grupo 1 `{documento.id}` → `{documento.familia_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.familia_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_UF.rpt`** (SHA-256 `DE1F5A10…1D2FFF`): grupo 1 `{documento.id}` → `{documento.cliente_uf_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.cliente_uf_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Municipio.rpt`** (SHA-256 `57820B13…E5D44E`): grupo 1 `{documento.id}` → `{documento.cliente_municipio_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.cliente_municipio_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Vendedor.rpt`** (SHA-256 `5B11CF81…4AB2F5`): grupo 1 `{documento.id}` → `{documento.vendedor_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.vendedor_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_EmissaoCliente.rpt`** (SHA-256 `3BBA738B…CC6C10`): grupo 1 `{documento.id}` → `{documento.data_emissao}` (condição "para cada dia"), crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.data_emissao}, "daily"`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático). Motivo da escolha: `data_emissao` por dia (decisão do usuário P4); idêntico a `_DataEmissao` (E1, mantidos os dois arquivos).
- **`OrdemServicoDocumento_Revisao.rpt`** (SHA-256 `132F8979…4F90BB`): grupo 1 `{documento.id}` → `{documento.revisao_nome}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.revisao_nome}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_TipoAtendimento.rpt`** (SHA-256 `5B138899…8A33D3`): grupo 1 `{documento.id}` → `{documento.tipo_atendimento_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.tipo_atendimento_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_Empresa.rpt`** (SHA-256 `A5A7AE5D…E268F0`): grupo 1 `{documento.id}` → `{documento.empresa_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.empresa_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_TipoProduto.rpt`** (SHA-256 `67B39705…50B39E`): grupo 1 `{documento.id}` → `{documento.tipo_item}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.tipo_item}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático). Motivo da escolha: `tipo_item` por instrução do usuário (associação; existem também `tipo_sped_nome`, `produtos_categoria_nome`; usuário verifica depois).
- **`OrdemServicoDocumento_CondicaoPagamentos.rpt`** (SHA-256 `A33EDB56…28DE2B`): grupo 1 `{documento.id}` → `{documento.condicao_pagamento_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.condicao_pagamento_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).
- **`OrdemServicoDocumento_DataEmissao.rpt`** (SHA-256 `96BB5023…C3E609`): grupo 1 `{documento.id}` → `{documento.data_emissao}` (condição "para cada dia"), crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.data_emissao}, "daily"`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático). Motivo da escolha: `data_emissao` por dia (decisão do usuário P4).
- **`OrdemServicoDocumento_Fornecedor.rpt`** (SHA-256 `0DAE3944…7F08EA`): grupo 1 `{documento.id}` → `{documento.fornecedor_id}`, crescente; `TotalMargemPercentual`: 8 ocorrências `{documento.id}` → `{documento.fornecedor_id}`; `TotalMargemPorcentagemGeral`: 5 ocorrências, mesma troca; totais cumulativos acompanhados: 7 + 12 objetos (reflexo automático).

## 2026-12-22 — PagamentosContaContabil_NOVO: layout do formato simplificado conforme PDF de referência (feature 003) — GERAL

- **Base**: `PagamentosContaContabil.rpt` NÃO alterado (SHA-256 `0D237C94…37DDBFC` antes e depois; os 36 .rpt existentes conferidos contra `evidence\baseline-rpt.json`: nenhum mudou). **Backups**: `BACKUPS\PagamentosContaContabil_20261222-1504.rpt` (original, hash idêntico) e `BACKUPS\PagamentosContaContabil_NOVO_20261222-1514.rpt` (versão intermediária do NOVO, hash idêntico).
- **Arquivo novo**: `PagamentosContaContabil_NOVO.rpt` (SHA-256 `4F496C78082508DE0A3829A8C8EB69054B6FBB5BBCB9483BC465C6E2DB346CF6`), tipo GERAL (raiz de RELATÓRIOS); o usuário publica manualmente; nada enviado. A troca do original é decisão futura e separada. Conexões (assinatura 5D02A3284CBB), tabelas, campos, parâmetros e subrelatórios idênticos ao original.
- **Como**: `tools\implement-pagamentos-layout.ps1` (SDK, x86, motor 13.0.33.4485). Log completo de cada propriedade (valor antigo → novo): `specs\003-pagamentos-conta-contabil-layout\evidence\implement-pagamentos-log.md`.
- **Fórmula nova** `{@GrupoConta}`: `if {@Simplificado} = 1 then {lancamentos.operacao_financeira_classificacao} else Right("0000000000" + ToText({lancamentos.conta_contabil_id}, 0, ""), 10)`. Grupo 1 passou de `{lancamentos.conta_contabil_id}` para `{@GrupoConta}` (crescente; ordenação e Summary `Sum({@VlLiquido}, {@GrupoConta})` acompanharam). No detalhado (`@Simplificado = 0`) o agrupamento e a ordem são os mesmos do original (decisão D-1).
- **PageHeaderSection3 (simplificado)**: fundo da seção 15263976 → 15132390 (cinza E6E6E6); Text10 "Conta Contábil" → "Código - Grupo Conta Contabil"; Text2 "Valor Líquido" → "Valor Pago"; Text15 negrito → regular; novo `RotuloEmp1` ("emp", D-2).
- **GroupFooterSection1 (linha simplificada)**: Text30 → "Plano de Contas: {operacao_financeira_classificacao} - {operacao_financeira_nome}" em negrito itálico (todos os elementos); novos `ContasSimpl1` ("Contas: {conta_contabil_classificacao} - {conta_contabil_nome}", negrito itálico), `TracoSimpl1` (travessão) e `LinhaSimpl1` (filete pontilhado); `SomadeVlLiquido2` em negrito.
- **ReportFooterSection1 (simplificado)**: Text18 "Total Geral :" → "Total Geral -", 8 → 10 pt; `SomadeVlLiquido4` 8 → 10 pt; `Line6` removida.
- **TSection3 (rodapé de página)**: novo `TextoRodapeSimpl1` "Undercar Tecnologia", Segoe UI 8, centralizado, **verde RGB (0, 128, 0) = OLE 32768**, visível só no simplificado (D-4).
- **Escopo**: objetos novos ocultos no detalhado por `@Simplificado`; `{@Titulo}` mantido (D-3).
- **Validação** (dados FICTÍCIOS A e B, exportação PDF pelo motor): detalhado do NOVO × original IDÊNTICO (0 diferenças) em A e B; simplificado A: 43 linhas, ordem, valores, contas e Total Geral 87.258,27 iguais à referência; negrito itálico na linha inteira; Total = soma das linhas; abre sem erro.
- **Riscos/diferenças aceitos**: runtime dos clientes não verificado (D-9); Retrato em vez de Paisagem (D-6); nomes de Plano longos cortados na coluna (4 casos no dataset A); Plano pago por mais de uma conta gera UMA linha (valor somado) mostrando a conta do último registro do grupo (somas por conta diferem do original, Total igual); simplificado cabe em 1 página (referência: 2 em paisagem); "emp" só no rótulo, sem valores (D-2).

## 2026-12-22 — Reorganização dos .rpt da raiz em pastas por módulo (feature 004) — GERAIS

- **Tipo**: movimentação de arquivos, sem alterar conteúdo, nome, conexão ou fórmula. Todos os 31 `.rpt` são GERAIS (pastas de módulo `VENDAS`, `FINANCEIRO` e `Relatórios Padrões`, constituição v1.4.0). Nada enviado a clientes; o usuário publica manualmente.
- **Backup**: `BACKUPS\reorganizacao_20261222-1608\` com os 31 arquivos, tamanho e SHA-256 idênticos (`specs\004-reorganizar-pastas-rpt\evidence\backup-reorganizacao.md`).
- **Validação**: hash, tamanho e data de modificação idênticos antes e depois nos 31; 0 `.rpt` na raiz; pastas de cliente, NAO USADO e backups antigos sem alteração; todos abrem sem erro (SDK x86, cópia temporária, sem salvar; `evidence\abertura.md`).
- **Referências**: caminhos (`RELATÓRIOS\<nome>.rpt`) atualizados só nos documentos vivos das specs 001 (8 linhas em 4 arquivos); campo `path`/nome dos baselines 001, 002 e 003 (hashes intocados). `evidence` e entradas anteriores deste changelog mantêm o registro histórico (por decisão do usuário); nelas, "raiz" significa a raiz antes desta reorganização. Cópias prévias dos documentos em `tools\backup-docs-reorganizacao\`.
- **Scripts em `tools`** que montam o caminho como `pasta-raiz + nome` (por exemplo `backup-rpt.ps1`, `create-new-report.ps1`) NÃO foram alterados e precisam de adaptação em feature própria.

### Por arquivo (origem → destino)

- **`ComissaoOrdemServicoDocumentoLiquido.rpt`**: `RELATÓRIOS\ComissaoOrdemServicoDocumentoLiquido.rpt` → `RELATÓRIOS\VENDAS\Comissao OS\ComissaoOrdemServicoDocumentoLiquido.rpt`; GERAL; SHA-256 antes e depois `336B9B6BE75E53AEF57AB433287ACE6D4695E443B9CB59E64A381D270F5E0CDC` (idêntico); 63488 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`ComissoesLiquido.rpt`**: `RELATÓRIOS\ComissoesLiquido.rpt` → `RELATÓRIOS\VENDAS\Comissao OS\ComissoesLiquido.rpt`; GERAL; SHA-256 antes e depois `E20EECDCD917C856CEEB50C38D7A211446D9F37DB501AFB6436D22A026C65DCB` (idêntico); 62976 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`EstoqueSaldoFamilia.rpt`**: `RELATÓRIOS\EstoqueSaldoFamilia.rpt` → `RELATÓRIOS\Relatórios Padrões\EstoqueSaldoFamilia.rpt`; GERAL; SHA-256 antes e depois `9F327EB488DF24A4FBA856A1BC0D537CFD6EB4F7FD0A996BC4C24A3C8E96E457` (idêntico); 59904 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`ExtratoCaixaBanco.rpt`**: `RELATÓRIOS\ExtratoCaixaBanco.rpt` → `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco.rpt`; GERAL; SHA-256 antes e depois `73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0` (idêntico); 54784 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`ExtratoCaixaBanco_NOVO.rpt`**: `RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt` → `RELATÓRIOS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO.rpt`; GERAL; SHA-256 antes e depois `CBECB1A9496D1B221116D4B3BD4A5CCA8CAFDF05DAF28E98740EDF26FBB80EDA` (idêntico); 54784 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`Orcamento.rpt`**: `RELATÓRIOS\Orcamento.rpt` → `RELATÓRIOS\VENDAS\Orcamentos\Orcamento.rpt`; GERAL; SHA-256 antes e depois `74B5838F052FF56EED573035CCDC1526D3139CC9B1E0F21F5B7EE68C286DF521` (idêntico); 120832 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrcamentoCliente.rpt`**: `RELATÓRIOS\OrcamentoCliente.rpt` → `RELATÓRIOS\VENDAS\Orcamentos\OrcamentoCliente.rpt`; GERAL; SHA-256 antes e depois `008DEEF2FE4DF0E5EA36993EF0AD43A76DAE5888F1AE271E47C4657C8D211693` (idêntico); 55808 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServico.rpt`**: `RELATÓRIOS\OrdemServico.rpt` → `RELATÓRIOS\Relatórios Padrões\OrdemServico.rpt`; GERAL; SHA-256 antes e depois `D9C62D207C8A49FB02632BA1D1A6CCFA5583B4FA8F3017F6DAB4A96F6403F269` (idêntico); 146432 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento.rpt`**: `RELATÓRIOS\OrdemServicoDocumento.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento.rpt`; GERAL; SHA-256 antes e depois `47190C850B8CD8F9C0C98D8964EA14E5B3A10796DBF9E0D4CDE3DEDFF711999A` (idêntico); 174592 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Cliente.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Cliente.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Cliente.rpt`; GERAL; SHA-256 antes e depois `E9DD15415859B7EBF03C9B3BD40F0C577F0BAFFBD48BA8A1D38324DCF9AC23D5` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_CondicaoPagamentos.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_CondicaoPagamentos.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_CondicaoPagamentos.rpt`; GERAL; SHA-256 antes e depois `A33EDB56A41FDC509C1608B180863668496A652022F6D4EDC4ED24D92728DE2B` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_DataEmissao.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_DataEmissao.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_DataEmissao.rpt`; GERAL; SHA-256 antes e depois `96BB5023E5D48196D12E186E029AE67F0EAE1D4C2E6BA1F309671FFDB3C3E609` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_EmissaoCliente.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_EmissaoCliente.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_EmissaoCliente.rpt`; GERAL; SHA-256 antes e depois `3BBA738BC70BB881E83ACA0625DF5FA23741EB4558D9858B330DAA5898CC6C10` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Empresa.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Empresa.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Empresa.rpt`; GERAL; SHA-256 antes e depois `A5A7AE5D6343E1C531F3AC88DDBDE1EC16444C720EECFECFA6FA2BED0CE268F0` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Familia.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Familia.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Familia.rpt`; GERAL; SHA-256 antes e depois `DC5643044BE021FDDD0E336DE7C339D6F48DCA2A0D692E3A46B34365D83FF4B3` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Fornecedor.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Fornecedor.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Fornecedor.rpt`; GERAL; SHA-256 antes e depois `0DAE3944FA60FED6370267E203CC2FF5E1243332B8671D7E3289D2C60F7F08EA` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Marca.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Marca.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Marca.rpt`; GERAL; SHA-256 antes e depois `491177A27D47A4FC861B2CB513FC11D98C7E1921673C9F36A066F8CFD853149D` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Municipio.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Municipio.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Municipio.rpt`; GERAL; SHA-256 antes e depois `57820B138B50D1D2D5E69A2D283DC32F952D247A1C05AF622EE23CC59DE5D44E` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Produto.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Produto.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Produto.rpt`; GERAL; SHA-256 antes e depois `8A77FC2CC3E1F7954D901A79BBEC197DD47F6089778B42F9454C0A836F4E0785` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Regiao.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Regiao.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Regiao.rpt`; GERAL; SHA-256 antes e depois `AC866E9B18BAFD7074818145D78FE195F757132D37766E72C15CDA7F76EECE60` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Revisao.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Revisao.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Revisao.rpt`; GERAL; SHA-256 antes e depois `132F89799E3D7005FE404C4E6B4F9FC86FC31C3409C164700CF7FB4B044F90BB` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Status.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Status.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Status.rpt`; GERAL; SHA-256 antes e depois `862DE510D4DF580D3C8F784D6837C3F99768089AEB762EE5151B52A92C3CB6CC` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_TipoAtendimento.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_TipoAtendimento.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_TipoAtendimento.rpt`; GERAL; SHA-256 antes e depois `5B138899DDA8D73102C49C4BA538125CE32381A2E4C85096C1C7E748F88A33D3` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_TipoProduto.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_TipoProduto.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_TipoProduto.rpt`; GERAL; SHA-256 antes e depois `67B39705A2AC84AF8C40237A70FC9EA15F4F2F496626D499E37048F2DC50B39E` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_UF.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_UF.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_UF.rpt`; GERAL; SHA-256 antes e depois `DE1F5A103840C47E2E34B845D8AFDBDE2CEA44DC36FEACB9571C9C6CD51D2FFF` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoDocumento_Vendedor.rpt`**: `RELATÓRIOS\OrdemServicoDocumento_Vendedor.rpt` → `RELATÓRIOS\VENDAS\Ordens de Servicos\OrdemServicoDocumento_Vendedor.rpt`; GERAL; SHA-256 antes e depois `5B11CF810AF8B869EBB03EC5AEA4F639B68F44AD7E64ECF6BEA46B69354AB2F5` (idêntico); 175104 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoModelo2.rpt`**: `RELATÓRIOS\OrdemServicoModelo2.rpt` → `RELATÓRIOS\Relatórios Padrões\OrdemServicoModelo2.rpt`; GERAL; SHA-256 antes e depois `68575A214119D630ECC1429C89FAEDC2303868551C3AD23CB0D2C2448A093F7D` (idêntico); 131584 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`OrdemServicoOficina.rpt`**: `RELATÓRIOS\OrdemServicoOficina.rpt` → `RELATÓRIOS\Relatórios Padrões\OrdemServicoOficina.rpt`; GERAL; SHA-256 antes e depois `30A7849C96892E8A0B42F1F5C2319F2FF44BADED5D82100E353A3AE6C625CE8D` (idêntico); 100864 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`PagamentosContaContabil.rpt`**: `RELATÓRIOS\PagamentosContaContabil.rpt` → `RELATÓRIOS\FINANCEIRO\Pagamentos\PagamentosContaContabil.rpt`; GERAL; SHA-256 antes e depois `0D237C942534166D20037C8B0C1144CC1BE1E7A5AE71B1055B8D2ADF437DDBFC` (idêntico); 53760 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`PagamentosContaContabil_NOVO.rpt`**: `RELATÓRIOS\PagamentosContaContabil_NOVO.rpt` → `RELATÓRIOS\FINANCEIRO\Pagamentos\PagamentosContaContabil_NOVO.rpt`; GERAL; SHA-256 antes e depois `22D1F72836A1DEB59F96ACD37958562083F560CD01E01B2DBD3F766732F9535D` (idêntico); 54784 bytes; abertura: OK; motivo: organização por módulo e tipo.
- **`PedidoCliente.rpt`**: `RELATÓRIOS\PedidoCliente.rpt` → `RELATÓRIOS\VENDAS\Pedidos\PedidoCliente.rpt`; GERAL; SHA-256 antes e depois `E587264DC5221EA90D573F7AB9F1CCF0457D988A937CB219CB8E1FEDDBD2505C` (idêntico); 54272 bytes; abertura: OK; motivo: organização por módulo e tipo.

- **Observação sobre `PagamentosContaContabil_NOVO.rpt` (feature 004)**: o hash no momento da reorganização é `22D1F72836A1DEB59F96ACD37958562083F560CD01E01B2DBD3F766732F9535D` (data de modificação 2026-12-22 15:22:43), diferente do `4F496C78…346CF6` registrado na entrada da feature 003. A alteração ocorreu depois da validação da 003 e não foi feita pelos scripts do agente (todas as execuções registraram hash inalterado). Em exportação de teste, o simplificado difere da versão validada na 003 (rótulo "emp" ausente e deslocamentos de ~0,1 pt); o detalhado continua idêntico. A reorganização moveu o arquivo exatamente como estava (hash antes = depois). Versão anterior preservada em `BACKUPS\PagamentosContaContabil_NOVO_20261222-1514.rpt` (intermediária) e cópia do estado atual em `BACKUPS\reorganizacao_20261222-1608\`.

## 2026-12-23 - ComissaoOrdemServicoLiquido_NOVO.rpt (feature 005)

- **Arquivo**: `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt` (GERAL), cópia de `ComissaoOrdemServicoLiquido.rpt`. Original não alterado (SHA-256 `7AB62D3D83E90D5BA2BB5236B8997234E740B40F90BA36A1A6143C36F369966D`). SHA-256 do _NOVO: `60980B3D481D1833F7D5F813045656162E9FE8750E14126AC2F1235C040B12CB`.
- **Backups** (`BACKUPS\VENDAS\Comissao OS`): `ComissaoOrdemServicoLiquido_20261223-1136.rpt`,`ComissaoOrdemServicoLiquido_NOVO_20261223-1139.rpt`,`ComissaoOrdemServicoLiquido_NOVO_20261223-1139b.rpt`. O primeiro é o original; os _NOVO são versões intermediárias desta mesma implementação.
- **Grupo novo**: `comissoes.documento_fiscal_id`, dentro do vendedor. Antes: um item por linha. Depois (detalhado): uma linha por documento, no rodapé do grupo; seção Detail suprimida.
- **Fórmulas novas**: ItemProduto, ItemServico, ItemComissao, DocTotalProdutos, DocTotalServicos, DocCusto, DocDesconto, DocLiquido, DocComissao, DocPercentual, VendedorTotalProdutos, VendedorTotalServicos, ContaDocumento (zebrado). Fórmulas existentes sem mudança.
- **Colunas**: "Produto/Serviço" (nome_produto, largura 3075) -> "Cliente" (pessoa_razao_social, 1950). "Valor Venda" (posição 5070) -> "Total Produtos" (3945). Nova "Total Serviços" (5070).
- **Total do vendedor**: soma de valor_total_com_rateio -> Total Produtos e Total Serviços; rótulo "Total: ..." de 4053 para 2928 de largura.
- **Sem mudança**: modo Simplificado, subrelatório ResumoGeral, conexões, cabeçalho, título, logo, orientação.
- **Motivo**: pedido do usuário (comissão por documento), confirmado em 2026-12-23. Runtime dos clientes não conferido (risco aceito pelo usuário).
- **Limitação**: o relatório converte nulo em valor padrão; `eh_servico` nulo é somado como produto.
- **Observação para o responsável (não corrigido)**: o Liquido usa `valor_total` (não `valor_total_com_rateio`, o Valor Venda) e não subtrai o Desconto.
- **Observação para o responsável (não corrigido)**: o Custo (`custo_informado` ou `preco_compra`) não é multiplicado pela `quantidade`.

## 2026-12-23 - ComissaoOrdemServicoLiquido_NOVO.rpt (feature 005, ajuste do grupo)

- **Arquivo**: `VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO.rpt` (GERAL). Original não alterado. SHA-256 atual do _NOVO: `30169AD804CF3B1FB0DFEA57F067B9F66E9350A4295BA641A57760EF567D9843` (substitui o da entrada anterior).
- **Backup antes do ajuste**: `BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO_20261223-1159c.rpt`.
- **Campo do grupo e das fórmulas de soma Doc***: `comissoes.documento_fiscal_id` -> `comissoes.documento`.
- **Motivo**: decisão do usuário; o número identifica cada documento. A condição sobre `documento_fiscal_id` nulo deixa de valer.
- **Limitação conhecida (aceita)**: `eh_servico` nulo seria somado como produto, porque o relatório converte nulo em valor padrão. O usuário conferiu no banco que o campo não pode ser nulo.

## 2026-12-23 - ComissaoOrdemServicoLiquido_NOVO.rpt (feature 005, complemento do registro)

Sem alteração no arquivo; completa as duas entradas anteriores (lido do `_NOVO` entregue).

**Fórmulas novas** (valor anterior: não existiam; motivo: linha por documento e totais de produtos e serviços):

- `@ItemProduto` = `if IsNull({comissoes.eh_servico}) then 0 else if {comissoes.eh_servico} = 0 then {comissoes.valor_total_com_rateio} else 0`
- `@ItemServico` = `if IsNull({comissoes.eh_servico}) then 0 else if {comissoes.eh_servico} = 1 then {comissoes.valor_total_com_rateio} else 0`
- `@ItemComissao` = `{@ValorTotal} * ({comissoes.percentual_comissao} / 100)`
- `@DocTotalProdutos` = `Sum({@ItemProduto}, {comissoes.documento})`
- `@DocTotalServicos` = `Sum({@ItemServico}, {comissoes.documento})`
- `@DocCusto` = `Sum({@ValorCusto}, {comissoes.documento})`
- `@DocDesconto` = `Sum({@ValorDesconto}, {comissoes.documento})`
- `@DocLiquido` = `Sum({@ValorTotal}, {comissoes.documento})`
- `@DocComissao` = `Sum({@ItemComissao}, {comissoes.documento})`
- `@DocPercentual` = `if Minimum({comissoes.percentual_comissao}, {comissoes.documento}) = Maximum({comissoes.percentual_comissao}, {comissoes.documento}) then Maximum({comissoes.percentual_comissao}, {comissoes.documento}) else if Sum({@ValorTotal}, {comissoes.documento}) = 0 then 0 else Sum({@ItemComissao}, {comissoes.documento}) / Sum({@ValorTotal}, {comissoes.documento}) * 100`
- `@VendedorTotalProdutos` = `Sum({@ItemProduto}, {comissoes.funcionario_id})`
- `@VendedorTotalServicos` = `Sum({@ItemServico}, {comissoes.funcionario_id})`
- `@ContaDocumento` = `WhilePrintingRecords; NumberVar nDocumento := nDocumento + 1;`

**Seções**

| Seção | Antes | Depois |
|---|---|---|
| Detail (TSection4) | suprimida quando `{@Simplificado} = 1` | sempre suprimida (condição `True`) |
| documentoHeaderSection1 | não existia | sempre suprimida; contém `@ContaDocumento` |
| documentoFooterSection1 | não existia | linha do documento; suprimida quando `{@Simplificado} = 1`; fundo `WhilePrintingRecords; NumberVar nDocumento; if Remainder(nDocumento, 2) = 0 then Color(250,250,250) else crNoColor` |
| PageHeaderSection1 (títulos) | "Produto/Serviço", "Valor Venda" | "Cliente", "Total Produtos" e o novo "Total Serviços" |
| GroupFooterSection2 (total do vendedor) | `Sum ({comissoes.valor_total_com_rateio}, {comissoes.funcionario_id})`; Text24 com largura 4053 | `@VendedorTotalProdutos` e `@VendedorTotalServicos`; Text24 com largura 2928 |

- **Ordenação**: acrescentado o grupo `comissoes.documento`, crescente.
- **Efeito da largura do Text24**: nomes de vendedor de tamanho comum saem cortados na linha "Total:" (o nome completo continua no cabeçalho do vendedor e no Resumo Geral).

## 2026-12-23 - ComissaoOrdemServicoBruto.rpt (GERAL, arquivo novo)

- Arquivo: `VENDAS\Comissao OS\ComissaoOrdemServicoBruto.rpt`, cópia de `ComissaoOrdemServicoLiquido_NOVO.rpt` (inalterado, SHA-256 `30169AD8...D9843`).
- Backup da origem: `BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoLiquido_NOVO_20261223-1547.rpt` (hash idêntico).
- Motivo: versão de "lucro bruto" da comissão, pedida pelo responsável; desconto não embutido confirmado pela O.S. 204.

| Seção | Objeto ou fórmula | Antes | Depois |
|---|---|---|---|
| Fórmula | `@DocTotalGeral` | não existia | `{@DocTotalProdutos} + {@DocTotalServicos} - {@DocDesconto}` |
| Fórmula | `@VendedorTotalGeral` | não existia | `{@VendedorTotalProdutos} + {@VendedorTotalServicos} - Sum({@ValorDesconto}, {comissoes.funcionario_id})` |
| PageHeaderSection1 | Text10 "Custo", Text13 "Liquido" | exibidos | removidos |
| PageHeaderSection1 | TextTotalGeral | não existia | "Total Geral", 7848/1020 |
| documentoFooterSection1 | DocCustoCampo, DocLiquidoCampo | exibidos | removidos |
| documentoFooterSection1 | DocTotalGeralCampo | não existia | `@DocTotalGeral`, 7860/1020 |
| GroupFooterSection2 | SomadeValorCusto1, SomadeValorTotal1 | exibidos | removidos |
| GroupFooterSection2 | VendTotalGeral | não existia | `@VendedorTotalGeral`, 7860/1020 |
| Cabeçalho, linha | Text6, DocCliente (início/largura) | 1995/1950 | 1995/2700 |
| Cabeçalho, linha, total | Total Produtos (Text23, DocProdutos, VendProdutos) | 3945/1125 | 4695/1125 |
| Cabeçalho, linha, total | Total Serviços (TextTotalServicos, DocServicos, VendServicos) | 5070/1125 | 5820/1125 |
| GroupFooterSection2 | Text24, rótulo "Total:" | 1017/2928 | 60/4635 |

- Nenhuma fórmula existente alterada ou apagada (`@DocCusto` e `@DocLiquido` ficam sem uso). Conexão, Simplificado, Resumo Geral, título, cabeçalho e orientação iguais.
- SHA-256 do arquivo novo: `8DCBD5AE58D59B985E67A503FFD9E907FA27DEB4525381F87B18A84CECEFF418`.
- Limitações: `eh_servico` nulo conta como produto; nomes muito longos ainda cortam; Vl. Comissão segue sobre valor menos custo; runtime dos clientes não conferido (risco aceito); validado só com dados fictícios; desconto em Total Serviços não conferido em separado.

## 2026-12-23 - ComissaoOrdemServicoBruto.rpt (GERAL) - espaço entre vendedores

- Arquivo: `VENDAS\Comissao OS\ComissaoOrdemServicoBruto.rpt`. Backup: `BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoBruto_20261223-1624.rpt` (hash `8DCBD5AE...F418`).
- Motivo: pedido do responsável (mais espaço entre os vendedores, marcado em uma captura de tela).

| Seção | Campo | Antes | Depois |
|---|---|---|---|
| GroupFooterSection2 (total do vendedor, só detalhado) | altura da seção | 286 | 626 |

- Nenhum objeto, fórmula ou conexão alterado. Texto exportado igual antes e depois (detalhado e simplificado).
- SHA-256 novo: `74D23DCDA16DDE3F736B60660270BEF68B5F5AD28B41F623625CE9C44B2AA3BD`.

## 2026-12-23 - ComissaoOrdemServicoBruto.rpt (GERAL) - Total Geral sem subtrair desconto

- Arquivo: `VENDAS\Comissao OS\ComissaoOrdemServicoBruto.rpt`. Backup: `BACKUPS\VENDAS\Comissao OS\ComissaoOrdemServicoBruto_20261223-1639.rpt` (hash `74D23DCD...3BD`).
- Motivo: correção do responsável: produtos e serviços já vêm com o desconto; subtrair de novo descontava duas vezes. Substitui a confirmação anterior pela O.S. 204.

| Fórmula | Antes | Depois |
|---|---|---|
| `@DocTotalGeral` | `{@DocTotalProdutos} + {@DocTotalServicos} - {@DocDesconto}` | `{@DocTotalProdutos} + {@DocTotalServicos}` |
| `@VendedorTotalGeral` | `{@VendedorTotalProdutos} + {@VendedorTotalServicos} - Sum({@ValorDesconto}, {comissoes.funcionario_id})` | `{@VendedorTotalProdutos} + {@VendedorTotalServicos}` |

- Coluna Desconto mantida, só informativa. Nenhum objeto, seção, outra fórmula ou conexão alterado.
- Teste com dados fictícios: 250 = 600,06; 204 = 700,00; 254 = 100,00; 5.007 = 11.062,82; colunas mantidas, Simplificado e Resumo Geral iguais à origem.
- SHA-256 novo: `D23899DD9C8CECE810DF33BFC072A2EB58908DAEBCA4B58FD98461757B968EC3`.

## 2026-12-28 — Criação de PedidoCliente_NOVO.rpt no padrão do OrdemServicoCliente.rpt (feature 005)
- **Arquivo**: `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` (novo; cópia de `PedidoCliente.rpt`, **GERAL** — pasta de módulo VENDAS). SHA-256 do novo: `ABB66BF070F1B594E3540098E6215CC154FDA8C34E2C0D95EB6A55FAEDA71520`.
- **Original** `VENDAS\Pedidos\PedidoCliente.rpt`: NÃO alterado; SHA-256 antes e depois `E587264DC5221EA90D573F7AB9F1CCF0457D988A937CB219CB8E1FEDDBD2505C`. Backup: `BACKUPS\VENDAS\Pedidos\PedidoCliente_20261228-1106.rpt` (tamanho e hash idênticos, confirmados). Modelo `OrdemServicoCliente.rpt` somente lido (hash inalterado).
- **Motivo**: cliente pediu o relatório de pedidos agrupado por cliente no padrão do de ordens de serviço agrupado por cliente.
- **Seções/objetos alterados (valor anterior → novo)**, só no NOVO (detalhe completo em `specs\005-pedido-cliente-padrao-os\evidence\implement-pedido-log.md`): página retrato (margens 360) → A4 paisagem (margens 227, como o modelo); `PageHeaderSection2`: objetos reposicionados na grade do modelo, `{@Titulo}` (Titulo1/Titulo2) → texto "Relatório de Pedido Agrupado por Cliente", caixa de legenda nova (DOC., V.V.U.); `PageHeaderSection1`/`PageHeaderSection3`: rótulos Lcto.→DOC., Produto/Serviço→Cod. - Produto, Qtde.→QTD., Vl. Unit.→V.V.U., Código/Pessoa→Cod. - Cliente, rótulos de formato "Relatório Completo/Detalhado" e coluna QTD. no simplificado; `TSection4` (detalhe): colunas V. Icms/V. Cofins/V. Pis removidas (decisão D-06a), demais campos reposicionados; `GroupFooterSection2`/`GroupFooterSection1`/`TSection7`: subtotal e totalizadores de QTD. (resumos novos `Sum(quantidade)` por cliente e geral) e removidas as somas de ICMS/COFINS/PIS; Total de Pedidos (`DistinctCount(id)`); `TSection3`: `{@NomeAplicativo}` ("M8 Sistemas") no rodapé; fontes e alinhamentos copiados dos objetos equivalentes do modelo.
- **Não alterado**: conexões, credenciais, servidores, tabelas, campos de banco, fórmulas existentes, grupo (`cliente_id`) e ordenação. Nenhum subrelatório ou fonte de dados do modelo foi copiado.
- **PENDENTES (não aplicados, campos ausentes na base)**: V.C.U., V.C.T., DESC., V.V.T., L.B.$, L.B.%, Lucratividade, Ticket Médio, Total Produtos/Serviços/Geral Bruto/Líquido/Descontos, Total de Veículos, Q.V.A., V.P.A., V.P.V., M.P.V., resumos por condição de pagamento, atendente, situação e veículo e seus 3 gráficos. Lista e campos faltantes em `specs\005-pedido-cliente-padrao-os\evidence\pendencias.md`.
- **Dúvidas decididas** (D-01 a D-13, propostas aceitas pelo usuário em 2026-12-28): `evidence\confirmacao.md`. Textos fixos: T-01 e T-04 trocados conforme proposta; os demais citados em D-04 pertencem a itens PENDENTES e não entram.
- **Validação**: abre em x86 (motor 13.0.33.4485); servidor, tabelas, campos e fórmulas idênticos à base; dados fictícios, totais conferem com o cálculo manual nos dois formatos; estrutura comparada com o PDF de exemplo (só rótulos e posições).
- **Risco aceito pelo usuário**: versão do runtime do Crystal nos clientes (`TODO(RUNTIME_VERSION)` da constituição). Nada foi enviado a clientes (Princípio XII).

## 2026-12-28 — Versão em espanhol de ExtratoCaixaBanco_NOVO (feature 006, lote 1 Financeiro)
- **Arquivo**: `FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO_ES.rpt` (novo; **GERAL** — pasta de módulo FINANCEIRO). SHA-256 do `_ES`: `1EC302E574D1EA2A3AEDDB91635F894FC7297EA9AB14F13D857EBA06277367A7`.
- **Origem** `ExtratoCaixaBanco_NOVO.rpt` (vigente): NÃO alterado; SHA-256 antes e depois `CBECB1A9496D1B221116D4B3BD4A5CCA8CAFDF05DAF28E98740EDF26FBB80EDA`. Backup: `BACKUPS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO_20261228-1624.rpt` (hash idêntico).
- **Motivo**: Princípio XIV, versão em espanhol (Uruguai) dos relatórios gerais; glossário v4 aprovado (`.specify/memory/glossario-es.md`).
- **Alterado só no `_ES`**: 13 textos fixos e 1 fórmula (literais de exibição); largura do objeto Text12 ("VALOR DE ENTRADA") de 1425 para 1545 twips (Left 6980→6860), autorizado por D-14, sem sobrepor vizinho.
- **Não alterado**: conexões, credenciais, campos de dados, nomes de campos/fórmulas/grupos/seções, literais de lógica, empresa e logo.
- **Validação**: abre em x86 (motor 13.0.33.4485); dados fictícios, PT × ES com mesma estrutura e números idênticos, diferenças só em textos fixos; sem estouros novos; hash dos 73 `.rpt` da linha de base inalterados. Detalhe: `specs\006-versao-espanhol-relatorios-gerais\evidence\lote-financeiro.md`.
- **Pendência**: `PagamentosContaContabil_NOVO_ES` não gerado (aguarda confirmação do usuário de que o `_NOVO` está definitivo, D-02). Nada foi enviado a clientes (Princípio XII).

## 2026-12-28 — Versão em espanhol dos Relatórios Padrões (feature 006, lote 2)
- **`Relatórios Padrões\EstoqueSaldoFamilia_ES.rpt`** (novo; **GERAL**): SHA-256 `6261BFB7EC502B8B7FA44D8A9D93DB17205AD18B5B53A66B542D047C5B726D2E`. Origem `EstoqueSaldoFamilia.rpt` NÃO alterada, SHA-256 antes e depois `9F327EB488DF24A4FBA856A1BC0D537CFD6EB4F7FD0A996BC4C24A3C8E96E457`. Backup: `BACKUPS\Relatórios Padrões\EstoqueSaldoFamilia_20261228-1654.rpt` (hash idêntico). Ajuste de largura (D-14, aprovado pelo usuário): `Text14` ("Precio de Costo") Left 9170 → 9170, Width 930 → 1200 twips (borda direita 10100 → 10370). Corte herdado do PT: `Text28` ("Precio de Venta" mostra "Ven", igual ao PT).
- **`Relatórios Padrões\OrdemServico_ES.rpt`** (novo; **GERAL**): SHA-256 `12EEC58B86FC6892C41EB2CF2ECF3FBDB2B9B8A15B5EEF43D92570EFD2BEDC4D`. Origem `OrdemServico.rpt` NÃO alterada, SHA-256 antes e depois `D9C62D207C8A49FB02632BA1D1A6CCFA5583B4FA8F3017F6DAB4A96F6403F269`. Backup: `BACKUPS\Relatórios Padrões\OrdemServico_20261228-1654.rpt` (hash idêntico). Exceção por objeto (glossário v5): `Text7` "C.P.: {cep}" (demais relatórios: "Cód. Postal:"); `Text48` "TOTAL DESC. GENERAL:" (sem alterar larguras). **Texto de garantia (`Text52`) com 4 linhas no ES (PT: 3)**, sem colisão. **Condição: a revisão do cliente é necessária para ENTREGAR `OrdemServico_ES` (D-13).**
- **`Relatórios Padrões\OrdemServicoModelo2_ES.rpt`** (novo; **GERAL**): SHA-256 `69694EF0E6F67D6FA9493A9DDBC7BCD9CB0B24A13447672AF042A6104419298A`. Origem `OrdemServicoModelo2.rpt` NÃO alterada, SHA-256 antes e depois `68575A214119D630ECC1429C89FAEDC2303868551C3AD23CB0D2C2448A093F7D`. Backup: `BACKUPS\Relatórios Padrões\OrdemServicoModelo2_20261228-1654.rpt` (hash idêntico). Ajustes de largura (D-14, aprovados pelo usuário): `Text3` nos subrelatórios `ObjetoManutencao` e `ObjetoManutencao2.rpt` ("Matrícula: {placa}"): Left 45 → 0, Width 1395 → 1452 twips (borda direita 1440 → 1452).
- **`Relatórios Padrões\OrdemServicoOficina_ES.rpt`** (novo; **GERAL**): SHA-256 `91877740121FD86E078FD1258F453BF2E0788B11A4BB3F16A5BE3C107B093AB6`. Origem `OrdemServicoOficina.rpt` NÃO alterada, SHA-256 antes e depois `30A7849C96892E8A0B42F1F5C2319F2FF44BADED5D82100E353A3AE6C625CE8D`. Backup: `BACKUPS\Relatórios Padrões\OrdemServicoOficina_20261228-1654.rpt` (hash idêntico). Sem ajuste de largura. Achado no PT (não alterado): `Text47` imprime a chave literal "{empresa_bairro}" (ver `achados-pt.md`).
- **`Relatórios Padrões\OrdemServico_ES_PESOS.rpt`** (novo; variante de moeda, FR-020): SHA-256 `13653536ED05CD5CB26806DF0C85EA6D616272A3AF20D34FF9202DC390299A92`, gerado do PT vigente `OrdemServico.rpt` (não do `_ES`). Alterados só símbolo e formato de moeda de 12 campos numéricos (principal: ValorTotalProdSemDesconto2, ValorTotalServSemDesconto1, TotalDescontos1, TotalGeral1; subrelatórios CondicoesPagamento, Itens, Servicos): símbolo `R$ ` → `$U `, decimal `,` e milhar `.` (já eram), sem converter valores. Textos iguais ao `OrdemServico_ES` (inclusive as exceções por objeto).
- **Motivo**: Princípio XIV; glossário v5 aprovado. **Não alterado**: conexões, credenciais, campos de dados, nomes de campos/fórmulas/grupos/seções, literais de lógica, empresa e logo.
- **Validação**: abre em x86 (motor 13.0.33.4485); dados fictícios por tabela; PT × ES com números idênticos, mesma estrutura e diferenças só em textos fixos; sem estouros novos; PESOS × ES só difere no símbolo; hash dos 73 `.rpt` da linha de base inalterados. Detalhe: `specs\006-versao-espanhol-relatorios-gerais\evidence\lote-padroes.md`.
- **Não verificado na renderização (fica para a conferência com dados reais)**: textos dos subrelatórios do D-22 ("Pie del Vehículo mantenimiento"), DIAGNÓSTICO, "Registros de trabajo", "Cierre", e `{@Titulo}`/`{@Filtro}`. A releitura do `_ES` por RAS confirmou os textos gravados.
- Nada foi enviado a clientes (Princípio XII).

## 2026-12-29 — Versão em espanhol de Orcamento + ajuste do usuário em OrdemServico_ES_PESOS (feature 006, lote 2 extra)
- **`Relatórios Padrões\Orcamento_ES.rpt`** (novo; **GERAL**): SHA-256 `4CAACAF97C0C43A8EA19F0A7041C6726F2CFB6AE869E15948B808FB89E07BD0F`. Origem `Orcamento.rpt` NÃO alterada, SHA-256 antes e depois `74B5838F052FF56EED573035CCDC1526D3139CC9B1E0F21F5B7EE68C286DF521`. Backup: `BACKUPS\Relatórios Padrões\Orcamento_20261229-1732.rpt` (hash idêntico). 61 textos e 3 literais de fórmula; sem ajuste de largura.
- **`Relatórios Padrões\Orcamento_ES_PESOS.rpt`** (novo; variante de moeda, FR-020): SHA-256 `F3A549E5C6348CC4DEFBE999D64F9821B3DA7F05ED21CF1C45929E72EC416C47`, gerado do PT vigente. 9 campos numéricos: símbolo `R$ ` → `$U `, decimal `,` e milhar `.`, sem converter valores.
- **Mudança de pasta feita pelo usuário**: `Orcamento.rpt` foi de `VENDAS\Orcamentos\` para `Relatórios Padrões\` (conteúdo idêntico, mesmo hash); commitada junto.
- **Exceções por objeto e termo** (glossário v5): `Text7` "C.P.: {cep}" (demais relatórios: "Cód. Postal:") e `Text14` "TOTAL DESC. GENERAL:", ambos por falta de largura, sem alterar fonte nem largura.
- **`Relatórios Padrões\OrdemServico_ES_PESOS.rpt` alterado manualmente pelo usuário** após o commit do lote 2: `Text29` passou a texto fixo "Ciudad: RIVERA" (antes `Ciudad: {município}/{UF}`) e `Text7` mudou de posição (Left 6598 → 5044, Top 802 → 1092). SHA-256 anterior `13653536ED05CD5CB26806DF0C85EA6D616272A3AF20D34FF9202DC390299A92`; novo `D37F0CC6A0382AE0687026F932BC43740339BF9B44C541D37A78CAFFAE82D1AE`. Registrado como está; este arquivo deixa de ser derivação exata do PT.
- **Validação**: abre em x86 (motor 13.0.33.4485); dados fictícios; PT × ES com números idênticos, mesma estrutura e diferenças só em textos fixos; PESOS × ES só difere no símbolo; hash dos `.rpt` em português inalterados. **Não verificado na renderização**: textos de subrelatórios condicionais, `{@Titulo}`, `{@Filtro}` (conferência com dados reais). Nada foi enviado a clientes (Princípio XII).

## 2026-12-30 — Relatórios de comissão O.S. para a CARTECH (feature 008)

- **Arquivos** (novos; **CLIENTE** CARTECH): `CARTECH\ComissaoOrdemServicoBruto.rpt` (SHA-256 `a1810df95b78efba5a728d4705239d0b07687c9af97a20f41febf77d6d00b9fe`) e `CARTECH\ComissaoOrdemServicoDocumentoBruto.rpt` (`76a8f3262f5e84b2450de774480fe165c368a0fbd533b827126f476ef1ee20ea`).
- **Origens** (**GERAIS**, `VENDAS\Comissao OS\`, não alteradas): `ComissaoOrdemServicoBruto.rpt` (`d23899dd…968ec3`) e `ComissaoOrdemServicoDocumentoBruto.rpt` (`0124543e…ddb39`). Backups com hash idêntico: `BACKUPS\VENDAS\Comissao OS\<Nome>_20261230-0922.rpt`. O `DocumentoBruto` de origem passa a ser controlado no git, sem alteração.
- **Por vendedor**: `@ItemProduto` e `@ItemServico` de `valor_total_com_rateio` para `valor_total_bruto`; `@DocTotalGeral` e `@VendedorTotalGeral` de produtos + serviços para produtos + serviços - desconto.
- **Por documento**:
  - grupo e ordenação: `documento_fiscal_id` → `documento`;
  - `@ValorTotal` e `@ValorVendaGeral`: produtos + serviços → menos o desconto;
  - comissão: `valor_comissao` gravado → (`valor_total` - custo) x percentual (`@ItemComissao`), no detalhado, Simplificado, Resumo Geral e rodapé;
  - "Valor Venda" do Simplificado, do Resumo Geral e rodapé "Valor Total": soma de `valor_total_bruto` → menos o desconto;
  - colunas: "Pessoa" → "Cliente", "Valor Produtos" → "Total Produtos", "Valor Serviços" → "Total Serviços", "Valor Venda" → "Total Geral", "Valor Comissão" → "Vl. Comissão"; novas "Desconto" e "% Comissão"; posições do relatório por vendedor, fundo alternado e espaço entre vendedores.
- **Motivo**: pedido do responsável (Total Geral = Produtos + Serviços - Desconto, desconto uma única vez), spec `specs\008-comissao-cartech`.
- **Conexão de banco**: não tocada.
- **Validação**: dados fictícios, x86, sem divergência (`specs\008-comissao-cartech\evidence\validacao.md`). Runtime do cliente não conferido (risco aceito). Nada foi enviado a clientes.

## 2026-12-30 — Correção do desconto em dobro nos relatórios CARTECH (feature 008)

- **Arquivos** (**CLIENTE** CARTECH): `CARTECH\ComissaoOrdemServicoBruto.rpt` (SHA-256 `d6d80669df840cf00d40e74d87e75798e7ce0dfc5ba5a150330f70e5ed8a9f3f`, antes `a1810df9…b9fe`) e `CARTECH\ComissaoOrdemServicoDocumentoBruto.rpt` (`d6e54cebb879536778330d3c298b9e36da3ca3846565680aa89583fd24ddf59e`, antes `76a8f326…20ea`). Backups com hash idêntico ao anterior: `BACKUPS\CARTECH\<Nome>_20261230-1625.rpt`. Gerais não alterados.
- **Problema** (O.S. 378, dados reais): `valor_total_bruto` chegou já com desconto (2.306,44 + 1.343,56 = 3.650,00) e o desconto era subtraído outra vez (3.225,00 em vez de 3.650,00).
- **Correção**: Produtos, Serviços e "Valor Venda" deixam de usar `valor_total_bruto`. Valor antes do desconto = `valor_total_com_rateio` + desconto do item + desconto em rateio; Total Geral = Produtos + Serviços - Desconto.
- **Conexão de banco**: não tocada.
- **Validação**: dados fictícios (metade dos itens com o campo "bruto" já descontado, mais os valores da O.S. 378), x86, sem divergência. Falta a conferência com dados reais. Nada foi enviado a clientes.
