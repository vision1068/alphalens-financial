# BetaLens back-test

3053 company-month observations, 561 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 287 | 3.9 | -1.08 | 37.6 | 47.0 |
| SELL | 148 | 6.93 | 0.12 | 38.5 | 52.0 |
| STRONG_SELL | 66 | 7.75 | -0.73 | 37.9 | 48.5 |
| INSUFFICIENT_DATA | 2492 | 11.41 | -0.66 | 36.9 | 61.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 128 | 5.22 | -1.35 | 43.0 | 51.6 |
| Q2 | 108 | 4.73 | -0.81 | 38.0 | 47.2 |
| Q3 | 112 | 4.62 | -0.97 | 37.5 | 47.3 |
| Q4 | 108 | 6.93 | 1.39 | 36.1 | 50.9 |
| Q5 | 105 | 4.25 | -1.83 | 39.0 | 45.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 58 | 4.08 | -1.21 | 46.6 | 48.3 |
| BUY | 114 | 2.45 | -1.71 | 38.6 | 49.1 |
| HOLD | 214 | 4.09 | -1.66 | 36.0 | 46.7 |
| SELL | 118 | 9.74 | 2.84 | 39.8 | 51.7 |
| STRONG_SELL | 57 | 6.13 | -2.21 | 40.4 | 49.1 |

Overall score rank correlation with later out-performance: 0.127 (positive in 63.3% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.097 | 11 | 63.6 |
| valuation | 0.046 | 42 | 66.7 |
| revenue_growth | 0.045 | 30 | 66.7 |
| price_trend | 0.021 | 47 | 55.3 |
| profitability | -0.035 | 42 | 40.5 |
| earnings_growth | -0.047 | 30 | 33.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 195 | 13.47 | 0.09 | 36.4 | 59.0 |
| SELL | 122 | 14.56 | -3.12 | 35.2 | 59.0 |
| STRONG_SELL | 51 | 14.73 | -3.38 | 37.3 | 52.9 |
| INSUFFICIENT_DATA | 2443 | 27.14 | -0.01 | 36.1 | 70.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 97 | 14.46 | -1.45 | 42.3 | 64.9 |
| Q2 | 79 | 19.25 | 4.64 | 39.2 | 60.8 |
| Q3 | 81 | 12.25 | -2.12 | 32.1 | 60.5 |
| Q4 | 79 | 10.8 | -3.81 | 36.7 | 57.0 |
| Q5 | 76 | 10.72 | -4.67 | 36.8 | 48.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 42 | 10.0 | -1.57 | 50.0 | 64.3 |
| BUY | 72 | 8.04 | -2.88 | 31.9 | 56.9 |
| HOLD | 154 | 15.64 | -0.02 | 37.7 | 60.4 |
| SELL | 98 | 15.78 | -1.48 | 35.7 | 58.2 |
| STRONG_SELL | 46 | 13.7 | -3.92 | 39.1 | 52.2 |

Overall score rank correlation with later out-performance: 0.225 (positive in 66.7% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.057 | 39 | 61.5 |
| dividend | 0.048 | 8 | 25.0 |
| revenue_growth | 0.036 | 27 | 70.4 |
| price_trend | -0.007 | 44 | 43.2 |
| profitability | -0.045 | 39 | 35.9 |
| earnings_growth | -0.064 | 27 | 40.7 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.0 | -1.83 | 0.83 | 43.8 | 0.127 |
| current | 6m | -0.5 | -4.67 | 4.17 | 44.7 | 0.225 |
| original | 3m | -1.47 | 0.27 | -1.74 | 42.9 | 0.079 |
| original | 6m | -1.14 | -3.18 | 2.04 | 46.1 | 0.195 |
| equal | 3m | -1.95 | -0.31 | -1.64 | 41.9 | 0.065 |
| equal | 6m | -1.91 | -1.91 | 0.0 | 44.7 | 0.159 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 78 |
| buy | 76 | 66 |
| hold | 49 | 43 |
| sell | 24 | 23 |
