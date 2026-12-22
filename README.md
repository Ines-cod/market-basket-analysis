# Market basket analysis

Do customers buy whole milk because it is common in most baskets, or is it especially common alongside certain products?

[Explore the analysis notebook](Association_Rule_Learning_Assignment_101337.ipynb) · [Basket data](groceries.csv)

## One rule worth inspecting

Among baskets containing other vegetables and yogurt, about 51% also contain whole milk. That sounds high, but the comparison with milk's usual frequency is what makes it interesting.

| Measure | Notebook result | Interpretation |
|---|---:|---|
| Support | 2.23% | Share of all baskets containing all three products |
| Confidence | 51.29% | Share of vegetables-and-yogurt baskets also containing milk |
| Lift | 2.01 | Milk appears about twice as often as its overall rate |

The rule describes co-occurrence. A promotion would need a separate experiment to establish whether it changed purchasing behaviour.

## Reproduce the analysis

```sh
python -m pip install pandas matplotlib mlxtend jupyterlab
jupyter lab
```

Open the notebook next to `groceries.csv`. The workflow cleans item names, encodes transactions, mines frequent itemsets with Apriori at 2% minimum support and filters rules at 20% confidence.

This repository preserves the original association rule learning coursework and its report.
