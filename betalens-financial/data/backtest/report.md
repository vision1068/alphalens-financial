# BetaLens back-test

2960 company-month observations, 516 with enough data for a signal, from 2022-09-30 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 272 | 4.24 | -0.84 | 38.6 | 47.4 |
| SELL | 144 | 7.37 | 0.63 | 39.6 | 53.5 |
| STRONG_SELL | 40 | 14.63 | 7.58 | 47.5 | 60.0 |
| INSUFFICIENT_DATA | 2444 | 10.91 | -0.76 | 36.6 | 60.8 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 109 | 4.61 | -0.98 | 44.0 | 50.5 |
| Q2 | 105 | 3.99 | -1.84 | 40.0 | 48.6 |
| Q3 | 104 | 5.88 | 0.18 | 38.5 | 46.2 |
| Q4 | 105 | 3.93 | -1.9 | 32.4 | 47.6 |
| Q5 | 93 | 11.7 | 6.2 | 48.4 | 59.1 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 52 | 3.75 | -1.1 | 48.1 | 48.1 |
| BUY | 98 | 2.11 | -2.0 | 38.8 | 50.0 |
| HOLD | 213 | 4.91 | -0.89 | 38.5 | 46.9 |
| SELL | 102 | 9.78 | 2.84 | 40.2 | 54.9 |
| STRONG_SELL | 51 | 11.54 | 4.88 | 45.1 | 56.9 |

Overall score rank correlation with later out-performance: -0.038 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.109 | 11 | 63.6 |
| valuation | 0.037 | 42 | 64.3 |
| price_trend | 0.032 | 48 | 47.9 |
| revenue_growth | 0.023 | 30 | 50.0 |
| profitability | -0.049 | 42 | 35.7 |
| earnings_growth | -0.055 | 30 | 33.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 186 | 14.51 | 0.71 | 38.2 | 60.2 |
| SELL | 118 | 15.37 | -1.51 | 36.4 | 61.0 |
| STRONG_SELL | 28 | 31.66 | 15.92 | 46.4 | 64.3 |
| INSUFFICIENT_DATA | 2395 | 26.41 | 0.05 | 35.9 | 69.6 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 80 | 14.27 | -0.17 | 46.2 | 62.5 |
| Q2 | 77 | 14.66 | -0.31 | 36.4 | 62.3 |
| Q3 | 75 | 18.7 | 3.54 | 37.3 | 65.3 |
| Q4 | 77 | 8.35 | -6.61 | 32.5 | 51.9 |
| Q5 | 67 | 22.6 | 9.19 | 46.3 | 64.2 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 9.95 | -1.88 | 48.7 | 61.5 |
| BUY | 62 | 5.59 | -4.29 | 32.3 | 54.8 |
| HOLD | 152 | 17.1 | 1.49 | 40.1 | 63.2 |
| SELL | 85 | 18.35 | -0.07 | 38.8 | 64.7 |
| STRONG_SELL | 38 | 24.65 | 11.95 | 42.1 | 55.3 |

Overall score rank correlation with later out-performance: -0.05 (positive in 52.4% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.079 | 8 | 37.5 |
| valuation | 0.036 | 39 | 61.5 |
| price_trend | 0.007 | 45 | 40.0 |
| revenue_growth | 0.001 | 27 | 44.4 |
| profitability | -0.06 | 39 | 33.3 |
| earnings_growth | -0.089 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.11 | 4.88 | -5.99 | 42.4 | -0.038 |
| current | 6m | 0.04 | 5.94 | -5.9 | 46.6 | -0.05 |
| original | 3m | -1.83 | 5.58 | -7.41 | 43.4 | -0.08 |
| original | 6m | -1.57 | 6.67 | -8.24 | 45.2 | -0.08 |
| equal | 3m | -1.79 | 4.08 | -5.87 | 43.4 | -0.082 |
| equal | 6m | -1.89 | 5.88 | -7.77 | 43.8 | -0.111 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 80 |
| buy | 76 | 67 |
| hold | 49 | 44 |
| sell | 24 | 27 |
