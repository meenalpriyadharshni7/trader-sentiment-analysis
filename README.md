# Trader Performance vs Market Sentiment (Fear vs Greed)

## Overview
This project analyzes how market sentiment (Fear vs Greed) affects trader
behavior and performance on the Hyperliquid platform using historical
trading data and the Bitcoin Fear & Greed Index.

## Data
- Bitcoin Fear & Greed Index (daily sentiment)
- Hyperliquid historical trader data (trade-level records)

## Methodology
- Data cleaning and validation
- Timestamp alignment and daily aggregation
- Feature engineering (PnL, win rate, trade frequency, position size, bias)
- Sentiment-based comparative analysis
- Trader segmentation
- Actionable strategy formulation
- Bonus: simple predictive model

## Key Insights
- Traders achieve higher average daily PnL during Fear periods than Greed periods.
- Greed periods are associated with higher activity but increased loss frequency.
- Consistent and frequent traders are more resilient across sentiment regimes.

## Strategy Recommendations
- During Fear periods, allocate higher position limits to consistent traders.
- During Greed periods, apply trade-frequency controls to reduce overtrading risk.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
