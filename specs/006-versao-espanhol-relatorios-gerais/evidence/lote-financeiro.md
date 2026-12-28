# Lote 1 (Financeiro) — validação PT × ES

Data: 2026-12-28. Glossário v4. Motor 13.0.33.4485 (x86).

| Arquivo | Resultado |
|---|---|
| `FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO_ES.rpt` | **APROVADO** |
| `FINANCEIRO\Pagamentos\PagamentosContaContabil_NOVO_ES.rpt` | **NÃO GERADO** (D-02: gerado por último, só depois de o usuário confirmar que o `_NOVO` está definitivo) |

## ExtratoCaixaBanco_NOVO_ES
- PT vigente: `ExtratoCaixaBanco_NOVO.rpt`, SHA-256 antes e depois `CBECB1A9496D1B221116D4B3BD4A5CCA8CAFDF05DAF28E98740EDF26FBB80EDA` (inalterado).
- Backup: `BACKUPS\FINANCEIRO\Extrato Caixa-Banco\ExtratoCaixaBanco_NOVO_20261228-1624.rpt`, hash idêntico.
- `_ES`: SHA-256 `1EC302E574D1EA2A3AEDDB91635F894FC7297EA9AB14F13D857EBA06277367A7`. 13 textos fixos e 1 fórmula (3 literais) alterados; releitura sem divergências.
- Sem subrelatórios, sem gráficos, sem objetos multilinha.
- Dados fictícios: `specs/001-extrato-caixa-geral/evidence/testdata-validacao.json` (mesmo DataSet nos dois).
- Comparação PT × ES (`compare-pt-es.py`): 2 páginas nos dois, mesma estrutura (linhas e posições verticais), **números idênticos**, diferenças só em textos fixos explicados pela tabela (9 linhas), **0 estouros novos**, **0 textos cortados**.
- Hash de TODOS os 73 `.rpt` da linha de base: 0 diferenças (SC-008).

## Estouro tratado (D-14)
`VALOR DE ENTRADA` (Text12, cabeçalho de colunas, alinhado à direita) era cortado como "VALOR DE ENTRAD" com a largura original (1425 twips). Alargado só o próprio objeto, para a esquerda: Left 6980→6860, Width 1425→1545 (borda direita 8405 preservada). Folga até Text2 (termina em 6850): 10 twips, sem sobrepor outro objeto e sem passar da margem. Declarado na tabela (`ajustes_largura`). Reportado ao usuário.

## Observações da renderização
- `{@Titulo}`/`{@Filtro}` (D-09/D-21): o título é definido pelo harness de teste (igual nos dois); a aplicação hospedeira o sobrescreve. Nada a confirmar neste lote além de a fórmula manter a sintaxe (releitura OK).
- "Página" é igual em espanhol (sem alteração).
- Rodapé: o carimbo de data/hora muda a cada execução e foi ignorado na comparação.

## Pendências
Nenhuma neste arquivo. `PagamentosContaContabil_NOVO_ES` aguarda a confirmação de D-02.
