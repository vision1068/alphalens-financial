# BetaLens back-test

23588 company-month observations, 23271 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3315 | 3.81 | -0.62 | 44.9 | 56.0 |
| BUY | 5203 | 4.21 | -0.39 | 45.8 | 58.4 |
| HOLD | 7962 | 3.71 | -0.68 | 44.8 | 58.2 |
| SELL | 3687 | 4.19 | -0.29 | 44.2 | 57.6 |
| STRONG_SELL | 3104 | 7.59 | 2.78 | 48.1 | 60.5 |
| INSUFFICIENT_DATA | 317 | 3.76 | -0.94 | 42.6 | 59.0 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4666 | 4.25 | -0.26 | 46.0 | 56.9 |
| Q2 | 4659 | 3.78 | -0.74 | 45.0 | 58.4 |
| Q3 | 4654 | 3.68 | -0.83 | 44.5 | 58.6 |
| Q4 | 4659 | 4.15 | -0.37 | 44.5 | 58.2 |
| Q5 | 4633 | 6.3 | 1.79 | 46.8 | 58.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2400 | 4.38 | -0.2 | 45.9 | 57.4 |
| BUY | 4655 | 3.76 | -0.65 | 45.4 | 56.8 |
| HOLD | 9441 | 3.85 | -0.62 | 44.8 | 58.5 |
| SELL | 4302 | 3.97 | -0.52 | 44.0 | 57.3 |
| STRONG_SELL | 2473 | 8.77 | 3.91 | 49.1 | 61.5 |

Overall score rank correlation with later out-performance: -0.009 (positive in 54.2% of 48 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.062 | 48 | 56.2 |
| liquidity | 0.046 | 48 | 64.6 |
| price_trend | 0.016 | 48 | 56.2 |
| valuation | 0.012 | 48 | 52.1 |
| revenue_growth | 0.006 | 48 | 54.2 |
| profitability | -0.009 | 48 | 37.5 |
| debt | -0.018 | 48 | 50.0 |
| earnings_growth | -0.024 | 48 | 33.3 |
| cash_flow_quality | -0.03 | 48 | 27.1 |
| dividend | -0.034 | 48 | 41.7 |
| cash_conversion_cycle | -0.042 | 48 | 35.4 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 3183 | 7.66 | -1.83 | 41.9 | 59.5 |
| BUY | 4897 | 8.5 | -0.99 | 42.0 | 62.4 |
| HOLD | 7367 | 7.63 | -1.88 | 41.1 | 63.1 |
| SELL | 3401 | 8.66 | -0.97 | 40.2 | 60.1 |
| STRONG_SELL | 2943 | 16.94 | 7.07 | 46.2 | 65.6 |
| INSUFFICIENT_DATA | 305 | 7.39 | -2.64 | 43.0 | 61.3 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 4369 | 8.74 | -0.83 | 42.8 | 60.3 |
| Q2 | 4362 | 7.35 | -2.22 | 40.6 | 62.8 |
| Q3 | 4359 | 7.28 | -2.3 | 40.9 | 63.3 |
| Q4 | 4362 | 8.35 | -1.22 | 40.7 | 61.4 |
| Q5 | 4339 | 14.55 | 4.98 | 44.9 | 63.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 2324 | 8.36 | -1.33 | 42.6 | 60.3 |
| BUY | 4392 | 8.06 | -1.17 | 41.6 | 60.4 |
| HOLD | 8744 | 7.75 | -1.84 | 41.3 | 63.6 |
| SELL | 3973 | 8.39 | -1.18 | 40.2 | 60.1 |
| STRONG_SELL | 2358 | 19.33 | 9.33 | 47.5 | 66.9 |

Overall score rank correlation with later out-performance: -0.019 (positive in 42.2% of 45 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| price_to_book | 0.095 | 45 | 53.3 |
| price_trend | 0.067 | 45 | 68.9 |
| liquidity | 0.06 | 45 | 66.7 |
| revenue_growth | 0.02 | 45 | 62.2 |
| valuation | 0.001 | 45 | 42.2 |
| profitability | -0.021 | 45 | 42.2 |
| debt | -0.027 | 45 | 55.6 |
| earnings_growth | -0.047 | 45 | 33.3 |
| cash_flow_quality | -0.048 | 45 | 15.6 |
| dividend | -0.052 | 45 | 33.3 |
| cash_conversion_cycle | -0.056 | 45 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -0.29 | 1.9 | -2.19 | 46.1 | -0.008 |
| current | 6m | -0.9 | 4.99 | -5.89 | 42.8 | -0.016 |
| original | 3m | -0.69 | 1.95 | -2.64 | 44.7 | -0.014 |
| original | 6m | -1.69 | 5.04 | -6.73 | 41.9 | -0.02 |
| equal | 3m | -0.64 | 1.89 | -2.53 | 44.7 | -0.017 |
| equal | 6m | -1.5 | 4.91 | -6.41 | 42.1 | -0.016 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 74 | 76 |
| buy | 66 | 68 |
| hold | 54 | 54 |
| sell | 44 | 42 |
