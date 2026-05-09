# Task 7 — Time Series Analysis

## Problem Statement
Analyze historical stock price data to identify long-term trends, seasonal patterns, and volatility, and produce a short-term price forecast using statistical modeling.

## Dataset Details
- **Dataset:** Stock Price Dataset (CBX on XZAG exchange)
- **File:** `dataset/stock-price.csv`
- **Rows:** 1,498 trading days
- **Columns:** `mic`, `symbol`, `isin`, `date`, `open_value`, `high_value`, `low_value`, `last_value`, `change_prev_close_percentage`, `turnover`
- **Period Covered:** January 2010 – December 2015

## Approach
1. Loaded and cleaned the dataset (parsed dates, handled 1 missing row, sorted chronologically)
2. **Trend Analysis** — Plotted raw closing price over the full period
3. **Moving Averages** — Overlaid 7-day and 30-day rolling averages to smooth fluctuations
4. **Returns Analysis** — Computed daily percentage returns and plotted their distribution
5. **Monthly Trends** — Resampled to monthly averages to visualize longer-term movement
6. **Seasonality Decomposition** — Applied additive decomposition (period=12) on monthly data
7. **Volatility Analysis** — Computed 30-day rolling standard deviation of returns
8. **Forecasting** — Used Holt-Winters Exponential Smoothing to generate a 30-day price forecast

## Results
| Metric | Value |
|---|---|
| Start Price | 2,023.36 |
| End Price | 1,689.63 |
| Overall Change | -333.73 (-16.49%) |
| Maximum Price | 2,333.76 |
| Minimum Price | 1,619.35 |
| Average Daily Return | -0.0095% |
| Average 30-day Volatility | 0.647% |

- The stock experienced an overall **downward trend** of -16.49% across the observed period
- Moving averages confirm a peak around mid-period followed by a gradual decline
- Daily returns are approximately normally distributed with slight negative skew
- Volatility spikes correspond to periods of sharp price movement
- The 30-day Exponential Smoothing forecast projects continuation of the recent trend
