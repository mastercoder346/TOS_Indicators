# 05_Options — Covered Call & Cash-Secured Put Screeners
## Quality-First Options Income Strategies

> **Philosophy**: "Only sell options on stocks you'd be proud to own forever."
> These screeners enforce a fundamental quality gate BEFORE evaluating option metrics.
> If the stock isn't worth owning, it's not worth trading options on.

---

## How the Quality Gate Works

Before any option analysis, both screeners check **7 fundamental quality criteria**:

| # | Criterion | Threshold | Why It Matters |
|---|-----------|-----------|----------------|
| 1 | **EPS TTM** | > $0 | Company must be profitable — no speculative names |
| 2 | **Return on Equity** | > 10% | Management efficiently deploys capital |
| 3 | **Net Profit Margin** | > 5% | Business has real pricing power |
| 4 | **Current Ratio** | > 1.0 | Can pay short-term obligations |
| 5 | **Book Value/Share** | > $0 | Positive shareholder equity |
| 6 | **Price** | > $20 | Institutional-grade stock with meaningful premiums |
| 7 | **Above 200 SMA** | ✓ | Long-term uptrend — own winners, not losers |

**Quality Gate**: At least **5 of 7** must pass, and **EPS must always be positive**.

If the quality gate **FAILS**, the screener displays:
```
■■■ QUALITY GATE FAILED — DO NOT SELL CALLS/PUTS ON THIS STOCK ■■■
```

---

## File Reference

### Options_CoveredCall_Screener.thinkscript
**Type**: Upper chart study (310 lines)

#### Quality Labels
```
[STOCK QUALITY: PASS 7/7 ■■■■■■■ — Worthy of ownership]
[EPS: $5.42 ✓ Profitable]  [ROE: 28.3% ✓ Efficient]
[Margin: 15.2% ✓ Healthy]  [Current Ratio: 1.84 ✓ Solvent]
[Book Value: $32.10 ✓ Positive Equity]
```

#### CC Score Labels (0-10, 7 factors)
```
[CC QUALITY: A ■■■■■■■■□□] 8/10
[IV Rank: 65% HIGH ✓ Rich premiums]  [Trend: Bullish ✓]
[Near 52wk High: -8.2% ✓ Room to run]  [Avg Volume: 2.3M ✓ Liquid]
[ATR: 2.1% Moderate ✓]  [RS vs SPX: Leading ✓]  [Earnings: ✓ Beat Estimates]
>>> SELL 30-45 DTE CALL | Quality Stock + Rich IV Strong Trend Earner <<<
```

#### Scoring
| Factor | Points | Logic |
|--------|--------|-------|
| Uptrend (50 + 200 SMA) | 0-2 | Both = 2, only 200 = 1 |
| IV Rank | 0-3 | >70 = 3, >50 = 2, >30 = 1 |
| Volume (> 500K) | 0-1 | Liquid options market |
| Distance from 52wk high | 0-1 | 2-15% below = sweet spot |
| ATR% (1-4%) | 0-1 | Moderate volatility |
| Relative Strength | 0-1 | RS > 50-MA = leader |
| Earnings beat | 0-1 | Most recent earnings beat estimates |

---

### Options_CSP_Screener.thinkscript
**Type**: Upper chart study (324 lines)

Same quality gate, plus CSP-specific analysis:

#### CSP Score Labels
```
[CSP QUALITY: A+ ■■■■■■■■■■] 9/10
[IV Rank: 72% HIGH ✓ Rich premiums]  [Trend: Uptrend ✓]
[Near Support: ✓ $142.50 — Good entry zone]
[Pullback: ✓ -7.3% from high — Buy the dip via put]
[RSI: 38 Neutral-Low — Decent]  [Avg Volume: 4.1M ✓ Liquid]
>>> SELL 30-45 DTE PUT | Strike near $142.50 | Quality stock at support Rich premium
    — Would PROUDLY own at this price <<<
[Own-At Price: $142.50 | P/E: 22.3 | At $142.50 P/E would be: 20.1]
```

#### Unique CSP Features
- **Support detection**: Finds swing low and 50 SMA proximity
- **P/E Analysis**: Shows current P/E and what P/E would be at support price
- **Own-At Price**: The price where the stock would be a great value to own
- **Pullback analysis**: RSI + percentage pullback from recent highs
- **Freefall safety**: Won't recommend puts if RSI < 25 (catching falling knives)

---

### Options_IVRank_Column.thinkscript
**Type**: Watchlist custom column (43 lines)

Displays IV Rank (0-100%) with 4-tier color coding:

| IV Rank Range | Background Color | Meaning |
|--------------|------------------|---------|
| 75-100% | Dark Green | Excellent premium — ideal for selling |
| 50-74% | Yellow/Gold | Good premium opportunity |
| 25-49% | Blue | Moderate — acceptable |
| 0-24% | Dark Blue | Low IV — poor premium environment |

---

## Installation

### Chart Studies (CC or CSP Screener)
1. **Charts** → **Studies** → **Edit Studies**
2. **Create** → Name: "Covered Call Screener" or "CSP Screener"
3. Paste the `.thinkscript` contents → **OK** → **Apply**
4. Toggle `showQuality` input to show/hide the fundamental detail labels

### Watchlist Column (IV Rank)
1. **Watchlist** → **Gear** → **Customize**
2. Search **"Custom"** → Add → Click script icon
3. Paste `Options_IVRank_Column.thinkscript` → **OK**

---

## Recommended Workflow

### Step 1: Build Your Quality Watchlist
Start with stocks from indices you trust (S&P 500, NASDAQ 100). Add the **IV Rank Column** and sort by highest IV Rank.

### Step 2: Qualify with Screener
Open each high IV Rank stock and apply the CC or CSP screener. The **Quality Gate** instantly tells you if the stock is worth your capital.

### Step 3: Check the Setup
For **Covered Calls**:
- Stock should be in an uptrend (above 50 + 200 SMA)
- IV Rank > 50% for rich premiums
- Not at extreme 52-week high (room for upside)
- Earnings beat confirms quality

For **Cash-Secured Puts**:
- Stock pulled back to support (swing low or 50 SMA)
- RSI < 60 (not overbought)
- IV Rank > 50% for rich put premiums
- You'd be happy owning at the strike price

### Step 4: Use TOS Option Hacker
Once you've identified a quality stock with a good setup:
1. Go to **Scan** → **Option Hacker**
2. Enter the symbol
3. Set filters:
   - **DTE**: 30-45 days
   - **Delta**: 0.20-0.30 (for CC: call delta; for CSP: put delta)
   - **Open Interest**: > 200
   - **Bid**: > $0.50

### Step 5: Execute with Confidence
You're selling options on a stock you'd want to own at any time, at an attractive entry point, with rich premium. Sleep well at night.

---

## Risk Management Tips

1. **Position sizing**: Never allocate more than 5% of portfolio to a single CSP position
2. **Earnings avoidance**: Don't sell options with expiration through earnings (check "Last Earnings" label)
3. **Stop loss**: If the quality gate would FAIL on a stock you already have a position on, close the position
4. **Diversify sectors**: Don't sell puts on 5 tech stocks — spread across sectors
5. **Roll early**: If delta exceeds 0.50, consider rolling to avoid assignment
6. **Market direction**: Check the MarketDirection indicator — don't sell puts in a bear market

---

## What Makes a Stock "Ownable"?

A stock passes the quality gate when it has:
- ✅ **Consistent profitability** (positive EPS) — not a story stock
- ✅ **Efficient management** (ROE > 10%) — capital works hard
- ✅ **Real margins** (NPM > 5%) — competitive moat exists
- ✅ **Financial stability** (Current Ratio > 1) — won't go bankrupt
- ✅ **Real value** (Book Value > 0) — tangible assets back the stock
- ✅ **Institutional grade** (Price > $20) — not a penny stock gamble
- ✅ **Market agrees** (Above 200 SMA) — trend is your friend

*AntiGravity Trading Suite — Quality First, Always*
