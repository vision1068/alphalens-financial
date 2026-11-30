# BetaLens back-test

2786 company-month observations, 585 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 23 | 5.25 | -0.18 | 43.5 | 52.2 |
| HOLD | 285 | 3.18 | -1.96 | 36.1 | 46.7 |
| SELL | 192 | 5.49 | -2.23 | 38.5 | 53.1 |
| STRONG_SELL | 45 | 12.2 | 0.04 | 40.0 | 53.3 |
| INSUFFICIENT_DATA | 2201 | 11.76 | 0.13 | 38.3 | 61.1 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 147 | 6.3 | -1.04 | 39.5 | 48.3 |
| Q2 | 106 | 4.55 | -1.17 | 38.7 | 53.8 |
| Q3 | 123 | 4.98 | -2.48 | 35.8 | 46.3 |
| Q4 | 106 | 1.41 | -4.29 | 34.0 | 50.0 |
| Q5 | 102 | 5.81 | -0.25 | 43.1 | 50.0 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 58 | 4.08 | -1.21 | 46.6 | 48.3 |
| BUY | 116 | 2.39 | -1.81 | 37.1 | 46.6 |
| HOLD | 232 | 3.91 | -2.49 | 34.5 | 47.4 |
| SELL | 123 | 6.1 | -1.19 | 41.5 | 55.3 |
| STRONG_SELL | 55 | 10.76 | -1.01 | 40.0 | 52.7 |

Overall score rank correlation with later out-performance: 0.151 (positive in 70.0% of 30 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.087 | 42 | 73.8 |
| price_trend | 0.024 | 48 | 50.0 |
| revenue_growth | 0.005 | 30 | 50.0 |
| dividend | -0.005 | 9 | 55.6 |
| profitability | -0.006 | 42 | 50.0 |
| earnings_growth | -0.012 | 30 | 40.0 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 28 | 15.62 | 0.77 | 53.6 | 67.9 |
| BUY | 12 | 1.76 | -5.22 | 33.3 | 50.0 |
| HOLD | 174 | 15.87 | 0.11 | 33.9 | 60.9 |
| SELL | 151 | 12.87 | -7.45 | 33.1 | 57.6 |
| STRONG_SELL | 37 | 20.32 | -4.69 | 37.8 | 56.8 |
| INSUFFICIENT_DATA | 2148 | 28.07 | 1.44 | 37.9 | 70.3 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 110 | 22.16 | 2.21 | 42.7 | 65.5 |
| Q2 | 69 | 16.05 | -0.47 | 30.4 | 65.2 |
| Q3 | 87 | 10.11 | -8.41 | 28.7 | 55.2 |
| Q4 | 69 | 7.98 | -8.57 | 30.4 | 55.1 |
| Q5 | 67 | 14.01 | -3.08 | 41.8 | 53.7 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 37 | 12.17 | -0.75 | 48.6 | 64.9 |
| BUY | 63 | 11.68 | -2.38 | 30.2 | 57.1 |
| HOLD | 158 | 17.86 | -0.04 | 35.4 | 62.0 |
| SELL | 98 | 10.39 | -9.2 | 32.7 | 58.2 |
| STRONG_SELL | 46 | 19.3 | -5.09 | 37.0 | 52.2 |

Overall score rank correlation with later out-performance: 0.248 (positive in 61.5% of 26 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| valuation | 0.117 | 38 | 76.3 |
| revenue_growth | 0.011 | 26 | 61.5 |
| profitability | -0.007 | 38 | 42.1 |
| price_trend | -0.012 | 44 | 43.2 |
| earnings_growth | -0.037 | 26 | 42.3 |
| dividend | -0.113 | 5 | 0.0 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -0.23 | -0.3 | 0.07 | 40.8 | 0.151 |
| current | 6m | 3.08 | -0.7 | 3.78 | 42.4 | 0.248 |
| original | 3m | -0.77 | 0.8 | -1.57 | 40.0 | 0.101 |
| original | 6m | 1.24 | 0.71 | 0.53 | 40.0 | 0.211 |
| equal | 3m | -1.05 | 0.61 | -1.66 | 40.0 | 0.095 |
| equal | 6m | 1.2 | 1.27 | -0.07 | 40.0 | 0.191 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 77 |
| buy | 76 | 65 |
| hold | 49 | 42 |
| sell | 24 | 27 |
