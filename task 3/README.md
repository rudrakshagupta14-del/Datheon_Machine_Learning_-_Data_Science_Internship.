# Customer Churn Prediction

## About the Project

This project predicts whether a telecom customer is likely to leave the
company (churn) or continue using its services. It uses the Telco
Customer Churn dataset.

## Dataset

-   File: `Telco-Customer-Churn.csv`
-   Total records: 7,043
-   Total columns: 21
-   Target column: `Churn`
-   `No` means the customer stayed.
-   `Yes` means the customer left.

## Tools and Libraries

-   Python
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn
-   Imbalanced-learn (SMOTE)
-   XGBoost

## Project Steps

### 1. Data Understanding and EDA

-   Loaded the dataset and checked its shape, columns, data types, and
    summary statistics.
-   Checked for duplicate and missing values.
-   Used count plots to understand churn and customer-service
    distributions.

### 2. Data Cleaning and Preprocessing

-   Created a working copy named `df_encode`.
-   Removed the `customerID` column because it is an identifier.
-   Converted categorical columns into numeric values.
-   Converted `TotalCharges` to numeric and filled missing values with
    its median.
-   Encoded the target column: `No = 0`, `Yes = 1`.

### 3. Train-Test Split

-   Separated the input features (`X`) and target (`y`).
-   Split the data into 80% training data and 20% testing data.
-   Used `stratify=y` to maintain the churn class ratio.

### 4. Handling Class Imbalance

The dataset contains more customers who stayed than customers who
churned. SMOTE was applied to the training data to balance the two
classes.

Training data before SMOTE: - No churn: 4,139 - Churn: 1,495

Training data after SMOTE: - No churn: 4,139 - Churn: 4,139

### 5. Model Training

Two classification models were trained: - Random Forest Classifier -
XGBoost Classifier

One-hot encoding was applied to the training and testing features for
the XGBoost model, and the test columns were aligned with the training
columns.

### 6. Model Evaluation

The models were evaluated using accuracy, precision, recall, F1-score,
ROC-AUC, classification reports, confusion matrices, and ROC curves.

## Results

  Metric        Random Forest   XGBoost
  ----------- --------------- ---------
  Accuracy              0.781     0.618
  Precision             0.581     0.404
  Recall                0.620     0.925
  F1-score              0.600     0.563
  ROC-AUC               0.839     0.802

### Cross-Validation

The notebook also calculated the mean 5-fold ROC-AUC score: - Random
Forest: 0.889 - XGBoost: 0.932

### Feature Importance

The XGBoost feature-importance plot showed that `Contract` was the most
influential feature in the model, followed by payment-method and
customer-service related features.

## Conclusion

Both models were able to identify customers who may churn. Random Forest
had higher accuracy and ROC-AUC in the test results. XGBoost had much
higher recall, which means it identified a larger share of actual churn
customers, but it also produced more false positive predictions.

The feature-importance analysis highlighted contract type as the
strongest feature in the trained XGBoost model.

## How to Run

1.  Keep `customer_churn.ipynb` and `Telco-Customer-Churn.csv` in the
    same folder.

2.  Install the required libraries if they are not already installed:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
    ```

3.  Open the notebook in Jupyter Notebook or JupyterLab.

4.  Run the notebook cells from top to bottom.

## Note

The reported scores are from the current notebook run. Results may vary
if the data split, random state, library versions, or model settings are
changed.
