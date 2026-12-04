# João Madeira: análises no Hackathon Terra Signal (Equipe 5)

Notebooks meus, feitos durante o hackathon. A entrega do time está na raiz do repositório.

| Notebook | O que tem |
|---|---|
| `eda_churn.ipynb` | Limpeza dos dados, churn por grupo, sentimento dos comentários (VADER) e um perfil de maior risco |
| `retorno_por_segmento.ipynb` | Segmentos de risco com ação sugerida, teto de gasto por cliente e retorno líquido por cenário |

## Principais resultados

Base histórica de 5.634 clientes, churn de 26,7%.

- Contrato mensal: 43% de churn, contra 3% no contrato de 2 anos
- Fibra: 42% de churn, contra 19% do DSL
- Primeiros 6 meses de casa: 52% de churn
- Fibra + mensal + cheque eletrônico: 1.038 clientes, 60% de churn e 41% de quem saiu
- Nos comentários: quem sai insatisfeito fica em média 7 meses e reclama da qualidade;
  quem sai com comentário positivo fica 27 meses e costuma citar preço

## Retorno das ações (cenários, não resultado medido)

Premissas: margem de 35%, 12 meses, R$ 30 por contato, R$ 5.000 de estrutura, 500 contatos.

- "Fibra mensal sem suporte" é o segmento que se paga com a menor taxa de sucesso (15%, sem contar a estrutura)
- Retorno líquido do plano: -R$ 1.080 com 20% de sucesso e +R$ 6.391 com 30%

## Observações

- Valores em R$. A margem de 35% foi informada pelo consultor do desafio.
- Taxa de sucesso, custo por contato, custo de estrutura e capacidade são premissas de exemplo.
- Os segmentos foram definidos olhando o histórico, então as taxas são um pouco otimistas.
- Os notebooks leem `../history.csv` e `../inference.csv`.
