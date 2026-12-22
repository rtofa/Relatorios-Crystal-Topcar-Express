# Research: Layout de referência para PagamentosContaContabil

Sem `NEEDS CLARIFICATION` no contexto técnico. Decisões de abordagem:

## D1. Ferramentas
- **Decisão**: reaproveitar `..\tools\` (inspeção, backup, cópia, validação, export, comparação). Criar só `implement-pagamentos-layout.ps1` e `build-pagamentos-testdata.py`.
- **Rationale**: o motor, o gate x86 e a abertura por cópia temporária já estão provados nas features 001/002. `implement-layout.ps1` é específico do extrato.
- **Alternativas**: editar no designer à mão (sem rastreio nem hash); adaptar o script da 001 (mistura de regras).

## D2. Levantamento sem criar arquivo
- **Decisão**: `inspect-rpt.ps1` abre por cópia temporária, sem salvar; a saída vai para fora de RELATÓRIOS e, depois, para `evidence\`. Hash do original antes e depois.
- **Rationale**: atende "somente leitura" e SC-002.
- **Alternativa**: abrir direto o original (risco de bloqueio/alteração).

## D3. Dados de teste
- **Decisão**: DataSet fictício montado a partir do PDF de referência (linhas de Plano de Contas, conta e valor), na mesma estrutura de tabelas do relatório, executado no original e no novo.
- **Rationale**: sem conexão com banco; permite comparar valores entre original e novo e reproduzir o Total Geral 87.258,27.
- **Alternativa**: banco real (proibido/indisponível).

## D4. Itens PENDENTES e "emp"
- **Decisão**: título mantido, coluna vazia, palavra "PENDENTE" não impressa. Conteúdo de "emp" só após decisão do usuário.
- **Rationale**: decisão da feature 001 e FR-005/FR-021.

## D5. Verde do rodapé
- **Decisão**: RGB 0,128,0, alterando só texto e cor do objeto "TopCar" (fonte, tamanho e posição intactos), registrado no changelog.

## D6. Comparação de layout
- **Decisão**: `pdf_layout.py` extrai posições/textos do PDF de referência e do exportado; tolerância de posição e fontes a 75% (limitação do motor de teste) tratadas como conhecidas.
- **Rationale**: método já usado na 001.

## D7. Pontos que só o levantamento responde (não decididos aqui)
Campo da empresa e se aparece nas linhas; ordem por `conta_contabil_id` vs código do Plano; formato detalhado; níveis de agrupamento e contas por Plano; existência de Total Geral, "Página X de Y", logo (variável) e nome da empresa; subrelatórios; presença de AgroAr fixo.
