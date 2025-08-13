# 🌸 Iris Dataset — KNN Classification with Preprocessing, Outlier Detection & Visualization

This project demonstrates a complete **machine learning workflow** using the **Iris dataset** and the **K-Nearest Neighbors (KNN)** algorithm.  
It includes **data exploration**, **outlier detection**, **preprocessing**, **model training**, **evaluation**, and **decision boundary visualization**.

---

## 📂 Project Overview
The project follows these main steps:
1. **Data Loading & Exploration** — Load the Iris dataset and understand its structure.
2. **Data Cleaning** — Check for missing values, remove duplicates, and detect outliers.
3. **Preprocessing** — Scale features and encode target labels for model compatibility.
4. **Model Training** — Train multiple KNN classifiers with different numbers of neighbors.
5. **Evaluation** — Compare accuracy scores and confusion matrices for different models.
6. **Visualization** — Plot accuracy vs. K and visualize KNN decision boundaries.

---

## 📊 Dataset Description
- **Samples:** 150 iris flowers  
- **Features:**  
  - Sepal length (cm)  
  - Sepal width (cm)  
  - Petal length (cm)  
  - Petal width (cm)  
- **Target Classes:**  
  - Setosa  
  - Versicolor  
  - Virginica  

---

## 🛠️ Workflow Steps

### 1. Data Loading & Exploration
- Load the dataset from `scikit-learn`.
- Review the first few rows, feature descriptions, and class names.
- Generate descriptive statistics to understand the data distribution.

### 2. Data Cleaning
- **Missing values:** Verify that no missing values are present.
- **Outlier detection:** Use statistical methods (Z-score) to find extreme values.
- **Duplicates:** Identify and remove duplicate rows if they exist.

### 3. Preprocessing
- **Feature Scaling:** Standardize all numeric features for better KNN performance.
- **Label Encoding:** Convert class labels into numeric form for training.

### 4. Model Training
- Train KNN classifiers with different values of **K** (from 1 to 10).
- Use **Euclidean distance** and **distance-based weighting**.
- Record accuracy and confusion matrices for each K.

### 5. Model Evaluation
- Select the best K value based on accuracy scores.
- Generate a classification report for precision, recall, and F1-score.

### 6. Visualization
- **Accuracy vs K plot:** Shows how accuracy changes with different neighbor counts.
- **Decision boundary plot:** Uses the first two features to visualize how the KNN model separates classes.

---



## 📦 Requirements
- pandas  
- numpy  
- matplotlib  
- scikit-learn  
- scipy  

Install all dependencies with:
```bash
pip install pandas numpy matplotlib scikit-learn scipy