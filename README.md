# Building and Analyzing a Stock Portfolio

Does optimizing portfolio weights beat simply splitting money equally? This project compares three weighting schemes on the same six large-cap US stocks against `SPY`, using daily data from January 1995 to December 2026.

![Growth of $1 in each portfolio vs. SPY](images/cumulative_returns.png)

## Results

| | SPY | Equal weight | Max Sharpe |
|---|---|---|---|
| Annualized return | 12.25% | 16.96% | 20.52% |
| Annualized volatility | 18.95% | 19.44% | 21.44% |
| Sharpe ratio | 0.43 | 0.66 | 0.77 |
| Sortino ratio | 0.61 | 0.96 | 1.12 |
| Max drawdown | -55.19% | -42.09% | -40.99% |
| Worst day | -10.94% | -9.51% | -18.51% |

**These are in-sample results.** The max-Sharpe weights were fitted on the same data they are measured on, and the six stocks were picked knowing they had survived and grown for 30 years. The table describes the past; it is not evidence of a strategy that would beat the market.

- **Diversification removed about a third of the risk.** The equal-weight portfolio's volatility is 19.4%, against a 29.3% weighted average for its stocks. Average pairwise correlation is 0.33.
- **The optimizer concentrated.** It put 77% in `AAPL` and `JNJ` and nothing in `DIS`, which produced the worst single day of any portfolio.
- **Low beta cut volatility but not efficiency.** An inverse-beta portfolio had the lowest volatility (17.7%) but a Sharpe ratio of 0.65, no better than equal weighting, so it was dropped.
- **Returns are far from normal.** Excess kurtosis runs from 9 to 11, so risk measures that assume normality understate large losses.

## Method

1. Download adjusted closes with `yfinance` and compute daily simple returns.
2. Build equal-weight, max-Sharpe (`PyPortfolioOpt`) and inverse-beta (CAPM regressions in `statsmodels`) portfolios.
3. Compare cumulative returns over the full sample and six stress periods, including the dot-com bust, 2008, COVID and 2022.
4. Measure volatility, Sharpe, Sortino, skewness, kurtosis, Jarque-Bera and drawdown.

## Limitations

- No out-of-sample test of the optimized weights.
- Survivorship and selection bias in the choice of stocks.
- Constant weights imply daily rebalancing, with no transaction costs.
- One flat risk-free rate (4.05%) is applied to all three decades.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook portfolio_analysis.ipynb
```

No API key is needed. Yahoo revises adjusted prices over time, so results may differ slightly from the saved outputs.

## About

Group project by a team of three in the MS Finance program at Baruch College (Fall 2026). I led the team: I set up the notebook, coordinated the work and kept the final version consistent. I also wrote the inverse-beta portfolio and portfolio selection sections.

Pharoah Evelyn
