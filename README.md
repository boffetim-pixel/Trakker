# TTC tracker

A phone-friendly tracker for a public proxy of the TradeTravelChill / BTMM-style M and W method, run as one system:

1. **Direction:** the 1D and 4h must agree (close and 13 EMA vs the 50 EMA).
2. **Setup:** a matching 1h W or M must be live or freshly confirmed.
3. **Trigger:** a 15m W or M confirms, with a volume spike on the second leg.
4. **Weekend rules:** no new trades from Friday's New York close until Monday 00:00 UTC; open trades close at Friday's close.

Open it at **https://boffetim-pixel.github.io/trakker/**. On a phone, use Share → Add to Home Screen.

Market data comes straight from Binance USDⓈ-M futures in your browser. Binance refuses US IP addresses. Candles are cached on the device. Nothing is sent anywhere else.

This is not TradeTravelChill's proprietary TBD system, and nothing here is financial advice. Simulated results are hypothetical and include fees, slippage and funding.
