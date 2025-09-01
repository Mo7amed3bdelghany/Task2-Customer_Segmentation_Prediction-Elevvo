# 🛍️ Customer Segmentation using Machine Learning

## 📌 Project Overview

Customer segmentation is a key task in marketing analytics, helping businesses group customers into distinct segments to better understand behaviors and preferences.

In this project, I applied unsupervised machine learning clustering algorithms to segment customers based on their data and identify meaningful groups.

The analysis was performed entirely in a Jupyter Notebook and shared here along with this README for reproducibility.

## 📂 Dataset

The dataset was obtained from Kaggle using the Kaggle API:

🔗 [Customer Segmentation Dataset – Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

To download it directly:
``` 
pip install opendatasets
```

``` python
import opendatasets as od
od.download("https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python")
```

## ⚙️ Methods & Techniques

I experimented with three clustering algorithms:

 - K-Means Clustering

 - Agglomerative Hierarchical Clustering

 - DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

To evaluate clustering performance, I used the **Silhouette Score**, which measures how similar an object is to its own cluster compared to other clusters.

## 📊 Results

 - K-Means gave the best performance with a Silhouette Score = 0.55465

 - Agglomerative and DBSCAN were tested but performed less effectively compared to K-Means.

## 🧰 Tech Stack

 - Python 🐍

 - Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`

 ## 📈 Key Insights

- Customer data can be segmented effectively using unsupervised learning.

- K-Means outperformed hierarchical and DBSCAN clustering in this dataset.

- Such segmentation can help businesses design personalized marketing strategies and improve customer engagement.

## 🙌 Acknowledgments

This project was created as part of my journey in Machine Learning and Data Science.