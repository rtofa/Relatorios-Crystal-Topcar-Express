# Mapa de destino proposto (T009/T010)

Fonte: `survey-fatos.json` (leitura por copia temporaria, x86, sem salvar; motor 13.0.33.4485) e `baseline-reorganizacao.json`.
**Nada foi movido.** Todos os destinos sao GERAIS (pasta de modulo, constituicao v1.3.0). Titulo: nenhum arquivo traz "Titulo do relatorio" em Resumo; a formula `{@Titulo}` tem o padrao generico "Relatorio Demonstracao" em todos (e definida na execucao). Por isso a evidencia de conteudo e o texto de cabecalho, a tabela de dados e as colunas.

| # | Arquivo | Titulo/evidencia de conteudo | SHA-256 | Destino proposto | Certeza | Status |
|---|---|---|---|---|---|---|
| 1 | `ComissaoOrdemServicoDocumentoLiquido.rpt` | tabela comissoes, "Relatorio Simplificado/Resumido", colunas Vendedor/Documento/% Comissao; nome cita Ordem de Servico, mas o conteudo nao diz o tipo do documento | `336B9B6BE75E53AE…` | `VENDAS\Comissao OS` | MEDIA | proposto |
| 2 | `ComissoesLiquido.rpt` | cabecalho e colunas IGUAIS aos de ComissaoOrdemServicoDocumentoLiquido; o nome nao cita OS e o conteudo nao informa o tipo do documento | `E20EECDCD917C856…` | `VENDAS\Comissao OS` | MEDIA | proposto |
| 3 | `EstoqueSaldoFamilia.rpt` | [decisao do usuario 2026-12-22: Relatorios Padroes, condicionado a emenda v1.4.0] tabela estoque, colunas Codigo/Descricao/Estoque Atual/Preco de Venda/Preco de Custo, parametro produto_id: e relatorio de ESTOQUE, que nao e VENDAS nem FINANCEIRO. Nao existe pasta de modulo para ele na constituicao v1.3.0; deixar na raiz o torna NAO CLASSIFICADO. Opcoes: (1) emenda criando o modulo ESTOQUE; (2) outra pasta existente | `9F327EB488DF24A4…` | `Relatórios Padrões` | BAIXA | proposto |
| 4 | `ExtratoCaixaBanco.rpt` | tabela extrato_caixa; colunas Conta/Saldo/Valor Entrada/Valor Saida (feature 001) | `73A59A3426661C7F…` | `FINANCEIRO\Extrato Caixa-Banco` | ALTA | proposto |
| 5 | `ExtratoCaixaBanco_NOVO.rpt` | tabela extrato_caixa; copia de trabalho da feature 001 | `CBECB1A9496D1B22…` | `FINANCEIRO\Extrato Caixa-Banco` | ALTA | proposto |
| 6 | `Orcamento.rpt` | cabecalho "ORCAMENTO", impressao de um documento (Pm-documento.id) | `74B5838F052FF56E…` | `VENDAS\Orcamentos` | ALTA | proposto |
| 7 | `OrcamentoCliente.rpt` | tabela documento, colunas Lcto./Produto-Servico/Pessoa, Simplificado/Resumido; sem texto "ORCAMENTO" no cabecalho (so o nome indica) | `008DEEF2FE4DF0E5…` | `VENDAS\Orcamentos` | MEDIA | proposto |
| 8 | `OrdemServico.rpt` | [decisao do usuario 2026-12-22: Relatorios Padroes, condicionado a emenda v1.4.0] impressao de UM documento ("ORDEM DE SERVICO", parametro Pm-documento.id, 6 subrelatorios), mesma tabela documento; mesmo tipo de Orcamento.rpt (impressao de um documento), que o mapa ja poe na pasta do seu tipo | `D9C62D207C8A49FB…` | `Relatórios Padrões` | MEDIA | proposto |
| 9 | `OrdemServicoDocumento.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `47190C850B8CD8F9…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 10 | `OrdemServicoDocumento_Cliente.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `E9DD15415859B7EB…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 11 | `OrdemServicoDocumento_CondicaoPagamentos.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `A33EDB56A41FDC50…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 12 | `OrdemServicoDocumento_DataEmissao.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `96BB5023E5D48196…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 13 | `OrdemServicoDocumento_EmissaoCliente.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `3BBA738BC70BB881…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 14 | `OrdemServicoDocumento_Empresa.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `A5A7AE5D6343E1C5…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 15 | `OrdemServicoDocumento_Familia.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `DC5643044BE021FD…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 16 | `OrdemServicoDocumento_Fornecedor.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `0DAE3944FA60FED6…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 17 | `OrdemServicoDocumento_Marca.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `491177A27D47A4FC…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 18 | `OrdemServicoDocumento_Municipio.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `57820B138B50D1D2…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 19 | `OrdemServicoDocumento_Produto.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `8A77FC2CC3E1F795…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 20 | `OrdemServicoDocumento_Regiao.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `AC866E9B18BAFD70…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 21 | `OrdemServicoDocumento_Revisao.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `132F89799E3D7005…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 22 | `OrdemServicoDocumento_Status.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `862DE510D4DF580D…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 23 | `OrdemServicoDocumento_TipoAtendimento.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `5B138899DDA8D731…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 24 | `OrdemServicoDocumento_TipoProduto.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `67B39705A2AC84AF…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 25 | `OrdemServicoDocumento_UF.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `DE1F5A103840C47E…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 26 | `OrdemServicoDocumento_Vendedor.rpt` | cabecalho "Relatorio de Ordem de Servico Agrupado por Documento", tabela documento, 5 subrelatorios | `5B11CF810AF8B869…` | `VENDAS\Ordens de Servicos` | ALTA | proposto |
| 27 | `OrdemServicoModelo2.rpt` | [decisao do usuario 2026-12-22: Relatorios Padroes, condicionado a emenda v1.4.0] impressao de UM documento ("ORDEM DE SERVICO: {@NumeroDocumento}", Pm-documento.id, 8 subrelatorios); modelo alternativo da mesma impressao | `68575A214119D630…` | `Relatórios Padrões` | MEDIA | proposto |
| 28 | `OrdemServicoOficina.rpt` | [decisao do usuario 2026-12-22: Relatorios Padroes, condicionado a emenda v1.4.0] impressao de UM documento (cabecalho com empresa, data de emissao e numero do documento, Pm-documento.id, 5 subrelatorios); NAO traz o texto "ORDEM DE SERVICO" no cabecalho lido, so o nome indica OS: confirmar | `30A7849C96892E8A…` | `Relatórios Padrões` | MEDIA | proposto |
| 29 | `PagamentosContaContabil.rpt` | tabela lancamentos; levantamento e validacao da feature 003 | `0D237C942534166D…` | `FINANCEIRO\Pagamentos` | ALTA | proposto |
| 30 | `PagamentosContaContabil_NOVO.rpt` | tabela lancamentos; arquivo novo da feature 003 | `22D1F72836A1DEB5…` | `FINANCEIRO\Pagamentos` | ALTA | proposto |
| 31 | `PedidoCliente.rpt` | tabela documento, mesmas colunas de OrcamentoCliente; sem texto "PEDIDO" no cabecalho (so o nome indica) | `E587264DC5221EA9…` | `VENDAS\Pedidos` | MEDIA | proposto |

## Resumo por destino

- `FINANCEIRO\Extrato Caixa-Banco`: 2 arquivo(s)
- `FINANCEIRO\Pagamentos`: 2 arquivo(s)
- `Relatórios Padrões`: 4 arquivo(s)
- `VENDAS\Comissao OS`: 2 arquivo(s)
- `VENDAS\Orcamentos`: 2 arquivo(s)
- `VENDAS\Ordens de Servicos`: 18 arquivo(s)
- `VENDAS\Pedidos`: 1 arquivo(s)
- (os 4 antes "A CONFIRMAR" estao em `Relatórios Padrões`, ver abaixo)
- Total: 31; todos carregaram sem erro e com hash inalterado: True

## Arquivos com conteudo identico (mesmo hash)

- nenhum

## Os 4 arquivos que eram "A CONFIRMAR" (T010) — decisao do usuario: todos em `Relatórios Padrões`

- **`OrdemServico.rpt`** — destino decidido: `Relatórios Padrões` (certeza do conteudo MEDIA). Evidencia: impressao de UM documento ("ORDEM DE SERVICO", parametro Pm-documento.id, 6 subrelatorios), mesma tabela documento; mesmo tipo de Orcamento.rpt (impressao de um documento), que o mapa ja poe na pasta do seu tipo.
- **`OrdemServicoModelo2.rpt`** — destino decidido: `Relatórios Padrões` (certeza do conteudo MEDIA). Evidencia: impressao de UM documento ("ORDEM DE SERVICO: {@NumeroDocumento}", Pm-documento.id, 8 subrelatorios); modelo alternativo da mesma impressao.
- **`OrdemServicoOficina.rpt`** — destino decidido: `Relatórios Padrões` (certeza do conteudo MEDIA). Evidencia: impressao de UM documento (cabecalho com empresa, data de emissao e numero do documento, Pm-documento.id, 5 subrelatorios); NAO traz o texto "ORDEM DE SERVICO" no cabecalho lido, so o nome indica OS: confirmar.
- **`EstoqueSaldoFamilia.rpt`** — destino decidido: `Relatórios Padrões` (certeza do conteudo BAIXA). Evidencia: tabela estoque, colunas Codigo/Descricao/Estoque Atual/Preco de Venda/Preco de Custo, parametro produto_id: e relatorio de ESTOQUE, que nao e VENDAS nem FINANCEIRO. Nao existe pasta de modulo para ele na constituicao v1.3.0; deixar na raiz o torna NAO CLASSIFICADO. Opcoes: (1) emenda criando o modulo ESTOQUE; (2) outra pasta existente.

## Pontos de atencao

1. `Relatórios Padrões` ainda NAO consta na constituicao (v1.3.0): so e movido depois da emenda v1.4.0 aprovada (pasta GERAL).
2. `ComissaoOrdemServicoDocumentoLiquido.rpt` e `ComissoesLiquido.rpt` tem cabecalho e colunas iguais: o mapa os poe juntos em `VENDAS\Comissao OS` por instrucao do usuario; o conteudo nao confirma que ambos sejam so de OS.
3. `OrcamentoCliente.rpt` e `PedidoCliente.rpt` tem cabecalho e colunas identicos (tabela documento); o conteudo nao distingue orcamento de pedido (a distincao deve estar no filtro aplicado na execucao). Destino por nome.
4. Tipos `ExtratoCaixaBanco_NOVO.rpt` e `PagamentosContaContabil_NOVO.rpt` seguem a pasta do original, como pedido.
