# BetaLens back-test

3010 company-month observations, 531 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 287 | 3.9 | -1.08 | 37.6 | 47.0 |
| SELL | 144 | 7.37 | 0.63 | 39.6 | 53.5 |
| STRONG_SELL | 40 | 14.63 | 7.58 | 47.5 | 60.0 |
| INSUFFICIENT_DATA | 2479 | 10.9 | -0.78 | 36.5 | 60.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 114 | 4.37 | -1.05 | 43.0 | 50.0 |
| Q2 | 106 | 3.96 | -1.76 | 40.6 | 49.1 |
| Q3 | 107 | 5.66 | -0.04 | 37.4 | 45.8 |
| Q4 | 106 | 3.93 | -1.79 | 33.0 | 48.1 |
| Q5 | 98 | 10.79 | 5.24 | 45.9 | 57.1 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 53 | 4.05 | -1.2 | 47.2 | 49.1 |
| BUY | 103 | 1.8 | -1.89 | 38.8 | 49.5 |
| HOLD | 222 | 4.56 | -1.2 | 37.4 | 46.4 |
| SELL | 102 | 9.78 | 2.84 | 40.2 | 54.9 |
| STRONG_SELL | 51 | 11.54 | 4.88 | 45.1 | 56.9 |

Overall score rank correlation with later out-performance: -0.036 (positive in 54.2% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.11 | 11 | 63.6 |
| valuation | 0.038 | 42 | 64.3 |
| price_trend | 0.033 | 48 | 50.0 |
| revenue_growth | 0.019 | 30 | 46.7 |
| profitability | -0.048 | 42 | 38.1 |
| earnings_growth | -0.088 | 30 | 16.7 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 195 | 13.47 | 0.09 | 36.4 | 59.0 |
| SELL | 118 | 15.37 | -1.51 | 36.4 | 61.0 |
| STRONG_SELL | 28 | 31.66 | 15.92 | 46.4 | 64.3 |
| INSUFFICIENT_DATA | 2433 | 26.38 | 0.02 | 36.0 | 69.6 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 83 | 13.66 | -0.38 | 44.6 | 62.7 |
| Q2 | 77 | 14.78 | -0.19 | 36.4 | 62.3 |
| Q3 | 78 | 17.36 | 2.62 | 35.9 | 62.8 |
| Q4 | 77 | 8.75 | -6.22 | 32.5 | 53.2 |
| Q5 | 70 | 20.82 | 7.73 | 44.3 | 61.4 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 40 | 9.95 | -1.87 | 47.5 | 62.5 |
| BUY | 64 | 5.28 | -4.28 | 31.2 | 54.7 |
| HOLD | 158 | 15.98 | 0.77 | 38.6 | 61.4 |
| SELL | 85 | 18.35 | -0.07 | 38.8 | 64.7 |
| STRONG_SELL | 38 | 24.65 | 11.95 | 42.1 | 55.3 |

Overall score rank correlation with later out-performance: -0.048 (positive in 52.4% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.079 | 8 | 50.0 |
| valuation | 0.035 | 39 | 61.5 |
| price_trend | 0.003 | 45 | 40.0 |
| revenue_growth | 0.002 | 27 | 44.4 |
| profitability | -0.06 | 39 | 33.3 |
| earnings_growth | -0.121 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.11 | 4.04 | -5.15 | 43.3 | -0.036 |
| current | 6m | -0.5 | 4.72 | -5.22 | 44.7 | -0.048 |
| original | 3m | -1.41 | 5.25 | -6.66 | 43.3 | -0.078 |
| original | 6m | -1.14 | 5.66 | -6.8 | 46.1 | -0.078 |
| equal | 3m | -1.87 | 4.09 | -5.96 | 42.3 | -0.081 |
| equal | 6m | -1.91 | 4.87 | -6.78 | 44.7 | -0.111 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 79 |
| buy | 76 | 67 |
| hold | 49 | 44 |
| sell | 24 | 27 |
