# K-Means Clustering — Mall Customer Segmentation

## Overview

This project demonstrates **K-Means Clustering** using the Mall Customer dataset.

The notebook loads the customer data and selects:

- `Annual Income (k$)`
- `Spending Score (1-100)`

for clustering. The number of clusters is investigated using **WCSS (Within-Cluster Sum of Squares)** and the Elbow Method.

## Algorithm

**K-Means Clustering** is an unsupervised machine learning algorithm that groups data points into clusters based on similarity.

### Workflow

1. Import Python libraries
2. Load the Mall Customer dataset
3. Select Annual Income and Spending Score features
4. Calculate WCSS for different values of K
5. Use the Elbow Method to identify a suitable number of clusters
6. Apply K-Means clustering
7. Visualize the customer clusters

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Files

```text
K-Means-Clustering/
├── K_Means_Clustering.ipynb
├── Mall_Customer.csv
├── README.md
└── requirements.txt
```

> The notebook expects `Mall_Customer.csv` to be available in the same folder.

## How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Start Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open

`K_Means_Clustering.ipynb`

and run the cells from top to bottom.

## Dataset Features Used

| Feature | Description |
|---|---|
| Annual Income (k$) | Customer annual income |
| Spending Score (1-100) | Customer spending score |

## Learning Outcome

This project demonstrates the practical workflow of applying K-Means clustering to customer data and selecting the cluster count using WCSS/Elbow analysis.
