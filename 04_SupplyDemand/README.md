# 📊 Module 04 — Supply & Demand Zones

## Overview

**SupplyDemand_Zones** detects and displays institutional supply and demand zones as colored cloud fills on your chart. The indicator tracks up to 3 demand zones and 3 supply zones, automatically invalidating them when price breaks through.

Supply and demand zones represent areas where large institutional orders were placed. Unlike simple support/resistance lines, these are **price ranges** (zones) that reflect the actual consolidation area before an impulsive move. When price returns to these zones, unfilled institutional orders may still exist — creating high-probability reversal areas.

---

## How the Algorithm Works

### Step 1: Measure Volatility with ATR

The indicator calculates the Average True Range (ATR) over the last `atrLength` bars (default 14) to establish a baseline for "normal" price movement:

```
ATR = Average(TrueRange(high, close, low), 14)
```

### Step 2: Detect Impulsive Moves

An **impulsive move** is a candle where the price change significantly exceeds normal volatility:

- **Big Move Up**: `(close - close[1]) > atrMultiplier × ATR`
- **Big Move Down**: `(close[1] - close) > atrMultiplier × ATR`

With the default `atrMultiplier = 1.5`, a candle must move **1.5× the ATR** to qualify as impulsive. This filters out normal fluctuations and highlights moves driven by institutional activity.

### Step 3: Define the Zone

The **zone** is not the impulsive candle itself — it's the **candle immediately before** the impulsive move. This "base candle" represents the consolidation area where institutions accumulated (demand) or distributed (supply) their orders:

- **Demand Zone**: High and low of the candle before a big up move
- **Supply Zone**: High and low of the candle before a big down move

### Step 4: Track Multiple Zones (Shift Register)

The indicator maintains 3 of each zone type using a shift-register pattern:

1. New zone detected → becomes Zone 1
2. Previous Zone 1 → shifts to Zone 2
3. Previous Zone 2 → shifts to Zone 3
4. Previous Zone 3 → discarded

Only zones with **distinct** price levels trigger a shift (prevents duplicates).

### Step 5: Zone Invalidation

A zone is "broken" and removed from the chart when:

- **Demand zone broken**: Price **closes below** the zone's bottom edge
- **Supply zone broken**: Price **closes above** the zone's top edge

Once broken, the zone's cloud disappears. The theory: if price sliced through the zone, the institutional orders have been consumed — the zone is no longer meaningful.

---

## Visual Elements

| Element | Description | Color |
|---------|-------------|-------|
| **Demand Zone Clouds** | Green shaded rectangles showing demand areas | Green `(0, 180, 100)` |
| **Supply Zone Clouds** | Red shaded rectangles showing supply areas | Red `(200, 50, 60)` |
| **"DEMAND" Bubbles** | Chart bubbles at the moment a demand zone forms | Green |
| **"SUPPLY" Bubbles** | Chart bubbles at the moment a supply zone forms | Red |
| **Active Zone Count** | Header label showing N/3 active zones | Green / Red |
| **Zone Price Labels** | Individual labels with exact zone price range | Green / Red |
| **Proximity Alerts** | "▲ NEAR DEMAND ZONE" / "▼ NEAR SUPPLY ZONE" | Green / Red |

### Cloud Appearance

Zones appear as **semi-transparent horizontal bands** that extend from the bar where they were created until they are broken. The cloud fills the area between the base candle's high and low:

```
┌─────────────────────────────┐  ← Zone Top (base candle high)
│      SUPPLY ZONE (red)      │
└─────────────────────────────┘  ← Zone Bottom (base candle low)

         ... price action ...

┌─────────────────────────────┐  ← Zone Top (base candle high)
│      DEMAND ZONE (green)    │
└─────────────────────────────┘  ← Zone Bottom (base candle low)
```

---

## Installation

1. Open **ThinkorSwim** platform
2. Go to **Charts** → click the **Studies** button (beaker icon)
3. Click **Import** (or **Create** → paste code)
4. Load the file: `SupplyDemand_Zones.thinkscript`
5. Click **Apply** → **OK**

The indicator will appear on your price chart with colored cloud zones.

---

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `atrMultiplier` | 1.5 | How many ATRs a candle must move to be "impulsive". Higher = fewer, stronger zones. Lower = more zones, more sensitive. |
| `atrLength` | 14 | Lookback period for ATR calculation |
| `showLabels` | Yes | Display header labels with zone counts and prices |
| `showZoneLabels` | Yes | Show "DEMAND" / "SUPPLY" chart bubbles at zone creation |
| `maxZones` | 3 | Informational only — always tracks 3 of each type |

### Tuning `atrMultiplier`

| Value | Behavior | Best For |
|-------|----------|----------|
| 1.0 | Very sensitive, many zones | Active markets, intraday |
| 1.5 (default) | Balanced | Swing trading on daily charts |
| 2.0 | Only strong institutional moves | Weekly analysis, high-cap stocks |
| 2.5+ | Very few zones | Major inflection points only |

### Tuning `atrLength`

| Value | Behavior |
|-------|----------|
| 7 | More responsive to recent volatility changes |
| 14 (default) | Industry standard, balanced |
| 21 | Smoother, less reactive to spikes |

---

## Understanding Zone Quality

Not all zones are equal. Higher quality zones have:

### ✓ Strong Departure
The impulsive candle away from the zone was large with high volume. The bigger the move, the more institutional interest exists at that level.

### ✓ Fresh (Untested)
The zone has never been retested since creation. First touches of a zone have the highest probability of producing a reaction.

### ✓ Wide Zone
Wider zones (larger base candle range) represent more substantial accumulation/distribution. Very narrow zones may produce weaker reactions.

### ✗ Multiple Tests
Each time price revisits a zone, it absorbs more of the unfilled orders. After 2-3 tests, the zone weakens significantly.

---

## Trading Tips

### 1. Zone + S/R Confluence
When a demand zone aligns with a support level from Module 03 (SupportResistance_Auto), that area has **double confirmation**. These confluences are the highest-probability trade setups.

### 2. Trading Demand Zone Bounces
When price approaches an active demand zone:
- Wait for a **bullish reversal candle** (hammer, engulfing) inside the zone
- Enter long with a stop-loss just below the zone bottom
- Target the nearest supply zone or resistance level
- Risk/reward should be at least 2:1

### 3. Trading Supply Zone Rejections
When price approaches an active supply zone:
- Wait for a **bearish reversal candle** (shooting star, bearish engulfing) inside the zone
- Enter short/close longs with a stop-loss just above the zone top
- Target the nearest demand zone or support level

### 4. Breakout Plays
When a zone is broken (cloud disappears):
- **Demand broken** (bearish): The breakdown below a demand zone signals institutional selling. Consider short entries or closing longs.
- **Supply broken** (bullish): The breakout above a supply zone signals institutional buying. Consider long entries.

### 5. Zone Age
Older zones (DZ3/SZ3) have been on the chart longest. If they haven't been tested, they may still be valid. But if price has drifted far away, the zone's relevance diminishes.

### 6. Proximity Alerts
The "▲ NEAR DEMAND ZONE" and "▼ NEAR SUPPLY ZONE" labels alert you when price is approaching a zone. Use this as a heads-up to prepare your trade plan.

---

## How Zones Get Invalidated

```
Scenario: Demand Zone Break

Price ─────────────────╲
                        ╲
┌──────────────────────  ╲─────── ← Zone Top
│    DEMAND ZONE          ╲
└──────────────────────────╲──── ← Zone Bottom
                            ╲
                             ╲   ← Close below zone = BROKEN
                              
After break: Cloud disappears, zone no longer active
```

The invalidation rule is strict: only a **closing price** beyond the zone edge breaks it. Intrabar wicks into the zone do not invalidate it — only closes count.

---

## Combining with Other Modules

- **Module 03 (S/R)**: Zone + S/R level = highest-conviction areas
- **Module 01 (Trend)**: Only trade demand bounces in uptrends, supply rejections in downtrends
- **Module 02 (Momentum)**: RSI oversold at demand zone = strong buy signal; RSI overbought at supply zone = strong sell signal

---

## FAQ

**Q: Why use the candle before the impulsive move instead of the impulsive candle itself?**
A: The base candle represents where institutions were accumulating/distributing. The impulsive candle is the result of that activity — by the time it completes, the opportunity has passed. Institutions' unfilled orders remain at the base level.

**Q: How many zones can be active at once?**
A: Maximum 3 demand zones and 3 supply zones (6 total). When a new zone forms, the oldest shifts out. Broken zones don't count toward the limit.

**Q: Does this indicator repaint?**
A: Zones are plotted at the moment of detection (the impulsive candle bar) and do not move. They can only disappear if price breaks through them.

**Q: What timeframe works best?**
A: Daily charts for swing trading. 4H/1H for active trading. Weekly for investment-grade zone identification. Adjust `atrMultiplier` based on timeframe.

---

*Part of the AntiGravity Trading System*
