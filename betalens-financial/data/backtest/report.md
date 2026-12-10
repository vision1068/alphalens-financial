# BetaLens back-test

2452 company-month observations, 470 with enough data for a signal, from 2022-10-31 to 2026-08-31. Look-back setting: 3 year(s).

Read this as indicative, not proof. Only today's KSE-100 members are tested, the window is a few years, and monthly samples overlap. Share returns here exclude dividends while the KSE-100 is a total-return index, so out-performance is understated by roughly each share's dividend yield.

## 3m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 39 | 3.48 | -1.81 | 46.2 | 46.2 |
| BUY | 21 | 4.71 | 0.02 | 47.6 | 52.4 |
| HOLD | 240 | 3.67 | -1.25 | 38.3 | 47.5 |
| SELL | 142 | 7.54 | 0.68 | 39.4 | 53.5 |
| STRONG_SELL | 28 | 21.15 | 11.95 | 50.0 | 64.3 |
| INSUFFICIENT_DATA | 1982 | 12.08 | 0.21 | 37.1 | 61.3 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 103 | 4.6 | -1.08 | 41.7 | 48.5 |
| Q2 | 96 | 5.6 | -0.72 | 42.7 | 54.2 |
| Q3 | 99 | 5.14 | -0.84 | 40.4 | 48.5 |
| Q4 | 96 | 2.74 | -3.58 | 29.2 | 46.9 |
| Q5 | 76 | 13.09 | 8.77 | 50.0 | 55.3 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 48 | 4.75 | -0.92 | 50.0 | 52.1 |
| BUY | 86 | 1.41 | -2.17 | 38.4 | 47.7 |
| HOLD | 197 | 4.16 | -1.48 | 37.6 | 46.7 |
| SELL | 90 | 11.11 | 3.17 | 40.0 | 55.6 |
| STRONG_SELL | 49 | 12.47 | 6.04 | 46.9 | 59.2 |

Overall score rank correlation with later out-performance: -0.032 (positive in 50.0% of 24 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.115 | 11 | 63.6 |
| price_trend | 0.037 | 47 | 53.2 |
| valuation | 0.021 | 42 | 57.1 |
| revenue_growth | 0.012 | 30 | 50.0 |
| profitability | -0.039 | 42 | 45.2 |
| earnings_growth | -0.063 | 30 | 30.0 |

## 6m after the signal

### By signal (current thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 30 | 13.44 | -0.52 | 53.3 | 66.7 |
| BUY | 14 | 1.94 | -3.56 | 42.9 | 57.1 |
| HOLD | 162 | 12.7 | -0.55 | 36.4 | 60.5 |
| SELL | 118 | 15.37 | -1.51 | 36.4 | 61.0 |
| STRONG_SELL | 19 | 47.18 | 24.97 | 52.6 | 78.9 |
| INSUFFICIENT_DATA | 1950 | 28.91 | 2.12 | 37.5 | 70.7 |

### By score rank each month (Q1 = top fifth)

| Quintile | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| Q1 | 76 | 14.45 | -0.56 | 42.1 | 61.8 |
| Q2 | 71 | 18.25 | 2.37 | 42.3 | 67.6 |
| Q3 | 73 | 13.75 | -1.72 | 34.2 | 65.8 |
| Q4 | 71 | 7.14 | -8.74 | 29.6 | 52.1 |
| Q5 | 52 | 24.85 | 14.66 | 50.0 | 63.5 |

### By signal (suggested thresholds)

| Signal | Observations | Avg return % | Avg vs KSE-100 % | Beat index % | Rose % |
|---|---|---|---|---|---|
| STRONG_BUY | 37 | 11.41 | -1.01 | 51.4 | 64.9 |
| BUY | 52 | 1.07 | -6.48 | 25.0 | 50.0 |
| HOLD | 140 | 15.81 | 0.28 | 40.0 | 64.3 |
| SELL | 77 | 20.22 | 0.1 | 39.0 | 66.2 |
| STRONG_SELL | 37 | 25.65 | 12.68 | 43.2 | 59.5 |

Overall score rank correlation with later out-performance: -0.042 (positive in 57.1% of 21 months).

### Which factors predicted out-performance

| Factor | Rank correlation | Months | Months positive % |
|---|---|---|---|
| dividend | 0.081 | 8 | 50.0 |
| price_trend | 0.002 | 44 | 45.5 |
| revenue_growth | -0.004 | 27 | 44.4 |
| valuation | -0.004 | 39 | 51.3 |
| profitability | -0.062 | 39 | 35.9 |
| earnings_growth | -0.108 | 27 | 33.3 |

## Alternative factor weightings

Top fifth and bottom fifth of scores each month, average return vs the KSE-100.

| Weighting | Horizon | Top fifth % | Bottom fifth % | Spread % | Top fifth beat index % | Rank correlation |
|---|---|---|---|---|---|---|
| current | 3m | -2.51 | 6.99 | -9.5 | 41.5 | -0.032 |
| current | 6m | -4.14 | 9.99 | -14.13 | 41.4 | -0.042 |
| original | 3m | -2.39 | 8.35 | -10.74 | 41.5 | -0.069 |
| original | 6m | -3.55 | 9.93 | -13.48 | 43.1 | -0.073 |
| equal | 3m | -2.5 | 6.96 | -9.46 | 42.7 | -0.067 |
| equal | 6m | -4.22 | 9.23 | -13.45 | 43.1 | -0.085 |

- `original`: valuation 12, revenue_growth 10, dividend 8, earnings_growth 12, profitability 12, price_trend 8
- `equal`: valuation 10, revenue_growth 10, dividend 10, earnings_growth 10, profitability 11, price_trend 11

## Suggested thresholds

Set so that about 10% of scores are Strong Buy, 20% Buy, 40% Hold, 20% Sell, 10% Strong Sell.

| Band | Current | Suggested |
|---|---|---|
| strong_buy | 87 | 81 |
| buy | 76 | 68 |
| hold | 49 | 44 |
| sell | 24 | 28 |
