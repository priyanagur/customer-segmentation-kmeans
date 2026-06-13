# Customer Segmentation using K-Means Clustering

## Project Overview

This project demonstrates customer segmentation using the K-Means clustering algorithm. The objective is to group customers based on their purchasing behavior so that businesses can better understand their customers and design targeted marketing strategies.

## Problem Statement

Businesses often have a large number of customers with different spending habits. Identifying groups of customers with similar characteristics can help improve decision-making and customer relationship management.

The goal of this project is to segment customers using:

* Annual Income (k$)
* Spending Score (1–100)

## Dataset

The project uses the **Mall Customers Dataset**, which contains information about customers visiting a shopping mall.

### Dataset Features:

* CustomerID
* Genre
* Age
* Annual Income (k$)
* Spending Score (1–100)

## Technologies Used

* Python
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Methodology

### 1. Data Loading and Exploration

* Loaded the dataset using Pandas.
* Examined the structure and dimensions of the dataset.
* Checked for missing values.

### 2. Feature Selection

The following features were selected for clustering:

* Annual Income (k$)
* Spending Score (1–100)

### 3. Elbow Method

The Elbow Method was used to determine the optimal number of clusters (K) by plotting WCSS (Within-Cluster Sum of Squares) against different values of K.

The elbow point was observed at:

**K = 5**

### 4. K-Means Clustering

The K-Means algorithm was applied with K = 5 to segment customers into distinct groups.

The algorithm follows these steps:

1. Initialize K centroids.
2. Assign each data point to the nearest centroid.
3. Recalculate the centroids.
4. Repeat until the centroids stabilize.

### 5. Visualization

The customer segments and their corresponding centroids were visualized using scatter plots.

## Results

The customers were successfully divided into five clusters representing different spending behaviors.

The segmented groups can help businesses:

* Identify high-value customers.
* Design targeted marketing campaigns.
* Improve customer retention strategies.
* Understand customer purchasing patterns.

## How to Run the Project

1. Clone the repository.

```bash
git clone <repository-url>
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run all the cells in `Customer_Segmentation.ipynb`.

## Project Structure

```text
customer-segmentation-kmeans/
│
├── Customer_Segmentation.ipynb
├── Mall_Customers.csv
├── README.md
└── requirements.txt
```

## Future Improvements

* Include additional customer features such as age and gender.
* Compare K-Means with other clustering algorithms.
* Develop an interactive dashboard for customer analysis.

## Conclusion

This project demonstrates the practical application of K-Means clustering for customer segmentation. By grouping customers with similar spending patterns, businesses can gain valuable insights and make data-driven decisions.
