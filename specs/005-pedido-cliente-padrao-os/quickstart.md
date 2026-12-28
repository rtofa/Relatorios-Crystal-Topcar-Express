# Quickstart: validar a feature 005 de ponta a ponta

Guia de execução e conferência. Detalhes de formato em [contracts/levantamento.md](./contracts/levantamento.md) e de entidades em [data-model.md](./data-model.md). Todos os scripts ficam em `..\tools\` e rodam em PowerShell x86:
`C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass -File <script> ...`
O caminho do motor vai em `-EnginePath` (GAC, versão 13.0.0 do motor 13.0.33.4485).

## Pré-requisitos

1. `git status` limpo, exceto a pasta da feature (Princípio XIII a). **Pendência**: o PDF de exemplo está untracked em `REFERENCIAS\`; precisa ser ignorado ou movido para o `git pull` poder rodar sem parar.
2. `git pull --ff-only` na `main` (XIII a).
3. Gate x86: o processo é de 32 bits; senão PARAR.
4. Hashes de partida (plan.md): modelo `8d125938…f84f6`, base `e587264d…2505c`, PDF `17f84387…92980`. Divergência ⇒ PARAR.

## Entrega 1: levantamento (somente leitura)

1. `first-test.ps1` no modelo e na base: abre por cópia temporária, sem salvar; registra versão do motor e hash antes e depois (iguais).
2. `baseline-rpt.json`: SHA-256 de todos os `.rpt`.
3. `inspect-rpt.ps1` no modelo e na base; `probe-modelo-pedido.ps1` para ordenação, formatos, gráficos e "Verdadeiro"; `audit-identidade.ps1` para nome da empresa e logo.
4. Estrutura do PDF de exemplo com `pdf_layout.py` (sem números nem nomes).
5. `build-levantamento.py` monta `levantamento.md`; escrever `duvidas.md` e `pendencias.md`.
6. Conferir: nenhum `.rpt` novo; hashes do modelo, da base e dos demais iguais à linha de base; soma do quadro-resumo igual ao total de itens.
7. **PARAR** e apresentar ao usuário (Gate G1). Esperado: tabela completa, dúvidas listadas, nada criado.

## Entrega 2: criação (só após confirmação escrita)

1. `git pull --ff-only` de novo; árvore limpa (XIII a).
2. `backup-rpt.ps1` do `PedidoCliente.rpt` (espelha `BACKUPS\VENDAS\Pedidos\`): tamanho e hash idênticos.
3. `create-new-report.ps1`: cria `VENDAS\Pedidos\PedidoCliente_NOVO.rpt` como cópia da base; recusa colisão.
4. `implement-pedido-padrao.ps1`: aplica só os itens aprovados com equivalente; PENDENTES ficam de fora; nenhum texto fixo trocado sem decisão; conexões iguais às da base.
5. `validate-open.ps1`: abre base e novo (x86) e compara conexão, tabelas e campos de banco.
6. `build-pedido-testdata.py` + `run-pedido-testdata.ps1` + `export-pdf.ps1`: PDF com dados fictícios, incluindo os subrelatórios.
7. `compare-pdf-structure.py` contra o PDF de exemplo (estrutura e formato) e contra o modelo; totais contra `calculo-manual.md`.
8. Confirmar hash do modelo, da base e dos demais `.rpt` iguais à linha de base.
9. Registrar em `BACKUPS\CHANGELOG.md`; gerar `pacote-entrega.md`.
10. Conformidade (Governança): pull feito, backup confirmado, classificação GERAL registrada, changelog gravado, validação sem divergência; só então commit e push por caminho (XIII c, d). Entrega sem envio a clientes.

## Resultado esperado

`PedidoCliente_NOVO.rpt` abre e passa na verificação x86; 100% dos itens do modelo com contrapartida ou PENDENTE; totais fictícios conferem com o cálculo manual; 0 `.rpt` com hash alterado.
