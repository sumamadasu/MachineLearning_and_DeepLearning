# Lab 07: K-Means Clustering (Network Performance Segmentation)

**Files:** [lab7.ipynb](./lab7.ipynb) | [07_KMeans_Clustering.pdf](./07_KMeans_Clustering.pdf)  
**Dataset:** `network_dataset.csv` (1,001 records)

## Overview
This lab applies **K-Means Clustering**—an unsupervised learning algorithm—to group unlabeled network performance metrics into distinct operational states. It uses the **Elbow Method** to determine the number of clusters and visualizes the resulting **6 clusters** in 3D space.

## Tools & Libraries Used
* **Python** (Jupyter Notebook)
* **Pandas** — Loading, selecting features, and cleaning tabular data
* **Matplotlib** — Plotting the Elbow Method curve and 3D cluster scatter plot
* **scikit-learn** — K-Means clustering (`KMeans`)

## What Was Done (Step-by-Step)
1. **Imported Libraries:** Loaded `pandas`, `matplotlib.pyplot`, and `KMeans` from `scikit-learn`, and suppressed minor warnings.
2. **Loaded & Selected Features:** Read `network_dataset.csv` (1,001 records) and selected 8 numeric network metrics: `bandwidth`, `throughput`, `congestion`, `packet_loss`, `latency`, `jitter`, `Percentage video occupancy`, and `Bitrate video`. Inspected sample records with `.head()` and `.tail()`.
3. **Data Cleaning:** Checked for missing values (`0` nulls) and duplicate records (`0` duplicates) to ensure clean input for clustering.
4. **Elbow Method (`k = 1` to `14`):** Trained `KMeans` models across `range(1, 15)` (`random_state=3`), recorded each model's inertia (within-cluster sum of squared distances), and plotted inertia against the number of clusters to evaluate where the curve flattens.
5. **Final Clustering (`k = 6`):** Fitted the final `KMeans(n_clusters=6, random_state=3)` model on the dataset and appended the assigned cluster labels (`0`–`5`) as a new `clusters` column.
6. **3D Visualization:** Created a 3D scatter plot displaying `bandwidth`, `throughput`, and `congestion`, color-coded by the 6 assigned clusters with a legend.

## Results & Takeaways
* The unlabeled network dataset was grouped into **6 operational clusters** (`0` through `5`), capturing distinct states ranging from **high-performance traffic** (lower congestion) to **intermediate usage** and **potential bottlenecks** (higher congestion and lower throughput).
* This type of unsupervised clustering is useful for **network optimization** and **anomaly detection**, helping surface unusual traffic patterns that deviate from standard operating states.

## Key Concepts Applied
* **K-Means Clustering:** An unsupervised learning algorithm that partitions unlabeled data into *k* distinct clusters by minimizing the distance between each data point and its assigned cluster centroid.
* **Inertia:** The sum of squared distances from each point to its closest cluster center; lower inertia means tighter, more compact clusters.
* **Elbow Method:** A heuristic for choosing *k* by plotting inertia against increasing cluster counts and looking for the "elbow" point where adding more clusters yields diminishing returns.