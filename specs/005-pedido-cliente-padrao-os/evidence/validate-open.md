# Validacao de abertura e de conexao (T026, somente leitura)

- Data/hora: 2026-12-28 11:21:51
- Motor: 13.0.33.4485 (processo 32 bits); abertura por copia temporaria, nada salvo
- Base: C:/Users/conta/MEUS PROJETOS/Relatórios Crystal/RELATÓRIOS/VENDAS/Pedidos/PedidoCliente.rpt
- Novo: C:/Users/conta/MEUS PROJETOS/Relatórios Crystal/RELATÓRIOS/VENDAS/Pedidos/PedidoCliente_NOVO.rpt
- abre_sem_erro: **True** (os dois relatorios abriram)

| Item | Base | Novo | Igual |
|---|---|---|---|
| Conexoes (assinatura SHA-256 de tipo/servidor/banco/atributos; credenciais nao impressas) | 2 conexao(oes), DB6E55387D4D | 2 conexao(oes), DB6E55387D4D | True |
| Tabelas e campos (nome, local, tipo) | 2: documento (79 campos); Imagens (2 campos) | 2: documento (79 campos); Imagens (2 campos) | True |
| Formulas (nome e texto) | 8 | 8 | True |
| Parametros | 0 | 0 | True |
| Subrelatorios | 0 | 0 | True |
| Secoes / objetos (informativo; o layout mudou de proposito) | 11 / 54 | 11 / 64 | - |
| SHA-256 do arquivo | E587264DC5221EA90D573F7AB9F1CCF0457D988A937CB219CB8E1FEDDBD2505C | ABB66BF070F1B594E3540098E6215CC154FDA8C34E2C0D95EB6A55FAEDA71520 | False (diferente e esperado: layout alterado) |

- Conexao, tabelas, campos, formulas, parametros e subrelatorios inalterados: **True**
