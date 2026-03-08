# Hyperliquid Trader Behavior Analysis Using Market Sentiment

## Objective

The goal of this project is to analyze how **Bitcoin market sentiment (Fear vs Greed)** affects trader behavior and performance on the Hyperliquid platform.

The analysis focuses on identifying patterns that can inform better trading strategies.

---

## Datasets

Two datasets were used.

### 1 Bitcoin Fear & Greed Index

Columns:

- Date
- Classification (Fear / Greed / Neutral / Extreme Fear / Extreme Greed)

Source:
Alternative.me Fear & Greed Index

---

### 2 Hyperliquid Historical Trader Data

Contains trading activity including:

- Account
- Coin
- Execution Price
- Trade Size
- Side (Buy/Sell)
- Timestamp
- Closed PnL
- Fees
- Trade ID

---

## Project Structure

## Analysis Steps

### 1 Data Preparation

- Load datasets
- Check missing values
- Remove duplicates
- Convert timestamps
- Align datasets by **date**

---

### 2 Feature Engineering

Key metrics created:

- Daily PnL
- Number of trades per day
- Average trade size
- Long/Short ratio
- Trader win rate

---

### 3 Behavior Analysis

We analyze how traders behave under different market sentiments:

- Trading activity
- Position bias
- Risk-taking behavior
- Trade sizes

---

### 4 Trader Segmentation

Traders are categorized into segments:

- Frequent vs Infrequent traders
- Profitable vs Losing traders

---

## Key Insights

### 1 Fear markets produce higher trading activity

Trade frequency increases significantly during **Fear periods**, indicating traders react strongly to volatility.

---

### 2 Profit opportunities increase during Fear markets

Higher volatility allows traders to capture short-term price movements.

---

### 3 Greed markets increase risk-taking

Traders increase **position sizes during Greed periods**, showing overconfidence behavior.

---

## Strategy Ideas

### Strategy 1 — Fear Volatility Strategy

During **Fear sentiment**:

- Increase short-term trading
- Use moderate leverage
- Focus on volatility strategies

---

### Strategy 2 — Greed Risk Management

During **Greed sentiment**:

- Reduce leverage
- Avoid oversized positions
- Focus on trend confirmation

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn



