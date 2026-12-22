# Quickstart: validação

0. **G0**: o usuário informa o arquivo base; confirmar que está na raiz (geral). Registrar hash.
1. **Gate de abertura** (x86): `first-test.ps1` no base; deve abrir sem erro, motor 13.0.33.4485.
2. **Levantamento** (somente leitura): listar grupos, dependências de `documento.id`, campos disponíveis, texto da TotalMargemPercentual. Entregar mapa agrupamento→campo/PENDENTE, opções A/B para Emissao/Cliente, Documentos/Itens e Data Emissão, e parecer do cabeçalho.
3. **G1**: o usuário aprova campos, nomes e decide as outras dependências.
4. **Backup** do base em `BACKUPS\` com hash idêntico (reconferir antes do lote) e **baseline** de hashes de todos os .rpt em `evidence\baseline-os.json`.
5. **Criar** cada variação (cópia + 2 alterações), sem sobrescrever.
6. **Validar** cada uma conforme [contracts/variacao.md](./contracts/variacao.md); hash do base e dos demais .rpt inalterado.
7. **Changelog** por arquivo; entregar lista de criados e PENDENTES, indicando GERAL, sem envio.
