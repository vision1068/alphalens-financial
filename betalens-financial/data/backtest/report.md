# BetaLens back-test

2918 company-month observations, 529 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 263 | 3.15 | -1.3 | 38.8 | 48.3 |
| SELL | 152 | 6.81 | -0.15 | 38.2 | 51.3 |
| STRONG_SELL | 54 | 9.6 | -0.31 | 37.0 | 48.1 |
| INSUFFICIENT_DATA | 2389 | 11.74 | -0.15 | 37.5 | 62.5 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 110 | 4.51 | -1.05 | 43.6 | 50.0 |
| Q2 | 106 | 4.67 | -1.06 | 39.6 | 50.9 |
| Q3 | 104 | 4.27 | -1.73 | 40.4 | 51.0 |
| Q4 | 106 | 4.74 | -0.98 | 33.0 | 48.1 |
| Q5 | 103 | 6.6 | 0.59 | 39.8 | 45.6 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 52 | 3.75 | -1.1 | 48.1 | 48.1 |
| BUY | 112 | 2.78 | -1.8 | 37.5 | 48.2 |
| HOLD | 215 | 3.98 | -1.84 | 37.7 | 49.8 |
| SELL | 96 | 7.67 | 2.31 | 41.7 | 50.0 |
| STRONG_SELL | 54 | 9.6 | -0.31 | 37.0 | 48.1 |

Overall score rank correlation with later out-performance: 0.131 (positive in 56.7% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.105 | 11 | 63.6 |
| valuation | 0.052 | 42 | 73.8 |
| revenue_growth | 0.041 | 30 | 66.7 |
| price_trend | 0.018 | 47 | 51.1 |
| profitability | -0.04 | 42 | 35.7 |
| earnings_growth | -0.05 | 30 | 33.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 174 | 10.79 | -1.13 | 36.2 | 59.8 |
| SELL | 126 | 15.17 | -3.05 | 35.7 | 59.5 |
| STRONG_SELL | 42 | 18.13 | -3.43 | 38.1 | 57.1 |
| INSUFFICIENT_DATA | 2343 | 27.98 | 1.14 | 37.1 | 71.1 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 81 | 13.92 | -0.38 | 45.7 | 61.7 |
| Q2 | 77 | 15.93 | 0.96 | 36.4 | 63.6 |
| Q3 | 76 | 12.46 | -2.64 | 34.2 | 68.4 |
| Q4 | 77 | 9.47 | -5.49 | 33.8 | 53.2 |
| Q5 | 75 | 12.65 | -2.79 | 38.7 | 52.0 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 9.95 | -1.88 | 48.7 | 61.5 |
| BUY | 70 | 8.46 | -2.75 | 32.9 | 57.1 |
| HOLD | 156 | 14.18 | -1.57 | 37.8 | 63.5 |
| SELL | 79 | 12.98 | -1.72 | 36.7 | 55.7 |
| STRONG_SELL | 42 | 18.13 | -3.43 | 38.1 | 57.1 |

Overall score rank correlation with later out-performance: 0.235 (positive in 70.4% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.056 | 39 | 69.2 |
| dividend | 0.052 | 8 | 25.0 |
| revenue_growth | 0.041 | 27 | 66.7 |
| price_trend | -0.014 | 44 | 43.2 |
| profitability | -0.053 | 39 | 28.2 |
| earnings_growth | -0.068 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.13 | 0.59 | -1.72 | 42.7 | 0.131 |
| current | 6m | -0.26 | -2.79 | 2.53 | 45.3 | 0.235 |
| original | 3m | -1.53 | 3.16 | -4.69 | 42.7 | 0.118 |
| original | 6m | -1.27 | -0.45 | -0.82 | 45.3 | 0.215 |
| equal | 3m | -1.84 | 2.3 | -4.14 | 42.7 | 0.106 |
| equal | 6m | -1.75 | 0.35 | -2.1 | 45.3 | 0.195 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 80 |
| buy | 76 | 66 |
| hold | 49 | 42 |
| sell | 24 | 24 |
