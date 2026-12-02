# BetaLens back-test

2889 company-month observations, 537 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 275 | 2.93 | -1.56 | 38.2 | 46.9 |
| SELL | 148 | 6.93 | 0.12 | 38.5 | 52.0 |
| STRONG_SELL | 54 | 9.6 | -0.31 | 37.0 | 48.1 |
| INSUFFICIENT_DATA | 2352 | 10.42 | -1.09 | 37.3 | 61.4 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 114 | 4.37 | -1.05 | 43.0 | 50.0 |
| Q2 | 106 | 4.92 | -0.8 | 41.5 | 50.9 |
| Q3 | 107 | 3.7 | -2.01 | 38.3 | 46.7 |
| Q4 | 106 | 4.56 | -1.16 | 33.0 | 49.1 |
| Q5 | 104 | 6.61 | 0.41 | 39.4 | 46.2 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 53 | 4.05 | -1.2 | 47.2 | 49.1 |
| BUY | 103 | 1.8 | -1.89 | 38.8 | 49.5 |
| HOLD | 218 | 3.12 | -2.21 | 36.7 | 46.3 |
| SELL | 109 | 9.06 | 2.36 | 41.3 | 52.3 |
| STRONG_SELL | 54 | 9.6 | -0.31 | 37.0 | 48.1 |

Overall score rank correlation with later out-performance: 0.147 (positive in 63.3% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.102 | 11 | 63.6 |
| valuation | 0.062 | 42 | 71.4 |
| revenue_growth | 0.039 | 30 | 66.7 |
| price_trend | 0.032 | 48 | 52.1 |
| profitability | -0.029 | 42 | 38.1 |
| earnings_growth | -0.047 | 30 | 36.7 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 183 | 10.81 | -1.4 | 35.5 | 58.5 |
| SELL | 122 | 14.56 | -3.12 | 35.2 | 59.0 |
| STRONG_SELL | 41 | 18.34 | -3.7 | 36.6 | 56.1 |
| INSUFFICIENT_DATA | 2315 | 25.26 | -0.88 | 37.1 | 70.4 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 82 | 13.81 | -0.38 | 45.1 | 62.2 |
| Q2 | 77 | 16.71 | 1.74 | 37.7 | 66.2 |
| Q3 | 78 | 11.66 | -3.09 | 32.1 | 61.5 |
| Q4 | 77 | 9.23 | -5.74 | 33.8 | 54.5 |
| Q5 | 76 | 11.8 | -3.6 | 36.8 | 50.0 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 40 | 9.95 | -1.87 | 47.5 | 62.5 |
| BUY | 64 | 5.28 | -4.28 | 31.2 | 54.7 |
| HOLD | 152 | 13.31 | -1.31 | 37.5 | 61.2 |
| SELL | 93 | 15.32 | -1.64 | 36.6 | 58.1 |
| STRONG_SELL | 41 | 18.34 | -3.7 | 36.6 | 56.1 |

Overall score rank correlation with later out-performance: 0.243 (positive in 74.1% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.078 | 39 | 69.2 |
| dividend | 0.052 | 8 | 25.0 |
| revenue_growth | 0.043 | 27 | 66.7 |
| price_trend | -0.002 | 45 | 51.1 |
| profitability | -0.038 | 39 | 41.0 |
| earnings_growth | -0.06 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.11 | 0.41 | -1.52 | 43.3 | 0.147 |
| current | 6m | -0.5 | -3.6 | 3.1 | 44.7 | 0.243 |
| original | 3m | -1.41 | 2.95 | -4.36 | 43.3 | 0.103 |
| original | 6m | -1.14 | -1.28 | 0.14 | 46.1 | 0.213 |
| equal | 3m | -1.87 | 2.25 | -4.12 | 42.3 | 0.091 |
| equal | 6m | -1.91 | -0.12 | -1.79 | 44.7 | 0.192 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 79 |
| buy | 76 | 67 |
| hold | 49 | 43 |
| sell | 24 | 24 |
