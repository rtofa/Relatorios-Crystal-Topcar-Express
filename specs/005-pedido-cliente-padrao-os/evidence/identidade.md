# Nome da empresa e logo (T008)

Fonte: `identidade-modelo.md` e `identidade-base.md` (`audit-identidade.ps1`, somente leitura).

| Item | Modelo | Base | Conclusão |
|---|---|---|---|
| Nome da empresa | campo `{@Empresa}` (fórmula, valor definido fora do `.rpt`), objetos `Empresa1` e `Empresa2`: um na página 1 e outro nas demais | idem (`Empresa1`, `Empresa2`, mesma troca por `PageNumber`) | NUNCA fixo, parametrizável pela fórmula. Mesmo mecanismo nos dois: MAPEADO (F-02). |
| Logo | `{Imagens.Logotipo}` (objeto `Logotipo1`), suprimido quando `PageNumber <> 1` | idem | Parametrizável pela tabela `Imagens` (existe nos dois). MAPEADO (C-nn). |
| Texto fixo de empresa | nenhum encontrado | nenhum encontrado | Sem identidade fixa nos dois. |
| `@NomeAplicativo` | "TopCar" (rodapé) | "M8 Sistemas" (rodapé) | Valor diferente entre modelo e base; vem de fórmula. Ver D-13. |
