# Strategy Alerts
**Last scan:** Friday January 01, 2027 at 01:30 AM  _(live re-scan; per-run snapshot unavailable)_

## Scan Summary

| | Count |
|---|---|
| Total signals (confidence ≥ 45) | 15 |
| 🟢 Bullish | 7 |
| 🔴 Bearish | 8 |
| 🔵 In cooldown (fired in last 6h) | 9 |
| 🟡 Available to fire (not in cooldown) | 6 |

_Note: without `last_scan.json` we cannot tell which signals fired on the most recent run vs. earlier in the cooldown window. Run `alert_system.py` to refresh the snapshot._

## All Active Signals

| Direction | Ticker | Strategy | Confidence | Win Rate | Max Drawdown | Status |
|---|---|---|---|---|---|---|
| 🟢 BULLISH | **CL=F** | ATR — Volatility Surge (Up) | 80.0 | 66.7% | -4.39% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **AERO-USD** | Keltner — Lower Channel Touch | 72.7 | 56.5% | -70.4% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **AERO-USD** | RSI Oversold | 71.6 | 60.4% | -56.68% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | Stochastic RSI Oversold | 50.9 | 57.0% | -41.6% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **AERO-USD** | Williams %R — Oversold | 49.4 | 44.9% | -94.25% | 🟡 Available |
| 🟢 BULLISH | **XBI** | Stochastic RSI Oversold | 47.8 | 60.7% | nan% | 🔵 In cooldown (≤6h) |
| 🟢 BULLISH | **GC=F** | Fisher Transform — Low Extreme | 46.9 | 59.3% | -13.25% | 🟡 Available |
| 🔴 BEARISH | **AERO-USD** | ATR — Volatility Surge (Down) | 72.7 | 54.5% | -45.01% | 🔵 In cooldown (≤6h) |
| 🔴 BEARISH | **GC=F** | TRIX — Bearish Cross | 72.4 | 64.3% | -10.26% | 🔵 In cooldown (≤6h) |
| 🔴 BEARISH | **CL=F** | Aroon — Strong Downtrend | 70.3 | 66.7% | -3.41% | 🔵 In cooldown (≤6h) |
| 🔴 BEARISH | **ADA-USD** | Vortex — Bearish | 61.0 | 45.9% | -29.23% | 🟡 Available |
| 🔴 BEARISH | **RKLB** | TRIX — Bearish Cross | 58.3 | 46.2% | -17.11% | 🔵 In cooldown (≤6h) |
| 🔴 BEARISH | **NEAR-USD** | ADX Strong Trend — Bearish | 58.3 | 58.3% | -69.02% | 🟡 Available |
| 🔴 BEARISH | **GC=F** | Williams %R — Overbought | 49.7 | 56.6% | -27.07% | 🟡 Available |
| 🔴 BEARISH | **GC=F** | ADX Strong Trend — Bearish | 48.8 | 59.2% | -41.42% | 🟡 Available |

---
*Not financial advice. Backtests use historical data.*