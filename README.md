The objective of this assignment is to evaluate your understanding of regression techniques in supervised learning by applying them to a real-world dataset. Use the California Housing dataset available in the sklearn library. This dataset contains
information about various features of houses in California and their respective median prices.

## 1. Loading and Preprocessing

**Steps Performed:**

1.Loading the dataset

2.Converted to a pandas DataFrame for easier handling.

3.Checking for missing values and duplicates,No missing or duplicate values were found in this dataset.

4.Handling Outliers,detected and handled outliers in the 'Population' column using capping to reduce the effect of extreme values.

5.Encoding, not required as all features are numerical.

6.Feature Scaling , applied StandardScaler to standardize the numerical features.

7.Data Splitting

# 2.Regression Algorithms Implemented
Implemented the following regression algorithms:

○ Linear Regression

○ Decision Tree Regressor

○ Random Forest Regressor

○ Gradient Boosting Regressor

○ Support Vector Regressor (SVR)

# 3. Model Evaluation and Comparison

Evaluate the performance of each algorithm using the following metrics:

○ Mean Squared Error (MSE)

○ Mean Absolute Error (MAE)

○ R-squared Score (R2)

**Best Model: Random Forest Regressor**

**Worst Model: Linear Regression**

# **Tools & Libraries Used**

1.Python 3.x

2.Pandas 

3.NumPy – Numerical operations

4.Scikit-learn (sklearn) – Dataset loading, model implementation, evaluation

5.Matplotlib / Seaborn – Data visualization
