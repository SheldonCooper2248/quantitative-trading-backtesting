# quantitative-trading-backtesting

A Python-based backtesting project to evaluate a moving-average crossover trading strategy on TCS, benchmarked against the NIFTY 50 index.

## 1. Project Overview

This project implements a quantitative trading strategy using historical stock market data to study the performance of technical trading signals.

A 20-day / 50-day Simple Moving Average (SMA) crossover strategy is designed and tested on TCS. Its performance is compared against a buy-and-hold approach, with the NIFTY 50 serving as a market benchmark.

The objective is to evaluate whether a systematic trading strategy can provide competitive returns while accounting for risk.

## 2. Trading Strategy

The project uses a Moving Average Crossover strategy based on two Simple Moving Averages:

- **20-day SMA:** Short-term price trend.
- **50-day SMA:** Long-term price trend.

Trading signals are generated based on the relationship between the two moving averages:

- **Buy Signal:** When the 20-day SMA crosses above the 50-day SMA.
- **Sell Signal:** When the 20-day SMA crosses below the 50-day SMA.

The resulting signals are used to construct and backtest the trading strategy.

## 3. Performance Evaluation

The strategy is evaluated using the following quantitative metrics:

| Metric | Purpose |
|---|---|
| Annualized Returns | Measures yearly investment performance |
| Sharpe Ratio | Evaluates risk-adjusted returns |
| Volatility | Measures variability in returns |
| Maximum Drawdown | Measures the largest peak-to-trough decline |

The performance of the moving-average crossover strategy is compared with a buy-and-hold strategy to understand differences in returns and risk.

## 4. Benchmarking

TCS is used as the primary stock for strategy implementation.

The NIFTY 50 index serves as the market benchmark, providing a reference for evaluating performance against broader market movements.

The analysis also examines buy-and-hold and signal-based performance over different time periods.

## 5. Visualizations

The project uses Matplotlib to visualize:

- Daily return distributions.
- Cumulative portfolio performance.
- Comparison of buy-and-hold and signal-based strategies.

These visualizations help examine the behaviour of the strategy under different market conditions.

## 6. Technologies Used

- **Python** – Implementation and analysis.
- **Pandas** – Data manipulation and time-series analysis.
- **NumPy** – Numerical computations.
- **yfinance** – Historical financial market data.
- **Matplotlib** – Data visualization.

## 7. How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
4. Run the cells sequentially to reproduce the analysis.

## 8. Limitations

- Historical performance does not guarantee future returns.
- Moving-average strategies may generate false signals in sideways markets.
- Backtested performance may differ from actual trading performance due to transaction costs and slippage.

## 9. Results and Visualizations

### 1. TCS Daily Log Return Distribution

![TCS Daily Log Return Distribution](tcs_daily_log_return_distribution.png)

### 2. TCS Strategy vs Buy-and-Hold

![TCS Strategy vs Buy-and-Hold](tcs_strategy_vs_buy_and_hold.png)

## 10. Author

**Garvit Ahuja**

[LinkedIn](https://www.linkedin.com/in/garvit-ahuja-787a98381/)
