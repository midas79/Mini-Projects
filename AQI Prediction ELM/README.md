# Air Quality Prediction using Extreme Learning Machine (ELM)

## Project Overview
This project implements an Extreme Learning Machine (ELM) classifier to predict air quality categories based on pollutant concentration levels. The model classifies air quality into different categories (Good, Moderate, Unhealthy) using pollutant measurements from Yogyakarta, Indonesia.

## Dataset
- **Source**: Pollutant Standards Index Jogja 2020
- **Features**: PM10, SO2, CO, O3, NO2 concentrations
- **Target**: Air quality categories (Good, Moderate, Unhealthy)
- **Size**: Multi-dimensional air quality measurements

## Methodology
1. **Data Preprocessing** - Label encoding and feature preparation
2. **Train-Test Split** - 80% training, 20% testing with stratification
3. **ELM Implementation** - Custom ELM classifier with configurable parameters
4. **Model Training** - Single-pass learning algorithm
5. **Performance Evaluation** - Accuracy, confusion matrix, classification metrics
6. **Feature Analysis** - Correlation and importance analysis

## ELM Model Architecture
- **Hidden Layer**: 100 neurons (configurable)
- **Activation Function**: ReLU
- **Learning Algorithm**: Moore-Penrose pseudoinverse
- **Output Layer**: Multi-class classification

## Key Features
### Model Implementation
- Custom ELM classifier built from scratch
- Configurable hidden layer size and activation functions
- Robust pseudoinverse calculation with fallback methods
- Proper handling of multi-class classification

### Analysis Components
- Comprehensive model evaluation metrics
- Feature correlation and importance analysis
- Confusion matrix visualization
- Synthetic data generation for model testing
- Performance comparison across different classes

## Results
- **Model Accuracy**: Achieved on test dataset
- **Classification Performance**: Per-class accuracy analysis
- **Feature Importance**: Ranking of pollutant contributions
- **Model Robustness**: Tested on synthetic data

## Evaluation Metrics
- **Accuracy Score**: Overall classification accuracy
- **Mean Squared Error**: Prediction error measurement
- **R-squared**: Coefficient of determination
- **Confusion Matrix**: Detailed classification breakdown
- **Classification Report**: Precision, recall, F1-score per class

## Visualizations
- Confusion matrix heatmap
- Feature correlation matrix
- Feature importance ranking
- Actual vs predicted scatter plots
- Category distribution analysis

## Tools and Technologies
- **Python**: pandas, numpy, matplotlib, seaborn
- **Machine Learning**: Custom ELM implementation, scikit-learn utilities
- **Visualization**: Comprehensive charts and statistical plots
- **Data Processing**: Label encoding, train-test splitting

## Business Applications
- **Environmental Monitoring**: Real-time air quality assessment
- **Public Health**: Early warning systems for pollution levels
- **Policy Making**: Data-driven environmental regulations
- **Urban Planning**: Air quality considerations in development

## Files Generated
- `elm_prediction_results.csv` - Detailed prediction results
- `elm_model_performance.csv` - Model performance metrics
- `synthetic_predictions.csv` - Synthetic data predictions
- `feature_importance.csv` - Pollutant importance ranking

## Key Insights
- Identification of most influential pollutants
- Model performance across different air quality categories
- Synthetic data validation for model robustness
- Feature correlation patterns in air quality data

This project demonstrates proficiency in machine learning algorithm implementation, environmental data analysis, and classification model development suitable for environmental monitoring and public health applications.