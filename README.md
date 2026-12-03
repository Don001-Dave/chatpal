# Chatpal
A personal ai generated trading website 

# ChartPal

A TradingView-style charting app that runs in your browser. Crypto, stocks, forex, commodities and indices on one chart, with drawing tools, indicators and bar replay. It's a single `index.html` file, so there's nothing to install and no server to run.

**Live demo:** https://don001-dave.github.io/chartpal/

## Features

- **Markets:** every Binance crypto pair, 200+ stocks, ETFs and world indices, 87 forex pairs plus any pair of 156 world currencies, commodities and futures. Live search finds any other ticker on the market.
- **Chart:** candles, bars, line, area, hollow and Heikin Ashi. Drag the chart in any direction. Drag the price axis to stretch it, and double-tap to reset it. Timeframes from 1 minute to 1 month, with a range bar (1D, 5D, 1M and more).
- **Drawing tools:** trend line, ray, horizontal and vertical line, rectangle, Fibonacci, text, measure, arrows, and long/short position. There is a draggable favorites bar, a property bar for color, width, style and extend, and resize handles. Each drawing has a settings page, an object tree and a ⋯ menu.
- **Indicators:** moving averages, RSI, MACD, Bollinger Bands, volume and more.
- **Bar replay:** pick a start point and play the market forward candle by candle. It works on every timeframe.
- **Extras:** watchlist, screener, heatmap, news, alerts, paper trading, dark and light themes, screenshot export.
- **Mobile-first:** a TradingView-like phone layout with a bottom tab bar, bottom chart bar and bottom sheets.

## Run it

Open `index.html` in any modern browser. To host it for free on GitHub Pages:

1. Upload `index.html` to a public repo.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. Open `https://<your-username>.github.io/<repo-name>/`.

## Data sources

Prices come straight from free public feeds in your browser: Binance for crypto, and Yahoo Finance and similar feeds for stocks, forex and commodities. Free feeds can be delayed or rate-limited. If a feed is unreachable, the chart shows clearly labelled demo data instead.

## Built with

- [Lightweight Charts](https://github.com/tradingview/lightweight-charts) by TradingView for the chart engine
- [Bootstrap Icons](https://icons.getbootstrap.com/) for the icons
- Plain HTML, CSS and JavaScript, with no framework and no build step needed to run

## Disclaimer

ChartPal is a learning project and is not affiliated with or endorsed by TradingView. It is not financial advice. Data may be delayed or inaccurate, and paper trading uses fake money. Don't make real trading decisions based on it.

## Author

Built by David ([@Don001-Dave](https://github.com/Don001-Dave)).
