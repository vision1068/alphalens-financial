# BetaLens back-test

3006 company-month observations, 559 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 285 | 3.98 | -1.05 | 37.9 | 47.4 |
| SELL | 148 | 6.89 | 0.07 | 37.8 | 51.4 |
| STRONG_SELL | 66 | 7.75 | -0.73 | 37.9 | 48.5 |
| INSUFFICIENT_DATA | 2447 | 11.38 | -0.71 | 36.6 | 61.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 128 | 5.22 | -1.35 | 43.0 | 51.6 |
| Q2 | 108 | 4.73 | -0.81 | 38.0 | 47.2 |
| Q3 | 111 | 4.72 | -0.92 | 37.8 | 47.7 |
| Q4 | 108 | 7.21 | 1.68 | 36.1 | 50.9 |
| Q5 | 104 | 4.03 | -2.16 | 38.5 | 45.2 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 53 | 4.05 | -1.2 | 47.2 | 49.1 |
| BUY | 119 | 2.53 | -1.69 | 38.7 | 48.7 |
| HOLD | 212 | 4.18 | -1.66 | 35.8 | 46.7 |
| SELL | 118 | 9.74 | 2.84 | 39.8 | 51.7 |
| STRONG_SELL | 57 | 6.13 | -2.21 | 40.4 | 49.1 |

Overall score rank correlation with later out-performance: 0.127 (positive in 63.3% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.098 | 11 | 63.6 |
| revenue_growth | 0.04 | 30 | 66.7 |
| valuation | 0.033 | 42 | 61.9 |
| price_trend | 0.023 | 47 | 53.2 |
| profitability | -0.031 | 42 | 45.2 |
| earnings_growth | -0.048 | 30 | 33.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 195 | 13.47 | 0.09 | 36.4 | 59.0 |
| SELL | 122 | 14.56 | -3.12 | 35.2 | 59.0 |
| STRONG_SELL | 51 | 14.73 | -3.38 | 37.3 | 52.9 |
| INSUFFICIENT_DATA | 2399 | 27.07 | -0.12 | 35.7 | 70.7 |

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
| STRONG_BUY | 40 | 9.95 | -1.87 | 47.5 | 62.5 |
| BUY | 74 | 8.12 | -2.69 | 33.8 | 58.1 |
| HOLD | 154 | 15.64 | -0.02 | 37.7 | 60.4 |
| SELL | 98 | 15.78 | -1.48 | 35.7 | 58.2 |
| STRONG_SELL | 46 | 13.7 | -3.92 | 39.1 | 52.2 |

Overall score rank correlation with later out-performance: 0.225 (positive in 66.7% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.048 | 8 | 25.0 |
| valuation | 0.038 | 39 | 59.0 |
| revenue_growth | 0.03 | 27 | 66.7 |
| price_trend | -0.001 | 44 | 43.2 |
| profitability | -0.043 | 39 | 35.9 |
| earnings_growth | -0.066 | 27 | 40.7 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.11 | -2.16 | 1.05 | 43.3 | 0.127 |
| current | 6m | -0.5 | -4.67 | 4.17 | 44.7 | 0.225 |
| original | 3m | -1.41 | 0.38 | -1.79 | 43.3 | 0.08 |
| original | 6m | -1.14 | -3.18 | 2.04 | 46.1 | 0.195 |
| equal | 3m | -1.87 | -0.33 | -1.54 | 42.3 | 0.066 |
| equal | 6m | -1.91 | -1.91 | 0.0 | 44.7 | 0.159 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 79 |
| buy | 76 | 66 |
| hold | 49 | 43 |
| sell | 24 | 23 |
