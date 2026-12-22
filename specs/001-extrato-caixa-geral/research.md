# Research: Extrato Caixa/Banco Geral (ExtratoCaixaBanco_NOVO)

Resolve os NEEDS CLARIFICATION do plano. Todas as decisões são provisórias até a verificação indicada.

## R1. Motor do Crystal Reports (runtime de desenvolvimento)

- **Status**: RESOLVIDO. A constituição v1.2.0 (opção A) separa a versão do produto (14.1.2.1121) da versão do motor (13.0.33.4485) e exige processo x86.
- **Motor usado pelo agente** (informado pelo usuário):
  - Caminho: `C:\Windows\Microsoft.NET\assembly\GAC_MSIL\CrystalDecisions.CrystalReports.Engine\v4.0_13.0.4000.0__692fbea5521e1304\CrystalDecisions.CrystalReports.Engine.dll`
  - Versão do motor: 13.0.33.4485 (Service Pack 33)
  - AssemblyVersion no arquivo: 13.0.4000.0 (confirmado nesta máquina)
- **Designer instalado** (informado pelo usuário): SAP BusinessObjects Crystal Reports 2013 SP2,
  versão 14.1.2.1121, edição CR Developer.
- **Arquitetura**: o motor é de 32 bits. O agente e os scripts do SDK DEVEM rodar como processo x86.
  Ver Constitution Check, item "Bitness".
- **Divergência (resolvida)**: 14.1.2.1121 é a versão do produto (designer), e não a do motor. A emenda v1.2.0 registra isso.
- **Decision**: usar o motor 13.0.33.4485 (processo x86), conforme constituição v1.2.0.
- **Opções** (escolhida: A, pelo usuário):
  - A. Emendar a constituição para separar "versão do produto 14.1.2.1121" de "versão do motor
    13.0.33.4485". Recomendado se o designer confirmar 14.1.2.1121 como versão do produto.
  - B. Localizar DLLs `CrystalDecisions` de versão 14.1.2.1121 nesta máquina e usar essas.
  - C. Manter a regra da constituição e não implementar com este motor.
- **Registro na máquina de desenvolvimento**: TODO(RUNTIME_VERSION) da constituição trata da versão
  dos clientes. A versão da máquina de desenvolvimento é registrada aqui: motor 13.0.33.4485, designer
  14.1.2.1121. A versão dos clientes continua em aberto.
- **Script**: o caminho do motor deve ser parâmetro (não fixo no código). O caminho não entra na constituição.

## R2. Linguagem do script

- **Decision**: PowerShell 5.1 (`powershell.exe`), que já existe no Windows 11 e carrega assemblies
  .NET Framework com `Add-Type -Path` ou `[Reflection.Assembly]::LoadFrom`.
- **Rationale**: o SDK do Crystal Reports é .NET Framework. Não exige instalar nada novo.
- **Alternatives**: C# com `csc.exe` (mais trabalho de compilação, usar só se PowerShell não carregar
  as DLLs); Python com pythonnet (exige instalação adicional).
- **Verificação**: carregar `CrystalDecisions.CrystalReports.Engine.dll` (motor 13.0.33.4485) em um processo
  x86 e abrir o `PedidoCliente.rpt` em modo somente leitura (primeiro teste, plan.md). Se falhar, mudar para C# (R2 revisada).

## R3. Como ler campos, fórmulas, parâmetros e seções

- **Decision**: usar a API do SDK `ReportDocument`:
  - `ReportDocument.Load(caminho, OpenReportMethod.OpenReportByTempCopy)` para abrir sem risco de
    alterar o arquivo original (cópia temporária);
  - `ReportDocument.Database.Tables` e `DataDefinition.FormulaFields` para campos e fórmulas;
  - `DataDefinition.ParameterFields` para parâmetros;
  - `ReportDocument.ReportDefinition.Sections` para seções (cabeçalho, grupos, detalhe, rodapé).
- **Rationale**: é a forma padrão de inspecionar `.rpt` pelo SDK, sem alterar o arquivo.
- **Verificação**: a lista de campos do `ExtratoCaixaBanco.rpt` deve bater com a inspeção manual no
  designer, e o hash do arquivo deve permanecer igual após a leitura.

## R4. Leitura do PDF de referência

- **Status**: RESOLVIDO. pypdf 7.0.0 instalado com autorização do usuário. O PDF tem 10 páginas.
- **Decision**: instalar pypdf (`pip install pypdf`) para extrair os textos de título, coluna e subtotal.
  Alternativa: poppler (`pdftoppm`), para ver páginas como imagem.
- **Rationale**: a tabela de correspondência precisa dos títulos exatos do PDF.
- **Observações da leitura (somente leitura)**:
  - Cabeçalho impresso: "AGROAR ASSISTENCIA TECNICA LTDA". Esse nome não pode ficar fixo no novo relatório (FR-007).
  - Colunas de linha: Emp, Documento, tipo (CR/CP), código, Pessoa, valores, Saldo Acumulado, Data.
  - Agrupamento por data, com linha de Subtotal por dia.
  - Saldo inicial por conta. O PDF traz várias contas (2 - CAIXA, 3 - COFRE, 5 - BANCO SICREDI). O critério de aceite usa a conta 2.
  - Limitação: a extração de texto não preserva a posição. A ordem das colunas "Valor Saída" e "Valor Entrada" precisa ser conferida visualmente.

## R5. Exportação para PDF e validação

- **Decision**: exportar pelo SDK com `ReportDocument.ExportToDisk(ExportFormatType.PortableDocFormat, caminho)`,
  aplicando os parâmetros de período (01/12/2026 a 17/12/2026) e conta ("2 - CAIXA") antes da exportação.
- **Rationale**: é a exportação usada pelo SDK e permite gerar o PDF a partir dos mesmos parâmetros nos
  dois relatórios, para comparação.
- **Verificação**: exportar o relatório atual e o novo com os mesmos parâmetros e comparar valores
  extraídos (entrada, saída, saldo acumulado) com o script `compare-values.ps1`.

## R6. Identificação da logo e do nome da empresa

- **Decision**: a logo vem da variável já existente (Clarifications, pergunta 1). O nome da empresa
  vem de campo do banco se existir; senão, PENDENTE.
- **Rationale**: decisão já tomada pelo usuário.
- **Verificação**: o `inspect-rpt.ps1` deve listar a variável da logo e sua seção, para que a cópia
  preserve a posição. Nome exato da variável ainda não conhecido.

## R7. Registro de criação do novo relatório

- **Decision**: entrada no `BACKUPS\CHANGELOG.md` com data, arquivo (geral: ExtratoCaixaBanco_NOVO.rpt),
  base usada (ExtratoCaixaBanco.rpt), campos implementados, PENDENTES e motivo.
- **Rationale**: Princípio VIII.

## R8. Fonte de dados do relatório (descoberto no levantamento, somente leitura)

- **Fato**: `ExtratoCaixaBanco.rpt` usa a fonte `ADO.NET (XML)` (DLL `crdb_adoplus.dll`), com duas tabelas:
  `extrato_caixa` (46 campos) e `Imagens` (`Logotipo`, `Barras`). Servidor = nome da tabela; banco vazio;
  sem usuário nem senha; **0 parâmetros**. Período, título, empresa e filtro são fórmulas com texto padrão
  (`{@DataInicio}`, `{@DataFim}`, `{@Titulo}`, `{@Empresa}`, `{@Filtro}`) que a aplicação preenche.
- **Decision**: a "conexão original" do FR-006 é essa fonte ADO.NET. Ela é preservada copiando o relatório
  base e sem alterar as tabelas. Não há credencial para proteger, mas a regra do Princípio V continua valendo.
- **Impacto na validação (R5)**: não existe período ou conta como parâmetro. Para executar o relatório com dados de
  teste, o script monta um `DataSet` com as tabelas `extrato_caixa` e `Imagens` e define as fórmulas de período.
  Os lançamentos do PDF (conta 2 - CAIXA, 43 linhas, saldo inicial 1.135,80) são candidatos a dados de teste.
- **Verificação**: `evidence\inspect-ExtratoCaixaBanco.md` e a sondagem de `DataSourceConnections` (credenciais omitidas).
