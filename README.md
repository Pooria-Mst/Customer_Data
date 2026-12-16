# Credit Card Customer Segmentation (Clustering)

Unsupervised segmentation of 8,950 credit card customers by how they use their cards, comparing K-Means, Mini-Batch K-Means, MeanShift and DBSCAN.

Kaggle notebook (with all outputs): https://www.kaggle.com/code/pooriamst/customer-data-analysis

## Data

`Project/Customer-Data.csv`: 8,950 customers and 18 columns about six months of card use, including balance, purchases (one-off and instalment), cash advances, purchase and cash-advance frequency, credit limit, payments, minimum payments, share of full payments and tenure. 314 rows with missing `MINIMUM_PAYMENTS` or `CREDIT_LIMIT` were dropped, leaving 8,636 customers. Features were standardised before clustering.

## Approach

1. Data checks: duplicates, missing values, negative values, hidden characters in column names, and an automatic profiling report.
2. Visual exploration: correlation heatmap, distributions and 3D scatter plots.
3. Four clustering methods, each tuned with three internal metrics: silhouette (higher is better), Calinski-Harabasz (higher is better) and Davies-Bouldin (lower is better).
4. A final comparison that also checks cluster sizes, then a profile of the chosen segments.

## Results

The density-based methods did not produce useful segments. Their best silhouette scores came from putting almost everyone in one cluster:

| Method | Cluster sizes |
|---|---|
| MeanShift (bandwidth 13) | 8,633 and 3 |
| DBSCAN (eps 2, min_samples 10) | 7,934 plus 702 noise points |
| K-Means (k = 2) | 5,023 and 3,613 |

K-Means with k from 2 to 8 (20 initialisations each):

| k | Silhouette | Calinski-Harabasz | Davies-Bouldin | Smallest cluster |
|---|---|---|---|---|
| 2 | 0.209 | 1648 | 1.91 | 3,613 |
| **3** | **0.248** | 1547 | 1.60 | 1,213 |
| 4 | 0.197 | 1539 | 1.58 | 394 |
| 5 | 0.192 | 1428 | 1.55 | 86 |
| 8 | 0.227 | 1296 | 1.36 | 23 |

I chose **k = 3**: the best silhouette score, a Calinski-Harabasz score close to the best, and no tiny clusters. Davies-Bouldin keeps improving as k grows, but larger k starts creating clusters of a few dozen customers.

## The three segments (averages)

| | Low-activity users | Frequent big spenders | Cash-advance users |
|---|---|---|---|
| Customers | 5,870 | 1,213 | 1,553 |
| Balance | 831 | 2,247 | 4,008 |
| Purchases | 519 | 4,297 | 384 |
| Cash advance | 333 | 468 | 3,903 |
| Purchase frequency | 0.47 | 0.95 | 0.23 |
| Cash-advance frequency | 0.07 | 0.06 | 0.45 |
| Credit limit | 3,270 | 7,776 | 6,714 |
| Share paying in full | 0.16 | 0.30 | 0.03 |

- **Low-activity users** (the majority): small balances and purchases, lower credit limits.
- **Frequent big spenders**: buy almost every month, spend the most, and are the most likely to pay in full.
- **Cash-advance users**: high balances carried from month to month, heavy use of cash advances and almost never pay in full. For a bank this is the group to watch for credit risk.

## What I fixed in this version

- Davies-Bouldin was being maximised; it is now minimised, as it should be.
- A few centroid cells were fitted on unscaled data; they now use the standardised features like the rest of the notebook.
- Added the cluster-size check and the final comparison and profile above.

## Limitations

- All silhouette scores are low (about 0.2 to 0.25), so the segments overlap. They summarise behaviour well, but they are not sharply separated groups.
- Dropping rows with missing values removes about 3.5% of customers; imputing them is an alternative.
- The money columns are heavily skewed; a log transform before scaling might give cleaner clusters.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn, Plotly, ydata-profiling, kneed
