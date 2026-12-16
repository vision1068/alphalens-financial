# BetaLens back-test

2544 company-month observations, 487 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 23 | 5.25 | -0.18 | 43.5 | 52.2 |
| HOLD | 257 | 3.03 | -1.54 | 38.1 | 46.3 |
| SELL | 140 | 7.83 | 0.83 | 40.7 | 55.0 |
| STRONG_SELL | 28 | 21.15 | 11.95 | 50.0 | 64.3 |
| INSUFFICIENT_DATA | 2057 | 12.06 | 0.18 | 37.0 | 61.8 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 105 | 4.41 | -1.41 | 41.0 | 47.6 |
| Q2 | 102 | 5.18 | -0.68 | 42.2 | 52.9 |
| Q3 | 101 | 4.84 | -1.15 | 40.6 | 49.5 |
| Q4 | 102 | 2.58 | -3.28 | 31.4 | 47.1 |
| Q5 | 77 | 12.71 | 8.45 | 49.4 | 54.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 48 | 4.75 | -0.92 | 50.0 | 52.1 |
| BUY | 102 | 1.11 | -2.41 | 36.3 | 45.1 |
| HOLD | 187 | 4.27 | -1.13 | 40.1 | 47.6 |
| SELL | 101 | 9.63 | 1.84 | 37.6 | 54.5 |
| STRONG_SELL | 49 | 12.47 | 6.04 | 46.9 | 59.2 |

Overall score rank correlation with later out-performance: -0.035 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.11 | 11 | 63.6 |
| price_trend | 0.039 | 47 | 51.1 |
| valuation | 0.034 | 42 | 66.7 |
| revenue_growth | 0.01 | 30 | 46.7 |
| profitability | -0.047 | 42 | 42.9 |
| earnings_growth | -0.084 | 30 | 23.3 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 15 | 1.66 | -4.24 | 40.0 | 53.3 |
| HOLD | 172 | 11.46 | -1.22 | 34.9 | 58.7 |
| SELL | 118 | 15.37 | -1.51 | 36.4 | 61.0 |
| STRONG_SELL | 19 | 47.18 | 24.97 | 52.6 | 78.9 |
| INSUFFICIENT_DATA | 2025 | 28.91 | 2.11 | 37.7 | 71.0 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 77 | 14.2 | -0.77 | 41.6 | 61.0 |
| Q2 | 75 | 17.33 | 2.18 | 41.3 | 68.0 |
| Q3 | 75 | 12.58 | -2.69 | 32.0 | 62.7 |
| Q4 | 75 | 6.4 | -8.75 | 29.3 | 50.7 |
| Q5 | 52 | 24.85 | 14.66 | 50.0 | 63.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 37 | 11.41 | -1.01 | 51.4 | 64.9 |
| BUY | 64 | 4.51 | -4.97 | 28.1 | 51.6 |
| HOLD | 129 | 14.37 | 0.22 | 39.5 | 62.8 |
| SELL | 87 | 18.35 | -1.53 | 35.6 | 64.4 |
| STRONG_SELL | 37 | 25.65 | 12.68 | 43.2 | 59.5 |

Overall score rank correlation with later out-performance: -0.043 (positive in 57.1% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.084 | 8 | 50.0 |
| valuation | 0.023 | 39 | 59.0 |
| price_trend | -0.003 | 44 | 50.0 |
| revenue_growth | -0.006 | 27 | 44.4 |
| profitability | -0.067 | 39 | 35.9 |
| earnings_growth | -0.129 | 27 | 25.9 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -2.56 | 6.71 | -9.27 | 39.8 | -0.035 |
| current | 6m | -3.91 | 9.99 | -13.9 | 41.4 | -0.043 |
| original | 3m | -3.2 | 8.56 | -11.76 | 39.8 | -0.073 |
| original | 6m | -4.73 | 9.93 | -14.66 | 39.7 | -0.073 |
| equal | 3m | -2.9 | 6.65 | -9.55 | 41.0 | -0.069 |
| equal | 6m | -4.54 | 9.23 | -13.77 | 41.4 | -0.085 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 81 |
| buy | 76 | 67 |
| hold | 49 | 45 |
| sell | 24 | 28 |
