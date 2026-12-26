# Market insights

- **run_utc:** 2026-12-26 01:47
- **commit:** 5ba4619
- **as_of:** 2026-12-24
- **market:** SPY
- **regime_test_period:** 2015-01-02 -> 2026-12-24

## Today

Market regime (SPY) as of 2026-12-24: **Elevated** (confidence 67%, 33 trading days so far; stretches of this regime have lasted ~14 days on average).

Historically, 37% of Elevated days were still Elevated 21 trading days later.

**SPY**: volatility forecast for the next 5 days 15% (higher than 68% of the last 10 years). In past Elevated periods (670 days in 37 separate episodes since 2015), the next 21 days averaged +2.2%, were up 79% of the time, and fell more than 5% 8% of the time; the worst 10% of 5-day moves were below -3.0%.

**XIU.TO**: volatility forecast for the next 5 days 13% (higher than 73% of the last 10 years). In past Elevated periods (660 days in 37 separate episodes since 2015), the next 21 days averaged +1.8%, were up 73% of the time, and fell more than 5% 4% of the time; the worst 10% of 5-day moves were below -2.3%.

**QQQ**: volatility forecast for the next 5 days 20% (higher than 63% of the last 10 years). In past Elevated periods (670 days in 37 separate episodes since 2015), the next 21 days averaged +3.0%, were up 77% of the time, and fell more than 5% 10% of the time; the worst 10% of 5-day moves were below -3.6%.

**XEQT.TO**: volatility forecast for the next 5 days 12% (higher than 62% of the last 10 years). In past Elevated periods (447 days in 37 separate episodes since 2015), the next 21 days averaged +1.4%, were up 73% of the time, and fell more than 5% 7% of the time; the worst 10% of 5-day moves were below -2.5%.

How much evidence: overlapping 21-day windows are not independent, so the episode count, not the day count, is closer to the real sample size. Treat regime statistics built on few episodes as rough.

## What followed each regime (SPY, out-of-sample labels)

| | days | episodes | share | avg_run_days | fwd21_mean | fwd21_median | p_up_21d | p_drop5_21d | fwd21_vol | q10_5d | p_drop3_5d |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Calm | 974 | 55 | 32.3% | 12 | 0.4% | 1.0% | 64.0% | 5.1% | 11.6% | -1.5% | 2.7% |
| Normal | 1010 | 64 | 33.5% | 10 | 0.8% | 1.4% | 65.0% | 8.2% | 13.7% | -2.1% | 5.5% |
| Elevated | 670 | 37 | 22.2% | 14 | 2.2% | 3.0% | 78.6% | 7.7% | 17.2% | -3.0% | 9.9% |
| Stressed | 359 | 9 | 11.9% | 36 | 2.3% | 3.3% | 66.3% | 14.2% | 22.9% | -3.3% | 12.5% |

## Regime profiles (latest fit)

| | typical_vol | typical_3m_return | typical_drawdown |
|---|---|---|---|
| Calm | 9.4% | +6.4% | -0.4% |
| Normal | 11.7% | +4.9% | -2.8% |
| Elevated | 20.6% | +0.9% | -7.3% |
| Stressed | 28.3% | -5.8% | -16.0% |

## Chance of being in each regime 21 trading days later

| | Calm | Normal | Elevated | Stressed |
|---|---|---|---|---|
| Calm | 55% | 35% | 9% | 2% |
| Normal | 32% | 41% | 26% | 1% |
| Elevated | 16% | 35% | 37% | 12% |
| Stressed | 4% | 2% | 24% | 71% |

## Config

```json
{
  "tickers": [
    "SPY",
    "QQQ",
    "XIU.TO",
    "XEQT.TO"
  ],
  "start": "2005-01-01",
  "data_dir": "data",
  "results_dir": "results",
  "window": 64,
  "test_start_year": 2015,
  "retrain_freq": "M",
  "train_years": 10,
  "min_train_years": 5,
  "val_frac": 0.2,
  "embargo_days": 1,
  "channels": 32,
  "levels": 5,
  "kernel_size": 3,
  "dropout": 0.2,
  "epochs": 40,
  "patience": 6,
  "batch_size": 256,
  "lr": 0.001,
  "weight_decay": 0.0001,
  "seed": 42,
  "target_vol": 0.1,
  "vol_span": 20,
  "signal_sd": 2.0,
  "min_signal_scale": 0.02,
  "tau": 0.25,
  "w_min": 0.0,
  "w_max": 1.0,
  "cost_bps": 5.0
}
```
