# BetaLens back-test

22569 company-month observations, 22256 with enough data for a signal, from 2022-09-30 to 2026-07-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3175 | 3.9 | -0.66 | 44.8 | 56.3 |
| BUY | 4941 | 4.35 | -0.43 | 45.5 | 58.6 |
| HOLD | 7598 | 3.83 | -0.8 | 44.3 | 58.2 |
| SELL | 3519 | 4.35 | -0.36 | 43.8 | 58.1 |
| STRONG_SELL | 3023 | 7.69 | 2.77 | 47.7 | 60.4 |
| INSUFFICIENT_DATA | 313 | 3.76 | -1.06 | 41.9 | 58.8 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4466 | 4.36 | -0.35 | 45.8 | 57.2 |
| Q2 | 4459 | 3.85 | -0.86 | 44.4 | 58.3 |
| Q3 | 4446 | 3.85 | -0.85 | 44.4 | 58.8 |
| Q4 | 4459 | 4.23 | -0.47 | 44.2 | 58.2 |
| Q5 | 4426 | 6.54 | 1.83 | 46.3 | 58.9 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2308 | 4.46 | -0.25 | 45.5 | 57.4 |
| BUY | 4413 | 3.86 | -0.7 | 45.2 | 56.8 |
| HOLD | 9009 | 3.97 | -0.74 | 44.4 | 58.7 |
| SELL | 4390 | 4.27 | -0.41 | 44.0 | 58.0 |
| STRONG_SELL | 2136 | 9.21 | 4.16 | 49.0 | 61.4 |

Overall score rank correlation with later out-performance: -0.008 (positive in 48.9% of 47 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.073 | 47 | 57.4 |
| liquidity | 0.053 | 47 | 66.0 |
| price_trend | 0.02 | 47 | 57.4 |
| revenue_growth | 0.012 | 47 | 57.4 |
| valuation | 0.011 | 47 | 51.1 |
| profitability | -0.012 | 47 | 40.4 |
| debt | -0.016 | 47 | 51.1 |
| earnings_growth | -0.028 | 47 | 34.0 |
| cash_flow_quality | -0.031 | 47 | 27.7 |
| dividend | -0.04 | 47 | 40.4 |
| cash_conversion_cycle | -0.041 | 47 | 36.2 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3056 | 7.64 | -2.02 | 41.1 | 59.3 |
| BUY | 4630 | 8.64 | -1.11 | 41.5 | 62.4 |
| HOLD | 7029 | 7.78 | -2.11 | 40.4 | 63.2 |
| SELL | 3245 | 8.78 | -1.22 | 39.6 | 60.6 |
| STRONG_SELL | 2850 | 17.08 | 6.94 | 45.3 | 65.2 |
| INSUFFICIENT_DATA | 301 | 7.33 | -2.89 | 42.2 | 61.1 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4175 | 8.82 | -1.06 | 42.0 | 60.1 |
| Q2 | 4171 | 7.33 | -2.54 | 39.7 | 62.8 |
| Q3 | 4155 | 7.45 | -2.42 | 40.5 | 63.4 |
| Q4 | 4171 | 8.44 | -1.44 | 40.2 | 61.7 |
| Q5 | 4138 | 14.89 | 5.01 | 44.1 | 63.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2238 | 8.44 | -1.38 | 42.0 | 60.1 |
| BUY | 4162 | 8.09 | -1.38 | 41.0 | 60.2 |
| HOLD | 8329 | 7.88 | -2.08 | 40.5 | 63.7 |
| SELL | 4058 | 8.97 | -0.98 | 40.3 | 61.1 |
| STRONG_SELL | 2023 | 20.06 | 9.76 | 46.2 | 66.0 |

Overall score rank correlation with later out-performance: -0.02 (positive in 40.9% of 44 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.108 | 44 | 56.8 |
| price_trend | 0.077 | 44 | 70.5 |
| liquidity | 0.068 | 44 | 70.5 |
| revenue_growth | 0.025 | 44 | 65.9 |
| valuation | -0.004 | 44 | 43.2 |
| profitability | -0.025 | 44 | 36.4 |
| debt | -0.029 | 44 | 56.8 |
| cash_conversion_cycle | -0.052 | 44 | 34.1 |
| cash_flow_quality | -0.053 | 44 | 13.6 |
| earnings_growth | -0.054 | 44 | 34.1 |
| dividend | -0.06 | 44 | 29.5 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -0.35 | 1.93 | -2.28 | 46.0 | -0.007 |
| current | 6m | -1.14 | 5.03 | -6.17 | 41.8 | -0.017 |
| original | 3m | -0.8 | 2.04 | -2.84 | 44.3 | -0.014 |
| original | 6m | -1.97 | 5.16 | -7.13 | 41.2 | -0.021 |
| equal | 3m | -0.78 | 1.93 | -2.71 | 44.3 | -0.016 |
| equal | 6m | -1.8 | 4.85 | -6.65 | 41.1 | -0.015 |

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
