# CANSLIM Analysis Suite for ThinkorSwim

## What is CANSLIM?

CANSLIM is a growth stock investment strategy developed by **William O'Neil**, founder of Investor's Business Daily. Each letter represents a key factor for identifying winning stocks before major price moves:

| Letter | Factor | What It Measures |
|--------|--------|------------------|
| **C** | Current Quarterly Earnings | Recent earnings growth vs. analyst estimates |
| **A** | Annual Earnings Growth | Consistent year-over-year profit growth |
| **N** | New Products / New Highs | Innovation catalysts and price near all-time highs |
| **S** | Supply & Demand | Volume-based accumulation vs. distribution |
| **L** | Leader or Laggard | Relative strength vs. the broad market |
| **I** | Institutional Sponsorship | Mutual fund and institutional ownership |
| **M** | Market Direction | Overall market trend (bull vs. bear) |

The methodology combines **fundamental** and **technical** analysis to find stocks with strong earnings that are breaking out of sound chart patterns — most notably the **Cup & Handle**.

---

## Files Included

| File | Type | Purpose |
|------|------|---------|
| `CANSLIM_Dashboard.thinkscript` | Upper Study | 7 factor labels + composite score overlay |
| `CANSLIM_CupHandle_Pattern.thinkscript` | Upper Study | Cup & Handle pattern detection with visual annotations |
| `CANSLIM_Scanner.thinkscript` | Scanner | Stock Hacker scan for CANSLIM breakout candidates |
| `CANSLIM_Score_Column.thinkscript` | Watchlist Column | Color-coded 0-7 score in watchlist |

---

## Installation Guide

### Installing Chart Studies (Dashboard & Cup/Handle)

1. Open **ThinkorSwim** (TOS)
2. Go to **Studies** → **Edit Studies** (or press `Ctrl+Shift+S`)
3. In the Edit Studies window, click **Create** in the lower left
4. Delete any default code in the editor
5. Open the `.thinkscript` file in a text editor, copy the entire contents
6. Paste into the TOS script editor
7. Name the study (e.g., `CANSLIM_Dashboard`)
8. Click **OK** to save
9. The study will now appear in your custom studies list
10. Apply it to your chart by double-clicking or selecting **Add**

Repeat for `CANSLIM_CupHandle_Pattern.thinkscript`.

### Setting Up the Stock Hacker Scanner

1. Go to **Scan** tab → **Stock Hacker**
2. Click **Add Study Filter**
3. Select **Custom...** from the dropdown
4. Click the **pencil/edit** icon
5. Paste the contents of `CANSLIM_Scanner.thinkscript`
6. Set the condition to: **Scan is true**
7. Click **OK**

#### Recommended Additional Filters in Stock Hacker

For best results, add these built-in filters alongside the custom scan:

| Filter Type | Setting |
|-------------|---------|
| **Stock** | Common Stock only (exclude ETFs, ADRs) |
| **Last Price** | Between $10 and $500 |
| **Avg Volume (50-day)** | Greater than 200,000 |
| **Market Cap** | Greater than $1 Billion |
| **EPS Growth (YoY)** | Greater than 25% |
| **Return on Equity** | Greater than 17% |

These fundamental filters correspond to the CANSLIM criteria that cannot be fully evaluated in ThinkScript alone.

### Adding the Watchlist Column

1. Open any **Watchlist** in TOS
2. Right-click on any column header
3. Select **Customize...**
4. Click **Create** to add a new custom column
5. Paste the contents of `CANSLIM_Score_Column.thinkscript`
6. Name it `CANSLIM Score`
7. Click **OK**
8. The column will display a score from 0-7 with a color-coded background

---

## Understanding the Labels

### Dashboard Labels

Each factor displays one of three states:

| Symbol | Meaning |
|--------|---------|
| ✓ | Factor passes — bullish |
| ✗ | Factor fails — bearish/weak |
| — | No data available |
| ⚠ | Cannot be determined in ThinkScript |

#### Individual Factor Labels

| Label | Pass Example | Fail Example | Notes |
|-------|-------------|-------------|-------|
| **C** | `[C: ✓ Beat +12.5%]` | `[C: ✗ Missed -3.2%]` | Based on earnings surprise % |
| **A** | `[A: ✓ EPS $4.52]` | `[A: ✗ EPS Negative]` | Trailing 12-month EPS |
| **N** | `[N: ✓ Near 52wk High]` | `[N: ✗ 15.3% Below High]` | Within 5% of 52-week high |
| **S** | `[S: ✓ Accumulation 12d]` | `[S: ✗ Distribution 14d]` | Accumulation vs distribution days |
| **L** | `[L: ✓ RS Leading]` | `[L: ✗ RS Lagging]` | RS line vs its 50-day MA |
| **I** | `[I: ⚠ Check External]` | — | Always yellow — verify externally |
| **M** | `[M: ✓ SPX Bullish]` | `[M: ✗ SPX Bearish]` | SPX above 50 & 200 SMA |

> **★ Symbol**: If the L factor shows `★`, it means relative strength is making a new 52-week high — an especially strong signal.

#### Composite Score Label

```
[CANSLIM: 5/7  ■■■■■□□]
```

| Score | Color | Interpretation |
|-------|-------|----------------|
| 6-7 | 🟢 Green | Strong CANSLIM candidate |
| 4-5 | 🟡 Gold | Moderate — review individual factors |
| 0-3 | 🔴 Red | Weak — does not meet CANSLIM criteria |

### Cup & Handle Labels

| Label | Example | Meaning |
|-------|---------|---------|
| Cup Depth | `[Cup Depth: 22.3%]` | Cyan if 12-35% (ideal), red if outside range |
| Handle Depth | `[Handle Depth: 6.1%]` | Green if valid, red if too deep |
| Cup Duration | `[Cup Duration: 150 bars]` | Informational — number of bars in lookback |
| Pattern Quality | `[Pattern Quality: A+]` | Grade from A+ to C (see below) |
| Breakout Level | `[Breakout Level: $185.50]` | The price level that triggers a breakout |

#### Pattern Quality Grades

| Grade | Criteria |
|-------|----------|
| **A+** | Cup 15-25%, handle <8%, volume dry-up in handle, price recovered to rim |
| **A** | Cup 12-35%, handle reasonable, most criteria met |
| **B** | Cup in range but handle slightly deep or shape imperfect |
| **C** | Marginal pattern — use extra caution |

---

## Watchlist Column Colors

| Score | Background Color | Meaning |
|-------|-----------------|---------|
| 6-7 | 🟢 Dark Green | Strong candidate |
| 5 | 🟢 Yellow-Green | Above average |
| 4 | 🟡 Yellow | Mixed signals |
| 3 | 🟠 Orange | Below average |
| 0-2 | 🔴 Dark Red | Poor CANSLIM profile |

---

## Limitations & Workarounds

### ThinkScript Limitations

1. **Institutional Sponsorship (I Factor)**: ThinkScript cannot access mutual fund holdings or institutional ownership data. The I factor always scores 0.
   - **Workaround**: Check IBD's Stock Checkup, Finviz, or WhaleWisdom for institutional data.

2. **Earnings Data**: `GetEstimatedEarnings()` and `GetActualEarnings()` only populate on the actual earnings date bars. The dashboard carries forward the last known values.
   - **Workaround**: The dashboard uses `CompoundValue` to persist the most recent earnings data.

3. **Annual Earnings Growth Rate**: ThinkScript provides `EarningsPerShareTTM()` but not multi-year growth rates. The A factor checks for positive EPS only.
   - **Workaround**: Add a fundamental filter in Stock Hacker for EPS growth > 25% YoY.

4. **Cup & Handle Shape**: The pattern detector uses mathematical heuristics, not visual pattern recognition. It identifies statistical characteristics of cup and handle formations.
   - **Workaround**: Always visually confirm the pattern on the chart.

5. **Scanner Performance**: Complex recursive calculations can cause scanner timeouts. The scanner script is intentionally simplified.
   - **Workaround**: Use additional built-in Stock Hacker filters to reduce the scan universe first.

### Data Dependencies

- Fundamental data (EPS, earnings) requires the stock to have reported earnings within the loaded chart history.
- Relative strength calculations require SPX data to be available.
- At least 252 bars of historical data should be loaded for accurate 52-week high calculations.

---

## Tips for Using the Cup & Handle Detector

### Ideal Setup

1. **Timeframe**: Use **daily charts** with at least **1 year** of data loaded
2. **Cup Duration**: Classic cups form over 7-65 weeks. The default 150-bar lookback covers ~30 weeks
3. **Handle**: Should form in the upper half of the cup and drift slightly downward
4. **Volume**: Look for declining volume during the handle and a volume surge on breakout

### Tuning the Parameters

| Parameter | Default | Tighter (fewer signals) | Looser (more signals) |
|-----------|---------|------------------------|-----------------------|
| cupLookback | 150 | 100 | 250 |
| handleLookback | 20 | 15 | 30 |
| minCupDepth | 12 | 15 | 10 |
| maxCupDepth | 35 | 30 | 45 |
| maxHandleDepthPct | 50 | 33 | 60 |
| volumeBreakoutMult | 1.5 | 2.0 | 1.2 |

### Key Rules from O'Neil

- The **handle must form in the upper half** of the cup
- **Volume should dry up** in the handle (low volume = healthy consolidation)
- **Breakout volume should be 40-50%+ above average** — the stronger the better
- The best cup and handles occur **after a prior uptrend of at least 30%**
- Avoid patterns with a **V-shaped bottom** — U-shapes are more reliable
- **Buy at the breakout point** (handle high), not before

### Common Mistakes

1. **Buying too early**: Wait for the actual breakout above the handle high with volume
2. **Ignoring market direction**: Even perfect patterns fail in bear markets (check M factor)
3. **Chasing extended stocks**: If a stock is more than 5% above the breakout level, wait for a pullback
4. **Ignoring the base count**: First and second base breakouts work best; third and later bases are riskier

---

## Quick Start Workflow

1. **Set up the Scanner**: Load `CANSLIM_Scanner.thinkscript` in Stock Hacker with the recommended fundamental filters
2. **Review Results**: Add the `CANSLIM_Score_Column` to your watchlist to quickly rank scan results
3. **Analyze Charts**: Apply both `CANSLIM_Dashboard` and `CANSLIM_CupHandle_Pattern` to promising charts
4. **Look for Confluence**: The best setups have:
   - CANSLIM score ≥ 5
   - Pattern quality A or A+
   - Price approaching the breakout level
   - Market direction bullish (M factor ✓)
5. **Verify Externally**: Check institutional sponsorship (I factor) on IBD or Finviz
6. **Execute**: Buy on breakout with volume confirmation; set stop-loss 7-8% below entry

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-05-28 | Initial release — all 4 CANSLIM files |

---

*Based on the CANSLIM methodology by William O'Neil. This suite is for educational and analytical purposes. Always do your own research before making investment decisions.*
