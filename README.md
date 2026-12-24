# Market Seasonality Dashboard

A Python and Plotly Dash application for exploring seasonal patterns in market
data and backtesting them. It covers 225 instruments, mostly NSE stocks and
indices, with about 1.16 million daily bars.

## What it does

| Tab | Purpose |
|---|---|
| Daily, Weekly, Monthly, Yearly | Return statistics by calendar day, trading day, weekday, week and month |
| Scenario | Trend, momentum and watchlist return analysis |
| Elections | Market behaviour around Indian and US election years |
| Scanner | Finds symbols with consecutive periods that match chosen conditions |
| Phenomena Backtester | Tests entering and exiting on set days of the month, with brokerage |
| Phenomena | Return statistics for a chosen window of days |
| Animated Charts | Animated view of returns over time |
| CandleStick Pattern | Pattern scan with RSI, Bollinger Band and Supertrend filters |

The backtester reports a full trade list plus net profit, annual return,
transaction costs, win and loss statistics, maximum adverse and favourable
excursion, maximum drawdown, profit factor, payoff ratio and CAR/MaxDD.

## How it works

```
Daily OHLCV CSV
   -> others/GenerateFiles.py          resample and derive return features
   -> Symbols/<ticker>/1_Daily.csv     plus Monday-week, expiry-week,
                                       monthly and yearly files
   -> tabs/*.py                        one Dash layout and callbacks per tab
   -> index.py                         app shell and tab routing
```

Shared filters and statistics are in `helper.py`.

## Run it

Tested with Python 3.13.

```bash
git clone https://github.com/DarshanPatel19/Dashboard.git
cd Dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python index.py
```

Then open http://localhost:8050. The download is large because the repository
includes the data files.

## Limitations

- Results are historical and descriptive. They are not trading advice.
- The backtester models brokerage but not slippage or market impact.
- Searching many patterns invites overfitting, and there is no out-of-sample
  split yet.
- Data is a static snapshot and does not update.
- The CandleStick Pattern scan needs `Basket Stocks/Basket.csv`, with a `Stocks`
  column of tickers. That file is not included.
- There are no automated tests yet.
