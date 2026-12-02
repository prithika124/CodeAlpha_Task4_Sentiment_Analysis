# Customer Review Sentiment Analysis Using NLP

## Project Overview
Analysis of Amazon Fine Food customer reviews using NLP
to identify positive, negative and neutral opinions.

## Dataset
Amazon Fine Food Reviews
Source: https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

Original records: 568,454
NLP sample: 50,000 reviews

## Technologies
- Python
- Pandas and NumPy
- NLTK
- TextBlob
- Matplotlib
- Seaborn
- WordCloud

## Workflow
1. Data exploration
2. Missing-value handling
3. Rating-based sentiment labeling
4. Text cleaning
5. Stopword removal
6. Lemmatization
7. TextBlob sentiment analysis
8. Sentiment visualization
9. Word cloud generation
10. Business insights

## Sentiment Classification
Rating-based:
- 1–2 stars: Negative
- 3 stars: Neutral
- 4–5 stars: Positive

TextBlob independently predicts sentiment using polarity.

## Project Scope
Text preprocessing and TextBlob analysis were performed
on a reproducible random sample of 50,000 reviews.

## Limitations
TextBlob is lexicon-based and may not understand sarcasm,
context or domain-specific language. Star ratings are proxy
labels, not manually verified sentiment ground truth.

## Author
Data Analytics Intern – CodeAlpha

## Internship Task
Task 4 – Sentiment Analysis
