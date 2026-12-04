# Housing Price Prediction

## About the Project

This project uses machine learning to predict the median house value
using information about houses and their surroundings. The dataset
contains housing information from California.

## Dataset

-   File: `housing.csv`
-   Number of records: 20,640
-   Number of columns: 10
-   Target column: `median_house_value`

The dataset includes details such as location, median age of houses,
total rooms, bedrooms, population, households, median income, and ocean
proximity.

## Tools and Libraries

-   Python
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn

## Project Steps

### 1. Data Loading and Exploration

-   Loaded the dataset using Pandas.
-   Checked the shape, columns, data types, missing values, and
    duplicate records.
-   Used `describe()` to understand the numerical data.

### 2. Exploratory Data Analysis (EDA)

Created visualizations to understand the dataset: - Count plot for ocean
proximity. - Histogram for housing median age. - Box plot for median
house value. - Correlation heatmap for numerical columns.

### 3. Data Cleaning and Feature Creation

-   Found 207 missing values in `total_bedrooms`.
-   Filled missing values using the median.
-   Checked for duplicate rows; none were found.
-   Created three new features:
    -   `rooms_per_household`
    -   `bedrooms_per_room`
    -   `population_per_household`

### 4. Data Preprocessing

-   Created a working copy named `df_decode`.
-   Converted `ocean_proximity` into numerical columns using one-hot
    encoding.
-   Applied StandardScaler to the selected numerical features.

### 5. Train-Test Split

-   Separated the input features (`X`) and target (`y`).
-   Used an 80% training set and 20% testing set.
-   Set `random_state=42`.

### 6. Model Training

The notebook trained and compared these regression models: - Linear
Regression - Ridge Regression - Lasso Regression

GridSearchCV with 5-fold cross-validation was used to find the best
alpha value for Ridge and Lasso.

Best alpha values: - Ridge: `1.0` - Lasso: `1.0`

### 7. Model Evaluation

The models were evaluated using: - R² score - Adjusted R² score - RMSE
(Root Mean Squared Error) - MAE (Mean Absolute Error)

The notebook also created: - Actual vs predicted value plots. - Residual
distribution plots.

## Results

### Linear Regression

-   Test R²: `0.5970`
-   Adjusted Test R²: `0.5955`
-   Training R²: `0.6582`
-   Adjusted Training R²: `0.6579`

### Ridge and Lasso Test Results

  Metric     Ridge Regression   Lasso Regression
  -------- ------------------ ------------------
  R²                   0.5969             0.5970
  RMSE              72,679.08          72,668.83
  MAE               50,898.78          50,889.68

Ridge and Lasso produced very similar results. Lasso had a slightly
higher R² score and slightly lower error values in this run.

## Conclusion

This project used regression models to estimate median house values from
housing and location-related features. Linear Regression, Ridge, and
Lasso achieved similar test performance, with an R² score of about 0.60
for all three.

The results show that the models explain around 60% of the variation in
the test-set house values. There is still room to improve prediction
performance through further feature engineering and model
experimentation.

## How to Run

1.  Keep `Housing Price Prediction.ipynb` and `housing.csv` in the same
    folder.

2.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

3.  Open the notebook in Jupyter Notebook or JupyterLab.

4.  Run the cells from top to bottom.

## Note

The scores in this README are from the uploaded notebook's saved
outputs. Results may change if the data, train-test split, random state,
or model settings are changed.
