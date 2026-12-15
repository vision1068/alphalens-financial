# BetaLens back-test

2496 company-month observations, 469 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 20 | 5.36 | 0.46 | 50.0 | 55.0 |
| HOLD | 241 | 3.73 | -1.01 | 41.9 | 48.1 |
| SELL | 141 | 7.61 | 0.71 | 39.7 | 53.9 |
| STRONG_SELL | 28 | 21.15 | 11.95 | 50.0 | 64.3 |
| INSUFFICIENT_DATA | 2027 | 11.54 | -0.43 | 36.9 | 61.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 100 | 5.14 | -0.66 | 47.0 | 51.0 |
| Q2 | 97 | 5.53 | -0.62 | 42.3 | 50.5 |
| Q3 | 99 | 4.46 | -1.39 | 41.4 | 49.5 |
| Q4 | 97 | 3.32 | -2.83 | 33.0 | 49.5 |
| Q5 | 76 | 13.09 | 8.77 | 50.0 | 55.3 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 48 | 4.75 | -0.92 | 50.0 | 52.1 |
| BUY | 97 | 3.82 | -0.87 | 44.3 | 49.5 |
| HOLD | 185 | 3.24 | -1.75 | 39.5 | 47.0 |
| SELL | 100 | 10.15 | 3.02 | 41.0 | 56.0 |
| STRONG_SELL | 39 | 15.27 | 7.18 | 46.2 | 59.0 |

Overall score rank correlation with later out-performance: -0.029 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.107 | 11 | 63.6 |
| revenue_growth | 0.088 | 30 | 60.0 |
| valuation | 0.058 | 42 | 69.0 |
| price_trend | 0.024 | 47 | 46.8 |
| earnings_growth | -0.031 | 30 | 33.3 |
| profitability | -0.037 | 42 | 38.1 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 164 | 12.85 | -0.22 | 39.0 | 62.2 |
| SELL | 117 | 15.37 | -1.62 | 35.9 | 60.7 |
| STRONG_SELL | 19 | 47.18 | 24.97 | 52.6 | 78.9 |
| INSUFFICIENT_DATA | 1990 | 27.7 | 0.79 | 36.6 | 70.9 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 74 | 15.0 | -0.32 | 44.6 | 62.2 |
| Q2 | 72 | 17.76 | 2.12 | 41.7 | 69.4 |
| Q3 | 74 | 13.32 | -2.0 | 32.4 | 63.5 |
| Q4 | 72 | 7.85 | -7.79 | 34.7 | 55.6 |
| Q5 | 52 | 24.85 | 14.66 | 50.0 | 63.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 37 | 11.41 | -1.01 | 51.4 | 64.9 |
| BUY | 65 | 9.15 | -2.46 | 35.4 | 60.0 |
| HOLD | 128 | 13.35 | -0.76 | 39.1 | 62.5 |
| SELL | 85 | 18.35 | -0.07 | 38.8 | 64.7 |
| STRONG_SELL | 29 | 32.65 | 16.65 | 44.8 | 62.1 |

Overall score rank correlation with later out-performance: -0.047 (positive in 57.1% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.073 | 8 | 50.0 |
| revenue_growth | 0.069 | 27 | 48.1 |
| valuation | 0.044 | 39 | 64.1 |
| price_trend | -0.004 | 44 | 45.5 |
| profitability | -0.051 | 39 | 41.0 |
| earnings_growth | -0.084 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -1.94 | 6.99 | -8.93 | 43.9 | -0.029 |
| current | 6m | -3.59 | 9.99 | -13.58 | 43.1 | -0.047 |
| original | 3m | -1.85 | 8.35 | -10.2 | 45.1 | -0.058 |
| original | 6m | -3.42 | 9.93 | -13.35 | 44.8 | -0.071 |
| equal | 3m | -2.41 | 6.84 | -9.25 | 43.9 | -0.06 |
| equal | 6m | -4.33 | 9.23 | -13.56 | 44.8 | -0.081 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 81 |
| buy | 76 | 66 |
| hold | 49 | 44 |
| sell | 24 | 27 |
