# TradingView EMA-RSI Strategy

Pine Script strategy for automated EMA-based long and short trading on TradingView, with an RSI cross filter for trade confirmation and webhook-based broker integration.

## Strategies

| Strategy | Entry Signal | RSI Filter | Exit Signal |
|----------|-------------|------------|-------------|
| **Long** | Price closes above 90 EMA | Fast RSI (10) > Slow RSI (40) | Price crosses below 10 EMA |
| **Short** | Price closes below 50 EMA | Fast RSI (10) < Slow RSI (40) | Price crosses above 15 EMA |

> Both strategies are combined in a single script (`ema_rsi_strategy.pine`). Long and short trading can be enabled/disabled independently via settings.

## Quick Start

1. Open TradingView and go to your chart (default: EUR/USD)
2. Open **Pine Editor**, paste the script, and click **Add to Chart**
3. Click the gear icon ⚙️ on the strategy to configure settings
4. Adjust EMA periods, RSI periods, date range, and enable/disable long or short trades

## Automated Trading

To connect to a broker, set up TradingView alerts:

- Right-click the chart → **Add Alert**
- Select your strategy and signal type (long/short entry or exit)
- Add a **Webhook URL** pointing to your broker endpoint

Supported brokers: 3Commas, Alertatron, PineConnector (MT4/MT5), Autoview, TradingView Paper Trading.

## Key Behaviors

- **One trade at a time** — no overlapping positions (`pyramiding=0`)
- **RSI filter** — entries only when Fast RSI and Slow RSI are aligned (optional, can be disabled)
- **No stop loss** by default — exits are EMA-crossover only
- **Signals during open trades** are ignored
- **Position sizing** defaults to 100% of equity (adjustable)

## Visual Indicators

- Blue line — long entry EMA
- Orange line — long exit EMA
- Purple line — short entry EMA
- Yellow line — short exit EMA
- Green background — long position open
- Red background — short position open
- BUY / SELL / SHORT / COVER labels on signals
- Info panel (top-right) — live status, EMA values, RSI readings, filter state

## Customization

All parameters are adjustable via the settings panel — no code editing needed:

- **EMA periods** — tune entry/exit levels for each direction independently
- **RSI periods** — adjust Fast (default 10) and Slow (default 40) RSI
- **RSI filter toggle** — enable or disable the RSI confirmation requirement
- **Long / Short toggles** — run one or both directions
- **Date range** — limit the active trading window
- **Timeframe** — designed for Daily, but works on 1H, 4H, Weekly, etc.

## Backtesting

Use TradingView's built-in **Strategy Tester** tab to review:
- Total trades & win rate
- Profit factor
- Max drawdown
