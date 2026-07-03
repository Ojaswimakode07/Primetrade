# Primetrade
Does the Bitcoin Fear &amp; Greed Index predict how traders actually perform? Analysis of ~211k Hyperliquid fills across 32 accounts vs. daily sentiment — turns out the edge is in Extreme Greed, not Extreme Fear.
# Trader Behavior vs. Bitcoin Market Sentiment

Data science screening task for the Web3 Trading Team — looking at whether the Bitcoin Fear & Greed Index says anything useful about how traders on Hyperliquid actually perform.

Short version: the obvious "buy the fear, sell the greed" story doesn't hold up. Traders trade the most (and biggest) during Fear regimes, but their actual edge — win rate, profit per trade, profit per dollar traded — is clearly best during Extreme Greed and worst during Extreme Fear. Full writeup and caveats below.

## Data

- `historical_data.csv` — ~211,000 individual fills across 32 accounts and 246 symbols on Hyperliquid, May 2023 – May 2025 (not included in this repo — see note below).
- `fear_greed_index.csv` — daily Bitcoin Fear & Greed classification, joined to trades on calendar date (IST).

> Raw data files aren't committed here since they weren't mine to redistribute. Drop your own copies in a `data/` folder with the same filenames and the notebook will pick them up — see [Running it](#running-it).

## What's in this repo

| File | What it is |
|---|---|
| `trader_sentiment_analysis.ipynb` | Full analysis — data loading, merging, all charts, runs top to bottom |
| `trader_sentiment_analysis.html` | Read-only rendered copy of the notebook, no Jupyter needed |
| `Trader_Sentiment_Insights_Report.docx` | Written summary of findings + strategy takeaways |
| `charts/` | PNG exports of the individual charts from the notebook |

## Key findings

1. **Fear regimes are the busiest, not the calmest.** Volume and median trade size both peak during Fear/Extreme Fear despite those being a minority of days in the sample.
2. **The actual edge sits in Extreme Greed.** Win rate (89% vs 76%), avg PnL per trade, and profit-per-dollar-traded (4.68% vs ~1.3–1.6%) are all best in Extreme Greed and worst in Extreme Fear — and this holds even after excluding the two largest accounts.
3. **Traders do lean contrarian (net long in fear, net short in greed) — it just isn't what's paying off.** The contrarian bet in Extreme Fear has the worst win rate in the dataset.
4. **Fear is also more expensive to trade** — average fees per fill are roughly double what they are in Extreme Greed.
5. **The raw sentiment score is a weak day-to-day predictor** (|r| < 0.3 across the board) — the signal only shows up once you bucket into regimes, not as a straight-line relationship.
6. **BTC dominates volume (60%+), and PnL is concentrated** in a handful of the 32 accounts, so treat the aggregate numbers with that in mind.

See the notebook or the report for the full breakdown, charts, and the strategy implications section.

## Running it

```bash
git clone <this-repo>
cd <this-repo>
pip install pandas numpy matplotlib jupyter

# put historical_data.csv and fear_greed_index.csv in a data/ folder
jupyter notebook trader_sentiment_analysis.ipynb
```

## Caveats

This covers 32 accounts over ~2 years, which is a small and probably semi-professional account base — not a representative sample of "traders" in general. Fills alone also can't establish causation: sentiment and trading activity could both just be reacting to the same underlying price moves. Treat the findings as testable hypotheses for a backtest, not a finished strategy.
