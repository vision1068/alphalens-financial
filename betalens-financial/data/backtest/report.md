# BetaLens back-test

2685 company-month observations, 479 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 245 | 3.7 | -0.95 | 40.0 | 49.0 |
| SELL | 146 | 7.4 | 0.39 | 39.0 | 52.7 |
| STRONG_SELL | 28 | 21.15 | 11.95 | 50.0 | 64.3 |
| INSUFFICIENT_DATA | 2206 | 11.28 | -0.28 | 36.6 | 60.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 104 | 4.52 | -1.36 | 42.3 | 49.0 |
| Q2 | 99 | 5.35 | -0.63 | 41.4 | 50.5 |
| Q3 | 100 | 4.88 | -1.11 | 42.0 | 54.0 |
| Q4 | 99 | 3.32 | -2.66 | 32.3 | 47.5 |
| Q5 | 77 | 12.94 | 8.68 | 49.4 | 54.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 48 | 4.75 | -0.92 | 50.0 | 52.1 |
| BUY | 94 | 1.39 | -2.25 | 36.2 | 44.7 |
| HOLD | 192 | 4.01 | -1.16 | 40.6 | 49.5 |
| SELL | 96 | 11.18 | 2.84 | 39.6 | 55.2 |
| STRONG_SELL | 49 | 12.47 | 6.04 | 46.9 | 59.2 |

Overall score rank correlation with later out-performance: -0.038 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.122 | 11 | 63.6 |
| price_trend | 0.033 | 48 | 43.8 |
| valuation | 0.029 | 42 | 57.1 |
| revenue_growth | 0.017 | 30 | 56.7 |
| profitability | -0.049 | 42 | 38.1 |
| earnings_growth | -0.076 | 30 | 30.0 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 164 | 11.97 | -0.42 | 37.2 | 61.6 |
| SELL | 122 | 15.98 | -1.49 | 36.9 | 61.5 |
| STRONG_SELL | 19 | 47.18 | 24.97 | 52.6 | 78.9 |
| INSUFFICIENT_DATA | 2165 | 27.41 | 1.29 | 36.6 | 69.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 77 | 13.99 | -0.97 | 41.6 | 61.0 |
| Q2 | 73 | 17.48 | 2.01 | 41.1 | 65.8 |
| Q3 | 74 | 13.21 | -2.18 | 33.8 | 68.9 |
| Q4 | 73 | 8.27 | -7.2 | 34.2 | 54.8 |
| Q5 | 52 | 25.08 | 14.88 | 50.0 | 63.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 37 | 11.41 | -1.01 | 51.4 | 64.9 |
| BUY | 59 | 4.57 | -5.26 | 27.1 | 49.2 |
| HOLD | 133 | 13.06 | -0.43 | 39.8 | 66.2 |
| SELL | 83 | 22.41 | 1.15 | 41.0 | 67.5 |
| STRONG_SELL | 37 | 25.65 | 12.68 | 43.2 | 59.5 |

Overall score rank correlation with later out-performance: -0.051 (positive in 57.1% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.086 | 8 | 50.0 |
| price_trend | 0.006 | 45 | 42.2 |
| revenue_growth | 0.002 | 27 | 40.7 |
| valuation | 0.001 | 39 | 56.4 |
| profitability | -0.067 | 39 | 33.3 |
| earnings_growth | -0.126 | 27 | 29.6 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -2.53 | 7.3 | -9.83 | 41.0 | -0.038 |
| current | 6m | -4.14 | 11.17 | -15.31 | 41.4 | -0.051 |
| original | 3m | -2.37 | 8.34 | -10.71 | 42.2 | -0.069 |
| original | 6m | -3.6 | 9.93 | -13.53 | 43.1 | -0.08 |
| equal | 3m | -2.68 | 6.79 | -9.47 | 42.2 | -0.07 |
| equal | 6m | -4.22 | 9.23 | -13.45 | 43.1 | -0.086 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 81 |
| buy | 76 | 67 |
| hold | 49 | 44 |
| sell | 24 | 28 |
