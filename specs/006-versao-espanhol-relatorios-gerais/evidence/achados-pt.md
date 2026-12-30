# Achados para uma feature de relatórios em português (fora da feature 006)

Registrados no G1 (D-17 e D-20); nada disso é alterado na 006.

| ID | Relatório | Achado | Ação sugerida na feature de PT |
|---|---|---|---|
| D-17 | `OrdemServicoCliente.rpt` e outros 33 (94 objetos) | O campo booleano `{@cabpagamento}` (fórmula `shared booleanvar cabpagamento;`) imprime "Verdadeiro" (valor, não texto fixo; objetos `cabpagamento1`, `cabpagamento3`, `cabpagamento2`) | Ocultar/suprimir o campo |
| D-20 | relatório com o texto 10 ("Atendente: {documento.vendedor_id} - {documento.vendedor_razao_social}") | Rótulo "Atendente" ligado a `vendedor_id` | Corrigir o rótulo (ou o campo) |

## Achados do lote 2 (2026-12-28)
- `OrdemServicoOficina.rpt`, `Text47` ("Bairro: {empresa_bairro}"): as chaves são texto literal (não há campo no objeto); o relatório imprime "{empresa_bairro}" em vez do bairro. Não corrigido (fora do escopo; PT intocado). O `_ES` mantém a mesma estrutura.
- `EstoqueSaldoFamilia.rpt`: cabeçalhos `Text13`, `Text23`, `Text28`, `Text14` já são cortados no PT ("Refer.fabricant", "Estoque Atua", "Preço de Ven", "Preço de Cus"); largura dos objetos menor que o texto.
- `OrdemServico.rpt`, `Text48` ("TOTAL DESCONTOS GERAL:"): a vírgula final/dois-pontos não aparece (texto no limite da largura).
- `OrdemServico.rpt`, `Text52` (garantia): objeto com 15885 twips de largura, maior que a página (11186).
