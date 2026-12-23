# Building and Analyzing a Stock Portfolio

Does optimizing portfolio weights beat simply splitting money equally? In-sample, yes. Out of sample on sector ETFs, there was no meaningful difference.

The project has two parts: an analysis of six large-cap US stocks (1995-2026) that I designed and led with a team of three, and my own walk-forward test of whether its main result holds up without hindsight (2004-2026).

## Out-of-sample test (individual extension)

![Out-of-sample growth of $1, net of trading costs](images/out_of_sample.png)

| January 2004 to December 2026, net of costs | Annualized return | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Sector ETFs: max Sharpe | 11.78% | 17.58% | 0.57 | -44.68% |
| Sector ETFs: equal weight | 11.64% | 17.79% | 0.56 | -53.54% |
| Six stocks: max Sharpe | 18.44% | 18.26% | 0.91 | -41.08% |
| Six stocks: equal weight | 16.52% | 18.48% | 0.80 | -43.63% |
| SPY | 11.83% | 18.64% | 0.54 | -55.19% |

- **Sector ETFs: no meaningful difference.** The Sharpe gap is 0.015, with a 95% block-bootstrap interval of -0.14 to +0.16. Max Sharpe led in the first half of the sample and trailed in the second.
- **Six stocks: not conclusive.** The gap is 0.115, with an interval of -0.04 to +0.27. These stocks were picked with hindsight, so their lead over `SPY` is not evidence of skill.
- **Setup:** weights refitted monthly on the previous 1,260 trading days, 30% cap per holding, Ledoit-Wolf covariance, 10 bps cost on turnover and lagged historical T-bill rates. The notebook includes a check that changing future returns leaves earlier results unchanged.

## In-sample analysis (group project)

![Growth of $1 in each portfolio vs. SPY](images/cumulative_returns.png)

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

## Method (group project)

1. Download adjusted closes with `yfinance` and compute daily simple returns.
2. Build equal-weight, max-Sharpe (`PyPortfolioOpt`) and inverse-beta (CAPM regressions in `statsmodels`) portfolios.
3. Compare cumulative returns over the full sample and six stress periods, including the dot-com bust, 2008, COVID and 2022.
4. Measure volatility, Sharpe, Sortino, skewness, kurtosis, Jarque-Bera and drawdown.

## Limitations

- Out-of-sample test: only one lookback window and one cost level were run.
- Both parts: the six stocks carry survivorship and selection bias.
- Group analysis only: constant weights imply daily rebalancing with no trading costs, and one flat risk-free rate (4.05%) covers all three decades. The Sharpe ratios in the two parts are therefore not directly comparable.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook portfolio_analysis.ipynb
```

No API key is needed. Yahoo revises adjusted prices over time, so results may differ slightly from the saved outputs.

## About

**Designed and led by Pharoah Evelyn.** This began as a three-person group project in the MS Finance program at Baruch College (Fall 2026).

- **My role in the group project:** I set up the notebook and its structure, proposed the max-Sharpe optimization with PyPortfolioOpt, wrote the inverse-beta portfolio and portfolio selection sections, and coordinated the team through to the final version. My two teammates contributed code and discussion for other sections.
- **My solo work:** the out-of-sample test (Section 8), added after the group project was finished.
