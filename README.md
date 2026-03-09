# Data Science Projects Collection

This repository contains three machine learning and data analysis projects demonstrating various techniques in classification, regression, and time series analysis.

## Projects Overview

| Project | Type | Description |
|---------|------|-------------|
| [task1](./task1/) | Classification | Iris Flower Species Classification using Logistic Regression |
| [task2](./task2/) | Data Analysis | Unemployment Rate Analysis in India with COVID-19 Impact Study |
| [task3](./task3/) | Regression | Car Price Prediction using Linear Regression |

---

## Project 1: Iris Flower Classification

**Objective**: Classify iris flowers into species (Setosa, Versicolor, Virginica) based on physical measurements.

### Key Details:
- **Algorithm**: Logistic Regression
- **Features**: Sepal/ petal length & width (4 features)
- **Accuracy**: 96.67%
- **Dataset**: 150 samples with balanced classes

### Results Summary:
```
Iris-setosa:     100% accuracy
Iris-versicolor: 90% recall  
Iris-virginica:  100% recall
```

---

## Project 2: Unemployment Rate Analysis  

**Objective**: Analyze unemployment trends in India and study COVID-19's impact on employment rates.

### Key Details:
- **Data Range**: May 2019 - October 2020
- **Datasets Combined**: Unemployment in India.csv + Unemployment_Rate_upto_11_2020.csv
- **Analysis Types**: Trend visualization, seasonal decomposition, COVID impact comparison

### Results Summary:
```
Pre-COVID Average (before Mar 2020):   9.46%
Post-COVID Average (Mar 2020 onwards):13.33%
Increase:                              +3.87 percentage points (+40.9%)
Peak Lockdown Period:                  >24% unemployment rate
```

---

## Project 3: Car Price Regression  

**Objective**: Predict car selling prices based on vehicle characteristics.

### Key Details:
- **Algorithm**: Linear Regression with Pipeline preprocessing
- **Numeric Features** (StandardScaler): Driven_kms, Year, Owner, Present_Price  
- **Categorical Features** (OneHotEncoder): Car_Name, Fuel_Type, Transmission,Selling_type
  
### Evaluation Metrics:
```
R² Score:    ~60% variance explained  
RMSE:        ~3.04 lakhs
MSE:         ~9.22
```

---

## Technologies Used Across Projects:

```python
# Data Processing & Visualizationimport pandas as pdimport numpy as npimport matplotlib.pyplot as pltimport seaborn as sns# Machine Learningfrom sklearn.model_selection import train_test_splitfrom sklearn.preprocessing import LabelEncoder StandardScaler OneHotEncoderfrom sklearn.linear_model import LogisticRegression LinearRegressionfrom sklearn.metrics import accuracy_score confusion_matrix classification_report mean_squared_error r2_score# Advanced Analyticsfrom statsmodels.tsa.seasonal import seasonal_decompose from sklearn.compose import ColumnTransformer from sklearn.pipeline import Pipeline```

---

## Repository Structure:

```
├── README.md                    # This file - project overview└── task1/│   ├── README.md            # Iris classification project details│   ├── iris_classification.ipynb │   └── Iris.csv                └── task2/
    ├── README.md                # Unemployment analysis project details    
    ├── unemployment_analysis.ipynb     
    ├── Unemployment in India.csv    
    └── Unemployment_Rate_upto_11_2020.csv    
└── task3/
    ├── README.md                # Car price regression project details    
    ├── car_price_regression.ipynb     
    └── car data.csv             
```

---

## How to Run These Notebooks:

1. Ensure you have Python installed with required libraries
   
```bashpip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter notebook``` 

2.Navigate to desired project folder (`cd task1` or `cd task2` or `cd task3`)  

3.Open Jupyter Notebook:`jupyter notebook`

4.Open the respective `.ipynb` file and run cells sequentially


5.Each notebook is self-contained with:- Import statements at the beginning 
 - Dataset loading from local CSV files   
 - Complete analysis code   
 - Visualizations embedded inline   
 - Summary results at the end   

--- 

Feel free to explore each project's detailed README for more specific information about methodology findings!
