# Respostas às dúvidas e decisões pendentes (T009 a T013)

Nada foi decidido nem aplicado. Fontes: `inspect-PagamentosContaContabil.md`, `probe-*.txt`, PDF de referência (43 linhas, soma 87.258,27 = Total Geral, 43 planos distintos, 3 contas distintas).

## FR-011(a) Empresa e a coluna "emp" (D-2)
- Campo da empresa: `{lancamentos.empresa_id}`, exibido em `empresaid1` **só no detalhe** (formato detalhado, rótulo "Emp." em `Text20`). Também existem `empresa_razao_social` e `empresa_fantasia`.
- No simplificado não aparece empresa nas linhas, e não há rótulo "emp" (P2). O grupo atual (`conta_contabil_id`) não separa por empresa.
- O PDF mostra "emp" só no cabeçalho, sem valores. **Diferença a decidir**: (A) só o rótulo, como o PDF; (B) rótulo mais o valor de `empresa_id` nas linhas.

## FR-011(b) Ordem (D-1)
- Ordenação atual: Sort[0] = `{lancamentos.conta_contabil_id}`, crescente. Grupo único: o mesmo campo.
- O PDF está em ordem crescente do **código do Plano** (conferido: a sequência do PDF é igual à sua própria ordenação por código).
- **A ordem por `conta_contabil_id` NÃO produz a sequência do PDF**: ela ordenaria por conta (caixa/banco), e o PDF ordena por Plano. As classificações das contas (1.1.01.04, 1.1.02.06, 1.1.02.11) aparecem misturadas ao longo das 43 linhas do PDF.

## FR-011(d) Níveis de agrupamento e uma conta por Plano (D-1)
- O relatório atual tem **um** nível de grupo: `conta_contabil_id`. A linha simplificada atual é "<id> - <nome da conta contábil>" com a soma da conta.
- O PDF tem linhas por **Plano de Contas**, com a conta ao lado: no exemplo, 43 linhas para só 3 contas. Com o agrupamento atual, o mesmo período sairia em **3 linhas** (uma por conta), não 43.
- Leitura provável (por nome de campo, não confirmada com dados): "Plano de Contas" = `operacao_financeira_classificacao`/`_nome` e "Contas" = `conta_contabil_classificacao`/`_nome`. Esses campos existem no relatório e hoje não são usados em nenhum objeto.
- Isto conflita com a decisão 2 (agrupamento por `conta_contabil_id`, não muda). **Opções (nada aplicado)**:
  - A. Manter o grupo atual. O simplificado continua com uma linha por conta; o PDF não é reproduzido nas linhas.
  - B. Passar o grupo/ordem para o Plano (`operacao_financeira_*`) e mostrar a conta na linha. Reproduz o PDF e a ordem, mas altera o agrupamento e os subtotais, e vale também para o detalhado, que não pode mudar.
  - C. Manter `conta_contabil_id` como grupo 1 e criar o Plano como nível 2, só visível no simplificado. As linhas ficam por Plano dentro de cada conta, mas a sequência global não é a do PDF.

## FR-011(c) Formato detalhado (D-5)
- **Existe.** O mesmo arquivo traz os dois formatos, alternados pela fórmula `{@Simplificado}` (0 = detalhado, 1 = simplificado). Seções do detalhado: `PageHeaderSection1`, `GroupHeaderSection1`, `TSection4`, `GroupFooterSection2`, `TSection7`.
- O cabeçalho de página (`PageHeaderSection2`), o rodapé de página (`TSection3`) e a **orientação da página** são comuns aos dois. Qualquer mudança neles muda também o detalhado, que não pode ser alterado. Saída segura (a decidir): objetos novos só visíveis com `@Simplificado = 1`. A orientação (D-6) não pode ser condicional.

## Outros pontos do levantamento (T013)
- **Total Geral**: existe nos dois formatos, `Sum({@VlLiquido})`; nenhum cálculo novo é necessário (FR-029).
- **"Página X de Y", data/hora**: existem.
- **Texto central do rodapé** (D-4): não há objeto "TopCar" para manter fonte/tamanho/posição. Para "Undercar Tecnologia" em verde seria preciso **criar** um objeto de texto. Opções: (A) criar objeto de texto central, Segoe UI 8 como `Text11`, visível só com `@Simplificado = 1`; (B) deixar PENDENTE.
- **Logo**: `Logotipo1` já aparece só na pág. 1. Nada a alterar.
- **Título** (D-5/D-3): `{@Titulo}` vale "Relatório Demonstração" por padrão. Só é preciso mudar a fórmula se o aplicativo não enviar o texto. Mudar a fórmula afeta o detalhado. Opções: (A) deixar como está, o aplicativo define; (B) trocar o texto padrão.
- **Rótulos** (D-7): "Conta Contábil" → "Código - Grupo Conta Contabil" e "Valor Líquido" → "Valor Pago" estão em `PageHeaderSection3`, que só aparece no simplificado. Seguro para o detalhado.
- **Valor Pago** vs `valor_liquido`: o relatório soma `@VlLiquido`. Confirmar que é o mesmo número do "Valor Pago" do PDF.
- **Orientação** (D-6): o relatório está em Retrato; o PDF é Paisagem. Mudar para Paisagem altera os dois formatos.
- **Subrelatórios**: 0. **Fonte de dados**: `lancamentos` e `Imagens`; nenhuma fonte fora da solicitação (FR-026). **Seleção de registros/grupos**: vazia.
- **Identidade fixa**: nenhum texto "AgroAr/LTDA/TopCar" no relatório. `@NomeAplicativo` = "M8 Sistemas" (sem uso).
