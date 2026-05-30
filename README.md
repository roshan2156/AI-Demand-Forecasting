# 🍽️ AI Demand Forecasting for Restaurant Sales

## Overview
This project focuses on AI-powered demand forecasting for restaurant sales using historical POS data from January 2023 to December 2024.

## Dataset
- Records: 5,848
- Date Range: Jan 2023 – Dec 2024
- Menu Items: 8
- Granularity: Daily sales per menu item

### Menu Items
- Biryani
- Butter Chicken
- Dal Makhani
- Gulab Jamun
- Mango Lassi
- Masala Dosa
- Naan
- Paneer Tikka

## Features
- Exploratory Data Analysis (EDA)
- Weekly & Monthly Seasonality Analysis
- Holiday Impact Analysis
- Time-Series Decomposition
- Autocorrelation Analysis (ACF/PACF)
- Feature Engineering
- Forecasting Dataset Preparation

## Installation

```bash
git clone https://github.com/yourusername/AI-Demand-Forecasting.git
cd AI-Demand-Forecasting
pip install pandas numpy matplotlib seaborn statsmodels
```

## Key Findings

### Business Growth
- 2023 Avg Daily Revenue: ₹148,654
- 2024 Avg Daily Revenue: ₹178,426
- YoY Growth: +20%

### Weekly Seasonality
- Best Day: Friday
- Worst Day: Monday
- Weekend Premium: +30.6%

### Monthly Seasonality
- Peak Months: October, November, December
- Lowest Month: June

### Holiday Impact
- Holiday Premium: +58.3%

## Feature Engineering

### Chronological Features
- day_of_week
- month
- year
- quarter
- week_of_year
- is_weekend
- is_holiday

### Lag Features
- lag_1
- lag_7
- lag_14

### Rolling Features
- rolling_7_mean
- rolling_14_mean
- rolling_30_mean

## Forecasting Strategy
Chronological train-test split:
- Train: First 10 months
- Test: Last 2 months

## Future Work
- SARIMA
- Prophet
- XGBoost
- Random Forest
- LightGBM
- Deployment Dashboard

## License
MIT License
