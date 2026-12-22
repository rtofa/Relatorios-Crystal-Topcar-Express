# Validacao de abertura e de conexao (T026, somente leitura)

- Data/hora: 2026-12-22 15:14:47
- Motor: 13.0.33.4485 (processo 32 bits); abertura por copia temporaria, nada salvo
- Base: c:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\PagamentosContaContabil.rpt
- Novo: c:\Users\conta\MEUS PROJETOS\Relatórios Crystal\RELATÓRIOS\PagamentosContaContabil_NOVO.rpt
- abre_sem_erro: **True** (os dois relatorios abriram)

| Item | Base | Novo | Igual |
|---|---|---|---|
| Conexoes (assinatura SHA-256 de tipo/servidor/banco/atributos; credenciais nao impressas) | 2 conexao(oes), 5D02A3284CBB | 2 conexao(oes), 5D02A3284CBB | True |
| Tabelas e campos (nome, local, tipo) | 2: lancamentos (45 campos); Imagens (2 campos) | 2: lancamentos (45 campos); Imagens (2 campos) | True |
| Formulas (nome e texto) | 12 | 13 | False |
| Parametros | 0 | 0 | True |
| Subrelatorios | 0 | 0 | True |
| Secoes / objetos (informativo; o layout mudou de proposito) | 12 / 57 | 12 / 61 | - |
| SHA-256 do arquivo | 0D237C942534166D20037C8B0C1144CC1BE1E7A5AE71B1055B8D2ADF437DDBFC | 4F496C78082508DE0A3829A8C8EB69054B6FBB5BBCB9483BC465C6E2DB346CF6 | False (diferente e esperado: layout alterado) |

- Conexao, tabelas, campos, formulas, parametros e subrelatorios inalterados: **False**

> Nota: a unica diferenca em formulas (12 -> 13) e a formula nova autorizada `@GrupoConta` (decisao D-1: grupo por Plano no simplificado, conta_contabil_id preenchido no detalhado). Conexoes, tabelas, campos, parametros e subrelatorios sao identicos.
