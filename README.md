# Diabetes Clustering and Classification

A notebook that explores a diabetes dataset and compares two approaches to classification. One fits separate models within clusters, and the other fits each model on the full training set.

## What the notebook does

- Visualizes patient features and class imbalance, then applies feature encoding, scaling, and resampling.
- Uses PCA to visualize and compare K-means, agglomerative clustering, and DBSCAN. It also reports internal clustering scores and agreement with the available labels.
- Compares logistic regression, random forests, SVM, and XGBoost using classification metrics and confusion matrices. It explores grid search, randomized search, and Optuna for hyperparameter tuning.

## Run locally

Start JupyterLab in the repository root and open [the notebook](diabetes-clustering-and-classification.ipynb). Download the CSV and place it at `100000-diabetes-clinical-dataset/diabetes_dataset.csv` before running the data-loading cell. [Kaggle dataset](https://www.kaggle.com/datasets/priyamchoksi/100000-diabetes-clinical-dataset/data)

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy scikit-learn imbalanced-learn xgboost optuna
jupyter lab
```
