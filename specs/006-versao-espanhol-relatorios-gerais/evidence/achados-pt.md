# Achados para uma feature de relatórios em português (fora da feature 006)

Registrados no G1 (D-17 e D-20); nada disso é alterado na 006.

| ID | Relatório | Achado | Ação sugerida na feature de PT |
|---|---|---|---|
| D-17 | `OrdemServicoCliente.rpt` e outros 33 (94 objetos) | O campo booleano `{@cabpagamento}` (fórmula `shared booleanvar cabpagamento;`) imprime "Verdadeiro" (valor, não texto fixo; objetos `cabpagamento1`, `cabpagamento3`, `cabpagamento2`) | Ocultar/suprimir o campo |
| D-20 | relatório com o texto 10 ("Atendente: {documento.vendedor_id} - {documento.vendedor_razao_social}") | Rótulo "Atendente" ligado a `vendedor_id` | Corrigir o rótulo (ou o campo) |
