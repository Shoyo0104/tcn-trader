# Market insights

- **run_utc:** 2026-12-10 09:58
- **commit:** e02a803
- **as_of:** 2026-12-09
- **market:** SPY
- **regime_test_period:** 2015-01-02 -> 2026-12-09

## Today

Market regime (SPY) as of 2026-12-09: **Elevated** (confidence 98%, 22 trading days so far; stretches of this regime have lasted ~13 days on average).

Historically, 36% of Elevated days were still Elevated 21 trading days later.

**SPY**: volatility forecast for the next 5 days 22% (higher than 85% of the last 10 years). In past Elevated periods (659 days in 37 separate episodes since 2015), the next 21 days averaged +2.3%, were up 79% of the time, and fell more than 5% 7% of the time; the worst 10% of 5-day moves were below -2.9%.

**XIU.TO**: volatility forecast for the next 5 days 16% (higher than 83% of the last 10 years). In past Elevated periods (649 days in 37 separate episodes since 2015), the next 21 days averaged +1.8%, were up 73% of the time, and fell more than 5% 4% of the time; the worst 10% of 5-day moves were below -2.3%.

**QQQ**: volatility forecast for the next 5 days 28% (higher than 82% of the last 10 years). In past Elevated periods (659 days in 37 separate episodes since 2015), the next 21 days averaged +3.1%, were up 77% of the time, and fell more than 5% 10% of the time; the worst 10% of 5-day moves were below -3.6%.

**XEQT.TO**: volatility forecast for the next 5 days 17% (higher than 82% of the last 10 years). In past Elevated periods (436 days in 37 separate episodes since 2015), the next 21 days averaged +1.4%, were up 73% of the time, and fell more than 5% 7% of the time; the worst 10% of 5-day moves were below -2.4%.

How much evidence: overlapping 21-day windows are not independent, so the episode count, not the day count, is closer to the real sample size. Treat regime statistics built on few episodes as rough.

## What followed each regime (SPY, out-of-sample labels)

| | days | episodes | share | avg_run_days | fwd21_mean | fwd21_median | p_up_21d | p_drop5_21d | fwd21_vol | q10_5d | p_drop3_5d |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Calm | 983 | 54 | 32.7% | 12 | 0.4% | 1.0% | 64.3% | 5.1% | 11.5% | -1.5% | 2.6% |
| Normal | 1001 | 63 | 33.3% | 10 | 0.8% | 1.4% | 64.8% | 8.1% | 13.7% | -2.1% | 5.6% |
| Elevated | 659 | 37 | 22.0% | 13 | 2.3% | 3.0% | 79.1% | 7.3% | 17.1% | -2.9% | 9.3% |
| Stressed | 359 | 9 | 12.0% | 36 | 2.3% | 3.3% | 66.3% | 14.2% | 22.9% | -3.3% | 12.5% |

## Regime profiles (latest fit)

| | typical_vol | typical_3m_return | typical_drawdown |
|---|---|---|---|
| Calm | 9.4% | +6.4% | -0.4% |
| Normal | 11.5% | +5.1% | -2.7% |
| Elevated | 20.1% | +1.2% | -6.6% |
| Stressed | 27.4% | -5.3% | -15.6% |

## Chance of being in each regime 21 trading days later

| | Calm | Normal | Elevated | Stressed |
|---|---|---|---|---|
| Calm | 56% | 34% | 9% | 2% |
| Normal | 31% | 42% | 26% | 1% |
| Elevated | 17% | 35% | 36% | 12% |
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
