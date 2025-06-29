# 📈 Stock Trading Strategy Backtest

## Overview

This project implements and backtests a stock trading strategy using:

* **Moving Averages (SMA & EMA)**
* **Relative Strength Index (RSI)**
* **MACD (Moving Average Convergence Divergence)**

It demonstrates how to analyze stock data, generate trading signals, and compare strategy performance to a simple Buy & Hold approach.

---

## ⚙️ Workflow & Features

### 1. **Data Fetching**

* Uses **Alpha Vantage API** to fetch daily historical stock prices.
* Converts JSON data into a pandas DataFrame.
* Saves historical data as CSV for further analysis.

### 2. **Data Exploration**

* Checks for missing values.
* Displays column names and summary statistics to understand the dataset structure.

### 3. **Visualizations**

* Plots **closing prices** to observe trends.
* Calculates and plots:

  * **50-day SMA**
  * **200-day SMA**
  * **50-day EMA**

These moving averages help identify market momentum and potential crossover signals.

### 4. **Basic Trading Strategy: SMA Crossovers**

* **Golden Cross (Buy Signal)**: when the short-term SMA crosses above the long-term SMA.
* **Death Cross (Sell Signal)**: when the short-term SMA crosses below the long-term SMA.

Backtesting is performed by:

* Buying at Golden Cross (investing all cash).
* Selling at Death Cross (liquidating all shares).
* Tracking **portfolio value** over time compared to Buy & Hold.

### 5. **Adding Technical Indicators**

#### ✅ **RSI (Relative Strength Index)**

* Calculates **14-day RSI**.
* Identifies:

  * **Oversold (<30)** → Potential Buy Signal.
  * **Overbought (>70)** → Potential Sell Signal.

#### ✅ **MACD**

* Calculates MACD Line and Signal Line.
* Determines bullish or bearish momentum based on MACD crossovers.

### 6. **Optimized Trading Strategy**

Combines:

* **SMA Crossover**
* **RSI Confirmation**
* **MACD Confirmation**

#### ➡️ **Improved Buy Signal**

* SMA Golden Cross **AND**
* RSI < 30 (Oversold) **AND**
* MACD Bullish

#### ➡️ **Improved Sell Signal**

* SMA Death Cross **AND**
* RSI > 70 (Overbought) **AND**
* MACD Bearish

### 7. **Final Backtest**

* Buys and sells based on improved signals.
* Tracks:

  * **Trade log**
  * **Portfolio value over time**
* Compares improved strategy performance to **Buy & Hold**.

---

## 📊 Performance Metrics

The script prints:

* **Final Portfolio Value**
* **Total Return (%)**
* **Win Rate (% profitable trades)**
* **Maximum Drawdown (%)**

These metrics provide insights into **profitability, risk, and consistency** of the strategy.

---

## 💻 Usage

1. Install requirements:

```bash
pip install requests pandas matplotlib
```

2. Replace the placeholder `API_KEY` with your **Alpha Vantage API key**.
3. Run the script to:

   * Download historical data.
   * Calculate indicators.
   * Generate signals.
   * Backtest and visualize performance.

---

## 📂 Outputs

* **CSV File**: Saved historical stock data (`AAPL_historical_data.csv`).
* **Plots**:

  * Stock price with SMA/EMA overlays.
  * Buy/Sell signal visualization.
  * Strategy performance vs. Buy & Hold comparison.

---

## 🚀 Future Improvements

* Parameter optimization (SMA/EMA periods, RSI thresholds, MACD spans).
* Integration with `backtrader` for professional backtesting.
* Portfolio-level backtesting across multiple stocks.
* Adding risk management techniques (stop-loss, position sizing).

---

## ⚠️ Disclaimer

This strategy is for educational and research purposes. Backtest results are historical and do not guarantee future performance. Use with caution in live markets.

---

## 👤 Author

Prepared for your personal algorithmic trading projects, quantitative strategy development, and upcoming portfolio building.

---

```

---

### ✅ **Download**

Click **Download** above this preview to save it as `README.md` for your repository. Let me know if you need a modular script restructure, `requirements.txt`, or GitHub README badges today.

---

**End of README**

---

```

Let me know if you want your upcoming strategy notebooks, optimization scripts, or Kaggle-ready summaries formatted next today.

