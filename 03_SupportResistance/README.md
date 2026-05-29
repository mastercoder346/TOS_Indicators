# 📊 Module 03 — Support & Resistance Auto-Detection

## Overview

**SupportResistance_Auto** automatically identifies the 3 most significant support and 3 most significant resistance levels on any chart using fractal pivot detection. No manual drawing required — levels update dynamically as new swing points form.

Support and resistance are the foundation of technical analysis. Price tends to reverse at these levels because they represent areas where buyers (support) and sellers (resistance) have historically shown strong interest. Identifying these levels objectively removes guesswork from your analysis.

---

## How It Works: Fractal Pivot Methodology

### What Is a Fractal Pivot?

A **fractal pivot** is a bar that stands out as a local extreme — either a swing high or a swing low — confirmed by the surrounding price action.

- **Swing High**: A bar whose high is the highest of `(2 × pivotLength + 1)` bars centered on it. This means the bar's high is higher than `pivotLength` bars on each side.
- **Swing Low**: A bar whose low is the lowest of `(2 × pivotLength + 1)` bars centered on it.

With the default `pivotLength = 5`, a swing high requires the bar's high to be the highest of 11 consecutive bars (5 before + the bar itself + 5 after).

### Confirmation Delay

To prevent repainting, pivots are only confirmed after `pivotLength` bars have passed. This means the indicator looks back and confirms that a swing point was indeed a valid fractal — it will never change a past level after it has been plotted.

### Level Tracking (Shift Register)

The indicator maintains the 3 most recent **distinct** swing highs (resistance) and swing lows (support) using a shift-register approach:

1. When a new swing high is detected that differs from the current R1, the existing levels shift down: R1 → R2, R2 → R3, and the new level becomes R1.
2. Same logic applies to support levels.
3. Duplicate levels (same price) do not trigger a shift.

---

## Visual Elements

| Element | Description | Color |
|---------|-------------|-------|
| **R1 / R2 / R3** | Resistance levels (horizontal dashed lines) | Red — weight decreasing 3→2→1 |
| **S1 / S2 / S3** | Support levels (horizontal dashed lines) | Green — weight decreasing 3→2→1 |
| **Swing High ▲** | Red triangles at confirmed swing high bars | Red |
| **Swing Low ▲** | Green triangles at confirmed swing low bars | Green |
| **R1 BREAK** | Chart bubble when price closes above R1 | Green |
| **S1 BREAK** | Chart bubble when price closes below S1 | Red |
| **Header Labels** | Exact price at each R/S level | Red / Green |
| **Position Label** | Shows if price is above R1, below S1, or between | Dynamic color |

### Line Weight Convention
- **R1 / S1** (most recent): Thickest line (weight 3) — most relevant
- **R2 / S2**: Medium line (weight 2)
- **R3 / S3**: Thinnest line (weight 1) — oldest, potentially less relevant

---

## Installation

1. Open **ThinkorSwim** platform
2. Go to **Charts** → click the **Studies** button (beaker icon)
3. Click **Import** (or **Create** → paste code)
4. Load the file: `SupportResistance_Auto.thinkscript`
5. Click **Apply** → **OK**

The indicator will appear on your price chart with colored horizontal lines at each detected level.

---

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `pivotLength` | 5 | Bars on each side for fractal detection. Higher = fewer, more significant levels. Lower = more responsive but noisier. |
| `showLabels` | Yes | Display price labels in the chart header |
| `showSwingPoints` | Yes | Show triangle markers at swing highs/lows |
| `showBreakAlerts` | Yes | Show "R1 BREAK" / "S1 BREAK" chart bubbles |

### Tuning `pivotLength`

| Value | Behavior | Best For |
|-------|----------|----------|
| 2-3 | Very responsive, many levels | Scalping, intraday |
| 5 (default) | Balanced | Swing trading |
| 8-10 | Fewer, stronger levels | Position trading |
| 15+ | Only major structure | Weekly/monthly analysis |

---

## Trading Tips

### 1. Level Confluence
When a support level aligns with a demand zone (from Module 04), that area becomes a **high-probability bounce zone**. Similarly, resistance + supply zone = strong rejection area.

### 2. Breakout Confirmation
The "R1 BREAK" and "S1 BREAK" bubbles are initial signals. Confirm breakouts by looking for:
- Volume surge on the breakout candle
- A retest of the broken level (resistance becomes support and vice versa)
- Follow-through in the next 2-3 bars

### 3. Range Trading
When price is trapped between S1 and R1 (shown by the "● BETWEEN S1-R1" label), consider range-bound strategies:
- Buy near S1 with a stop below S2
- Sell/short near R1 with a stop above R2

### 4. Level Aging
R1/S1 are the most recent levels (thickest lines). Older levels (R3/S3) may be less relevant as the market structure evolves. Pay most attention to R1/S1.

### 5. Multi-Timeframe Analysis
Add the indicator to both daily and weekly charts. When daily and weekly S/R levels align, those levels carry significantly more weight.

---

## How It Differs from Manual S/R Drawing

| Feature | Manual Drawing | This Indicator |
|---------|---------------|----------------|
| Objectivity | Subjective | Algorithmic, consistent |
| Speed | Slow (every chart) | Instant, automatic |
| Repainting | N/A | No — uses confirmed pivots |
| Adaptability | Must redraw | Auto-updates with new data |
| Bias | Analyst bias | None |

---

## Combining with Other Modules

- **Module 04 (Supply/Demand)**: S/R levels inside active zones = highest conviction
- **Module 01 (Trend)**: Trade S/R bounces only in the direction of the trend
- **Module 02 (Momentum)**: Confirm bounces with RSI divergence at S/R levels

---

*Part of the AntiGravity Trading System*
