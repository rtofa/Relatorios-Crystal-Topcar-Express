# Research: Reorganização dos .rpt (feature 004)

## R1 — Como mover sem alterar nada
**Decision**: `Move-Item` na mesma unidade (renomeia entrada de diretório, bytes intactos), um arquivo por vez, com hash SHA-256 de origem registrado antes e conferido no destino; também registrar tamanho e data de modificação antes/depois.
**Rationale**: mover na mesma unidade não reescreve conteúdo; hash prova integridade; evita cópia+exclusão (Princípio IX).
**Alternatives**: copiar e apagar origem (viola IX); robocopy /MOV (mesmo efeito, menos controle por arquivo).

## R2 — Obter o título do relatório
**Decision**: abrir cada `.rpt` por cópia temporária (`OpenReportByTempCopy`, x86) e ler `SummaryInfo.ReportTitle`; se vazio, usar o texto do cabeçalho (`{@Titulo}` ou texto do PageHeader) e rebaixar a certeza. Título do nome do arquivo não conta como evidência.
**Rationale**: o título pedido pelo usuário vive no conteúdo; a cópia temporária não trava nem altera o original.
**Alternatives**: ler strings do binário (frágil); usar só o nome (não é "confirmar pelo conteúdo").

## R3 — Grau de certeza
**Decision**: ALTA = nome, título e conteúdo concordam com o mapa; MÉDIA = nome concorda, título ausente/genérico; BAIXA = divergência ou sem evidência (vira "A CONFIRMAR"). Os 4 arquivos do usuário entram como "A CONFIRMAR" com evidência e sugestão.

## R4 — Backup da reorganização
**Decision**: `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>\` com os 31 `.rpt` pelos nomes originais (cópia plana, como estava a raiz), tamanho e hash conferidos um a um; se algum não bater, nada é movido. Backups antigos em `BACKUPS\` ficam onde estão.

## R5 — Referências a atualizar (levantamento prévio, somente leitura)
Fatos medidos: ~105 arquivos de texto fora de `BACKUPS`/clientes contêm ".rpt" (maioria: `specs\001` e `specs\002` `evidence`, com 13 e 61 arquivos); `BACKUPS\CHANGELOG.md` 30 citações; constituição 10; `CLAUDE.md` 0. A maioria cita **nome** (ex.: `OrdemServicoDocumento_UF.rpt`), não caminho.
**Decision**: classificar cada citação em (a) caminho completo, (b) local textual ("na raiz", "raiz de RELATÓRIOS"), (c) só nome. Atualizar (a) e (b) que se referem aos arquivos movidos; (c) não muda. Entradas históricas do changelog mantêm o texto, e a nova entrada traz a tabela origem→destino. O `baseline-rpt.json` (001–003) tem campo `path` relativo à raiz: atualizar só o `path` (hashes intocados) e gerar `baseline-reorganizacao.json` novo.
**Rationale**: reescrever nomes soltos não ajuda e falsifica o registro histórico; o usuário pediu atualizar "caminhos citados". A constituição só cita a raiz como regra antiga ou em exemplos; o levantamento diz quais linhas.
**Alternatives**: substituir todo nome por caminho (altera o histórico, ruído); não atualizar nada (viola FR-012).
**Risco**: confirmar essa política na aprovação do mapa.
**Decisão do usuário (2026-12-22)**: atualizar só documentos vivos (specs vivas, CLAUDE.md); `evidence` e entradas antigas do changelog ficam como registro histórico; o changelog novo traz a tabela origem→destino. Baseline: só o campo `path`.

## R6 — Edição segura dos documentos
**Decision**: antes de editar, copiar cada documento a atualizar para `tools\backup-docs-reorganizacao\` (fora de `RELATÓRIOS`), alterar só a substring do caminho (substituição exata, com contagem esperada por arquivo) e gerar um relatório de diferenças. Codificação (UTF-8 com/sem BOM) e quebras de linha preservadas.
**Rationale**: Princípio IX (nada sobrescrito sem cópia); reversível.

## R7 — Efeito nos scripts de `tools`
**Finding**: ~22 scripts citam `.rpt`; os que resolvem o relatório por `ReportsDir + nome` quebram para arquivos movidos. Fora do escopo (Princípio X e pedido do usuário). **Decision**: só listar no levantamento e sugerir feature de adaptação.

## R8 — Abertura de verificação
**Decision**: `open-check-all.ps1` percorre o mapa, abre cada arquivo movido por cópia temporária, registra carga OK/erro e as contagens de seções/fórmulas para comparação com o levantamento, e nunca salva. Gate x86 antes (`first-test.ps1`).
