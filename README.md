# Data Science and Machine Learning Projects

This repository contains four beginner-friendly data science and machine learning tasks. Each task focuses on a different problem, from classifying flowers to predicting house prices and understanding customer feedback.

## Projects Included

| Task | Project | Type | Main Goal |
|---|---|---|---|
| 1 | Iris Flower Classification | Classification | Predict the species of an Iris flower from its measurements. |
| 2 | Housing Price Prediction | Regression | Predict the median house value using housing and location details. |
| 3 | Customer Churn Prediction | Classification | Predict whether a telecom customer may leave the company. |
| 4 | Customer Review Sentiment Analysis | NLP Classification | Classify customer reviews as positive, negative, or neutral. |

---

## 1. Iris Flower Classification

**Goal:** Classify an Iris flower into Setosa, Versicolor, or Virginica using four measurements: sepal length, sepal width, petal length, and petal width.

**Dataset:** Iris dataset loaded using Seaborn. It originally contains 150 rows; one duplicate row was removed, leaving 149 rows.

**Main steps:**
- Explore the data and visualize flower measurements.
- Remove the duplicate row and encode the species labels.
- Scale the measurement features.
- Split the data into training and testing sets.
- Train and evaluate Logistic Regression and Decision Tree models.

**Models and test accuracy:**

| Model | Accuracy |
|---|---:|
| Logistic Regression | 93.33% |
| Decision Tree | 93.33% |

**Notebook:** `iris_datheon.ipynb`

---

## 2. Housing Price Prediction

**Goal:** Predict the median value of houses in California using information such as location, median income, number of rooms, bedrooms, population, and ocean proximity.

**Dataset:** California Housing dataset (`housing.csv`) with 20,640 records and 10 columns.

**Main steps:**
- Explore the data using summary statistics and charts.
- Fill missing `total_bedrooms` values with the median.
- Create additional features such as rooms per household and bedrooms per room.
- Encode `ocean_proximity` and scale numerical features.
- Train and compare regression models.
- Use GridSearchCV to select Ridge and Lasso alpha values.

**Models and test results:**

| Model | R² Score | RMSE | MAE |
|---|---:|---:|---:|
| Linear Regression | 0.5970 | — | — |
| Ridge Regression | 0.5969 | 72,679.08 | 50,898.78 |
| Lasso Regression | 0.5970 | 72,668.83 | 50,889.68 |

The models achieved an R² score of about 0.60 on the test data.

**Notebook:** `Housing Price Prediction.ipynb`

---

## 3. Customer Churn Prediction

**Goal:** Predict whether a telecom customer is likely to leave the company (`Yes`) or stay (`No`).

**Dataset:** Telco Customer Churn (`Telco-Customer-Churn.csv`) with 7,043 records and 21 columns.

**Main steps:**
- Explore customer details and churn distribution.
- Remove the customer ID and clean `TotalCharges`.
- Convert categorical columns into numerical features.
- Split the data into training and testing sets.
- Use SMOTE on the training data to balance the churn classes.
- Train and compare Random Forest and XGBoost models.
- Evaluate using accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices, and ROC curves.

**Model results:**

| Metric | Random Forest | XGBoost |
|---|---:|---:|
| Accuracy | 0.781 | 0.618 |
| Precision | 0.581 | 0.404 |
| Recall | 0.620 | 0.925 |
| F1-score | 0.600 | 0.563 |
| ROC-AUC | 0.839 | 0.802 |

Random Forest had higher test accuracy and ROC-AUC. XGBoost had higher recall, meaning it identified a larger share of customers who actually churned.

**Notebook:** `customer_churn(2).ipynb`

---

## 4. Customer Review Sentiment Analysis

**Goal:** Understand the opinion expressed in a customer review and classify it as:
- **Positive:** The customer expresses satisfaction.
- **Negative:** The customer expresses dissatisfaction.
- **Neutral:** The review does not express a clear positive or negative opinion.

**Dataset:** `sentiment_reviews_expanded.csv` with 85 reviews.

| Sentiment | Number of reviews |
|---|---:|
| Neutral | 36 |
| Positive | 25 |
| Negative | 24 |
| **Total** | **85** |

**Main steps:**
- Explore the review text and sentiment distribution.
- Clean the text by lowercasing, removing HTML and punctuation, removing common stopwords, and applying lemmatization.
- Keep negation words such as `not`, `no`, and `nor`.
- Convert text into numerical features using TF-IDF with unigrams and bigrams.
- Train and compare Naive Bayes and Logistic Regression.
- Evaluate using accuracy, classification reports, and confusion matrices.
- Train final models on the full dataset and test new review examples.

**Model test accuracy:**

| Model | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 52.94% |
| Logistic Regression | 64.71% |

Logistic Regression performed better on this test split. The dataset is still small, so these results are an initial experiment.

**Notebook:** `sentiment_reviews(2).ipynb`

---

## Tools and Libraries Used

- **Python** – main programming language.
- **Pandas** – loading and working with datasets.
- **NumPy** – numerical operations.
- **Matplotlib and Seaborn** – charts and data visualization.
- **Scikit-learn** – preprocessing, model training, and evaluation.
- **NLTK** – text cleaning and lemmatization for sentiment analysis.
- **Imbalanced-learn** – SMOTE for handling class imbalance in customer churn.
- **XGBoost** – gradient boosting model for customer churn.

## Installation

Install the main libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy mlxtend nltk imbalanced-learn xgboost
```

## How to Run the Projects

1. Download or clone this repository.
2. Keep each notebook with its required dataset file in the same folder.
3. Open the required `.ipynb` file in Jupyter Notebook or JupyterLab.
4. Install any missing libraries.
5. Run the notebook cells from top to bottom.

**Dataset notes:**
- Iris data is loaded directly from Seaborn, so a separate CSV is not needed.
- The housing notebook uses `housing.csv`.
- The churn notebook uses `Telco-Customer-Churn.csv`.
- The sentiment notebook uses `sentiment_reviews_expanded.csv`.

## Overall Summary

These four tasks provide practice with different parts of a typical data science workflow:

1. **Classification:** Predicting a category, such as flower species or customer churn.
2. **Regression:** Predicting a numerical value, such as a house price.
3. **Natural Language Processing:** Preparing text and classifying customer opinions.
4. **Model Evaluation:** Comparing models using suitable performance metrics.

The results shown above are from the saved notebook outputs. Scores may change if the data split, random state, library versions, or model settings are changed. The sentiment dataset is small, and model performance should be tested on more reviews before using it in a real application.
