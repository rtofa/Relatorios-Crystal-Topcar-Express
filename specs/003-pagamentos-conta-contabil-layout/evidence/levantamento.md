# Levantamento: PagamentosContaContabil.rpt × PDF de referência (entrega 1)

Somente leitura. GERAL (raiz). Hash do original antes/depois: `0D237C94…37DDBFC`, inalterado. Gate x86: APROVADO (motor 13.0.33.4485). Nenhum .rpt criado.

- Tabela completa: [correspondencia.md](correspondencia.md) · Pendências: [pendencias.md](pendencias.md) · Dúvidas e opções: [duvidas.md](duvidas.md) · Clientes: [clientes-geral.md](clientes-geral.md)

## Resumo
1. O relatório já tem os dois formatos (`@Simplificado`), cabeçalho com nome/logo por página, "Página X de Y", datas, faixa "Relatório Simplificado/Resumido", rodapé com data/hora e Total Geral. Muito do PDF já existe.
2. **Maior diferença**: o PDF tem uma linha por **Plano de Contas** (43 linhas, 3 contas); o relatório agrupa só por **conta contábil**. Com a decisão atual (agrupamento não muda), o simplificado sairia com 1 linha por conta e fora da ordem do PDF.
3. Pendentes: texto central do rodapé (não há objeto "TopCar"), rótulo "emp" no simplificado, traço, filete pontilhado e fundo cinza.
4. Cabeçalho/rodapé de página e orientação são comuns ao detalhado, que não pode mudar. Retrato × Paisagem é uma diferença.
5. Lista de clientes do relatório geral: só o usuário tem.
6. Runtime dos clientes: ainda não informado (FR-027).

## Decisões necessárias do usuário
- **D-1** Agrupamento/ordem (opções A, B, C em `duvidas.md`). Confirmar também que Plano = `operacao_financeira_*` e Conta = `conta_contabil_classificacao/_nome`.
- **D-2** "emp": só rótulo (A) ou rótulo + valor nas linhas (B).
- **D-3** Título: manter `{@Titulo}` ou trocar o texto padrão.
- **D-4** Texto central do rodapé: criar objeto "Undercar Tecnologia" verde (visível só no simplificado) ou deixar PENDENTE.
- **D-5** Aceita limitar as mudanças ao simplificado usando visibilidade por `@Simplificado = 1` nos objetos novos?
- **D-6** Orientação: manter Retrato (não altera o detalhado) ou passar para Paisagem (altera os dois).
- **D-7** Rótulos "Código - Grupo Conta Contabil" e "Valor Pago" no simplificado (seguro).
- **D-8** Criar objetos de layout sem dado (traço, filete, fundo cinza)? Não são campos de banco.
- **D-9** Runtime dos clientes: informar a versão ou aceitar o risco.
- **Lista de clientes** que usam o relatório.
