# TTC tracker

A phone-friendly tracker for a public proxy of the TradeTravelChill / BTMM-style M and W method, run as one system:

1. **Direction:** the 1D and 4h must agree (close and 13 EMA vs the 50 EMA).
2. **Setup:** a matching 1h W or M must be live or freshly confirmed.
3. **Trigger:** a 15m W or M confirms, with a volume spike on the second leg.
4. **Weekend rules:** no new trades from Friday's New York close until Monday 00:00 UTC; open trades close at Friday's close.

Open it at **https://boffetim-pixel.github.io/Trakker/**. On a phone, use Share → Add to Home Screen.

Market data comes straight from Binance USDⓈ-M futures in your browser. Binance refuses US IP addresses. Candles are cached on the device. Nothing is sent anywhere else.

## Rule sets

- **TBD swing** (default, closest to her method): 1D and 4h agree → 4h M/W setup → 1h M/W trigger with a volume spike and delta divergence on the second leg, UK/US sessions only, target at the next liquidity level (last week's, yesterday's or the Asia session's high/low, or the 200/800 EMA). On Binance BTC perpetuals, Dec 2021 to Dec 2026: 56 trades, +0.24R per trade, positive every year 2022–2026, 9.5% max drawdown. Not proven: few trades, and some switches were chosen after seeing the data.
- **Validated** (15m): chosen on Bitstamp spot data. On Binance futures it was about break-even in 2021–23 and lost in 2024 to May 2026.
- **TBD position**: 4h trigger under a 1D setup, held for weeks. Too few trades to judge.

**Long term (Now tab):** a spot cycle layer. Hold BTC while the weekly candle closes above the weekly 50 EMA, cash otherwise, with an optional crash-buy add-on (half a position on a daily W after a 50% fall, 20% stop). On Binance spot 2018 to Dec 2026, including 0.1% fees and 0.05% slippage: $1,000 → about $12,400 against $3,500 for holding, worst drawdown −53% against −81%.

All backtests include fees, slippage and, for futures, real funding.

Two frozen paper accounts run side by side: *Validated v1* from 10 Dec 2026 and *TBD swing v1* from 13 Dec 2026. The Analysis tab also has a cycle-bottom monitor (daily drop levels, drawdown, hash ribbons from mempool.space), which is a checklist, not a trade rule.

This is not TradeTravelChill's proprietary TBD system, and nothing here is financial advice. Simulated results are hypothetical and include fees, slippage and funding.
