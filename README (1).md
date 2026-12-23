# Wine Quality Analysis: PCA and t-SNE

## Project Overview

This project explores the Wine Quality dataset and applies dimensionality reduction techniques to examine the structure of its physicochemical features in relation to wine quality ratings. The notebook combines exploratory data analysis (EDA), feature scaling, Principal Component Analysis (PCA), and t-distributed Stochastic Neighbor Embedding (t-SNE). It also compares a Decision Tree Regressor trained on the original scaled features with one trained on the PCA-transformed features.

## Objectives

- Explore the distributions and relationships among wine physicochemical properties.
- Examine how selected chemical properties relate to wine quality.
- Prepare the numeric features for dimensionality reduction through standardization.
- Use PCA to reduce the feature space while retaining 95% of the variance.
- Use t-SNE to create a two-dimensional representation for visual exploration.
- Compare Decision Tree Regression performance using the original scaled features and PCA features.

## Dataset

The notebook retrieves the **Wine Quality** dataset from the UCI Machine Learning Repository using the `ucimlrepo` package (dataset ID: 186). It uses the physicochemical feature columns and the wine quality target. Duplicate records are examined and removed during preprocessing.

Dataset source: [UCI Machine Learning Repository – Wine Quality](https://archive.ics.uci.edu/dataset/186/wine+quality)

## Methods and Workflow

1. **Data acquisition:** Fetch the dataset from UCI with `ucimlrepo`.
2. **Data cleaning:** Inspect missing values and duplicate records; remove duplicates.
3. **Exploratory data analysis:** Review numeric distributions and investigate relationships such as alcohol content versus quality, acidity versus pH, and residual sugar versus density.
4. **Feature scaling:** Standardize the numeric input features with `StandardScaler`.
5. **PCA:** Fit PCA with a 95% explained-variance threshold and inspect the cumulative explained variance.
6. **t-SNE:** Project the scaled feature data into two dimensions and visualize the points by quality rating.
7. **Model comparison:** Train and evaluate Decision Tree Regressors on the original scaled features and the PCA-transformed features using a train/test split.

## Techniques and Libraries

- **Pandas, NumPy:** data manipulation and numerical operations
- **Matplotlib, Seaborn:** data visualization
- **Scikit-learn:** `StandardScaler`, `PCA`, `TSNE`, `train_test_split`, `DecisionTreeRegressor`, and regression metrics
- **ucimlrepo:** retrieving the UCI dataset

## Key Points from the Analysis

- The notebook identifies duplicate records as a notable part of the initial dataset and removes them before further analysis.
- The analysis observes a positive association between alcohol content and wine quality, while also noting that alcohol alone does not determine quality.
- PCA is configured to retain 95% of the variance; the notebook reports the resulting number of components during execution.
- t-SNE and PCA are both used for two-dimensional visual exploration, but they serve different purposes: PCA captures directions of high variance, while t-SNE emphasizes local neighborhood structure.
- The Decision Tree comparison evaluates whether dimensionality reduction can reduce the number of input features while maintaining useful predictive performance. The actual metric values are produced when the notebook is run.

## How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd wine-quality-pca-tsne
```

### 2. Install the dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ucimlrepo
```

### 3. Open the notebook

Run `wine-quality-pca-tsne.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab. The dataset is fetched directly from UCI, so a separate local dataset download is not required.

## Repository Contents

```text
wine-quality-pca-tsne/
├── README.md
└── wine-quality-pca-tsne.ipynb
```

## Notes

- t-SNE coordinates are for visualization and should not be interpreted as directly meaningful feature measurements.
- The notebook's regression metrics should be reviewed after execution; no fixed performance values are claimed in this README.
