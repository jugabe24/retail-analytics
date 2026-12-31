# Customer segments and shopping baskets

Two questions about how people shop, answered with unsupervised learning: which kinds of customers are there, and which products end up in the same basket?

![The five customer segments](images/segments.webp)

## Customer segments

`customer-segmentation.ipynb` groups 200 customers by income and spending with K-Means. The elbow method and the silhouette coefficient both point to five groups, and hierarchical clustering finds practically the same ones.

| Segment | Customers | Average age | Income (k$) | Spending (1-100) |
|---|---|---|---|---|
| Standard | 81 | 42.7 | 55.3 | 49.5 |
| Premium | 39 | 32.7 | 86.5 | 82.1 |
| Savers | 35 | 41.1 | 88.2 | 17.1 |
| Low profile | 23 | 45.2 | 26.3 | 20.9 |
| Young spenders | 22 | 25.3 | 25.7 | 79.4 |

## Shopping baskets

`market-basket.ipynb` looks for products that are bought together in 9,835 supermarket baskets. Apriori and FP-Growth find the same 333 frequent itemsets, which give 231 rules. These are three of the strongest:

| If the basket has | It also tends to have | Confidence | Lift |
|---|---|---|---|
| Citrus fruit, other vegetables | Root vegetables | 36% | 3.30 |
| Other vegetables, yogurt | Whipped or sour cream | 23% | 3.27 |
| Beef | Root vegetables | 33% | 3.04 |

A lift of 3.30 means that the product appears 3.3 times as often as in an average basket. A rule says that products are bought together, not that one purchase causes the other.

## Run it

```sh
pip install -r requirements.txt
jupyter lab
```

## Data

*Mall Customers* and *Groceries*, two public datasets, are included in `data/`.

Summary and rendered notebooks at [jugabe.dev](https://jugabe.dev/projects/retail-analytics/).
