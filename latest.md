- Uploaded: 2026-12-31 09:17 UTC
- Bot service: active
- Last check-in: 2026-12-31 09:13 UTC
- Account now: $99,972.01, drawdown 0.03%
- Errors in the last 24 hours: 0

# Nightly review 2026-12-31

**Decision:** trend rule has fixed settings: nothing to tune

**Live permission:** withheld (latest backtest failed: return beats buy-and-hold)

## Paper experiment, day 8 of 21

- Account: $99,997.03 (-0.00% since the start), worst drawdown -0.00%
- Holding: all cash
- Time offline so far: 0.0 hours
- Test orders filled in the last 7 days: 24

- BTC/USD: $49,947.42, -7.8% from its 50-day average, -26.4% from its 100-day average, -26.7% from its 200-day average
- ETH/USD: $1,594.42, -1.0% from its 50-day average, -21.8% from its 100-day average, -21.6% from its 200-day average

| Same days, simulated | Return |
|---|---|
| Trend rule, BTC + ETH | +0.00% |
| Trend rule, BTC | +0.00% |
| Trend rule, ETH | +0.00% |
| Just holding BTC | +5.42% |
| Just holding ETH | +4.47% |

Trades in the last 7 days:

- 2026-12-25 04:00:20 UTC: sell 0.000507 BTC/USD at $49,309.64 (volatile: +0.00 -> +0.00)
- 2026-12-26 04:00:27 UTC: sell 0.015706 ETH/USD at $1,558.81 (volatile: +0.00 -> +0.00)

## Results

- 1d: -0.00%, worst drawdown -0.00%
- 7d: -0.00%, worst drawdown -0.00%
- 30d: -0.00%, worst drawdown -0.00%
- Orders in 24h: {'filled': 4, 'refused': 0, 'unknown': 0}
- Errors in 24h: 0
- Average slippage over 30 days: 4.0 bps on 35 fills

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

Unseen data only, 2021-01-01 to 2026-12-30, costs included.

| | System | Buy and hold |
|---|---|---|
| Return | +51.7% | +93.8% |
| Sharpe | 0.76 | 0.16 |
| Worst drawdown | -11.7% | -79.1% |

Trades: 348. Return at double costs: +43.5%.

Holding each: BTC/USD +71.7%, ETH/USD +115.9%. Average share invested: 13%.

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
| 1 | 2021-01-01 to 2021-12-31 | +17.6% | +228.3% | -6.3% | 59 |
| 2 | 2022-01-01 to 2022-12-31 | -5.5% | -66.7% | -5.7% | 33 |
| 3 | 2023-01-01 to 2023-12-31 | +15.6% | +107.6% | -7.0% | 70 |
| 4 | 2024-01-01 to 2024-12-30 | +14.5% | +70.3% | -9.7% | 75 |
| 5 | 2024-12-31 to 2025-12-30 | +3.2% | -8.7% | -8.0% | 73 |
| 6 | 2025-12-31 to 2026-12-30 | -0.2% | -45.1% | -6.2% | 38 |

## By regime

| Regime | Share of time | Log return |
|---|---|---|
| calm | 15% | +0.122 |
| ranging | 63% | +0.069 |
| volatile | 19% | +0.215 |
| crash | 3% | +0.010 |
