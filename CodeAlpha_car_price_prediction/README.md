# Car Price Regression

This notebook demonstrates how to collect car-related features and train a linear regression model to predict car selling prices.

## Overview

A machine learning regression project using Linear Regression to predict car selling prices based on various vehicle features.

## Dataset

- **Source**: `car data.csv`
- **Target Variable**: Selling_Price
- **Total Samples**: Based on dataset shape

### Features Used

| Type | Features |
|------|----------|
| Numeric | Driven_kms, Year, Owner, Present_Price |
| Categorical | Car_Name, Fuel_Type, Transmission, Selling_type |

## Model Details

| Aspect | Details |
|--------|---------|
| Algorithm | Linear Regression |
| Preprocessing | StandardScaler (numeric), OneHotEncoder (categorical) |
| Train/Test Split | 80%/20% |

## Evaluation Metrics

```
R² Score: 0.5997 (59.97% variance explained)
RMSE: 3.04
MSE: 9.22
```

## Real-world Applications

- Automotive Dealerships - Competitive vehicle pricing
- Online Marketplace Platforms - Automated pricing algorithms  
- Bank/Loan Assessment - Collateral value prediction
- Insurance Premium Calculation - Vehicle valuation
- Auction Valuations - Fair market value estimation
- Fleet Management - Depreciation tracking and replacement schedules

## Libraries Used:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler, OneHotEncoder from sklearn.compose import ColumnTransformerfrom sklearn.pipeline import Pipelinefrom sklearn.linear_model import LinearRegressionfrom sklearn.metrics import mean_squared_error, r2_score```

## Project Structure:

```
task3/
├── car_price_regression.ipynb    # Main notebook with complete analysis code and visualizations  
└── car data.csv                  # Dataset containing used car listings with features like mileage year fuel type transmission and selling price
