# Bloomberg Terminal (React)

> Browser-based trading terminal with live candlestick charts, technical indicators, fundamentals, news sentiment, and analyst consensus — powered by the Anthropic Claude API.

![Stack](https://img.shields.io/badge/Stack-React%20%7C%20Claude%20API%20%7C%20Chart.js-informational)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Live%20Demo-brightgreen)

---

## Overview

A fully functional Bloomberg-style trading terminal built in React, designed to run entirely in the browser with no external data API key required. Market data, fundamentals, news, and analyst ratings are fetched in real time via the Claude API with web search.

Built as both a personal research tool and a showcase of AI-powered financial applications. The terminal replicates the core UX of professional trading platforms at zero infrastructure cost.

---

## Features

### Charts & Technical Analysis
- **Candlestick chart** — 90-day OHLCV data rendered on HTML5 Canvas
- **EMA overlays** — EMA20 and EMA50 plotted directly on price chart
- **RSI(14)** — Relative Strength Index with overbought/oversold zones
- **MACD(12,26,9)** — MACD line, signal line, and histogram

### Data Tabs
- **Fundamentals** — P/E ratio, EPS, market cap, revenue, margins
- **News** — Latest headlines with sentiment classification (bullish / bearish / neutral)
- **Analyst consensus** — Buy / Hold / Sell ratings aggregated from analyst coverage

### UX
- Bloomberg-inspired dark UI
- Ticker search with instant load
- Demo mode with procedurally generated data (no API key needed)
- Responsive layout

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (hooks) |
| Charts | Chart.js + custom Canvas renderer |
| Data layer | Anthropic Claude API with web search |
| Styling | CSS variables, dark theme |
| Hosting | GitHub Pages / Netlify |

---

## How It Works
```
User enters ticker (e.g. AAPL)
        │
        ▼
Claude API called with web_search tool
        │
        ├── Fetches OHLCV price data (90 days)
        ├── Fetches fundamentals (P/E, EPS, revenue...)
        ├── Fetches latest news + sentiment
        └── Fetches analyst consensus ratings
        │
        ▼
React renders:
  - Candlestick chart (Canvas)
  - EMA20 / EMA50 overlays
  - RSI panel
  - MACD panel
  - Fundamentals tab
  - News tab
  - Analyst tab
```

No Bloomberg subscription. No external API keys. Just Claude.

---

## Demo Mode

When no Claude API key is provided, the terminal runs in **demo mode**:
- Procedurally generated OHLCV data (realistic price simulation)
- Sample fundamentals and news
- Full UI available for exploration

To use live data, add your Anthropic API key in the settings panel.

---

## Setup

1. **Clone the repository**
```bash
   git clone https://github.com/rdgsc/bloomberg-terminal-react.git
   cd bloomberg-terminal-react
```

2. **Install dependencies**
```bash
   npm install
```

3. **Add your API key** (optional — demo mode works without it)
```bash
   # Create a .env file
   REACT_APP_ANTHROPIC_KEY=your_key_here
```

4. **Run locally**
```bash
   npm start
```

5. **Build for production**
```bash
   npm run build
```

---

## Screenshots

> Dark terminal UI with candlestick chart, RSI, MACD, and fundamentals panel.

---

## Repository Structure
```
bloomberg-terminal-react/
├── src/
│   ├── components/
│   │   ├── CandlestickChart.jsx    # Canvas-based OHLCV chart
│   │   ├── RSIPanel.jsx            # RSI(14) indicator
│   │   ├── MACDPanel.jsx           # MACD(12,26,9) indicator
│   │   ├── FundamentalsTab.jsx     # Company fundamentals
│   │   ├── NewsTab.jsx             # News + sentiment
│   │   └── AnalystTab.jsx          # Analyst consensus
│   ├── hooks/
│   │   └── useClaudeData.js        # Claude API data fetching
│   ├── utils/
│   │   └── demoData.js             # Procedural demo data generator
│   ├── App.jsx
│   └── index.js
├── public/
└── README.md
```

---

## Use Cases

- **Personal research** — quick fundamental + technical overview on any ticker
- **Portfolio showcase** — demonstrates AI-powered FinTech application development
- **Learning tool** — explore technical indicators on historical price data

---

## Roadmap

- [ ] Portfolio tracker (multi-ticker watchlist)
- [ ] Options chain viewer
- [ ] Earnings calendar
- [ ] Backtesting module for simple strategies
- [ ] Export to PDF report

---

## Disclaimer

This terminal is for informational and educational purposes only. It does not constitute financial advice. Data is fetched via AI web search and may not be accurate or complete. Always verify with official sources before making investment decisions.

---

## Author

**Rodolphe de Gouvion Saint-Cyr**
Finance & Management student — ESDES Lyon Business School
Founder of NEURAXIS (AI automation for SMEs)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/rodolphe-de-gouvion-saint-cyr-2660103b2)
[![NEURAXIS](https://img.shields.io/badge/Website-NEURAXIS-gold)](https://neuraxis.fr)
