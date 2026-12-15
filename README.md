# Crude Oil Price Forecast (SARIMA)

Time series analysis and 12-month forecast of crude oil prices using SARIMA/SARIMAX in Python.

## Problem
Predict where crude oil prices are heading over the next 12 months, with a confidence range, using only historical prices.

## Data
- Daily crude oil closing prices, Jan 1986 to Jul 2018 (8,223 rows)
- Converted to monthly averages (Jan 1986 to Jun 2018, 390 months); the partial July 2018 month was dropped

## Method
1. **Cleaning:** daily to monthly resampling, interpolation of missing values
2. **Seasonal decomposition:** strong non-linear trend, weak seasonality (about ±2 dollars), large residuals in 2008-09
3. **Rolling statistics:** mean and standard deviation change over time, so the series is not stationary
4. **ADF test:** p = 0.45 on raw prices (non-stationary); p ≈ 0 after first differencing, so d = 1
5. **Model selection:** `auto_arima` (AIC-based), best model **SARIMA(3,1,1)(2,0,0)[12]**
6. **Evaluation:** last 12 months held out as a test set
7. **Forecast:** refit on all data, 12-month forecast (Jul 2018 to Jun 2019) with 95% confidence intervals

## Results
| Metric | SARIMA | Naive baseline |
|---|---|---|
| RMSE | 11.72 | 15.47 |
| MAPE | 16.40% | - |

- The model reduced RMSE by about 24% compared to a "repeat last value" baseline
- Actual prices stayed inside the 95% interval during the test year
- Residual correlogram showed no leftover autocorrelation

## Limitations
- The point forecast was nearly flat and missed the 2017-18 price rise, because a price-only model cannot see supply decisions (OPEC) or demand shocks
- Residual variance grows after 2004 and the tails are fat; a log transform or GARCH-type model could help
- Only one 12-month test window was used; rolling-origin cross-validation would be more robust

## Tech
Python, pandas, NumPy, statsmodels, pmdarima, scikit-learn, matplotlib

## Run it
```bash
pip install pandas numpy matplotlib statsmodels pmdarima scikit-learn openpyxl
```
Open `crude_oil_forecast.ipynb` in Jupyter or Google Colab and run all cells.
