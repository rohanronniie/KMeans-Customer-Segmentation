# Customer Segmentation using KMeans

This project uses KMeans clustering to segment customers
based on their annual income and spending score.

Customer segmentation helps businesses understand
different customer groups and target them effectively.

---

## Problem Description

The dataset contains information about mall customers,
including income and spending behavior.

Since no target labels exist, this is an unsupervised
learning problem.

---

## Dataset

Mall Customer Segmentation dataset (Kaggle)

Features used:
- Annual Income (k$)
- Spending Score (1–100)

CustomerID was removed because it has no business meaning.

---

## Approach

1. Load dataset  
2. Select relevant features  
3. Apply feature scaling  
4. Use Elbow method to find optimal K  
5. Train KMeans model  
6. Visualize clusters  
7. Save segmented dataset  
8. Interpret clusters in business terms  

---

## Why Scaling is Important

KMeans uses distance.
Without scaling, one feature can dominate
and distort clustering.

---

## Results

- Elbow method suggests K = 5
- Customers are grouped into meaningful segments
- Clusters can be used for marketing strategies

---

## Visual Outputs

### Elbow Plot
![Elbow](elbow_plot.png)

### Cluster Visualization
![Clusters](cluster_visualization.png)

---

## Files in this Repository

| File | Purpose |
|------|--------|
| KMeans_Customer_Segmentation.ipynb | Full notebook |
| Mall_Customers.csv | Dataset used |
| elbow_plot.png | Elbow method |
| cluster_visualization.png | Cluster visualization |
| segmented_customers.csv | Final segmented data |
| README.md | Documentation |

---

## Key Learnings

- KMeans is an unsupervised algorithm
- Feature scaling is critical
- Elbow method helps choose K
- Clusters can drive business decisions

---

## Tools

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn
