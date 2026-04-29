# Daily Demand Forecasting — PPC Cement

## Project Overview

This project builds an end-to-end daily demand forecasting system for PPC Cement sales using 3.5 years of historical data. The goal is to predict daily cement sales (in tons) for the next 60 days to support inventory planning and supply chain operations.

- **Historical Data:** January 1, 2022 – June 30, 2025
- **Forecast Period:** July 1, 2025 – August 31, 2025 (60 days)
- **Best Approach:** Ensemble of Random Forest + XGBoost + MA30

---

## Dataset

| Property | Details |
|----------|---------|
| Period | Jan 1, 2022 – Jun 30, 2025 |
| Total Records | 1,312 daily observations |
| Columns | DATE, SALES (tons) |
| Missing Values | None |
| Mean Daily Sales | 198.93 tons |
| Std Deviation | 97.43 tons |
| Seasonality | Annual (365-day cycle) |

---

## Project Workflow

```
Raw Data → EDA → Time Series Decomposition
→ Feature Engineering → Train-Test Split
→ Train 8 Models → Evaluate (RMSE, MAPE)
→ Ensemble Top 3 → 60-Day Forecast
```

---

## Models Used

| Model | Type |
|-------|------|
| Random Forest | Machine Learning |
| XGBoost | Machine Learning |
| ARIMA(1,1,1) | Statistical |
| SARIMA(1,1,1)(1,1,1,30) | Statistical |
| Exp. Smoothing Additive | Statistical |
| Exp. Smoothing Multiplicative | Statistical |
| Moving Average (MA30) | Baseline |
| Naive Forecast | Baseline |

---

## Model Results

| Model | Test RMSE | Test MAPE |
|-------|-----------|-----------|
| **Random Forest** | **49.91** | **0.329** |
| XGBoost | 53.18 | 0.346 |
| MA_30 | 55.96 | 0.424 |
| ARIMA(1,1,1) | 57.67 | 0.430 |
| SARIMA(1,1,1) | 62.82 | 0.432 |
| Exp. Smoothing Mul | 64.15 | 0.476 |
| Exp. Smoothing Add | 64.66 | 0.474 |
| Naive | 80.43 | 0.692 |

> Lower RMSE and MAPE = Better model

---

## 60-Day Forecast Results

**Ensemble Formula:**
```
Forecast = (Random Forest + XGBoost + MA30) / 3
```

| Metric | Value |
|--------|-------|
| Daily Estimate | ~158 tons/day |
| 60-Day Total | ~9,789 tons |
| 95% Upper Bound | ~225 tons/day |
| 95% Lower Bound | ~91 tons/day |

---

## Libraries Used

| Library | Purpose |
|---------|---------|
| pandas | Data manipulation |
| numpy | Numerical operations |
| matplotlib / seaborn | Visualizations |
| statsmodels | ARIMA, SARIMA, Exp Smoothing |
| scikit-learn | Random Forest, metrics |
| xgboost | XGBoost model |




