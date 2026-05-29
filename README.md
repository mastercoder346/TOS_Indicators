# AntiGravity ThinkorSwim Indicator Suite
## Professional Trading Indicators for Swing Trading

A comprehensive collection of **15 ThinkScript indicators, scanners, and watchlist columns** organized into 6 modules for the ThinkorSwim platform. Built for serious swing traders who follow CANSLIM, Minervini VCP, and options income strategies.

---

## 📦 Module Overview

| # | Module | Files | Purpose |
|---|--------|-------|---------|
| 01 | **CANSLIM** | 4 scripts + README | CANSLIM 7-factor scoring, Cup & Handle pattern detection, scanner, watchlist column |
| 02 | **VCP** | 4 scripts + README | Minervini Trend Template, Volatility Contraction Pattern, 2 scanners, watchlist column |
| 03 | **Support & Resistance** | 1 script + README | Auto-detected fractal S/R levels with break alerts |
| 04 | **Supply & Demand** | 1 script + README | ATR-based supply/demand zones as colored clouds |
| 05 | **Options** | 3 scripts + README | Covered Call & Cash-Secured Put screeners with IV Rank column |
| 06 | **Shared** | 2 scripts | Relative Strength Line and Market Direction indicators |

---

## 🚀 Quick Start Installation

### Step 1: Add Chart Studies
1. Open ThinkorSwim → **Charts** tab
2. Click **Studies** → **Edit Studies** (beaker icon)
3. Click **Create** (bottom left) → Name your study
4. Delete the default code → **Paste** the `.thinkscript` file contents
5. Click **OK** → Click **Apply**

### Step 2: Add Scanners
1. Go to **Scan** tab → **Stock Hacker**
2. Click **Add Study Filter** → **Custom**
3. Click the **pencil icon** to open the script editor
4. Paste the scanner `.thinkscript` contents
5. Set the scan to filter where **plot Scan** = **true**
6. Set universe (e.g., S&P 500, NASDAQ 100, or custom list)

### Step 3: Add Watchlist Columns
1. Open any **Watchlist**
2. Click the **gear icon** → **Customize**
3. Search for **"Custom"** → Add a new custom column
4. Click the **script icon** → Paste the column `.thinkscript` contents
5. Click **OK** → Column appears in watchlist

---

## 📊 Recommended Chart Layout

### Layout: "AntiGravity Swing Setup"
Use a 3-panel chart layout:

```
┌─────────────────────────────────────────────────────┐
│  UPPER PANEL (Price Chart)                          │
│  Studies (pick what fits your analysis):             │
│  ├── CANSLIM_Dashboard.thinkscript (labels only)    │
│  ├── CANSLIM_CupHandle_Pattern.thinkscript          │
│  ├── VCP_Dashboard.thinkscript (labels + MAs)       │
│  ├── SupportResistance_Auto.thinkscript             │
│  ├── SupplyDemand_Zones.thinkscript                 │
│  └── Options_CoveredCall_Screener.thinkscript (or CSP) │
├─────────────────────────────────────────────────────┤
│  LOWER PANEL 1: RelativeStrength_Line.thinkscript   │
├─────────────────────────────────────────────────────┤
│  LOWER PANEL 2: MarketDirection_Indicator.thinkscript│
└─────────────────────────────────────────────────────┘
```

> **Tip**: Don't load ALL upper studies simultaneously. Choose based on your current analysis:
> - **Finding breakouts**: VCP Dashboard + S/R + S/D Zones
> - **CANSLIM analysis**: CANSLIM Dashboard + Cup & Handle + RS Line
> - **Options screening**: CC or CSP Screener + S/R

---

## 📋 Complete File Reference

### 01_CANSLIM/
| File | Type | Description |
|------|------|-------------|
| `CANSLIM_Dashboard.thinkscript` | Upper Study | 7-factor CANSLIM scoring with colored labels |
| `CANSLIM_CupHandle_Pattern.thinkscript` | Upper Study | Cup & Handle pattern detection with visual annotations |
| `CANSLIM_Scanner.thinkscript` | Scanner | Find CANSLIM-qualified stocks near breakout |
| `CANSLIM_Score_Column.thinkscript` | Watchlist Column | 0-7 composite score with color gradient |

### 02_VCP/
| File | Type | Description |
|------|------|-------------|
| `VCP_Dashboard.thinkscript` | Upper Study | 8 Trend Template labels + contraction metrics + breakout detection |
| `VCP_TrendTemplate_Scanner.thinkscript` | Scanner | Find all stocks passing Minervini's Trend Template |
| `VCP_Contraction_Scanner.thinkscript` | Scanner | Trend Template + active volatility contraction |
| `VCP_Score_Column.thinkscript` | Watchlist Column | 0-10 VCP quality score |

### 03_SupportResistance/
| File | Type | Description |
|------|------|-------------|
| `SupportResistance_Auto.thinkscript` | Upper Study | 3 support + 3 resistance levels with swing markers |

### 04_SupplyDemand/
| File | Type | Description |
|------|------|-------------|
| `SupplyDemand_Zones.thinkscript` | Upper Study | Green demand / red supply zone clouds |

### 05_Options/
| File | Type | Description |
|------|------|-------------|
| `Options_CoveredCall_Screener.thinkscript` | Upper Study | CC candidate analysis with reasoning labels |
| `Options_CSP_Screener.thinkscript` | Upper Study | CSP candidate analysis with support integration |
| `Options_IVRank_Column.thinkscript` | Watchlist Column | IV Rank 0-100% with color coding |

### 06_Shared/
| File | Type | Description |
|------|------|-------------|
| `RelativeStrength_Line.thinkscript` | Lower Study | RS Line vs SPX with new high/low dots and cloud |
| `MarketDirection_Indicator.thinkscript` | Lower Study | Market health: SPX trend + VIX + RSI dashboard |

---

## 🎨 Visual Design

All indicators use a consistent professional color palette optimized for dark TOS backgrounds:

| Element | Color | Usage |
|---------|-------|-------|
| 🟢 Bullish/Pass | Bright Green | Positive signals, passing criteria |
| 🔴 Bearish/Fail | Coral Red | Negative signals, failing criteria |
| 🔵 Info/RS | Cyan | Informational, RS Line, 50 SMA |
| 🟡 Warning/Breakout | Gold | Breakouts, warnings, caution |
| 🟣 Special | Magenta | 200 SMA, handle zones, special markers |
| ⬜ Neutral | Light Gray | Unknown/unavailable data |

### Label Format
```
[Factor: ✓ Detail]     — passing criteria (green)
[Factor: ✗ Detail]     — failing criteria (red)
[Score: 7/10 ■■■■■■■□□□] — visual score bar
```

---

## 🔄 Recommended Workflow

### Swing Trade Discovery
```
1. Run VCP_TrendTemplate_Scanner → Get list of Stage 2 stocks
2. Add CANSLIM_Score_Column + VCP_Score_Column to watchlist
3. Sort by VCP Score (descending)
4. Open high-scoring charts with VCP_Dashboard + S/R + S/D Zones
5. Look for VCP breakout signals near support/demand zones
6. Use RelativeStrength_Line to confirm the stock is a leader
7. Check MarketDirection — only trade when market is bullish
```

### Options Income
```
1. Build a watchlist of stocks you'd want to own
2. Add Options_IVRank_Column — sort by highest IV Rank
3. For stocks in uptrend → Apply Options_CoveredCall_Screener
4. For stocks at support  → Apply Options_CSP_Screener
5. Follow the recommendation label for strike selection
6. Use TOS Option Hacker: DTE 30-45, Delta 0.20-0.30
```

---

## ⚠️ Known Limitations

1. **No Institutional Ownership**: ThinkScript cannot access institutional ownership data. CANSLIM "I" factor always shows ⚠. Use IBD/MarketSmith externally.
2. **No IBD RS Rating**: The RS Line is a proxy (stock/SPX ratio). It's directionally accurate but not the proprietary 1-99 IBD rating.
3. **Scanner Fundamentals**: Custom ThinkScript scanners CANNOT use fundamental functions. Add fundamental filters via Stock Hacker's built-in "Fundamental" category.
4. **Options Greeks**: Delta/Gamma/Theta functions are unreliable in custom studies. Use TOS's native option chain for Greeks.
5. **Cup & Handle Lookback**: The pattern detector uses a fixed lookback window. Adjust `cupLookback` for different chart timeframes.
6. **Supply/Demand Zones**: Tracking is limited to the 3 most recent zones per type to avoid chart clutter.

---

## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| "Error: cannot find function" | Ensure you're pasting into the ThinkScript editor (not Strategy) |
| Study loads slowly | Reduce chart history or increase aggregation period |
| Labels not showing | Check that `showLabels` input is set to **Yes** |
| Scanner returns no results | Broaden criteria (e.g., remove the SPX market condition) |
| IV Rank shows 0 | Stock may not have 252 bars of IV data (new listing or low options volume) |
| S/R lines at wrong levels | Adjust `pivotLength` input (higher = fewer, more significant levels) |
| Cloud colors too bright | TOS chart settings → Appearance → adjust opacity if supported |

---

## 📚 Further Reading

- **CANSLIM**: *How to Make Money in Stocks* by William O'Neil
- **VCP**: *Trade Like a Stock Market Wizard* by Mark Minervini
- **Supply/Demand**: *Supply and Demand Trading* by Frank Miller
- **Options Income**: *The Options Playbook* by Brian Overby

---

*AntiGravity Trading Suite v1.0 — Built for professional swing traders*
