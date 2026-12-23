# Week 3 – Customer Segmentation (K-Means Clustering)

Groups mall customers into segments using **K-Means Clustering** on their **Annual Income** and **Spending Score**. The number of clusters is chosen with the **Elbow Method** and the result is evaluated with the **Silhouette Score**.

[← Back to main README](../README.md)

---

## Contents

| File | Description |
|------|-------------|
| `Week3_Customer_Segmentation.ipynb` | Full analysis and code for the clustering task |
| `Mall_Customers.csv` | Dataset (Kaggle) |
| `images/` | Screenshots of the notebook visualizations |
| `README.md` | This file |

---

## Objective

Understand and implement K-Means Clustering in Python to group customers based on how much they earn and how much they spend, so that each group can be targeted differently.

| Item | Description |
|------|-------------|
| Input features | `Annual Income (k$)` and `Spending Score (1-100)` |
| Algorithm | K-Means Clustering (unsupervised, so there is no target variable) |
| Evaluation | Elbow Method (WCSS) and Silhouette Score |

## Dataset

- 200 rows × 5 columns (`CustomerID`, `Genre`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`)
- No missing values and no duplicate records
- 112 female and 88 male customers
- Annual income ranges from 15k to 137k (mean 60.56k) and spending score from 1 to 99 (mean 50.20)
- Source: [Mall Customer Segmentation Data (Kaggle)](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentationtutorial-in-python)

## Approach

1. Load the dataset and display the first five records
2. Perform basic EDA: shape, info, missing values, duplicates and descriptive statistics
3. Analyze the distribution of Annual Income and Spending Score with histograms and box plots
4. Select `Annual Income (k$)` and `Spending Score (1-100)` as the features
5. Scale the features with `StandardScaler`, so that neither feature dominates the distance calculation
6. Run K-Means for k = 1 to 10 and plot WCSS (the **Elbow Method**) to choose k
7. Train the final `KMeans` model with `k-means++` initialization and a fixed `random_state`
8. Add a `Cluster` column and summarize each cluster
9. Plot the clusters on a scatter plot together with the centroids
10. Evaluate the clustering with the **Silhouette Score**
11. Interpret each customer group

## Results

| Metric | Value |
|--------|-------|
| Selected number of clusters (k) | 5 |
| Silhouette Score (k = 5) | 0.5547 |

The Elbow curve bends at k = 5. The Silhouette Score is also highest at k = 5, as the table shows:

| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| Silhouette Score | 0.3213 | 0.4666 | 0.4939 | **0.5547** | 0.5399 | 0.5281 | 0.4552 | 0.4571 | 0.4432 |

**Customer segments:**

| Cluster | Avg. Annual Income | Avg. Spending Score | Customers | Customer group |
|---------|--------------------|---------------------|-----------|----------------|
| 0 | 55.3k | 49.5 | 81 | Standard customers |
| 1 | 86.5k | 82.1 | 39 | Premium customers |
| 2 | 25.7k | 79.4 | 22 | Enthusiastic spenders |
| 3 | 88.2k | 17.1 | 35 | Careful high earners |
| 4 | 26.3k | 20.9 | 23 | Budget-conscious customers |

**Interpretation:** A Silhouette Score of 0.55 means the five groups are reasonably well separated. Cluster 1 (high income, high spending) is the most valuable group and the best target for loyalty programs. Cluster 3 has the money but spends little, so better promotions could win more of their spending. Cluster 2 spends heavily despite a low income, so discounts and installment offers suit them. Cluster 0 is the largest group and responds to general marketing, and Cluster 4 responds best to low-priced items and sales.

## Visualizations

<!-- Save each plot from the notebook into the images/ folder using the file names below, and it will appear here. -->

**1. Distribution of Annual Income**

![Distribution of Annual Income](images/income_distribution.png)

**2. Distribution of Spending Score**

![Distribution of Spending Score](images/spending_distribution.png)

**3. Box plot of Annual Income**

![Box Plot of Annual Income](images/income_boxplot.png)

**4. Box plot of Spending Score**

![Box Plot of Spending Score](images/spending_boxplot.png)

**5. Elbow Method graph**

![Elbow Method](images/elbow_method.png)

**6. Customer segments with centroids**

![Customer Segments](images/customer_segments.png)

---

## Run

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook Week3_Customer_Segmentation.ipynb
```

Keep `Mall_Customers.csv` in the same folder as the notebook.

## Possible Improvements

- Include `Age` (and encoded `Genre`) as extra features
- Compare with other algorithms such as Hierarchical Clustering or DBSCAN
- Try other values of k and compare the Silhouette Scores
- Visualize the clusters in 3D with `Age`, `Annual Income` and `Spending Score`
