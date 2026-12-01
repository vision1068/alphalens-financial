# BetaLens back-test

2791 company-month observations, 510 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 23 | 5.25 | -0.18 | 43.5 | 52.2 |
| HOLD | 244 | 3.55 | -1.04 | 40.2 | 48.8 |
| SELL | 150 | 7.02 | -0.06 | 38.7 | 52.0 |
| STRONG_SELL | 53 | 10.01 | -0.08 | 37.7 | 49.1 |
| INSUFFICIENT_DATA | 2281 | 11.35 | -0.25 | 37.4 | 61.6 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 107 | 5.0 | -0.84 | 43.9 | 51.4 |
| Q2 | 102 | 5.12 | -0.74 | 42.2 | 52.0 |
| Q3 | 101 | 3.73 | -2.26 | 38.6 | 48.5 |
| Q4 | 102 | 5.57 | -0.29 | 34.3 | 49.0 |
| Q5 | 97 | 7.24 | 0.84 | 41.2 | 47.4 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 52 | 3.75 | -1.1 | 48.1 | 48.1 |
| BUY | 104 | 3.52 | -1.23 | 40.4 | 50.0 |
| HOLD | 206 | 4.17 | -1.88 | 37.4 | 49.5 |
| SELL | 103 | 8.89 | 3.03 | 40.8 | 50.5 |
| STRONG_SELL | 44 | 8.39 | -1.86 | 40.9 | 50.0 |

Overall score rank correlation with later out-performance: 0.131 (positive in 56.7% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.111 | 11 | 63.6 |
| revenue_growth | 0.062 | 30 | 63.3 |
| valuation | 0.054 | 42 | 71.4 |
| price_trend | 0.016 | 48 | 47.9 |
| profitability | -0.033 | 42 | 38.1 |
| earnings_growth | -0.073 | 30 | 23.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 15 | 1.66 | -4.24 | 40.0 | 53.3 |
| HOLD | 162 | 11.9 | -0.55 | 37.7 | 61.7 |
| SELL | 126 | 15.17 | -3.05 | 35.7 | 59.5 |
| STRONG_SELL | 41 | 18.34 | -3.7 | 36.6 | 56.1 |
| INSUFFICIENT_DATA | 2239 | 27.44 | 1.22 | 37.4 | 70.3 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 79 | 14.71 | 0.07 | 45.6 | 64.6 |
| Q2 | 74 | 16.98 | 1.64 | 39.2 | 66.2 |
| Q3 | 76 | 11.51 | -3.58 | 31.6 | 63.2 |
| Q4 | 74 | 10.45 | -4.89 | 36.5 | 55.4 |
| Q5 | 71 | 13.41 | -2.78 | 38.0 | 52.1 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 9.95 | -1.88 | 48.7 | 61.5 |
| BUY | 65 | 10.11 | -1.66 | 35.4 | 61.5 |
| HOLD | 150 | 14.64 | -1.57 | 38.0 | 63.3 |
| SELL | 84 | 13.65 | -1.53 | 35.7 | 56.0 |
| STRONG_SELL | 36 | 17.51 | -4.42 | 38.9 | 55.6 |

Overall score rank correlation with later out-performance: 0.238 (positive in 70.4% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| revenue_growth | 0.068 | 27 | 70.4 |
| dividend | 0.067 | 8 | 37.5 |
| valuation | 0.053 | 39 | 66.7 |
| price_trend | -0.018 | 45 | 42.2 |
| profitability | -0.042 | 39 | 43.6 |
| earnings_growth | -0.094 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -0.95 | 0.84 | -1.79 | 43.3 | 0.131 |
| current | 6m | 0.1 | -2.78 | 2.88 | 46.5 | 0.238 |
| original | 3m | -2.02 | 3.28 | -5.3 | 42.3 | 0.118 |
| original | 6m | -1.82 | -0.49 | -1.33 | 43.7 | 0.219 |
| equal | 3m | -1.81 | 2.15 | -3.96 | 44.3 | 0.108 |
| equal | 6m | -1.56 | 0.35 | -1.91 | 45.1 | 0.2 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 80 |
| buy | 76 | 66 |
| hold | 49 | 42 |
| sell | 24 | 23 |
