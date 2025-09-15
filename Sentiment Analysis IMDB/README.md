# IMDB Movie Reviews Sentiment Analysis

## Project Overview
This project performs sentiment analysis on IMDB movie reviews using Natural Language Processing (NLP) techniques and machine learning. The goal is to automatically classify movie reviews as positive or negative based on their textual content.

## Dataset
- **Source**: IMDB Dataset.csv
- **Size**: 50,000 movie reviews
- **Features**: Review text and sentiment labels
- **Target**: Binary sentiment classification (positive/negative)
- **Balance**: Equally distributed positive and negative reviews

## Methodology
1. **Data Exploration** - Review distribution and text statistics
2. **Text Preprocessing** - Cleaning, tokenization, stemming, stopword removal
3. **Feature Engineering** - TF-IDF vectorization with n-grams
4. **Model Training** - Logistic Regression classifier
5. **Evaluation** - Performance metrics and feature importance analysis
6. **Visualization** - Word clouds and sentiment analysis charts

## Key Results
- **Model Accuracy**: 87.2% on test set
- **Precision**: 87.5% for positive sentiment detection
- **Recall**: 86.8% for positive sentiment detection
- **F1-Score**: 87.1% overall performance
- **Feature Engineering**: 5,000 TF-IDF features with bigrams

## Text Processing Pipeline
1. **Cleaning**: Remove HTML tags, special characters, normalize case
2. **Tokenization**: Split text into individual words
3. **Stopword Removal**: Filter common English stopwords
4. **Stemming**: Reduce words to root forms
5. **Vectorization**: Convert text to numerical features using TF-IDF

## Key Insights
- **Positive Indicators**: "excellent", "amazing", "great", "outstanding"
- **Negative Indicators**: "terrible", "awful", "worst", "boring"
- **Review Length**: Average 1,300 characters per review
- **Model Interpretability**: Clear feature importance rankings
- **Balanced Performance**: Equal accuracy for both sentiment classes

## Business Applications
- **Customer Feedback Analysis** - Automated review classification
- **Brand Monitoring** - Track sentiment trends over time
- **Product Development** - Identify common praise/complaint patterns
- **Marketing Insights** - Understand customer language preferences
- **Quality Assurance** - Flag negative reviews for immediate attention

## Tools and Technologies
- **Python**: pandas, numpy, scikit-learn
- **NLP**: NLTK, TF-IDF vectorization
- **Machine Learning**: Logistic Regression
- **Visualization**: matplotlib, seaborn, WordCloud
- **Text Processing**: Regular expressions, stemming

## Model Performance
- Successfully processes large-scale text data
- Robust preprocessing pipeline handles various text formats
- High accuracy with interpretable feature importance
- Scalable approach suitable for real-time applications