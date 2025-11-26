# Security Market Line Analysis

A comprehensive financial analysis project implementing the Security Market Line (SML) model using Python to analyze the risk-return relationship of 30 Indian stocks from the NIFTY50 index.

##  Project Overview

This project demonstrates the application of the Capital Asset Pricing Model (CAPM) and Security Market Line theory to evaluate the risk-return characteristics of Indian equity markets. The analysis covers a 6-year period from January 2016 to November 2022, providing insights into systematic risk and expected returns.

## Key Features

- **Comprehensive Dataset**: Analysis of 30 stocks from NIFTY50 index
- **Time Series Analysis**: Weekly data spanning 6+ years (324 observations)
- **Risk-Return Modeling**: Implementation of CAPM and SML framework
- **Statistical Analysis**: Beta calculation, correlation analysis, and risk metrics
- **Data Visualization**: Professional charts and graphs using matplotlib and seaborn

## 📈Dataset

- **Period**: January 8, 2016 to November 3, 2022
- **Frequency**: Weekly observations
- **Stocks**: 30 major Indian companies from NIFTY50
- **Benchmark**: NIFTY50 index as market proxy
- **Risk-free Rate**: Government bond yields

[Dataset Source](https://docs.google.com/spreadsheets/d/1Df9zcDFRcF9uopvTnyo4CN_WSvMgW3faIRTqIR7YYHU/edit?usp=sharing)

## Technical Implementation

### Libraries Used
```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import statsmodels.api as sm
import seaborn as sns
from scipy.stats import skew, kurtosis
```

### Key Methodologies

1. **Logarithmic Returns Calculation**
   - Converted price data to log returns for statistical analysis
   - Applied to individual stocks, market index, and risk-free rates

2. **Beta Estimation**
   - Calculated systematic risk (beta) for each stock
   - Used regression analysis against market returns

3. **Security Market Line Construction**
   - Plotted expected returns vs. systematic risk
   - Identified over/undervalued securities

## Analysis Components

### Risk Metrics
- **Beta Coefficients**: Measure of systematic risk
- **Standard Deviation**: Total risk measurement
- **Correlation Analysis**: Relationship with market movements
- **Skewness & Kurtosis**: Distribution characteristics

### Performance Evaluation
- **Expected Returns**: Based on CAPM model
- **Risk-Adjusted Returns**: Sharpe ratio analysis
- **Market Efficiency**: Security pricing evaluation

## Key Findings

The analysis provides insights into:
- Risk-return profiles of major Indian stocks
- Market efficiency in the Indian context
- Sector-wise risk characteristics
- Time-varying beta coefficients
- Market volatility patterns during the analysis period

## echnical Skills Demonstrated

- **Programming**: Python, Pandas, NumPy
- **Statistical Analysis**: Regression, correlation, distribution analysis
- **Data Visualization**: Matplotlib, Seaborn
- **Financial Modeling**: CAPM implementation
- **Time Series Analysis**: Return calculations and trend analysis

## Project Structure

```
Security Market Line/
├── Security_Market_Line.ipynb    
├── README.md                     
```
