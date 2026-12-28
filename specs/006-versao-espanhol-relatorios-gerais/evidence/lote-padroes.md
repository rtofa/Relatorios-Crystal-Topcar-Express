# Lote 2 (Relatórios Padrões) — validação PT × ES em rascunho

Data: 2026-12-28. Glossário v4. Motor 13.0.33.4485 (x86). **Estado: APROVADO** (validação com os arquivos reais gerados em `Relatórios Padrões\`; os 5 passaram).

Dados: DataSet fictício por tabela (`run-generico-testdata.ps1` + `build-generico-testdata.py`), o mesmo para PT e ES; OrdemServico usa as linhas de `specs/002-variacoes-agrupamento-os/evidence/testdata-os-ficticio.json`.

| Arquivo | Resultado em rascunho |
|---|---|
| `EstoqueSaldoFamilia_ES` | **APROVADO** (D-14 em `Text14`; corte herdado do PT em `Text28`) |
| `OrdemServicoModelo2_ES` | **APROVADO** (D-14 em `Text3` dos subrelatórios `ObjetoManutencao` e `ObjetoManutencao2.rpt`) |
| `OrdemServicoOficina_ES` | **APROVADO** (sem ajuste) |
| `OrdemServico_ES` | **APROVADO** (após as decisões abaixo; linha adicional na garantia) |
| `OrdemServico_ES_PESOS` | Comparação ES × PESOS **aprovada** (14 campos `R$`→`$U`, 12 objetos alterados, valores idênticos) |

## Ajustes D-14 aplicados (declarados em `ajustes_largura` nas tabelas)
- `EstoqueSaldoFamilia.Text14` ("Precio de Costo", alinhado à direita, fonte 8): 930 → 1200 twips, para a direita (R 10100 → 10370); sem vizinho à direita, dentro da margem útil (11186). O PT já cortava "Preço de Cus".
- `OrdemServicoModelo2` subrelatórios `ObjetoManutencao` e `ObjetoManutencao2.rpt`, `Text3` ("Matrícula: {placa}"): Left 45 → 0, Width 1395 → 1452 (borda direita 1440 → 1452; folga de 15 até `Text4`). "Matrícula: ABC-1234" (~1440 twips) cortava o último dígito.
- `OrdemServicoOficina`: nenhum ajuste necessário.

## Decisões do usuário sobre os estouros (2026-12-28) e resultado
1. `OrdemServico.Text7`: "Cód. Postal:" → **"C.P.:"** (exceção só desse objeto; glossário v5, seção 11). "C.P.: 12345-678" cabe em 1844 twips na fonte 12 (não foi preciso "CP:"). Sem alterar fonte nem largura.
2. `OrdemServico.Text48`: "TOTAL GENERAL DE DESCUENTOS:" → **"TOTAL DESC. GENERAL:"** (glossário v5, linha 110). Sem alargar; aparece inteiro.
3. Ajustes de largura D-14 aprovados pelo usuário (valores antes → depois no changelog).

## Quebra de linha adicional (informativo, D-13)
`OrdemServico.Text52` (garantia): ES com 4 linhas (PT: 3); a 4ª cai em y=98,4 dentro da moldura `Box6`, sem colisão. Revisão do cliente é condição para ENTREGAR `OrdemServico_ES`.

## Cortes herdados do PT (não pioram no ES)
`EstoqueSaldoFamilia.Text28` ("Preço/Precio de Ven..."), "UNIT"/"DESC" nos itens de `OrdemServico`, "Marca" etc. Registrados para o changelog.

## Observações
- D-22 ("Pie del Vehículo mantenimiento"), DIAGNÓSTICO, "Registros de trabajo" e "Cierre" **não apareceram** nas renderizações com estes dados (subrelatórios/seções condicionais sem linhas): a confirmação na renderização fica pendente; a releitura do `_ES` por RAS confirmou os textos gravados.
- `OrdemServicoOficina.Text47` é texto literal "Bairro: {empresa_bairro}" (não é campo): imprime as chaves no PT; o ES mantém a mesma estrutura ("Barrio: {empresa_bairro}"). Registrado em `achados-pt.md`.
- `-Moeda Pesos` implementado em `implement-es.ps1` (só `OrdemServico` e `Orcamento`): símbolo `$U`, decimal vírgula, milhar ponto; não converte valores.

## Não verificado na renderização (fica para a conferência com dados reais)
Textos dos subrelatórios do D-22 ("Pie del Vehículo mantenimiento"), DIAGNÓSTICO, "Registros de trabajo" e "Cierre", e `{@Titulo}` / `{@Filtro}`: não apareceram com os dados fictícios. A releitura por RAS confirmou o que foi gravado.

## Hash
Todos os 73 `.rpt` da linha de base (`hash-antes-todos.txt`): 0 diferenças antes do commit.
