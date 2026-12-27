- Uploaded: 2026-12-27 18:17 UTC
- Bot service: active
- Last check-in: 2026-12-27 18:12 UTC
- Account now: $99,998.23, drawdown 0.00%
- Errors in the last 24 hours: 0

# Nightly review 2026-12-27

**Decision:** trend rule has fixed settings: nothing to tune

**Live permission:** withheld (latest backtest failed: return beats buy-and-hold)

## Paper experiment, day 4 of 21

- Account: $99,998.23 (-0.00% since the start), worst drawdown -0.00%
- Holding: all cash
- Time offline so far: 0.0 hours
- Test orders filled in the last 7 days: 16

- BTC/USD: $49,306.39, -12.4% from its 50-day average, -28.7% from its 100-day average, -27.9% from its 200-day average
- ETH/USD: $1,577.94, -4.8% from its 50-day average, -24.2% from its 100-day average, -22.5% from its 200-day average

| Same days, simulated | Return |
|---|---|
| Trend rule, BTC + ETH | +0.00% |
| Trend rule, BTC | +0.00% |
| Trend rule, ETH | +0.00% |
| Just holding BTC | +4.06% |
| Just holding ETH | +3.39% |

Trades in the last 7 days:

- 2026-12-23 06:23:14 UTC: sell 0.000229 BTC/USD at $47,140.44 (volatile: +0.00 -> +0.00)
- 2026-12-25 04:00:20 UTC: sell 0.000507 BTC/USD at $49,309.64 (volatile: +0.00 -> +0.00)
- 2026-12-26 04:00:27 UTC: sell 0.015706 ETH/USD at $1,558.81 (volatile: +0.00 -> +0.00)

## Results

- 1d: -0.00%, worst drawdown -0.00%
- 7d: -0.00%, worst drawdown -0.00%
- 30d: -0.00%, worst drawdown -0.00%
- Orders in 24h: {'filled': 5, 'refused': 0, 'unknown': 0}
- Errors in 24h: 0
- Average slippage over 30 days: 4.2 bps on 19 fills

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

Unseen data only, 2020-12-28 to 2026-12-26, costs included.

| | System | Buy and hold |
|---|---|---|
| Return | +53.7% | +108.5% |
| Sharpe | 0.78 | 0.18 |
| Worst drawdown | -11.7% | -79.1% |

Trades: 348. Return at double costs: +45.4%.

Holding each: BTC/USD +87.3%, ETH/USD +129.6%. Average share invested: 14%.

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
| 1 | 2020-12-28 to 2021-12-27 | +20.2% | +290.1% | -6.1% | 58 |
| 2 | 2021-12-28 to 2022-12-27 | -6.3% | -69.3% | -6.1% | 34 |
| 3 | 2022-12-28 to 2023-12-27 | +17.0% | +113.2% | -7.0% | 69 |
| 4 | 2023-12-28 to 2024-12-26 | +13.6% | +66.0% | -9.7% | 75 |
| 5 | 2024-12-27 to 2025-12-26 | +2.9% | -10.7% | -8.0% | 74 |
| 6 | 2025-12-27 to 2026-12-26 | -0.2% | -45.0% | -6.2% | 38 |

## By regime

| Regime | Share of time | Log return |
|---|---|---|
| calm | 15% | +0.122 |
| ranging | 63% | +0.069 |
| volatile | 19% | +0.228 |
| crash | 3% | +0.010 |
