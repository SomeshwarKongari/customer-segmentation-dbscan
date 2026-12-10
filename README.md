# customer-segmentation-dbscan
Unsupervised customer segmentation with DBSCAN, StandardScaler, Silhouette Score, and Matplotlib in Python.
# Customer Segmentation using DBSCAN Clustering

An unsupervised machine learning project that segments mall customers based on their **Annual Income** and **Spending Score** using the **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise) algorithm.

## 📌 Project Overview
Customer segmentation helps businesses tailor marketing strategies to distinct consumer groups. Unlike K-Means, DBSCAN identifies clusters of varying shapes based on data density and automatically flags outliers (noise points) without requiring a predefined number of clusters.

## 📂 Dataset
* **Source:** `shopping_data.csv` (200 records, 5 features)
* **Features Used for Clustering:**
  * `Annual Income (k$)`[cite: 1]
  * `Spending Score (1-100)`[cite: 1]

## 🛠️ Tech Stack
* **Python 3**[cite: 1]
* **Pandas & NumPy** – Data manipulation and filtering[cite: 1]
* **Scikit-Learn** – Feature scaling (`StandardScaler`), `DBSCAN`, and `silhouette_score` evaluation[cite: 1]
* **Matplotlib** – Cluster visualization[cite: 1]

## ⚙️ Workflow
1. **Data Exploration:** Inspected dataset structure and verified zero missing values across 200 entries[cite: 1].
2. **Feature Selection & Scaling:** Selected income and spending score features and standardized them using `StandardScaler` so distance calculations (`eps`) treat both axes equally[cite: 1].
3. **Model Training:** Applied `DBSCAN(eps=0.5, min_samples=5)` to group core density regions and isolate outlier customers (`Cluster = -1`)[cite: 1].
4. **Evaluation & Tuning:** Evaluated cluster separation using the **Silhouette Score** (`0.351`) and tested multiple `eps` and `min_samples` combinations[cite: 1].
5. **Visualization:** Plotted non-noise clusters on a 2D scatter plot to inspect customer groupings[cite: 1].

## 📊 Key Results & Insights
* **Clusters Identified:** 2 primary density clusters + 8 outlier/noise customers (with `eps=0.5, min_samples=5`)[cite: 1].
* **Cluster 0 (General Customer Base):** Spans low-to-middle income shoppers across moderate spending tiers, alongside high-income low-spenders[cite: 1].
* **Cluster 1 (High-Value Target Segment):** High-income earners (`>$70k`) with high spending scores (`>65`)—ideal candidates for VIP loyalty programs and premium promotions[cite: 1].
* **Noise Points (`-1`):** Extreme high-income/extreme-spending outliers that warrant individualized analysis[cite: 1].

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
