# BetaLens back-test

2878 company-month observations, 475 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 17 | -3.72 | -3.81 | 47.1 | 23.5 |
| BUY | 19 | 4.51 | -0.05 | 42.1 | 47.4 |
| HOLD | 263 | 3.15 | -1.3 | 38.8 | 48.3 |
| SELL | 148 | 7.23 | 0.35 | 39.2 | 52.7 |
| STRONG_SELL | 28 | 21.15 | 11.95 | 50.0 | 64.3 |
| INSUFFICIENT_DATA | 2403 | 11.07 | -0.42 | 37.1 | 60.8 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 106 | 3.97 | -1.75 | 41.5 | 47.2 |
| Q2 | 103 | 5.52 | -0.29 | 39.8 | 51.5 |
| Q3 | 87 | 2.67 | -2.16 | 40.2 | 49.4 |
| Q4 | 103 | 4.91 | -0.9 | 33.0 | 48.5 |
| Q5 | 76 | 10.32 | 6.25 | 47.4 | 52.6 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 44 | 0.13 | -2.05 | 40.9 | 36.4 |
| BUY | 105 | 3.04 | -1.55 | 38.1 | 47.6 |
| HOLD | 187 | 2.74 | -2.26 | 38.0 | 49.2 |
| SELL | 90 | 11.82 | 3.98 | 42.2 | 54.4 |
| STRONG_SELL | 49 | 12.47 | 6.04 | 46.9 | 59.2 |

Overall score rank correlation with later out-performance: -0.083 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.127 | 11 | 63.6 |
| valuation | 0.054 | 42 | 66.7 |
| price_trend | 0.028 | 48 | 52.1 |
| revenue_growth | 0.008 | 30 | 53.3 |
| profitability | -0.056 | 42 | 33.3 |
| earnings_growth | -0.079 | 30 | 26.7 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 11 | -1.74 | -4.58 | 54.5 | 63.6 |
| BUY | 12 | 3.76 | -2.06 | 50.0 | 66.7 |
| HOLD | 174 | 10.79 | -1.13 | 36.2 | 59.8 |
| SELL | 122 | 15.98 | -1.49 | 36.9 | 61.5 |
| STRONG_SELL | 19 | 47.18 | 24.97 | 52.6 | 78.9 |
| INSUFFICIENT_DATA | 2357 | 26.9 | 0.92 | 36.8 | 69.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 77 | 12.97 | -1.99 | 40.3 | 66.2 |
| Q2 | 75 | 17.72 | 2.57 | 40.0 | 64.0 |
| Q3 | 61 | 9.33 | -3.38 | 32.8 | 63.9 |
| Q4 | 75 | 9.56 | -5.6 | 33.3 | 53.3 |
| Q5 | 50 | 22.69 | 12.17 | 48.0 | 62.0 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 26 | 0.83 | -3.57 | 50.0 | 57.7 |
| BUY | 68 | 10.53 | -2.27 | 32.4 | 58.8 |
| HOLD | 131 | 10.4 | -2.74 | 35.9 | 61.8 |
| SELL | 76 | 22.36 | 2.09 | 42.1 | 67.1 |
| STRONG_SELL | 37 | 25.65 | 12.68 | 43.2 | 59.5 |

Overall score rank correlation with later out-performance: -0.078 (positive in 47.6% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.094 | 8 | 50.0 |
| valuation | 0.047 | 39 | 66.7 |
| revenue_growth | -0.0 | 27 | 51.9 |
| price_trend | -0.005 | 45 | 42.2 |
| profitability | -0.069 | 39 | 30.8 |
| earnings_growth | -0.114 | 27 | 29.6 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.51 | 5.04 | -6.55 | 41.5 | -0.083 |
| current | 6m | -1.21 | 8.62 | -9.83 | 42.9 | -0.078 |
| original | 3m | -2.15 | 7.82 | -9.97 | 40.2 | -0.118 |
| original | 6m | -2.03 | 10.09 | -12.12 | 44.6 | -0.116 |
| equal | 3m | -2.78 | 6.54 | -9.32 | 39.0 | -0.119 |
| equal | 6m | -3.07 | 9.5 | -12.57 | 42.9 | -0.124 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 74 |
| buy | 76 | 65 |
| hold | 49 | 43 |
| sell | 24 | 28 |
