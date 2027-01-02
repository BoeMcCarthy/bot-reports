- Uploaded: 2027-01-02 03:17 UTC
- Bot service: active
- Last check-in: 2027-01-02 03:16 UTC
- Account now: $99,779.80, drawdown 0.22%
- Errors in the last 24 hours: 0

# Nightly review 2027-01-02

**Decision:** trend rule has fixed settings: nothing to tune

**Live permission:** withheld (latest backtest failed: return beats buy-and-hold)

## Paper experiment, day 10 of 21

- Account: $99,779.80 (-0.22% since the start), worst drawdown -0.22%
- Holding: all cash
- Time offline so far: 0.0 hours
- Test orders filled in the last 7 days: 26

- BTC/USD: $47,316.95, -11.1% from its 50-day average, -29.5% from its 100-day average, -30.4% from its 200-day average
- ETH/USD: $1,548.36, -2.8% from its 50-day average, -23.2% from its 100-day average, -23.9% from its 200-day average

| Same days, simulated | Return |
|---|---|
| Trend rule, BTC + ETH | -0.20% |
| Trend rule, BTC | +0.00% |
| Trend rule, ETH | -0.41% |
| Just holding BTC | -0.14% |
| Just holding ETH | +1.45% |

Trades in the last 7 days:

- 2026-12-26 04:00:27 UTC: sell 0.015706 ETH/USD at $1,558.81 (volatile: +0.00 -> +0.00)
- 2026-12-31 04:00:28 UTC: buy 2.026903 ETH/USD at $1,645.45 (ranging: +0.00 -> +0.03)
- 2027-01-02 00:00:10 UTC: sell 2.021836 ETH/USD at $1,546.22 (ranging: +0.03 -> +0.00)

## Results

- 1d: -0.12%, worst drawdown -0.17%
- 7d: -0.22%, worst drawdown -0.22%
- 30d: -0.22%, worst drawdown -0.22%
- Orders in 24h: {'filled': 5, 'refused': 0, 'unknown': 0}
- Errors in 24h: 0
- Average slippage over 30 days: 4.2 bps on 43 fills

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

Unseen data only, 2021-01-03 to 2027-01-01, costs included.

| | System | Buy and hold |
|---|---|---|
| Return | +48.8% | +72.9% |
| Sharpe | 0.73 | 0.14 |
| Worst drawdown | -11.7% | -79.2% |

Trades: 348. Return at double costs: +40.9%.

Holding each: BTC/USD +46.4%, ETH/USD +99.3%. Average share invested: 13%.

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
| 1 | 2021-01-03 to 2022-01-02 | +15.8% | +219.7% | -6.3% | 58 |
| 2 | 2022-01-03 to 2023-01-02 | -5.7% | -67.5% | -5.7% | 33 |
| 3 | 2023-01-03 to 2024-01-02 | +17.7% | +112.8% | -7.0% | 70 |
| 4 | 2024-01-03 to 2025-01-01 | +12.7% | +63.8% | -9.7% | 75 |
| 5 | 2025-01-02 to 2026-01-01 | +3.1% | -8.7% | -8.0% | 73 |
| 6 | 2026-01-02 to 2027-01-01 | -0.3% | -47.7% | -6.3% | 39 |

## By regime

| Regime | Share of time | Log return |
|---|---|---|
| calm | 15% | +0.106 |
| ranging | 63% | +0.072 |
| volatile | 19% | +0.210 |
| crash | 3% | +0.010 |
