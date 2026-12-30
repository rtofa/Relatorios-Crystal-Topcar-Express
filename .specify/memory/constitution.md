<!--
Sync Impact Report
Versão: 1.7.0 -> 1.8.0 (MINOR: nova pasta de CLIENTE `CARTECH`)
Alterado: Princípio II e Restrições de Pastas e Ambiente (lista de pastas de cliente).
Motivo: feature 008, relatórios de comissão O.S. específicos da CARTECH.
Pendente: nenhum.
Aprovada pelo usuário em 2026-12-30.
-->
<!--
Sync Impact Report (histórico)
Versão: 1.6.0 -> 1.7.0 (MINOR: variante de moeda da versão ES e glossário no controle de versão)
Alterados: Princípio XIII(a) (exceção à árvore limpa cobre `.specify/memory/glossario-es.md` em
  edição), XIII(d) (o glossário pode ser commitado quando alterado pela feature), XIV(b)
  (exceção de símbolo e formato de moeda na variante), XIV(d) (nome `<Nome>_ES_<MOEDA>.rpt` só
  para relatórios designados na spec, com autorização do usuário) e XIV(f) (a variante produz os
  mesmos números, diferindo só nos textos fixos e no símbolo e formato de moeda).
Motivo: o glossário é rastreado e fica fora de `specs/NNN-.../`; a feature 006 precisa de
  variante de moeda para relatórios designados na própria spec.
Nota: a v1.6.1 (PATCH do glossário) foi proposta mas nunca gravada; esta emenda a absorve.
Pendente: nenhum.
Aprovada pelo usuário em 2026-12-28.
Histórico: 1.5.0 -> 1.6.0 (MINOR: novo Princípio XIV, Versão em Espanhol)
Adicionado: Princípio XIV. Versão em Espanhol.
Alterados: Princípio II (relatório GERAL exige versão ES), Fluxo Obrigatório de Alteração (novo
  passo 6; antigos 6 a 8 viram 7 a 9), Governance (revisão de conformidade inclui a versão ES).
Pendente: `.specify/memory/glossario-es.md` não existe; será criado e aprovado na feature 006,
  a partir dos textos reais. O PedidoCliente_NOVO entra no escopo da feature 006.
Aprovada pelo usuário em 2026-12-28.
Histórico: 1.4.0 -> 1.5.0 (MINOR: novo Princípio XIII, Controle de Versão)
Alterados: Princípio X, Princípio XII, Fluxo (passos 0 e 8), Governance. Aprovada em 2026-12-28.
-->
<!--
Sync Impact Report (histórico)
Versão: 1.4.0 -> 1.5.0 (MINOR: novo Princípio XIII, Controle de Versão)
Adicionado: Princípio XIII. Controle de Versão.
Alterados: Princípio X (git permitido nos termos do XIII), Princípio XII (push ao repositório do
  projeto não é envio a clientes), Fluxo Obrigatório de Alteração (passos 0 e 8), Governance
  (revisão de conformidade inclui pull feito e push concluído).
Pendente: nenhum. Trechos que ainda usam "raiz" para localizar relatórios NÃO foram alterados
  nesta emenda (listados ao usuário para decisão posterior).
Aprovada pelo usuário em 2026-12-28.
Histórico: 1.3.0 -> 1.4.0 (MINOR: nova pasta GERAL `Relatórios Padrões`)
Alterado: Princípio II e Restrições de Pastas e Ambiente (lista de pastas GERAIS). Aprovada em 2026-12-22.
Histórico: 1.2.0 -> 1.3.0 (MINOR: expansão material da regra GERAL/CLIENTE)
Alterados: Princípio II (classificação por pasta de primeiro nível, listas explícitas),
  IV (backup mantém a estrutura de pastas de origem), VI (movimentação não é alteração de
  conteúdo), X (exceção para reorganização pedida), XI (pasta não classificada),
  XII (movimentação só a pedido), Restrições de Pastas e Ambiente (listas explícitas).
Pendente: nenhum. Backups antigos em BACKUPS\ não são movidos.
Aprovada pelo usuário em 2026-12-22.
-->

# Constituição do Projeto Relatórios Crystal

## Core Principles

### I. Escopo Restrito
Alterar SOMENTE o que a solicitação descreve. NÃO DEVE haver "melhorias", ajustes de
formatação, renomeações ou correções não solicitadas, mesmo quando identificadas durante a
alteração. Problemas encontrados fora do escopo DEVEM ser apenas reportados ao usuário.

### II. Impacto Antes de Alterar
Antes de qualquer alteração, o agente DEVE identificar se o arquivo é GERAL ou de CLIENTE, pela
pasta de primeiro nível dentro de RELATÓRIOS, conforme as listas explícitas de "Restrições de
Pastas e Ambiente":
- GERAL: pasta de módulo (`VENDAS`, `FINANCEIRO`), pasta de relatórios padrão
  (`Relatórios Padrões`) ou qualquer subpasta delas (por exemplo `VENDAS\Ordens de Servicos`);
- CLIENTE: pasta de cliente (`ALIBERTI`, `RENOVACAR`, `BRAKE SISTEMA ANTIGO`, `CARTECH`).
Qualquer pasta de primeiro nível que não conste em nenhuma lista, e qualquer `.rpt` solto na
raiz, é NÃO CLASSIFICADO: o agente PARA e pergunta (Princípio XI). Novas pastas de módulo ou de
cliente só passam a valer por emenda desta constituição.
Alterações em relatórios GERAIS afetam todos os clientes e DEVEM ter confirmação explícita do
usuário antes da execução, acompanhada da lista de clientes afetados sempre que possível.
Alterações em relatórios de CLIENTE afetam somente aquele cliente.
Todo relatório GERAL criado ou alterado exige também versão em espanhol, nos termos do
Princípio XIV.

### III. Isolamento entre Clientes
NÃO DEVE haver cópia, movimentação ou replicação de alterações entre um relatório geral e um
relatório de cliente, nem entre relatórios de clientes diferentes, sem pedido explícito do
usuário para aquela operação específica.

### IV. Backup Obrigatório
Antes de qualquer alteração, o .rpt original DEVE ser copiado para `BACKUPS`, mantendo a
estrutura de pastas de origem, tanto para relatórios GERAIS quanto de CLIENTE, por exemplo
`BACKUPS\VENDAS\Ordens de Servicos\<NomeDoRelatorio>_<AAAAMMDD-HHMM>.rpt` ou
`BACKUPS\ALIBERTI\<NomeDoRelatorio>_<AAAAMMDD-HHMM>.rpt`. O caminho de origem DEVE constar no
changelog. Backups anteriores a esta regra (por exemplo `BACKUPS\<Nome>_<data>.rpt`) NÃO são
movidos. Uma reorganização de pastas usa `BACKUPS\reorganizacao_<AAAAMMDD-HHMM>\`.
O backup DEVE ser confirmado (arquivo existe e tem tamanho e hash idênticos ao original).
Sem backup confirmado, NENHUMA alteração DEVE ser feita.

### V. Conexões de Banco Intocadas
NUNCA DEVE haver alteração, criação, cópia ou transferência de conexões de banco ou credenciais
entre relatórios. Cada relatório MANTÉM a conexão original que possui.

### VI. Validação Antes da Entrega
Após qualquer alteração, o agente DEVE:
1. Abrir o relatório com o SDK e confirmar que carrega sem erro;
2. Executar o relatório com dados de teste;
3. Comparar o resultado com o do backup.
Divergência não explicada BLOQUEIA a entrega.
Mover um arquivo entre pastas não é alterar o conteúdo do relatório. A validação de uma
movimentação é: hash idêntico antes e depois, mais abertura com o SDK, em x86, sem salvar
(os passos 2 e 3 acima não se aplicam).

### VII. Compatibilidade de Runtime
O relatório salvo DEVE abrir na mesma versão de runtime do SAP Crystal Reports usada pelos
clientes. A compatibilidade DEVE ser verificada antes da entrega.
O agente DEVE verificar a arquitetura do processo (x86) antes de abrir qualquer relatório e DEVE
interromper a execução se o processo não for x86.
Versão de runtime dos clientes: TODO(RUNTIME_VERSION): não informada. DEVE ser definida antes
da primeira entrega.

### VIII. Changelog Completo
Cada alteração DEVE ser registrada em `BACKUPS\CHANGELOG.md` com: data, arquivo (geral ou
cliente), seção, fórmula ou campo alterado, valor anterior, valor novo e motivo.
Alteração sem registro no changelog NÃO É considerada concluída.

### IX. Nada É Excluído
NENHUM arquivo DEVE ser excluído. NENHUM .rpt DEVE ser sobrescrito sem backup prévio
confirmado conforme o Princípio IV.

### X. Separação entre Ferramentas e Relatórios
Scripts do SDK DEVEM ficar FORA de RELATÓRIOS (por exemplo, em uma pasta `tools`). Dentro de
RELATÓRIOS, o agente SOMENTE PODE alterar os .rpt solicitados e gravar o changelog em
`BACKUPS\CHANGELOG.md`.
Operações de git no repositório do projeto (verificar estado, `git pull --ff-only`, commit e
push) são permitidas ao agente, exclusivamente nos termos do Princípio XIII.
Exceção: em reorganização pedida explicitamente pelo usuário, o agente PODE criar as pastas de
módulo e de tipo, mover os `.rpt` aprovados e atualizar os caminhos citados em `specs`,
`evidence`, changelog e `CLAUDE.md`. Nada além disso.

### XI. Parar e Perguntar
O agente DEVE PARAR e perguntar ao usuário, sem alterar nenhum arquivo, quando:
- a solicitação for ambígua;
- o arquivo for GERAL e a alteração não tiver confirmação explícita;
- a alteração afetar totais ou cálculos financeiros sem regra clara;
- houver subrelatório ou fonte de dados não mencionada na solicitação;
- a validação falhar sem causa clara;
- o arquivo estiver bloqueado;
- a pasta de primeiro nível ou o arquivo for NÃO CLASSIFICADO (Princípio II).

### XII. Entrega Sem Envio
O agente NUNCA DEVE enviar, publicar ou sincronizar arquivos com clientes. A entrega consiste em
apresentar ao usuário, para revisão: o arquivo alterado, o changelog atualizado e o resultado da
validação, indicando explicitamente se o arquivo é GERAL ou de CLIENTE.
Mover um `.rpt` entre pastas só é permitido por pedido explícito do usuário, sem alterar conteúdo
nem nome, com hash conferido antes e depois (Princípio VI).
O push para o repositório do projeto NÃO é envio a clientes e é permitido conforme o
Princípio XIII. Enviar, publicar ou sincronizar arquivos com bases ou sistemas de clientes
continua PROIBIDO.

### XIII. Controle de Versão
O projeto usa git, com branch `main` e remoto `origin`.
a) Antes de iniciar qualquer alteração, e antes do backup do Princípio IV, o agente DEVE verificar
   o estado do repositório e executar `git pull --ff-only` na `main`. Pré-condições: o repositório
   tem remoto configurado, a branch atual é `main` e não há alterações locais não commitadas,
   EXCETO os arquivos da própria feature em andamento (pasta `specs/NNN-.../`), criados nas
   etapas de spec, plan e tasks, e o glossário `.specify/memory/glossario-es.md` quando está
   em edição pela feature (Princípio XIV e), todos commitados ao final conforme (d). Qualquer
   outra alteração local não commitada: PARAR e perguntar. Se alguma pré-condição falhar, ou se
   o pull não for fast-forward (divergência) ou trouxer conflito, o agente PARA e pergunta (Princípio XI).
   NUNCA DEVE descartar, guardar (stash), reescrever ou resolver à força alterações locais ou
   remotas.
b) Se o pull trouxer mudanças em `.rpt`, o agente DEVE reportar quais arquivos mudaram, usar a
   versão puxada como base do backup e atualizar os hashes de referência antes de qualquer
   alteração.
c) Ao FINALIZAR uma alteração (validação aprovada, changelog gravado e conformidade verificada),
   o agente DEVE criar um commit e dar push na `main`. Trabalho parcial ou com validação falha
   NÃO é commitado.
d) O commit DEVE incluir somente os arquivos da alteração, adicionados por caminho (NUNCA
   `git add -A` nem `git add .`): os `.rpt` alterados ou criados, a pasta de backup criada pela
   alteração (`BACKUPS\<pasta da alteração>`, pois `BACKUPS` é rastreada pelo git), o changelog,
   os documentos da spec da feature e, quando alterado pela feature, o glossário
   `.specify/memory/glossario-es.md`. Em emenda da constituição, somente
   `.specify/memory/constitution.md`, e a mensagem dispensa o "(feature NNN)". Mensagem no
   formato `<tipo>: <resumo> (feature NNN)`, citando o relatório.
e) NUNCA usar push forçado, reescrever histórico, pular verificações (`--no-verify`), alterar a
   configuração do git, apagar branches ou tags. Se o push for rejeitado, o agente PARA e
   informa, sem tentar contornar.
f) NÃO commitar credenciais, PDFs de `REFERENCIAS` nem saídas de teste com dados reais de
   cliente, salvo autorização do usuário. Em dúvida, PARAR e perguntar.

### XIV. Versão em Espanhol
a) ESCOPO. Todo relatório GERAL (Princípio II) criado ou alterado por uma feature DEVE ganhar
também uma versão em espanhol, entregue na mesma feature. Relatório específico de cliente
(pasta de cliente, ou nome de cliente no nome do arquivo) NÃO exige versão em espanhol. A palavra
"Cliente" em nomes como `OrdemServicoCliente`, `PedidoCliente` ou `OrdemServicoDocumento_Cliente`
é um tipo de agrupamento, NÃO nome de cliente; relatórios assim são GERAIS.

b) O QUE TRADUZIR: somente os textos fixos escritos no relatório: títulos, rótulos, cabeçalhos de
coluna, legendas de siglas, rodapés, textos de solicitação de parâmetros, títulos de gráficos e
literais de exibição dentro de fórmulas.
EXCEÇÃO DE MOEDA: na variante de moeda prevista em (d), além dos textos fixos, troca-se o
SÍMBOLO e o FORMATO de moeda (nos textos fixos e no formato dos campos numéricos), sem
converter valores, sem taxa de câmbio e sem alterar fórmulas, campos ou ligações. Qualquer
outra alteração de formato de campo continua proibida.

c) O QUE NÃO TRADUZIR: campos de dados; nomes de campos, fórmulas, parâmetros, grupos e seções;
literais de fórmula usados em lógica (comparações e condições); valores que vêm do banco
(situação, condição de pagamento, produto etc.); nome da empresa e logo (parametrizáveis);
conexões. Em dúvida se um literal é de exibição ou de lógica, o agente PARA e pergunta
(Princípio XI).

d) NOME E ORIGEM: `<NomeDoRelatório>_ES.rpt`, na mesma pasta da versão em português. É gerado
SOMENTE a partir da versão em português FINAL e já validada da mesma feature. Se já existir a
`_ES` e a versão em português correspondente for alterada, a `_ES` é regenerada a partir da nova
versão, com backup e hash da `_ES` anterior (Princípio IV) e registro no changelog (Princípio
VIII). Nunca é alterada à mão sem essa regeneração.
VARIANTE DE MOEDA: além de `<NomeDoRelatório>_ES.rpt`, o relatório que o usuário designar na
spec da feature, com autorização dele, pode ter a variante `<NomeDoRelatório>_ES_<MOEDA>.rpt`
(por exemplo `_ES_PESOS`), na mesma pasta. Ela é gerada da versão em português final e
validada (não da `_ES`), com as mesmas regras de backup, changelog e regeneração desta
alínea. A designação é feita na spec de cada feature, nunca por iniciativa do agente. A `_ES`
na moeda original continua obrigatória.

e) GLOSSÁRIO ÚNICO em `.specify/memory/glossario-es.md`, aprovado pelo usuário. Se o arquivo não
existir, é criado com os termos necessários e só vale após aprovação do usuário. Termo ou sigla
que não esteja nele: propor e AGUARDAR a aprovação antes de usar.

f) VALIDAÇÃO: com dados fictícios, a versão ES DEVE produzir os mesmos números e a mesma
estrutura (campos, fórmulas, grupos, seções) que a versão PT, diferindo só nos textos fixos.
Texto que não couber no objeto (corte ou estouro) DEVE ser reportado, e ajuste de largura só com
aprovação do usuário.
A variante de moeda prevista em (d) DEVE produzir os mesmos números que a versão PT, diferindo
só nos textos fixos e no símbolo e formato de moeda; nenhum valor é convertido.

g) Cada spec de feature que cria ou altera relatório GERAL DEVE incluir a versão ES como
requisito.

## Restrições de Pastas e Ambiente

- Os relatórios existem SOMENTE nesta máquina. O envio aos clientes é feito manualmente pelo
  usuário, fora do agente.
- Produto instalado (designer): SAP BusinessObjects Crystal Reports 2013 SP2, versão do produto
  14.1.2.1121, edição CR Developer.
- Motor de runtime usado pelo agente: `CrystalDecisions.CrystalReports.Engine`, versão do motor
  13.0.33.4485 (Service Pack 33), instalado nesta máquina.
- A versão do produto (14.1.2.1121) e a versão do motor (13.0.33.4485) são coisas distintas. Nenhuma
  delas DEVE ser usada no lugar da outra.
- A alteração de .rpt DEVE ser feita localmente, usando o SDK instalado nesta máquina.
- O agente NÃO DEVE usar motor de outra versão, nem de outra instalação do Crystal Reports.
- O agente e os scripts do SDK DEVEM rodar como processo x86 (32 bits), porque o motor é de 32 bits.
- A pasta `NAO USADO` NUNCA DEVE ser alterada.
- A pasta `BACKUPS` NUNCA DEVE ser tratada como fonte de relatórios para alteração ou entrega.
  Ela é destino de backups e do changelog.
- Pastas de módulo (`VENDAS`, `FINANCEIRO`), a pasta `Relatórios Padrões` e suas subpastas contêm
  relatórios GERAIS.
- Pastas de cliente (`ALIBERTI`, `RENOVACAR`, `BRAKE SISTEMA ANTIGO`, `CARTECH`) contêm relatórios
  específicos daquele cliente.
- Pastas de apoio, que não são relatório ativo e não mudam de lugar sem pedido explícito:
  `NAO USADO`, `BACKUPS`, `REFERENCIAS`, `specs`, `.specify`, `.claude` e o arquivo `CLAUDE.md`.
- Estas listas são explícitas: pasta de primeiro nível fora delas é NÃO CLASSIFICADA e exige
  parar e perguntar. Novas pastas de módulo ou de cliente entram por emenda.

## Fluxo Obrigatório de Alteração

0. Verificar o repositório e fazer `git pull --ff-only` (Princípio XIII).
1. Interpretar a solicitação. Se for ambígua, PARAR (Princípio XI).
2. Classificar o arquivo como GERAL ou de CLIENTE (Princípio II). Se for GERAL, obter confirmação
   explícita com a lista de clientes afetados.
3. Criar o backup e confirmá-lo (Princípio IV).
4. Alterar somente o escopo solicitado (Princípios I e V).
5. Validar: carregar, executar com dados de teste e comparar com o backup (Princípios VI e VII).
6. Gerar e validar a versão em espanhol (Princípio XIV), se o relatório for GERAL.
7. Registrar a alteração no changelog (Princípio VIII).
8. Entregar para revisão, sem envio (Princípio XII).
9. Commit e push na `main` após a entrega validada (Princípio XIII).

Qualquer falha em uma etapa DEVE interromper o fluxo e ser reportada ao usuário.

## Governance

- Esta constituição prevalece sobre qualquer outra prática ou instrução do agente neste projeto.
- Emendas DEVEM ser propostas por escrito e aprovadas explicitamente pelo usuário antes de
  serem gravadas. Cada emenda DEVE atualizar a linha de versão e o Sync Impact Report.
- Política de versionamento (semântico):
  - MAJOR: remoção ou redefinição incompatível de princípio (ex.: permitir transferência de
    conexões entre relatórios).
  - MINOR: novo princípio ou seção, ou expansão material de regra existente.
  - PATCH: esclarecimentos, correções de texto ou ajustes não semânticos.
- Revisão de conformidade: antes de cada entrega, o agente DEVE verificar e informar:
  pull feito e push concluído; backup criado e confirmado; classificação GERAL/CLIENTE
  registrada; changelog gravado; validação aprovada sem divergência não explicada; versão em espanhol gerada e validada, ou
  relatório de CLIENTE (Princípio XIV). Qualquer item não conforme BLOQUEIA a entrega.

**Version**: 1.8.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-30
