# Strategy Alerts
**Last scan:** Wednesday December 30, 2026 at 01:44 AM  _(live re-scan; per-run snapshot unavailable)_

## Scan Summary

| | Count |
|---|---|
| Total signals (confidence ≥ 45) | 11 |
| 🟢 Bullish | 8 |
| 🔴 Bearish | 3 |
| 🔵 In cooldown (fired in last 6h) | 7 |
| 🟡 Available to fire (not in cooldown) | 4 |

_Note: without `last_scan.json` we cannot tell which signals fired on the most recent run vs. earlier in the cooldown window. Run `alert_system.py` to refresh the snapshot._

## All Active Signals

| Direction | Ticker | Strategy | Confidence | Win Rate | Max Drawdown | Status |
|---|---|---|---|---|---|---|
| 🟢 BULLISH | **AERO-USD** | Keltner — Lower Channel Touch | 73.0 | 56.5% | -70.4% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **AERO-USD** | RSI Oversold | 72.0 | 60.0% | -62.45% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | CCI — Extreme Oversold | 69.4 | 62.6% | -42.77% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | VWAP Deviation — Oversold | 67.1 | 65.8% | -16.11% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | Stochastic RSI Oversold | 51.0 | 57.1% | -41.6% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **AERO-USD** | Williams %R — Oversold | 51.0 | 45.5% | -94.25% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | Stochastic (Full) — Oversold | 48.5 | 60.6% | -32.82% | 🟡 Available |
| 🟢 BULLISH | **GC=F** | Williams %R — Oversold | 46.6 | 63.4% | -44.93% | 🟡 Available |
| 🔴 BEARISH | **AERO-USD** | ATR — Volatility Surge (Down) | 72.7 | 54.5% | -45.01% | 🔵 In cooldown (≤6h) |
| 🔴 BEARISH | **AERO-USD** | SMA 30 — Bearish Loss | 49.5 | 50.0% | -59.9% | 🟡 Available |
| 🔴 BEARISH | **IWM** | Stochastic RSI Overbought | 48.9 | 54.2% | -28.19% | 🟡 Available |

---
*Not financial advice. Backtests use historical data.*