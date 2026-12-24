- Uploaded: 2026-12-24 09:17 UTC
- Bot service: active
- Last check-in: 2026-12-24 09:13 UTC
- Account now: $99,999.36, drawdown 0.00%
- Errors in the last 24 hours: 0

# Nightly review 2026-12-24

**Decision:** trend rule has fixed settings: nothing to tune

**Live permission:** withheld (latest backtest failed: return beats buy-and-hold)

## Paper experiment, day 1 of 21

- Account: $99,999.36 (-0.00% since the start), worst drawdown -0.00%
- Holding: all cash
- Time offline so far: 0.0 hours
- Test orders filled in the last 7 days: 8

- BTC/USD: $47,013.31, -18.9% from its 50-day average, -32.8% from its 100-day average, -31.5% from its 200-day average
- ETH/USD: $1,524.51, -10.5% from its 50-day average, -27.6% from its 100-day average, -25.2% from its 200-day average

| Same days, simulated | Return |
|---|---|
| Trend rule, BTC + ETH | +0.00% |
| Trend rule, BTC | +0.00% |
| Trend rule, ETH | +0.00% |
| Just holding BTC | -0.78% |
| Just holding ETH | -0.11% |

Trades in the last 7 days:

- 2026-12-23 06:23:14 UTC: sell 0.000229 BTC/USD at $47,140.44 (volatile: +0.00 -> +0.00)

## Results

- 1d: -0.00%, worst drawdown -0.00%
- 7d: -0.00%, worst drawdown -0.00%
- 30d: -0.00%, worst drawdown -0.00%
- Orders in 24h: {'filled': 9, 'refused': 0, 'unknown': 0}
- Errors in 24h: 0
- Average slippage over 30 days: 4.2 bps on 9 fills

## Problems and changes

- none

## Confidence scorecard, BTC/USD, all history

| Level | Days | Average next 10 days | Rose |
|---|---|---|---|
| 1 | 625 | +2.2% | 53% |
| 2 | 598 | +3.8% | 60% |
| 3 | 663 | +2.1% | 54% |
| 4 | 493 | +2.4% | 52% |
| 5 | 394 | +1.6% | 57% |

## Confidence scorecard, BTC/USD, last year

| Level | Days | Average next 10 days | Rose |
|---|---|---|---|
| 1 | 41 | -3.6% | 26% |
| 2 | 59 | +0.6% | 45% |
| 3 | 37 | -1.6% | 41% |
| 4 | 42 | +0.9% | 53% |
| 5 | 18 | -2.5% | 24% |

## Confidence scorecard, ETH/USD, all history

| Level | Days | Average next 10 days | Rose |
|---|---|---|---|
| 1 | 279 | +3.3% | 54% |
| 2 | 433 | +2.3% | 58% |
| 3 | 481 | +1.7% | 52% |
| 4 | 422 | +0.6% | 46% |
| 5 | 313 | +2.2% | 50% |

## Confidence scorecard, ETH/USD, last year

| Level | Days | Average next 10 days | Rose |
|---|---|---|---|
| 1 | 38 | -2.3% | 41% |
| 2 | 59 | +3.2% | 54% |
| 3 | 37 | -0.9% | 39% |
| 4 | 27 | -1.1% | 45% |
| 5 | 38 | -2.2% | 32% |

# Backtest: FAILED, live trading refused

Unseen data only, 2020-12-25 to 2026-12-23, costs included.

| | System | Buy and hold |
|---|---|---|
| Return | +60.3% | +122.8% |
| Sharpe | 0.86 | 0.20 |
| Worst drawdown | -11.7% | -79.1% |

Trades: 347. Return at double costs: +51.5%.

Holding each: BTC/USD +97.4%, ETH/USD +148.2%. Average share invested: 14%.

## Go-live checks

- [ ] return beats buy-and-hold
- [x] Sharpe beats buy-and-hold
- [x] beats buy-and-hold in at least half the folds
- [x] made money
- [x] still profitable at double costs
- [x] drawdown stayed under 15%
- [x] drawdown halt never triggered
- [x] at least 30 trades

## Folds

| Fold | Period | System | Buy and hold | Worst DD | Trades |
|---|---|---|---|---|---|
| 1 | 2020-12-25 to 2021-12-24 | +25.4% | +336.2% | -5.9% | 57 |
| 2 | 2021-12-25 to 2022-12-24 | -6.3% | -69.1% | -6.4% | 34 |
| 3 | 2022-12-25 to 2023-12-24 | +15.8% | +103.9% | -7.0% | 69 |
| 4 | 2023-12-25 to 2024-12-23 | +14.8% | +73.9% | -9.7% | 75 |
| 5 | 2024-12-24 to 2025-12-23 | +2.8% | -11.0% | -8.0% | 74 |
| 6 | 2025-12-24 to 2026-12-23 | -0.2% | -47.6% | -6.2% | 38 |

## By regime

| Regime | Share of time | Log return |
|---|---|---|
| calm | 15% | +0.128 |
| ranging | 63% | +0.065 |
| volatile | 19% | +0.269 |
| crash | 3% | +0.010 |
