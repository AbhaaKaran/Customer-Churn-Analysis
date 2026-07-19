# Customer-Churn-Analysis
Customer Churn Prediction

## Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. This project aims to predict whether a customer is likely to churn based on customer demographics, account information, and service usage.

The project follows a complete Machine Learning pipeline, including data preprocessing, exploratory data analysis, statistical analysis, model building, hyperparameter tuning, and model evaluation.

---

## Dataset

- **Dataset:**  Customer Churn Dataset
- **Records:** 7043 customers
- **Target Variable:** Churn

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

---


## Workflow

### 1. Data Preprocessing

- Loaded the dataset
- Checked missing values
- Converted data types
- Handled missing values
- Label encoded binary categorical features
- One-hot encoded multi-category features
- Saved the cleaned dataset

---

### 2. Exploratory Data Analysis (EDA)

Performed:

- Dataset overview
- Class distribution
- Correlation analysis
- Histograms
- Count plots
- Box plots
- Pair plots
- Heatmap

---

### 3. Statistical Analysis

Performed statistical tests including:

- Descriptive Statistics
- Skewness
- Kurtosis
- Shapiro-Wilk Normality Test
- Independent T-Test
- Pearson Correlation

---

### 4. Model Building

The following Machine Learning models were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

### 5. Hyperparameter Tuning

Performed hyperparameter tuning using:

- RandomizedSearchCV
- GridSearchCV

---

### 6. Model Evaluation

Compared:

- Original Logistic Regression
- Random Search Logistic Regression
- Grid Search Logistic Regression

The original Logistic Regression model achieved the best performance based on the F1 Score and was selected as the final model.

---

## Results

| Model | F1 Score |
|--------|---------:|
| Logistic Regression | **0.6092** |
| SVM | 0.5562 |
| Random Forest | 0.5496 |
| KNN | 0.5123 |
| Decision Tree | 0.5020 |

Final Model:

**Logistic Regression**

---

## Future Improvements

- Handle class imbalance using SMOTE
- Feature Selection
- XGBoost and LightGBM
- Model Deployment using Flask or Streamlit
- Real-time churn prediction dashboard

---

## Author

**Abhaa Karan**

B.Tech Computer Science & Engineering

Data Science & Machine Learning Enthusiast
