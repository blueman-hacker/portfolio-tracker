
# 📊 Portfolio Tracker

This is a simple console-based **Stock Portfolio Tracker** built with Python. It allows users to input multiple stock purchases and track their performance over time, both individually and at the portfolio level. It uses real-time financial data from Yahoo Finance via the `yfinance` library.

---

## 🛠 Features

### ✅ Stock Input
You can input:
- Stock Ticker (e.g., `AAPL`, `GOOG`, `AMD`)
- Purchase Price
- Purchase Date (in `YYYY-MM-DD` format)
- Number of Shares

You can enter as many stocks as you'd like.

---

### 📈 Individual Stock Metrics
For each ticker you input, the script calculates:
1. **% Gain/Loss Since Start of Day**
2. **% Gain/Loss Since Start of Week**
3. **% Gain/Loss Over 1 Month**
4. **% Gain/Loss Over 1 Week**
5. **% Gain/Loss Over 1 Year**
6. **% Gain/Loss Since Bought**

Each stock also includes a chart of its **price over time**.

---

### 💼 Portfolio-Level Metrics
The script aggregates all stocks in your portfolio to give you:
1. **Total Portfolio Value**
2. **Total Invested Amount**
3. **Total Gain/Loss in $**
4. **% Gain/Loss Since Bought**

A second chart shows the **cumulative return of your portfolio over time**, based on historical prices.

---

## 📊 Visuals

- **Stock Charts**  
  For each individual stock, a line chart is generated showing its closing prices over the last 6 months.

- **Portfolio Chart**  
  A cumulative return line chart shows how the total portfolio value has changed over time compared to the initial investment.

---

## 🔧 Dependencies

Make sure you have the following Python libraries installed:

\`\`\`bash
pip install yfinance pandas matplotlib pandas_datareader
\`\`\`

---

## ▶️ How to Use

1. Run the script in your Python environment.
2. Follow the console prompts:
   - Enter the ticker, price, date, and number of shares.
   - Type `done` when you're finished.
3. The script will fetch historical data and calculate all metrics.
4. You’ll see:
   - Console output of metrics per stock.
   - One chart per stock.
   - Summary of portfolio metrics.
   - Cumulative return chart for the whole portfolio.

---

## 🧠 How It Works

- **Yahoo Finance Data**: Real-time and historical prices are retrieved via the `yfinance` API.
- **Metrics Calculation**: Uses past price data to compute percentage changes.
- **Portfolio Aggregation**: Combines each stock’s value on every day since the earliest purchase to build a time-series of total portfolio value.
- **Charting**: Uses `matplotlib` for visualization.

---

## 📌 Notes

- Market data may not be available on all dates (e.g., weekends/holidays).
- If a stock doesn’t have data available for a given date range, it is skipped from certain calculations.
- Dates are handled in `datetime` and adjusted dynamically based on today's date.

---

## 📎 Example

\`\`\`plaintext
Enter stock symbol (or type 'done' to finish): AAPL
Enter the price you bought AAPL at: 130
Enter the date you bought AAPL (YYYY-MM-DD): 2023-07-01
Enter how many shares of AAPL you bought: 10
...
\`\`\`

Then the output will show:
- Gains/losses across different timeframes for AAPL
- AAPL price chart
- Total invested and current value
- Portfolio performance summary
- Portfolio return chart

---

## 📤 Future Improvements

- Save/load portfolio to/from a file (JSON, CSV)
- Export results to PDF
- Web interface (e.g., using Streamlit)
- Integration with brokerage APIs for real-time syncing

---

## 📄 License

MIT License. Use freely with attribution.
