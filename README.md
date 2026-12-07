# Freqtrade Strategies: research fork

A working fork of [freqtrade/freqtrade-strategies](https://github.com/freqtrade/freqtrade-strategies), the community strategy collection for the [Freqtrade](https://www.freqtrade.io/) crypto trading bot. On top of the upstream collection I added a desktop backtesting GUI, a set of market-regime strategies, hyperopt runs, and a one-command Docker deployment.

> Research and education only. Nothing here is financial advice, and backtest results do not predict live results.

## What I added

### Backtest GUI (`backtest_gui.py`, `run_gui.py`)

A Tkinter front end for running backtests without the command line. You pick a strategy (found automatically in `user_data/strategies/`), a config file, a timeframe and a date range, with presets for the last 7, 30 or 90 days or the last year. The GUI runs `freqtrade backtesting`, shows progress and saves the results. See [GUI_README.md](GUI_README.md).

```bash
pip install freqtrade
python run_gui.py
```

### Strategies

All of these live in `user_data/strategies/`.

| Group | Strategies | Idea |
|---|---|---|
| Market-regime filtering | `SmoothOperator_Optimized`, `_v2`, `_Final` | Upstream SmoothOperator, rebuilt to trade only in bear or sideways markets, with hyperopt-tuned ROI, stop-loss and entry/exit thresholds |
| Bear-market | `BearMarketRSI`, `BearMarketPatterns`, `BearMarketHybrid`, `PatternRecognition_BearMarket*` | RSI and candlestick-pattern entries gated on a detected downtrend |
| Scalping | `ScalpingSimple`, `ScalpingUltraFast`, `ScalpingMARibbon`, `HighFreqMAPullback` | 1-minute strategies built on moving-average crossovers, ribbons and pullbacks |
| Multi-timeframe | `ElliotV5_SMA` (+ hyperopt params) | Elliott-wave oscillator on 5m, with a 1h informative trend filter |
| Switching | `CryptoKMLMSwitcher_Advanced` | A port of a stock-market "KMLM switcher" to crypto: RSI on the major pairs decides between defensive (stable) and aggressive (volatile) pairs |
| Other | `DipBuyingStrategy`, `SimpleTestStrategy`, `PatternRecognition_Debug` | Dip buying, plus scaffolding for testing the pipeline |

I also brought several upstream strategies from `berlinguyinca/` up to date:

- `Supertrend`: fixed NumPy compatibility.
- `Bandtastic`: reduced its startup-candle requirement.
- Quickie, ReinforcedQuickie, CMCWinner, MACDStrategy, SmoothOperator and SmoothScalp: copied to the top level so the GUI and the deploy script can use them.

[STRATEGY_GUIDE.md](STRATEGY_GUIDE.md) has my notes on the optimization runs.

### Deployment (`deploy.sh`)

A script that installs Docker if it is missing and builds a `freqtrade-production/` folder containing:

- the chosen strategy and config;
- a `docker-compose.yml`;
- `monitor.sh` and `backup.sh` helpers.

Add your exchange keys to `freqtrade-production/config.json`, then run `docker-compose up -d`. [DEPLOYMENT_GUIDE_COMPLETE.md](DEPLOYMENT_GUIDE_COMPLETE.md) covers local, VPS and cloud setups. Start in dry-run mode.

### Demo (`demo_backtest.py`)

A self-contained example that needs neither Freqtrade nor exchange data. It generates synthetic price data, runs a simple indicator strategy over it and plots the trades.

## Running a backtest from the command line

```bash
freqtrade download-data --exchange binance --pairs BTC/USDT --timeframes 5m 1h --timerange 20240101-
freqtrade backtesting --config config_example.json \
  --strategy SmoothOperator_Optimized_Final --timerange 20240101-20240131
```

`config_example.json` has dry-run on and placeholder keys. Copy it to `config.json` (which git ignores) before adding anything real.

## Upstream collection

Everything else in `user_data/strategies/` comes from the upstream repository. That includes `Strategy001`–`005`, `berlinguyinca/`, `futures/`, `lookahead_bias/` and the rest. Credit belongs to the Freqtrade community; see the [upstream README](https://github.com/freqtrade/freqtrade-strategies#readme) for how those strategies are meant to be used.

## License

GPL-3.0, the same as upstream. See [LICENSE](LICENSE).
