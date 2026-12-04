# Iris Flower Classification

## About the Project

This project uses machine learning to classify an Iris flower into one
of three species based on its flower measurements.

The three species are: - Setosa - Versicolor - Virginica

## Dataset

The Iris dataset was loaded directly from Seaborn using
`sns.load_dataset("iris")`.

It contains four input features: - `sepal_length` - `sepal_width` -
`petal_length` - `petal_width`

The target column is `species`.

-   Original dataset: 150 rows and 5 columns.
-   One duplicate row was removed.
-   Final dataset used for processing: 149 rows.

## Tools and Libraries

-   Python
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   Scikit-learn
-   SciPy
-   mlxtend

## Project Steps

### 1. Data Understanding and EDA

-   Checked the dataset shape, columns, data types, and summary
    statistics.
-   Checked missing values and duplicate rows.
-   Created a correlation heatmap.
-   Used box plots to compare flower measurements across species.
-   Used a count plot to check the number of flowers in each species.

### 2. Data Cleaning and Processing

-   Removed the duplicate row.
-   Created a working copy named `df_decode`.
-   Converted species labels into numbers:
    -   Setosa = 0
    -   Versicolor = 1
    -   Virginica = 2
-   Applied StandardScaler to the four measurement features.

### 3. Feature Analysis

-   Used Pearson correlation to check the relationship between each
    measurement and the encoded species.
-   Used a chi-square test to examine the features.
-   All four features had p-values below 0.05 in the notebook results.

### 4. Train-Test Split

-   Separated the input features (`X`) and target (`y`).
-   Used an 80% training set and 20% testing set.
-   Used `stratify=y` to keep the class distribution balanced.
-   Set `random_state=42`.

### 5. Model Training

Two classification models were trained: - Logistic Regression - Decision
Tree Classifier

### 6. Model Evaluation

Both models were evaluated using: - Accuracy - Precision - Recall -
F1-score - Classification report - Confusion matrix

The notebook also displayed decision boundaries using petal length and
petal width.

## Results

  Metric                 Logistic Regression   Decision Tree
  -------------------- --------------------- ---------------
  Accuracy                            93.33%          93.33%
  Weighted Precision                    0.93            0.93
  Weighted Recall                       0.93            0.93
  Weighted F1-score                     0.93            0.93

Both models correctly classified all 10 Setosa samples in the test set.
Each model achieved 90% precision, recall, and F1-score for Versicolor
and Virginica.

## Conclusion

The project successfully classified Iris flowers using Logistic
Regression and Decision Tree. Both models achieved 93.33% accuracy on
the test data.

The results show that the four flower measurements can be used to
distinguish between the three Iris species.

## How to Run

1.  Open `iris_datheon.ipynb` in Jupyter Notebook or JupyterLab.

2.  Install the required libraries if needed:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn scipy mlxtend
    ```

3.  Run the notebook cells from top to bottom.

The dataset is loaded directly through Seaborn, so a separate CSV file
is not required.

## Note

The scores in this README are from the saved outputs in the uploaded
notebook. Results may change if the train-test split, random state, or
model settings are changed.
