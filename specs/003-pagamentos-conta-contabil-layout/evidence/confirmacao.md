# Confirmação do usuário (T016), 2026-12-22

Resposta ao levantamento, recebida na conversa. O formato detalhado NÃO pode mudar; só o simplificado.

| Id | Decisão |
|---|---|
| D-1 | Mapeamento confirmado: Plano de Contas = `operacao_financeira_*`; Contas = `conta_contabil_*`. `@VlLiquido` corresponde ao "Valor Pago" do PDF. **Substitui "o agrupamento não muda".** Avaliar e testar no motor um grupo por fórmula: com `@Simplificado = 1` agrupa pelo código do Plano; com `@Simplificado = 0` mantém `conta_contabil_id` com zeros à esquerda (ordem do detalhado preservada). O detalhado deve ficar idêntico ao do original. Se houver qualquer diferença no detalhado ou o motor não aceitar a fórmula: PARAR e avisar antes de aplicar outra opção. Se for preciso cair na opção A: linhas por Plano como PENDENTE. Verificar e reportar se um mesmo Plano pode ter pagamentos de mais de uma conta e o efeito na linha |
| D-2 | Opção A: só o rótulo "emp", como no PDF, visível só no simplificado |
| D-3 | Manter `{@Titulo}` como está |
| D-4 | Criar objeto de texto "Undercar Tecnologia", verde, no rodapé, visível só no simplificado (Segoe UI 8, como `Text11`). Registrar o RGB no changelog |
| D-5 | Sim: mudanças limitadas ao simplificado por visibilidade com `@Simplificado = 1` nos objetos novos |
| D-6 | Manter Retrato. Diferença ACEITA em relação ao PDF (Paisagem) |
| D-7 | Sim: rótulos "Código - Grupo Conta Contabil" e "Valor Pago" em `PageHeaderSection3` |
| D-8 | Sim: criar traço, filete pontilhado e fundo cinza, visíveis só no simplificado |
| D-9 | Risco da versão de runtime dos clientes ACEITO (registrado em Assumptions) |
| Clientes | Relatório geral, arquivo novo, original inalterado, publicação manual pelo usuário. Sem lista de clientes |

**Validação obrigatória**: exportar o detalhado do novo e do original com os mesmos dados de teste e comparar. Qualquer diferença bloqueia a entrega.
**Autorização**: iniciar a segunda entrega (backup com hash, cópia e layout).
