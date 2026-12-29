# synent-task7-timeseriesanalysis-snehaR
Time series analysis of stock prices: trend analysis, seasonality detection and forecasting. Synent Data Science Internship, Task 7.

# Stock Price Time Series Analysis (Apple)

Synent Technologies Data Science Internship - Task 7

## Problem Statement
Analyse the daily price history of a stock to identify long-term trends,
detect seasonality and forecast future values.

## Dataset
Apple (AAPL) daily stock prices from 2015-01-02 to 2026-12-11
(3,004 trading days), downloaded with the yfinance library
(source: Yahoo Finance). Prices are adjusted for splits and dividends.

- Raw file: `aapl_stock_prices.csv` (Date, Close, High, Low, Open, Volume)
- Processed file: `stock_time_series_cleaned.csv` (close price with 50-day
  and 200-day moving averages)

## Approach
1. **Cleaning:** converted dates, sorted by date, removed duplicate dates and
   checked for missing closing prices (none found).
2. **Trend analysis:** plotted the closing price, 50-day and 200-day moving
   averages, a linear trend line, yearly returns and the distribution of daily
   returns. An ADF test checked whether prices are stationary.
3. **Seasonality detection:** decomposed monthly average prices into trend,
   seasonal and residual parts, then compared average returns by calendar
   month, by year and month (heatmap) and by weekday.
4. **Forecast (optional):** trained a Holt-Winters model on the earlier months,
   tested it on the last 12 months (RMSE and MAPE), then projected the next
   12 months.

## Time-Based Insights

### Trend
- The price rose from 24.15 to 338.65 between January 2015 and December 2026,
  a total change of about 1,302%.
- The trend slope is positive (about 0.098 per trading day), and the price
  stayed above its 200-day average on 72% of days, which points to a strong
  long-term uptrend.
- The ADF test gave a p-value of 0.994, so the price series is not stationary:
  it has a trend.
- The best year was 2019 (+88.7%) and the worst was 2022 (-28.2%). Other
  strong years were 2020 (+78.2%) and 2023 (+54.8%). The 2026 figure (+25.4%)
  covers the year to date, up to 11 December.
- The highest price was 358.54 on 2026-11-27 and the lowest was 20.53 on
  2016-05-12.

### Volatility and risk
- Average daily return was 0.104% with daily volatility of 1.80%.
- The maximum drawdown was -38.5%, reaching its lowest point on 2019-01-03.

### Seasonality
- By calendar month, July had the best average monthly return (6.33%) and
  September the weakest (-1.39%).
- The seasonal component of the decomposition peaks in December (+6.21) and is
  lowest in April (-6.74). These swings are small next to a price that moved
  from about 20 to over 350, so the long-term trend dominates the seasonal
  pattern.
- The decomposition and the monthly return averages do not point to the same
  months, so seasonality in this stock is modest and not strongly consistent.

### Forecast
- On the last 12 months held out for testing, the Holt-Winters model reached
  an RMSE of 33.67 and a MAPE of 9.2%, which means the monthly price
  forecast was off by about 9% on average.
- [Describe what the forecast chart shows: does the projection follow the
  upward trend, and where does it miss the actual prices?]

## Limitations
Stock prices are affected by many outside factors, such as earnings, news and
the wider market. The forecast demonstrates the method and is not investment
advice.

## Files
- `task7_stock_time_series.ipynb` - notebook with explanations
- `aapl_stock_prices.csv` - raw data
- `stock_time_series_cleaned.csv` - processed data
- `images/` - saved charts


## Tech Stack
Python, pandas, statsmodels, Matplotlib, Seaborn, yfinance, Google Colab

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
video Link : https://lnkd.in/p/gHjRCAee
