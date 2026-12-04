# Customer Review Sentiment Analysis

## Project Overview
This project uses Natural Language Processing (NLP) and machine learning to understand customer reviews.

The model classifies each review into one of three categories:
- **Positive** – the customer is happy or satisfied.
- **Negative** – the customer is unhappy or dissatisfied.
- **Neutral** – the review does not show a clear positive or negative opinion.

## Dataset
The project uses `sentiment_reviews_expanded.csv`.

The dataset contains 85 customer reviews with three columns:
- `review_id` – unique ID of each review.
- `review_text` – the customer's written review.
- `sentiment` – the actual sentiment label.

Sentiment distribution:

| Sentiment | Number of reviews |
|---|---:|
| Neutral | 36 |
| Positive | 25 |
| Negative | 24 |
| **Total** | **85** |

No missing values or duplicate rows were found in the notebook checks.

## Tools and Libraries
- Python
- Pandas and NumPy
- NLTK – text cleaning and lemmatization
- Matplotlib and Seaborn – visualizations
- Scikit-learn – machine learning and evaluation

## Project Steps
1. Load and explore the customer review dataset.
2. Check missing values and duplicate records.
3. Clean the review text:
   - Convert text to lowercase.
   - Remove HTML tags, punctuation and numbers.
   - Remove common stopwords while keeping negation words such as `not`, `no` and `nor`.
   - Apply lemmatization.
4. Split the data into training and testing sets (80:20).
5. Convert text into numerical features using TF-IDF.
6. Train two classification models:
   - Multinomial Naive Bayes
   - Logistic Regression
7. Evaluate the models using accuracy, classification reports and confusion matrices.
8. Compare the model results.
9. Train final models on the complete dataset and test predictions on new reviews.

## Model Results
The notebook's 80:20 test split contains 68 training reviews and 17 testing reviews.

| Model | Test Accuracy |
|---|---:|
| Multinomial Naive Bayes | 52.94% |
| Logistic Regression | 64.71% |

Logistic Regression performed better on this test split.

## Example Predictions
The final Logistic Regression model was tested with these example reviews:

| Review | Predicted sentiment |
|---|---|
| The product quality is excellent and I am very happy | Positive |
| The product is very bad and I am not satisfied | Negative |
| The phone comes with a charger and USB cable | Neutral |

## How to Run
1. Keep `sentiment_reviews_expanded.csv` in the same folder as the notebook.
2. Open `sentiment_reviews(2).ipynb` in Jupyter Notebook.
3. Install the required libraries if they are not already installed.
4. Run the notebook cells from top to bottom.

## Conclusion
This project demonstrates how NLP and machine learning can be used to classify customer feedback. Logistic Regression achieved 64.71% accuracy on the current test split.

The dataset is still small, so the results are an initial experiment and may change with a different split or more reviews. A larger and more varied dataset would help build a more reliable model.
