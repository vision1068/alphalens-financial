# BetaLens back-test

3154 company-month observations, 627 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 30 | 3.74 | 0.82 | 53.3 | 50.0 |
| HOLD | 308 | 4.02 | -1.54 | 35.4 | 47.4 |
| SELL | 192 | 5.49 | -2.23 | 38.5 | 53.1 |
| STRONG_SELL | 57 | 9.51 | -0.52 | 40.4 | 52.6 |
| INSUFFICIENT_DATA | 2527 | 11.1 | -0.78 | 37.1 | 61.0 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 153 | 6.62 | -0.57 | 43.1 | 51.0 |
| Q2 | 126 | 5.05 | -1.42 | 34.9 | 51.6 |
| Q3 | 115 | 3.94 | -2.21 | 34.8 | 43.5 |
| Q4 | 126 | 3.38 | -3.07 | 34.9 | 50.8 |
| Q5 | 106 | 5.23 | -0.68 | 43.4 | 50.9 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 63 | 3.76 | -0.81 | 47.6 | 47.6 |
| BUY | 127 | 2.21 | -1.69 | 38.6 | 48.0 |
| HOLD | 246 | 5.0 | -1.94 | 33.7 | 47.6 |
| SELL | 130 | 6.02 | -1.48 | 41.5 | 54.6 |
| STRONG_SELL | 60 | 9.22 | -0.68 | 40.0 | 53.3 |

Overall score rank correlation with later out-performance: 0.145 (positive in 70.0% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.072 | 42 | 73.8 |
| dividend | 0.046 | 10 | 60.0 |
| price_trend | 0.01 | 48 | 41.7 |
| revenue_growth | 0.005 | 30 | 50.0 |
| earnings_growth | -0.013 | 30 | 43.3 |
| profitability | -0.024 | 42 | 40.5 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 20 | 2.76 | -2.15 | 45.0 | 60.0 |
| HOLD | 218 | 15.18 | 0.53 | 34.9 | 59.2 |
| SELL | 159 | 12.1 | -7.27 | 33.3 | 57.2 |
| STRONG_SELL | 47 | 15.95 | -4.18 | 38.3 | 53.2 |
| INSUFFICIENT_DATA | 2478 | 26.46 | -0.36 | 36.1 | 69.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 121 | 20.05 | 1.66 | 43.8 | 65.3 |
| Q2 | 95 | 17.73 | 1.62 | 33.7 | 65.3 |
| Q3 | 86 | 7.93 | -6.91 | 29.1 | 50.0 |
| Q4 | 95 | 7.39 | -8.73 | 31.6 | 55.8 |
| Q5 | 77 | 12.3 | -2.95 | 41.6 | 51.9 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 44 | 9.8 | -1.33 | 50.0 | 63.6 |
| BUY | 82 | 9.01 | -2.35 | 32.9 | 58.5 |
| HOLD | 188 | 17.92 | 0.66 | 36.2 | 60.1 |
| SELL | 110 | 10.83 | -8.38 | 33.6 | 57.3 |
| STRONG_SELL | 50 | 14.24 | -4.93 | 36.0 | 50.0 |

Overall score rank correlation with later out-performance: 0.231 (positive in 66.7% of 27 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.101 | 39 | 79.5 |
| revenue_growth | -0.0 | 27 | 51.9 |
| price_trend | -0.019 | 45 | 37.8 |
| profitability | -0.021 | 39 | 46.2 |
| earnings_growth | -0.038 | 27 | 48.1 |
| dividend | -0.052 | 7 | 28.6 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | 0.1 | -0.67 | 0.77 | 43.5 | 0.145 |
| current | 6m | 2.81 | -0.84 | 3.65 | 45.3 | 0.231 |
| original | 3m | -0.66 | -0.04 | -0.62 | 42.7 | 0.091 |
| original | 6m | 1.29 | -0.37 | 1.66 | 44.2 | 0.196 |
| equal | 3m | -0.77 | -0.33 | -0.44 | 41.9 | 0.08 |
| equal | 6m | 1.05 | -0.09 | 1.14 | 43.2 | 0.163 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 78 |
| buy | 76 | 65 |
| hold | 49 | 42 |
| sell | 24 | 26 |
