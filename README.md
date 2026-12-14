# Clustering Economies with K-Means

## Objective

I use K-Means clustering to group economies based on development indicators and compare the results with the World Bank's income classification.

## Methodology

- Loaded 10 World Bank development indicators for 209 economies.
- Handled missing values using median imputation.
- Standardized the features using StandardScaler.
- Fitted K-Means with K=4.
- Compared K from 2 to 10 using the elbow method and silhouette scores.
- Visualized the clusters using PCA.
- Compared the clusters with the World Bank's income groups.
- Used AI to generate a function for choosing K and verified its results over two rounds.

## Key Findings

- 18.2% of Gini index values were imputed using the median.
- K=4 produced four clusters containing 53, 11, 51, and 94 economies.
- K=2 had the highest silhouette score of 0.2729, compared with 0.2065 for K=4.
- The first two principal components explained 54.8% of the total variance.
- The largest cluster contained 27 high-income economies and 50 upper-middle-income economies.
- In Round 1, the AI used n_init=10 instead of n_init='auto'. After revising my prompt, all Round 2 results matched Step 4 with 0% difference.

## Extension and Challenge

- K=3 had a higher silhouette score than K=5.
- For the California Housing dataset, K=2 had the highest silhouette score of 0.3328.
- The California housing clusters mainly reflected geographic differences rather than income differences.
