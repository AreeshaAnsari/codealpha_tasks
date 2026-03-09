# Iris Flower Classification

This notebook demonstrates how to use measurements of Iris flowers (setosa, versicolor, virginica) as input data to train a machine learning model that classifies species.

## Overview

A machine learning classification project using Logistic Regression to predict iris flower species based on physical measurements.

## Dataset

- **Source**: `Iris.csv`
- **Features**:
  - SepalLengthCm
  - SepalWidthCm
  - PetalLengthCm
  - PetalWidthCm
- **Target**: Species (Setosa, Versicolor, Virginica)
- **Total Samples**: 150

## Model Details

| Aspect | Details |
|--------|---------|
| Algorithm | Logistic Regression |
| Train/Test Split | 80%/20% |
| Accuracy | **96.67%** |

## Key Results

- Setosa: Perfect classification (100%)
- Versicolor: High precision (100%), Recall=90%
- Virginica: Precision=91%, Recall=100%

## Libraries Used

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
```

## Project Structure

```
task1/
├── iris_classification.ipynb    # Main notebook with complete analysis code and visualizations  
└── Iris.csv                     # Dataset file containing iris flower measurements and species labels
