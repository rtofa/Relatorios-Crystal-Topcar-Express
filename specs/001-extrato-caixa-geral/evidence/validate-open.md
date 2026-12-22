# Validacao de abertura e de conexao (T026, somente leitura)

- Data/hora: 2026-12-21 08:41:48
- Motor: 13.0.33.4485 (processo 32 bits); abertura por copia temporaria, nada salvo
- Base: C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\ExtratoCaixaBanco.rpt
- Novo: C:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\ExtratoCaixaBanco_NOVO.rpt
- abre_sem_erro: **True** (os dois relatorios abriram)

| Item | Base | Novo | Igual |
|---|---|---|---|
| Conexoes (assinatura SHA-256 de tipo/servidor/banco/atributos; credenciais nao impressas) | 2 conexao(oes), 5CC0C013C8B7 | 2 conexao(oes), 5CC0C013C8B7 | True |
| Tabelas e campos (nome, local, tipo) | 2: extrato_caixa (46 campos); Imagens (2 campos) | 2: extrato_caixa (46 campos); Imagens (2 campos) | True |
| Formulas (nome e texto) | 17 | 17 | True |
| Parametros | 0 | 0 | True |
| Subrelatorios | 0 | 0 | True |
| Secoes / objetos (informativo; o layout mudou de proposito) | 18 / 63 | 18 / 67 | - |
| SHA-256 do arquivo | 73A59A3426661C7F44F4005AA36E61CCFB9EBFF6C6DFCD14B0EA6E6D07D0B0D0 | 84CFAECCAB95AEC4AB7D4FB4641921B3C12D02D77AA6DB71DADDFDF05CBE0344 | False (diferente e esperado: layout alterado) |

- Conexao, tabelas, campos, formulas, parametros e subrelatorios inalterados: **True**
