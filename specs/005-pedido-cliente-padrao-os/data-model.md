# Data Model: PedidoCliente_NOVO no padrão do OrdemServicoCliente

Entidades do levantamento e da entrega. Não há banco: tudo é arquivo e evidência.

## Entidades

| Entidade | Atributos principais | Relações e regras |
|---|---|---|
| **Modelo** | caminho `VENDAS\Ordens de Servicos\OrdemServicoCliente.rpt`; SHA-256; tabelas e campos; fórmulas; parâmetros; seção de seleção de registros; grupos; ordenação; seções; objetos; subrelatórios; gráficos | Somente leitura. Hash conferido no início e no fim. |
| **Base** | caminho `VENDAS\Pedidos\PedidoCliente.rpt`; SHA-256; mesmos atributos do Modelo | Nunca alterada. Fonte de dados e de campos do novo. |
| **ItemModelo** | id (`S-nn` seção, `C-nn` campo, `F-nn` fórmula, `P-nn` parâmetro, `G-nn` grupo, `O-nn` ordenação, `R-nn` filtro, `B-nn` subrelatório, `H-nn` gráfico, `T-nn` texto fixo); tipo; nome; definição lida do `.rpt` | Todo ItemModelo tem exatamente um Mapeamento. |
| **Mapeamento** | id do ItemModelo; equivalente na Base (campo, fórmula ou posição) ou **PENDENTE**; critério (R4); campos que faltam | Sem equivalente ⇒ PENDENTE. Nunca campo derivado nem inventado. |
| **TextoFixo** | id; texto exato; onde aparece (seção e objeto); termo que aciona (Ordem de Serviço, O.S., Veículo, Atendente, Orçado/Orçada); proposta | O novo mantém o texto do modelo até decisão. |
| **Dúvida** | id `D-nn`; categoria (texto fixo, formatação, campo estranho, divergência de conceito, formato simplificado, fonte ausente); descrição; evidência; proposta; decisão do usuário (em branco até responder) | Vive em `duvidas.md`. Dúvida sem decisão não é replicada nem corrigida. |
| **LinhaDeBase** | caminho de cada `.rpt` do repositório; SHA-256 | `evidence\baseline-rpt.json`, gerada antes de qualquer outra coisa. |
| **RelatórioNovo** | `VENDAS\Pedidos\PedidoCliente_NOVO.rpt`; SHA-256; log da aplicação | Só existe após a confirmação do usuário (G1). Não sobrescreve nada. |
| **Backup** | `BACKUPS\VENDAS\Pedidos\PedidoCliente_<AAAAMMDD-HHMM>.rpt`; tamanho; SHA-256 | Hash idêntico ao da Base; confirmado antes da cópia. |
| **DadosFictícios** | JSON com a estrutura da tabela do PedidoCliente, casos de borda | Sem dado de cliente real. |
| **Validação** | abertura x86; PDF; comparação estrutural com o Modelo e o exemplo; totais x cálculo manual; hashes | Divergência não explicada bloqueia (Princípio VI). |

## Estados

```text
Levantamento (somente leitura) -> [G1: usuário confirma e decide as dúvidas]
  -> Backup confirmado -> Cópia NOVO -> Itens aplicados -> Validação aprovada
  -> Changelog -> Entrega (sem envio) -> Commit e push (XIII)
Qualquer falha ou ambiguidade: PARAR e perguntar (XI).
```

## Regras de validação

- Todo ItemModelo do levantamento tem Mapeamento (SC-002): contagem de itens do modelo = contagem de linhas da tabela.
- Todo Mapeamento PENDENTE lista os campos que faltam; nenhum equivalente é "aproximado".
- Todo TextoFixo com termo de ordem de serviço tem proposta; nenhum é trocado antes da decisão.
- RelatórioNovo: conexões, servidor, banco e tabelas idênticos aos da Base; nenhum campo de banco novo (SC-007).
- Hash do Modelo, da Base e de todos os outros `.rpt` iguais à LinhaDeBase no fim (SC-004).
