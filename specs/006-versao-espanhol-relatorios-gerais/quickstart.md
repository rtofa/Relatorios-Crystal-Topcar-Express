# Quickstart: validar a feature 006

Pré-requisitos: Windows, SDK Crystal (motor 13.0.33.4485) no GAC, PowerShell x86, `..\tools\` presente, árvore git limpa exceto `specs/006-...` (Princípio XIII), `git pull --ff-only` feito.

## Entrega 1: levantamento (somente leitura)
1. Registrar hash SHA-256 dos 34 `.rpt` GERAIS (linha de base).
2. Rodar a sondagem em x86 (`probe-textos-es.ps1`, parâmetros: raiz de RELATÓRIOS, `-EnginePath`), uma vez por arquivo; saída em `evidence/`.
3. Gerar `inventario.md`, `classificacao.md`, proposta de `glossario-es.md`, `viabilidade.md`, `duvidas.md` (`build-inventario-es.py`).
4. Provas de viabilidade em cópias fora de RELATÓRIOS (`ñ ¿ ¡`, literal em fórmula, parâmetro, `GetSubreport`).
5. Conferir: hashes iguais à linha de base; `git status` só mostra `specs/006-...` e o glossário proposto.
Esperado: 34 linhas no inventário; toda ocorrência de texto classificada; glossário sem repetições; PARAR para aprovação.

## Entrega 2: por lote (após aprovação)
1. Pull (`--ff-only`), backup do PT vigente (tamanho e hash idênticos).
2. `implement-es.ps1` gera `<Nome>_ES.rpt` (recusa destino existente).
3. `run-es-testdata.ps1` + `compare-pt-es.py`: números iguais, estrutura igual, relatório de estouro.
4. Changelog, pacote de entrega, revisão de conformidade (inclui XIV), commit e push por caminho.
Esperado: PT com hash idêntico; `_ES` aprovado; nada enviado a clientes.
