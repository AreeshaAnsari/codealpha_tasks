# Unemployment Rate Analysis

This notebook analyzes unemployment rate data in India to clean, explore, and visualize trends. It investigates the impact of COVID-19 and identifies key patterns or seasonal trends that could inform economic or social policies.

## Overview

A comprehensive data analysis project examining unemployment rates across India with a focus on understanding the COVID-19 pandemic's impact on employment.

## Datasets

| File | Description |
|------|-------------|
| `Unemployment in India.csv` | Historical unemployment data by region |
| `Unemployment_Rate_upto_11_2020.csv` | Unemployment rate data up to November 2020 |

### Key Columns
- Date
- Region
- Estimated Unemployment Rate (%)
- Area (Urban/Rural)

## Analysis Performed

1. **Data Cleaning**: Combined datasets, parsed dates, removed duplicates
2. **Exploration**: Statistical summary and trend visualization
3. **COVID-19 Impact**: Before/after comparison analysis
4. **Seasonal Patterns**: Monthly averages and trend decomposition

## Key Findings

### COVID-19 Impact Analysis:
| Period | Average Unemployment Rate |
|--------|---------------------------|
| Pre-COVID (before Mar 2020) | 9.46% |
 Post-COVID (Mar 2020 onwards) | 13.33% |
 Change | +3.87 percentage points |

**Percentage Increase: 40.9%**

### Additional Insights:
- Sharp spike above 24% visible in April-May 2020 during lockdown
 Gradual decline toward 8-12% later in the year  
 - No strong seasonal pattern detected - variations driven primarily by crisis rather than predictable cycles


## Libraries Used:

```pythonimport pandas as pdimport numpy as npimport matplotlib.pyplot as pltimport seaborn as snsfrom statsmodels.tsa.seasonal import seasonal_decompose```

## Project Structure:

```
task2/
├── unemployment_analysis.ipynb              # Main notebook with complete analysis code and visualizations  
├── Unemployment in India.csv                # Dataset containing regional unemployment figures across Indian states 
└── Unemployment_Rate_upto_11_2020.csv       # Dataset tracking monthly unemployment rates through late 2020
