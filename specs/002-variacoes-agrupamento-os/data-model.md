# Data Model: Variações de agrupamento

- **BaseReport**: nome, caminho (raiz), hash SHA-256, assinatura (conexões por hash, tabelas, campos, fórmulas, seções).
- **Agrupamento**: nome no sistema (19), nome de arquivo, estado ∈ {SemArquivo (Documento), Pendente, Aprovado, ACompor/AData (aguarda escolha), Criado}, campo equivalente (`tabela.campo`), tipo do campo.
- **DependenciaDocumentoId**: tipo (fórmula, total, seção, resumo, grupo), nome, trecho, decisão do usuário ∈ {manter, trocar}.
- **Variacao**: Agrupamento + arquivo, hash, backup do base, campo do grupo, direção (Ascendente), ocorrências trocadas na TotalMargemPercentual, resultado da validação.
- **EntradaChangelog**: data, arquivo (GERAL), grupo e fórmula alterados, valor anterior → novo, motivo.

Regras: Agrupamento só vira Criado após Aprovado; Variacao só difere do base em grupo e TotalMargemPercentual.
