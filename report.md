
---

# 4️⃣ 1-Page Write-Up (Required)

Save as **report.md**

```markdown
# Hyperliquid Trader Behavior vs Market Sentiment

## Methodology

Two datasets were used for the analysis: the Bitcoin Fear & Greed Index and Hyperliquid historical trader data.

First, both datasets were cleaned and duplicates were removed. Timestamps were converted into datetime format and aligned on a daily level to merge trading activity with market sentiment.

Several key metrics were computed:

- daily trader PnL
- number of trades per day
- average trade size
- long/short ratio
- trader activity levels

The merged dataset was then analyzed to observe how trader performance and behavior change under different sentiment conditions such as Fear, Neutral, and Greed.

Charts and aggregated tables were used to compare trading activity, profitability, and risk-taking behavior across sentiment regimes.

---

## Insights

The analysis reveals several behavioral patterns.

First, trading activity increases significantly during Fear periods. Traders execute more trades when markets become volatile, indicating that fear-driven markets create more short-term trading opportunities.

Second, profitability tends to be higher during Fear markets compared to Greed markets. This may be due to increased volatility, which allows traders to capture rapid price movements.

Third, trade sizes are generally larger during Greed markets, suggesting that traders take on more risk when sentiment becomes optimistic.

These findings indicate that market psychology strongly influences trading behavior and risk-taking.

---

## Strategy Recommendations

Based on the analysis, two strategy ideas emerge.

During Fear markets, traders can increase short-term trading activity to capitalize on volatility. However, risk management should still be applied to avoid excessive drawdowns.

During Greed markets, traders should reduce leverage and avoid overly large positions. Since optimism often leads to overextended markets, risk management becomes more important during these periods.

Overall, adapting trading strategies based on market sentiment can improve both profitability and risk control.