# 🔮 Crypto Token Predictor

Production-grade ML crypto screening system using LightGBM ensemble with 40+ features.

## Quick Start

```bash
./setup.sh          # Install dependencies
./run.sh --scan     # Run full scan (takes ~5-10 min)
./run.sh --dash     # Open dashboard
```

## Architecture

### Backend (`predictor.py`)
- **Data Sources:** CoinGecko (top 200 tokens), Binance (funding, OI), Alternative.me (Fear & Greed)
- **Features (40+):** RSI, MACD, Bollinger, ATR, ADX, EMA crossovers, MFI, VWAP, BTC correlation/beta, funding rate z-scores, volume ratios, realized volatility
- **Model:** 5-seed LightGBM ensemble with cross-sectional z-score normalization
- **Scoring:** Composite 0-100 (50% ML + 20% Momentum + 15% Volume + 15% Risk-adjusted)

### Frontend (`dashboard.html`)
- Standalone HTML file — no build step, no server needed
- Dark neon crypto aesthetic with glassmorphism
- Loads from `data/predictions.json` (falls back to embedded sample data)

## Commands

| Command | Description |
|---------|-------------|
| `python predictor.py --scan` | Full scan: fetch data, compute features, train, predict |
| `python predictor.py --train` | Retrain model |
| `python predictor.py --backtest` | Walk-forward backtest |

## Output

`data/predictions.json` contains:
- Top 5 tokens for 1-week and 1-month horizons
- Score breakdowns (ML, momentum, volume, risk)
- Feature importance (SHAP-based)
- Sector scores
- Market regime & Fear/Greed index
- Backtest statistics

## Disclaimer

This is for educational/research purposes only. Not financial advice. Past performance does not guarantee future results.
