GOLD & MARKET PRO — FREE MVP

Files:
- index.html: app interface and TradingView chart widget
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline app-shell cache

Run:
1. Keep all 3 files in the same folder.
2. For local preview, open index.html in a modern browser. The chart needs internet.
3. To install as an app, publish the folder to an HTTPS static host (for example GitHub Pages), then open the URL:
   - Android Chrome: menu > Install app / Add to Home screen
   - iPhone Safari: Share > Add to Home Screen
   - Computer Chrome/Edge: install icon in address bar or menu > Install

Current features:
- TradingView Advanced Chart embed, starting at OANDA:XAUUSD, 15m
- Symbol selector with several market symbols
- CSV-based sample backtester for a basic moving-average crossover
- Local browser processing for uploaded CSV (not uploaded to a server)

Important limits:
- This is an independent MVP, not a 100% TradingView clone.
- TradingView chart widget is provided by TradingView and requires internet.
- Widget functionality/data availability depends on TradingView; this does not include TradingView account sync, premium indicators, broker trading, or guaranteed real-time data.
- Backtest is educational and simplified: long-only MA crossover, no spread, commission, slippage, swap, or intrabar execution model.
- Sample data is synthetic and only for testing the app UI.
- No cloud login/sync yet. Do not store passwords or API keys in this app.
