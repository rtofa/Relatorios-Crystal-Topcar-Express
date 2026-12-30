# Research: decisões técnicas

Sem itens NEEDS CLARIFICATION em aberto. Base: [levantamento.md](levantamento.md).

## R1 - Como gerar a linha por documento
- **Decision**: grupo dentro do vendedor, linha no rodapé, Detail suprimida.
- **Rationale**: as fórmulas com variáveis compartilhadas do total de comissão continuam sendo avaliadas com Detail suprimida.
- **Alternatives considered**: agregar na origem dos dados (fora do escopo).

## R2 - Campo do grupo
- **Decision**: `comissoes.documento`.
- **Rationale**: o usuário informa que o número identifica cada documento; `documento_fiscal_id` nulo vira 0 e juntava documentos no teste.
- **Alternatives considered**: `documento_fiscal_id` (usado primeiro, substituído).

## R3 - Somas
- **Decision**: fórmulas `Sum(...)` sobre fórmulas por item sem efeito colateral.
- **Rationale**: `@ValorComissao` acumula em variável compartilhada e não pode ser somada.
- **Alternatives considered**: totais correntes.

## R4 - eh_servico nulo
- **Decision**: aceitar a limitação.
- **Rationale**: o relatório converte nulo em padrão (nulo vira 0); o usuário conferiu que o campo não aceita nulo.
- **Alternatives considered**: tratamento de nulo por fórmula (testado, sem efeito); desligar a conversão no relatório (mudaria outros cálculos; não testado).
- **Nota**: `@ItemProduto` e `@ItemServico` ainda começam com `if IsNull(...)`. Essa guarda não tem efeito enquanto a conversão de nulos estiver ligada.

## R5 - Forma de alterar o .rpt
- **Decision**: SDK ReportAppServer em x86, partindo sempre de uma cópia do original.
- **Rationale**: permite criar grupo, fórmulas e objetos; a reconstrução é repetível.
- **Alternatives considered**: edição manual no designer.

## R6 - Comparação antes x depois
- **Decision**: texto extraído com `pdftotext -raw` e comparação dos blocos de desenho do PDF no Simplificado.
- **Rationale**: `-layout` embaralha as linhas; a única diferença de desenho é o horário de impressão.
- **Alternatives considered**: `pdftotext -bbox` (não suportado pela versão instalada).
