# Customer segments and shopping baskets

Two unsupervised learning problems about how people shop: which kinds of customers there are, and which products end up in the same basket.

![The five customer segments](images/segments.webp)

- 200 customers grouped into five segments, with K-Means and hierarchical clustering in close agreement.
- 333 frequent itemsets and 231 association rules with lift above 1, identical with Apriori and FP-Growth.

- `customer-segmentation.ipynb`: K-Means and hierarchical clustering on 200 mall customers.
- `market-basket.ipynb`: Apriori and FP-Growth on 9,835 supermarket baskets.

```sh
pip install -r requirements.txt
jupyter lab
```

Data: *Mall Customers* and *Groceries*, two public datasets, included in `data/`.

Summary and rendered notebooks at [jugabe.dev](https://jugabe.dev/projects/retail-analytics/).
