# Task 04 – Sentiment Analysis Using NLP

## Objective

The objective of this project was to build a machine learning model that can identify the sentiment of a text review.

The model classifies reviews into positive or negative categories.

## Dataset

- Dataset: Sentiment Reviews Dataset
- Type: Text Classification
- Target Variable: Sentiment

## Work Performed

1. Loaded and explored the text dataset.
2. Checked missing and duplicate values.
3. Cleaned the text data.
4. Removed HTML tags and unnecessary characters.
5. Removed stopwords.
6. Converted text into numerical features using TF-IDF.
7. Split the dataset into training and testing sets.
8. Trained machine learning models.
9. Compared model performance.
10. Created a function to predict sentiment for custom text input.

## Algorithms Used

- Multinomial Naive Bayes
- Logistic Regression

## Techniques Used

- Text Cleaning
- Tokenization
- Stopword Removal
- TF-IDF Vectorization

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Results

| Model | Accuracy | F1 Score |
|---|---|---|
| Multinomial Naive Bayes | Add score | Add score |
| Logistic Regression | Add score | Add score |

## Custom Prediction

The project also includes a prediction function that allows users to enter their own text and get a sentiment prediction.

Example:

```python
predict_sentiment("This product is really good")
```

Expected output: Positive

## Conclusion

This project helped me understand the basics of Natural Language Processing and how machine learning models can work with text data.

I learned how to clean text, convert it into numerical features using TF-IDF, and build sentiment classification models.

## Tools Used

Python, Pandas, NumPy, Scikit-learn, NLTK, Jupyter Notebook