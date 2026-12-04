# João Madeira: análises no Hackathon Terra Signal (Equipe 5)

Notebooks meus, feitos durante o hackathon. A entrega do time está na raiz do repositório.

| Notebook | O que tem |
|---|---|
| `eda_churn.ipynb` | Limpeza dos dados, churn por grupo, sentimento dos comentários (VADER) e um perfil de maior risco |
| `retorno_por_segmento.ipynb` | Segmentos de risco com ação sugerida, teto de gasto por cliente e retorno líquido por cenário |

## Observações

- Valores em R$. A margem de 35% foi informada pelo consultor do desafio.
- Taxa de sucesso, custo por contato, custo de estrutura e capacidade são premissas de exemplo.
- Os segmentos foram definidos olhando o histórico, então as taxas são um pouco otimistas.
- Os notebooks leem `../history.csv` e `../inference.csv`.
