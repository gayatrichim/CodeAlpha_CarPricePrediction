# Car Price Prediction using Machine Learning (Task 3)

## Overview
This project aims to predict the selling price of used cars based on various features such as year of manufacture, present market price, distance driven, fuel type, transmission, and ownership history. The objective is to understand how these factors influence car prices and to build regression models that can make reliable predictions.

This task is completed as part of the CodeAlpha Data Science Internship.

## Dataset
The dataset contains information about used cars, including numerical and categorical attributes related to car pricing. The data is stored locally in CSV format and used directly for analysis and model training.
Dataset link: https://www.kaggle.com/datasets/vijayaadithyanvg/car-price-predictionused-cars

## Tools and Libraries Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

## Data Preprocessing
The following preprocessing steps were performed:
- Verified that the dataset contains no missing values
- Removed columns that do not contribute to prediction, such as car names
- Converted categorical variables into numerical format using one-hot encoding
- Selected relevant features for model training
- Split the dataset into training and testing sets

## Exploratory Data Analysis
Exploratory analysis was carried out to understand the data better:
- Visualized relationships between important numerical features
- Used a correlation heatmap to identify strong and weak feature relationships
- Analyzed the impact of features such as present price and year on selling price

## Models Implemented
The following regression models were implemented and evaluated:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Each model was trained on the same dataset and evaluated using appropriate performance metrics.

## Results and Observations
- Present market price and year of manufacture strongly influence the selling price
- Tree-based models performed better than linear regression
- Machine learning models can effectively predict used car prices with good accuracy

## Project Structure
- Jupyter Notebook containing complete code, analysis, and visualizations
- CSV file containing the dataset
- README.md file describing the project

## Conclusion
This project demonstrates a practical application of machine learning in price prediction. The results show that regression models can provide useful insights and reasonably accurate predictions for used car pricing.

## Author
Gayatri Chim