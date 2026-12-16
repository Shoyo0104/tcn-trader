# Market insights

- **run_utc:** 2026-12-16 09:38
- **commit:** 1b2438c
- **as_of:** 2026-12-14
- **market:** SPY
- **regime_test_period:** 2015-01-02 -> 2026-12-14

## Today

Market regime (SPY) as of 2026-12-14: **Elevated** (confidence 98%, 25 trading days so far; stretches of this regime have lasted ~14 days on average).

Historically, 36% of Elevated days were still Elevated 21 trading days later.

**SPY**: volatility forecast for the next 5 days 27% (higher than 92% of the last 10 years). In past Elevated periods (662 days in 37 separate episodes since 2015), the next 21 days averaged +2.2%, were up 79% of the time, and fell more than 5% 8% of the time; the worst 10% of 5-day moves were below -3.0%.

**XIU.TO**: volatility forecast for the next 5 days 18% (higher than 89% of the last 10 years). In past Elevated periods (652 days in 37 separate episodes since 2015), the next 21 days averaged +1.8%, were up 73% of the time, and fell more than 5% 4% of the time; the worst 10% of 5-day moves were below -2.3%.

**QQQ**: volatility forecast for the next 5 days 36% (higher than 91% of the last 10 years). In past Elevated periods (662 days in 37 separate episodes since 2015), the next 21 days averaged +3.0%, were up 77% of the time, and fell more than 5% 11% of the time; the worst 10% of 5-day moves were below -3.6%.

**XEQT.TO**: volatility forecast for the next 5 days 21% (higher than 92% of the last 10 years). In past Elevated periods (439 days in 37 separate episodes since 2015), the next 21 days averaged +1.4%, were up 73% of the time, and fell more than 5% 8% of the time; the worst 10% of 5-day moves were below -2.4%.

How much evidence: overlapping 21-day windows are not independent, so the episode count, not the day count, is closer to the real sample size. Treat regime statistics built on few episodes as rough.

## What followed each regime (SPY, out-of-sample labels)

| | days | episodes | share | avg_run_days | fwd21_mean | fwd21_median | p_up_21d | p_drop5_21d | fwd21_vol | q10_5d | p_drop3_5d |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Calm | 983 | 54 | 32.7% | 12 | 0.4% | 1.0% | 64.3% | 5.1% | 11.5% | -1.5% | 2.6% |
| Normal | 1001 | 63 | 33.3% | 10 | 0.8% | 1.4% | 64.8% | 8.1% | 13.7% | -2.1% | 5.6% |
| Elevated | 662 | 37 | 22.0% | 14 | 2.2% | 3.0% | 78.7% | 7.8% | 17.1% | -3.0% | 9.7% |
| Stressed | 359 | 9 | 11.9% | 36 | 2.3% | 3.3% | 66.3% | 14.2% | 22.9% | -3.3% | 12.5% |

## Regime profiles (latest fit)

| | typical_vol | typical_3m_return | typical_drawdown |
|---|---|---|---|
| Calm | 9.4% | +6.4% | -0.4% |
| Normal | 11.6% | +5.1% | -2.8% |
| Elevated | 20.3% | +1.1% | -6.9% |
| Stressed | 27.8% | -5.5% | -15.8% |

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
