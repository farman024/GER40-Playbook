# GER40 Trading Playbook

![GER40 Trading Playbook Dashboard](screenshot.png)

Single-file HTML dashboard for executing GER40 (DAX) intraday trades using ICT/SMC algorithmic price action.

Designed for IST timings during CEST summer. Winter = add 1 hour to all times.

---

## Session Zones (IST - CEST Summer)

| Zone | Time | Action |
|------|------|--------|
| Pre-Market | 11:30 - 12:30 | Monitor gaps. Plot PDH, PDL, pre-market high/low. Check EUR/USD. No trading. |
| Golden Window | 12:30 - 15:00 | Xetra cash open. Peak volume. Primary trading window. |
| Dead Zone | 15:00 - 18:00 | European lunch. High chop. Close terminal. Protect capital. |
| Macro Trigger | 18:00 - 19:00 | US news (CPI, NFP, ECB). Be flat 15 min before release. |
| Power Hour | 19:00 - 21:00 | NYSE open. Mirror US trend. Second primary window. |
| Cash Close | 21:00 | Flatten everything. No overnight holds. Verify no pending orders. |

---

## 5-Step Confluence (Must Pass All Before Entry)

| # | Condition | Detail |
|---|-----------|--------|
| 1 | Valid Session | Golden Window (12:45-14:30) or Power Hour (19:15-20:30) only |
| 2 | Liquidity Sweep | Opening 15m candle swept PDH/PDL or pre-market high/low and snapped back |
| 3 | Market Structure Shift | Displacement candle closed past recent swing high/low on 1m or 5m |
| 4 | Fibonacci OTE Zone | Price at 62%-79% retracement of the displacement swing |
| 5 | FVG + Order Block | An OB or FVG aligns within the OTE zone - below 50% for longs, above for shorts |

**Fail one = no trade. Close the terminal.**

---

## Workflow (6 Steps)

1. **Pre-Market Setup** (11:30-12:15) - Identify daily bias, plot PDH/PDL/pre-market levels, check EUR/USD
2. **The 15-Minute Filter** (12:30-12:45) - Do NOT trade the open. Let volatility settle. Watch for sweeps.
3. **Trade Execution** (12:45-14:30) - Enter on pullback to verified structure. Hard SL 35-50 pts. Min 1:2 RR. Take 50% at +40 pts, move SL to BE.
4. **Midday Lull** (15:00-17:45) - Close all morning positions by 15:00. Close the terminal.
5. **Wall Street Synchronicity** (17:45-20:30) - Check economic calendar. Monitor US indices at 19:00.
6. **Day-End Endgame** (20:30-21:00) - Close all trades. Verify no pending orders.

---

## HTF Bias Rules (1-Hour Chart)

**Bullish** - Higher highs + higher lows. 1H close above prior swing high. Price below 50% fib (discount). Bullish OB/FVG holding.

**Bearish** - Lower highs + lower lows. 1H close below prior swing low. Price above 50% fib (premium). Bearish OB/FVG rejecting.

---

## Risk Management

| Metric | Value |
|--------|-------|
| Max risk per trade | 1% |
| Daily loss cap | 2% (2 consecutive losses = close terminal) |
| Daily profit target | 3-4% (stop when hit) |
| Min risk-reward | 1:2 |
| TP1 (50%) | +40 points, then move SL to break-even |
| TP2 (runner) | -0.272 Fibonacci extension |
| Weekly payout | Withdraw 50% of net profits every Friday |

### Hard Rules
- No averaging down. Lose = accept it and walk.
- One-tap rule - stopped out? Do NOT re-enter the same level without a fresh MSS.
- Re-break filter - tagged BE stop a second time? Step back. No third entry in the same session.
- Winning streak protection - after 3 consecutive green days, cut risk to 0.5% for 2 days.

---

## News Protocol

1. **15-min lockdown** - Be flat before high-impact events (CPI, NFP, ECB). Cancel all limit orders.
2. **10-min wait** - First 1-5 minutes after news are retail traps. Do not react.
3. **Post-news entry** - Wait for volatility to settle. Identify the institutional displacement candle. Place limit order at the resulting FVG or Order Block. SL behind the news spike high/low.

---

## Features

- Live session clock - auto-detects current zone with IST display
- Countdown timer + progress ring - shows time remaining in current zone
- Zone change toast + desktop notifications - alerts on transitions
- Pre-trade checklist wizard - 5-step interactive modal with pass/fail verdict
- Workflow checklist - 22 tasks across 6 steps with progress bar
- HTF bias reference - visual cards for bullish/bearish daily bias
- News trading protocol - complete 5-step post-news entry system
- Risk and defence tables - trade management rules, re-entry filters, profit preservation
- Gold/black terminal aesthetic - no emojis in UI (all inline SVGs), noise texture background

---

Built by **Farman J - AI Generalist**

File: `ger40-dashboard-2.html` - open in any browser to use.
