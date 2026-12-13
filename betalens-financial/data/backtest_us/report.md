# BetaLens back-test

23662 company-month observations, 23323 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3320 | 3.81 | -0.62 | 44.9 | 56.0 |
| BUY | 5212 | 4.23 | -0.37 | 45.8 | 58.4 |
| HOLD | 7958 | 3.74 | -0.65 | 44.8 | 58.3 |
| SELL | 3687 | 4.2 | -0.29 | 44.2 | 57.6 |
| STRONG_SELL | 3146 | 7.55 | 2.75 | 48.0 | 60.4 |
| INSUFFICIENT_DATA | 339 | 4.03 | -0.62 | 42.8 | 58.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4680 | 4.28 | -0.23 | 46.0 | 56.9 |
| Q2 | 4660 | 3.78 | -0.74 | 45.0 | 58.4 |
| Q3 | 4665 | 3.68 | -0.83 | 44.5 | 58.6 |
| Q4 | 4660 | 4.2 | -0.31 | 44.5 | 58.2 |
| Q5 | 4658 | 6.29 | 1.77 | 46.9 | 58.8 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2408 | 4.41 | -0.17 | 46.0 | 57.5 |
| BUY | 4658 | 3.8 | -0.61 | 45.5 | 56.8 |
| HOLD | 9439 | 3.85 | -0.62 | 44.8 | 58.5 |
| SELL | 4584 | 4.11 | -0.35 | 44.3 | 57.7 |
| STRONG_SELL | 2234 | 9.02 | 4.07 | 49.1 | 61.2 |

Overall score rank correlation with later out-performance: -0.009 (positive in 50.0% of 48 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.062 | 48 | 56.2 |
| liquidity | 0.047 | 48 | 66.7 |
| price_trend | 0.016 | 48 | 56.2 |
| valuation | 0.012 | 48 | 50.0 |
| revenue_growth | 0.006 | 48 | 54.2 |
| profitability | -0.009 | 48 | 39.6 |
| debt | -0.018 | 48 | 50.0 |
| earnings_growth | -0.023 | 48 | 35.4 |
| cash_flow_quality | -0.031 | 48 | 27.1 |
| dividend | -0.035 | 48 | 41.7 |
| cash_conversion_cycle | -0.043 | 48 | 35.4 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3186 | 7.66 | -1.83 | 41.9 | 59.5 |
| BUY | 4905 | 8.54 | -0.95 | 42.0 | 62.4 |
| HOLD | 7362 | 7.65 | -1.86 | 41.2 | 63.2 |
| SELL | 3401 | 8.66 | -0.97 | 40.1 | 60.2 |
| STRONG_SELL | 2983 | 16.82 | 6.96 | 46.3 | 65.4 |
| INSUFFICIENT_DATA | 327 | 7.93 | -1.99 | 44.0 | 62.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4382 | 8.78 | -0.78 | 42.9 | 60.3 |
| Q2 | 4363 | 7.36 | -2.21 | 40.7 | 62.8 |
| Q3 | 4368 | 7.28 | -2.29 | 40.9 | 63.2 |
| Q4 | 4363 | 8.43 | -1.14 | 40.7 | 61.5 |
| Q5 | 4361 | 14.47 | 4.9 | 44.9 | 63.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2332 | 8.4 | -1.3 | 42.7 | 60.3 |
| BUY | 4391 | 8.11 | -1.12 | 41.7 | 60.4 |
| HOLD | 8743 | 7.76 | -1.83 | 41.3 | 63.6 |
| SELL | 4244 | 8.81 | -0.75 | 40.9 | 60.7 |
| STRONG_SELL | 2127 | 19.68 | 9.62 | 47.0 | 66.2 |

Overall score rank correlation with later out-performance: -0.018 (positive in 44.4% of 45 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.095 | 45 | 53.3 |
| price_trend | 0.066 | 45 | 68.9 |
| liquidity | 0.06 | 45 | 68.9 |
| revenue_growth | 0.021 | 45 | 62.2 |
| valuation | 0.002 | 45 | 44.4 |
| profitability | -0.021 | 45 | 42.2 |
| debt | -0.026 | 45 | 55.6 |
| earnings_growth | -0.046 | 45 | 33.3 |
| cash_flow_quality | -0.049 | 45 | 15.6 |
| dividend | -0.053 | 45 | 33.3 |
| cash_conversion_cycle | -0.057 | 45 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -0.26 | 1.87 | -2.13 | 46.2 | -0.008 |
| current | 6m | -0.85 | 4.94 | -5.79 | 42.7 | -0.015 |
| original | 3m | -0.64 | 1.96 | -2.6 | 44.8 | -0.014 |
| original | 6m | -1.63 | 5.02 | -6.65 | 42.1 | -0.019 |
| equal | 3m | -0.58 | 1.91 | -2.49 | 44.8 | -0.016 |
| equal | 6m | -1.4 | 4.95 | -6.35 | 42.2 | -0.016 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 74 | 76 |
| buy | 66 | 68 |
| hold | 54 | 54 |
| sell | 44 | 41 |
