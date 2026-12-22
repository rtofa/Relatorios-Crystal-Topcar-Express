# Validacao do formato simplificado (T028/T029)

## 1. Novo (dataset A) x PDF de referencia
- [x] referencia lida: 43 linhas, Total Geral 87258.27
- [x] novo tem 43 linhas por Plano (referencia 43)
- [x] ordem dos codigos de Plano igual a da referencia (crescente por codigo)
- [x] valor pago de cada linha igual ao da referencia
- [x] codigo da conta de cada linha igual ao da referencia
- [x] nome da conta de cada linha igual ao da referencia
- [x] nome do Plano igual ou cortado na largura da coluna (5 linha(s) cortada(s) em Retrato; PDF e Paisagem)
    - 3.2.02.01.01: "Empr?stimos e Financiamento" (referencia: "Empr?stimos e Financiamentos")
    - 3.2.02.01.19: "Manutencao de equipamentos" (referencia: "Manutencao de equipamentos ferramen")
    - 3.2.02.01.21: "Material de Trabalho - Ferram" (referencia: "Material de Trabalho - Ferramentas Com")
    - 3.2.02.01.23: "Material de Trabalho - Produt" (referencia: "Material de Trabalho - Produtos Compra")
    - 3.2.04.01.01: "Compra de Mercadoria Distrib" (referencia: "Compra de Mercadoria Distribuidores")
- [x] Total Geral do novo 87258.27 = referencia 87258.27 = soma das linhas 87258.27

## 2. Novo x original, mesmos lancamentos (dataset A)
- [x] soma das linhas do novo por conta = linha por conta do original {4: Decimal('3760.99'), 6: Decimal('79088.21'), 11: Decimal('4409.07')}
- [x] Total Geral novo 87258.27 = original 87258.27

## 3. Casos de borda (dataset B)
- [x] Total Geral B: novo 87474.04 = original 87474.04 = soma das linhas do novo e do original
- [x] linhas do novo em ordem crescente de codigo do Plano, inclusive Planos de teste "1.9.01.01" (primeiro) e "3.2.09.09.09" (ultimo)
- **Efeito do Plano pago por 2 contas** (3.2.02.01.20: SICREDI 5.000,00 + SANTANDER 150,00): o novo gera UMA linha com a soma 5150.00 e mostra so UMA conta (1.1.02.11 - BANCO SANTANDER - AGROAR JARDIM); a linha mostra a conta do ultimo registro do grupo. No original cada conta tinha a sua linha.
- Estorno (tipo 5) no Plano 3.2.02.01.22: 72,00 - 12,00 = 60.00 (sinal respeitado)
- Diferenca por conta (original x soma das linhas do novo) em B: {6: (Decimal('79076.21'), Decimal('74076.21')), 11: (Decimal('4559.07'), Decimal('9559.07'))} (decorre do Plano com 2 contas; o Total Geral nao muda)

## 4. Elementos do simplificado no novo (dataset A)
- [x] presente: titulo
- [x] presente: Data Inicial
- [x] presente: Data Final
- [x] presente: pagina
- [x] presente: faixa
- [x] presente: cabecalho Codigo - Grupo Conta Contabil
- [x] presente: cabecalho Valor Pago
- [x] presente: rotulo emp
- [x] presente: Total Geral -
- [x] presente: rodape Undercar Tecnologia
- [x] presente: nome da empresa
- [x] sem "TopCar" nem nome fixo da AgroAr no cabecalho
- [x] simplificado do dataset A cabe em 1 pagina em Retrato (referencia: 2 paginas em Paisagem; diferenca aceita D-6)

## 5. Cores

- [x] verde RGB (0, 128, 0) presente no simplificado do novo
- [x] verde ausente no original e no detalhado do novo
- [x] fundo cinza RGB (230, 230, 230) presente so no simplificado do novo

## 6. Estilo das linhas de dados (negrito italico na linha inteira)

- [x] 43 linhas de dados encontradas na pagina (43)
- [x] em todas as linhas: Plano (uma fonte so), Contas (uma fonte so) e valor (uma fonte so)
- [x] Plano e Contas usam a mesma fonte (negrito italico)
- [x] valor pago usa fonte diferente do texto (negrito sem italico)

**RESULTADO: APROVADO (0 falhas)**
