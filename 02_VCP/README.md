# 📐 VCP — Volatility Contraction Pattern Suite

> **Mark Minervini's Volatility Contraction Pattern (VCP)** adapted for ThinkorSwim with full Trend Template validation, contraction analytics, scanners, and watchlist scoring.

---

## 📖 What Is the VCP?

The **Volatility Contraction Pattern** is a price consolidation pattern identified by Mark Minervini (*Trade Like a Stock Market Wizard*, *Think & Trade Like a Champion*). It describes the behavior of a stock that is building a base after an advance, characterized by:

1. **Successive contractions** — Each swing within the base gets tighter (e.g., 25% → 15% → 8% → 3%).
2. **Volume dry-up** — As the base matures, volume declines, indicating sellers are exhausted.
3. **Proximity to highs** — The stock is consolidating near its 52-week high, not collapsing.
4. **Breakout on volume** — The stock breaks out of the tight range on volume at least 50% above average.

The VCP is most reliable when the stock is in a **Stage 2 uptrend**, which is validated by Minervini's **Trend Template**.

---

## 📋 Minervini's Trend Template (8 Criteria)

The Trend Template is a systematic checklist that confirms a stock is in a healthy Stage 2 uptrend. **All 8 conditions should ideally be met:**

| # | Criterion | What It Means |
|---|-----------|---------------|
| 1 | Price > 50 SMA | Short-term trend is up |
| 2 | 50 SMA > 150 SMA | Medium-term alignment |
| 3 | 150 SMA > 200 SMA | Long-term alignment |
| 4 | Price > 150 SMA and > 200 SMA | Price above key long-term levels |
| 5 | 200 SMA trending up (vs 20 bars ago) | Long-term trend direction confirmed |
| 6 | Price ≥ 30% above 52-week low | Significant recovery / strength |
| 7 | Price within 25% of 52-week high | Near highs, not a fallen stock |
| 8 | Relative Strength line above its MA | Outperforming the benchmark (SPX) |

> **Score 7-8 = Strong uptrend** | **5-6 = Developing** | **0-4 = Not ready**

---

## 📁 Files in This Suite

### 1. `VCP_Dashboard.thinkscript` — Upper Chart Study

The primary analysis tool. Apply to any stock chart to get a full VCP read.

**What it shows:**

- **8 Trend Template labels** — Each criterion with ✓/✗ and green/red coloring
- **Trend Template summary** — `[TREND TEMPLATE: X/8 ■■■■■■□□]` with block meter
- **Bollinger Bandwidth** — `[BB Width: X.X% ↓/↑]` — contracting or expanding
- **Volume Ratio** — `[Vol Ratio: X.Xx]` — 10-day vs 50-day average volume
- **ATR Ratio** — `[ATR Ratio: X.XX]` — 5-bar vs 20-bar ATR for volatility contraction
- **20-Bar Range** — `[20-Bar Range: X.X%]` — how tight the current base is
- **VCP Quality Score** — `[VCP SCORE: X/10 ■■■■■□□□□□]` — composite rating
- **Pivot Line** — Gold dashed line at the 20-bar high (shown when trend score ≥ 6)
- **Breakout Arrow** — Gold arrow when price breaks the pivot on heavy volume
- **Moving Averages** — 50 SMA (cyan), 150 SMA (gold), 200 SMA (magenta)

**Inputs:**

| Input | Default | Description |
|-------|---------|-------------|
| `showLabels` | Yes | Toggle all dashboard labels |
| `showMAs` | Yes | Toggle 50/150/200 SMA plots |
| `rsBenchmark` | SPX | Symbol for relative strength comparison |
| `rsMALength` | 50 | MA length for RS line comparison |
| `bbLength` | 20 | Bollinger Band lookback |
| `bbNumDev` | 2.0 | Bollinger Band deviation multiplier |
| `breakoutVolMult` | 1.5 | Volume multiplier for breakout confirmation |

---

### 2. `VCP_TrendTemplate_Scanner.thinkscript` — Stock Hacker Scanner

First-pass scanner to find **all stocks in a Stage 2 uptrend**. Uses all 8 Trend Template criteria plus a $10 minimum price filter (replacing RS line check for scanner simplicity).

**Expected results:** Typically 200-500 stocks depending on market conditions.

---

### 3. `VCP_Contraction_Scanner.thinkscript` — Stock Hacker Scanner

Second-pass scanner that layers **active contraction signals** on top of the Trend Template:

- Bollinger Bandwidth below its 20-period average
- Volume below 50-day average (dry-up)
- Within 10% of 52-week high
- ATR(5) < ATR(20) (volatility contracting)

**Expected results:** Typically 20-80 stocks — the prime VCP candidates.

---

### 4. `VCP_Score_Column.thinkscript` — Watchlist Custom Column

Displays the **VCP Quality Score (0-10)** with color-coded background for rapid screening in a watchlist.

**Color guide:**

| Score | Background | Meaning |
|-------|-----------|---------|
| 8-10 | 🟢 Green | Prime VCP candidate |
| 6-7 | 🟡 Gold | Promising, monitor closely |
| 4-5 | 🟠 Orange | Developing, not ready |
| 0-3 | 🔴 Red | Weak, skip |

---

## 🛠️ Installation

### Chart Study (VCP_Dashboard)

1. In ThinkorSwim, go to **Charts** tab
2. Click **Studies** → **Edit Studies**
3. Click **Create** (bottom left)
4. Name it `VCP_Dashboard`
5. Paste the contents of `VCP_Dashboard.thinkscript`
6. Click **OK** → **Apply**
7. The study appears as an upper study with labels and MA lines

### Scanners (TrendTemplate & Contraction)

1. Go to **Scan** tab → **Stock Hacker**
2. Click **Add Study Filter**
3. Select **Custom…**
4. Click the **Thinkscript Editor** (pencil) icon
5. Paste the scanner script
6. Set filter to **"is true"**
7. Add additional filters as desired:
   - Market Cap > $500M
   - Average Volume > 200K
   - Price > $10
8. Click **Scan**

### Watchlist Column (VCP_Score)

1. In any **Watchlist**, right-click the column header
2. Select **Customize…**
3. Click **Create Custom Quote** (or Import)
4. Name it `VCP_Score`
5. Paste the contents of `VCP_Score_Column.thinkscript`
6. Click **OK**
7. Add the new column to your watchlist

---

## 🏷️ Label Reference

### Trend Template Labels
| Label | Green (✓) | Red (✗) |
|-------|-----------|---------|
| `[Price > 50 SMA]` | Price is above the 50-day SMA | Price has broken below |
| `[50 SMA > 150 SMA]` | MAs properly stacked | MA crossover warning |
| `[150 SMA > 200 SMA]` | Long-term alignment bullish | Long-term trend weakening |
| `[Price > 150 & 200 SMA]` | Above both key MAs | Below one or both |
| `[200 SMA Trending Up]` | Rising 200 SMA | Flat or declining |
| `[>30% Above 52wk Low]` | Strong recovery from lows | Too close to yearly low |
| `[Within 25% of 52wk High]` | Near highs | Too far from highs |
| `[RS Line Strong]` | Outperforming SPX | Underperforming SPX |

### Contraction Labels
| Label | Green | Yellow | Red |
|-------|-------|--------|-----|
| `[BB Width: X.X%]` | Contracting (↓) | — | Expanding (↑) |
| `[Vol Ratio: X.Xx]` | < 0.8 (dry-up) | 0.8-1.2 | > 1.2 (heavy) |
| `[ATR Ratio: X.XX]` | < 0.8 (tightening) | 0.8-1.2 | > 1.2 (volatile) |
| `[20-Bar Range: X.X%]` | < 10% (tight) | 10-20% | > 20% (wide) |

---

## 📈 Swing Trading Workflow with VCP

### Step 1: Weekly Scan
Run the **Trend Template Scanner** to build your universe of Stage 2 stocks.
Filter further by market cap, sector, or average volume.

### Step 2: Daily Contraction Scan
Run the **Contraction Scanner** daily to find stocks actively tightening.
Add results to a dedicated watchlist.

### Step 3: Watchlist Ranking
Apply the **VCP Score Column** to your watchlist.
Sort by score — focus on 8+ scores.

### Step 4: Chart Analysis
Apply the **VCP Dashboard** to each top candidate.
Verify:
- All 8 Trend Template criteria pass (or 7/8 minimum)
- Bollinger Bandwidth is below average and declining
- Volume is drying up (ratio < 0.8)
- ATR ratio shows contraction (< 0.8)
- 20-bar range is tight (< 10%)
- Pivot line is visible (gold dashed line)

### Step 5: Entry
**Buy on breakout** when:
- Price crosses above the pivot level (gold dashed line)
- Volume is 1.5x+ the 50-day average
- The gold breakout arrow appears
- VCP Score is 8+

### Step 6: Risk Management
- **Stop loss**: Just below the low of the tightest contraction (the most recent swing low within the base)
- **Position size**: Risk no more than 1% of portfolio per trade
- **Profit targets**: 2:1 to 3:1 reward-to-risk, or trail with the 10 or 21 EMA

---

## ⚠️ Important Notes

- **No indicator is perfect.** The VCP is a *pattern recognition* framework, not a guarantee. Always use stop losses.
- **Scanner performance**: The Contraction Scanner uses multiple calculations. If it times out, increase the scan price range or reduce the stock universe.
- **RS Line in scanners**: The two scanner scripts use a `close > $10` filter instead of the RS line check (which requires cross-referencing SPX and can slow scanners). The full RS check is in the Dashboard and Score Column.
- **Bar count**: The 252-bar lookback for 52-week high/low requires at least 1 year of data loaded on the chart.
- **Timeframe**: Best used on **daily** charts for swing trading setups. Can be adapted for weekly charts for position trades.

---

## 📚 Further Reading

- *Trade Like a Stock Market Wizard* — Mark Minervini
- *Think & Trade Like a Champion* — Mark Minervini
- *How to Make Money in Stocks* — William O'Neil (CAN SLIM methodology, closely related)
- *Momentum Masters* — Minervini, Ryan, Zanger, Ritchie II

---

*Part of the AntiGravity TOS Indicators suite.*
