# 06_Shared — Foundational Indicators
## Relative Strength Line & Market Direction

These two indicators provide foundational data used across the entire AntiGravity suite. They should be added as **lower studies** on every chart layout.

---

## RelativeStrength_Line.thinkscript

### What It Does
Plots a stock's price performance relative to a benchmark index (default: SPX). A rising RS Line means the stock is **outperforming** the market — a critical requirement in CANSLIM ("L" factor) and Minervini's methodology.

### Visual Elements
| Element | Description | Color |
|---------|-------------|-------|
| **RS Line** | `close / close(SPX)` normalized to 100 | Cyan, weight 2 |
| **RS EMA** | 21-period EMA of the RS Line | Gold, dashed |
| **New High Dots** | Dots when RS Line hits 252-bar high | Green |
| **New Low Dots** | Dots when RS Line hits 252-bar low | Red |
| **Cloud Fill** | Between RS Line and EMA | Green (above) / Red (below) |

### Labels
- `RS: ▲ Leading SPX` / `RS: ▼ Lagging SPX` — direction
- `RS > EMA ✓` / `RS < EMA ✗` — momentum
- `RS NEW HIGH ★` — when RS Line is at 52-week high (strong signal!)

### Inputs
| Parameter | Default | Description |
|-----------|---------|-------------|
| `benchmark` | "SPX" | Comparison index |
| `emaLength` | 21 | EMA smoothing period |
| `lookbackPeriod` | 252 | Bars for new high/low detection |
| `showLabels` | yes | Toggle labels |
| `showCloud` | yes | Toggle cloud fill |

### Installation
1. **Charts** → **Studies** → **Edit Studies**
2. **Create** → Name: "RS Line"
3. Paste the contents of `RelativeStrength_Line.thinkscript`
4. Click **OK** → Study appears in the lower panel

### Trading Tips
- **Buy leaders**: Only consider stocks where the RS Line is above its EMA and rising
- **RS New High before Price New High**: This is one of the most powerful bullish signals — the stock is leading the market before its own breakout
- **Avoid laggards**: If RS Line is below EMA and falling, the stock is underperforming — skip it

---

## MarketDirection_Indicator.thinkscript

### What It Does
Provides a comprehensive market health dashboard — the "M" in CANSLIM. Shows whether the overall market environment is favorable for trading. **Never fight the market trend.**

### Visual Elements
| Element | Description | Color |
|---------|-------------|-------|
| **SPX RSI Line** | RSI(14) of SPX | Green (≥50) / Red (<50) |
| **Overbought Line** | Reference at 70 | Red, dashed |
| **Neutral Line** | Reference at 50 | Gray, dashed |
| **Oversold Line** | Reference at 30 | Green, dashed |
| **Cloud Zones** | 50-70 zone, 30-50 zone | Green / Red |

### Labels
| Label | Values | Colors |
|-------|--------|--------|
| Market Status | `BULLISH` / `CAUTIOUS` / `BEARISH` | Green / Yellow / Red |
| SPX vs 50d | `SPX > 50d ✓` / `SPX < 50d ✗` | Green / Red |
| SPX vs 200d | `SPX > 200d ✓` / `SPX < 200d ✗` | Green / Red |
| VIX Level | `Low` / `Normal` / `Elevated` / `Fear` | Green / Cyan / Yellow / Red |
| RSI | `Overbought` / `Neutral` / `Oversold` | Red / Gray / Green |

### Market Conditions
| Status | Criteria | Action |
|--------|----------|--------|
| 🟢 **BULLISH** | SPX > 50 SMA AND SPX > 200 SMA | Full position sizing, take breakout trades |
| 🟡 **CAUTIOUS** | SPX > 200 SMA but < 50 SMA | Reduce position size, be selective |
| 🔴 **BEARISH** | SPX < 200 SMA | Avoid new longs, consider hedging or sitting in cash |

### Inputs
| Parameter | Default | Description |
|-----------|---------|-------------|
| `marketIndex` | "SPX" | Market index to track |
| `vixSymbol` | "VIX" | Volatility index |
| `showLabels` | yes | Toggle labels |

### Installation
Same as RS Line — add as a lower study.

### Trading Tips
- **Only go long when Market Status is BULLISH** — this single rule avoids most drawdowns
- **VIX spikes** (>30): Market is in fear mode. Wait for VIX to decline before entering new positions
- **RSI Oversold on SPX**: Can be a swing buying opportunity IF the 200 SMA is still holding
- **Distribution days**: When SPX drops on high volume while RSI is declining, reduce exposure

---

## Cross-Module Integration

These shared indicators are referenced by other modules:
- **CANSLIM Dashboard**: Uses the "M" factor logic identical to MarketDirection
- **CANSLIM Dashboard**: Uses RS Line logic identical to RelativeStrength for the "L" factor
- **VCP Dashboard**: Checks RS Line above MA for Trend Template criterion #8
- **Options Screeners**: Use RS Line for relative strength scoring

---

*Both indicators work on any stock chart and automatically reference external symbols (SPX, VIX).*
