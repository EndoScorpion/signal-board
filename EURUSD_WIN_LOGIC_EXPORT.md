# EURUSD Win Logic & Formula Export
**Generated:** 2026-12-25 | **Source:** SAFE-RUN Session (session_01MMNY74KmTsTreJMaKhrcjU)  
**Data Source:** FXOpen ECN EURUSD 5-digit only (RULE 1 — no exceptions)

---

## Core Strategy: MR_RegimeSwitch
- **Base:** ZScore mean-reversion vs SMA3000 attractor on EURUSD M15
- **Regime gate:** Only trade when attractor is stable (Hurst H < 0.48 or equiv)
- **Entry:** ZScore crosses 0 (or threshold per filter) + filter pass
- **Exit:** When ZScore reverts toward SMA3000 (or time-based at N bars)

---

## Best Performers (Verified)

### #StackC Cycle 39
- **PF:** 2.96 (Profit Factor)
- **Years tested:** 7/7 all positive
- **Status:** BEST on record (as of 2026-12-05)
- **Data:** FXOpen ECN EURUSD 5-digit ✅

### Stack v2 (Cycle 1)
- **OOS PF:** 1.75
- **Net profit:** $57.6 on n=112 trades (all years positive)
- **Composition:** G11-3@22 + Mon17@22 + T82
- **Note:** Cycle 1 plateau reached; Cycle 2 theories queued

### S3 BandpassZeroCross
- **Baseline WR:** 86.6%
- **Target tests:** Regime anticipation + H1-H4 heuristics
- **Status:** Pending DC online (blocked)

---

## Chaos Theory Filters (Cycle 1 & 2)

### Cycle 1: T-C1 through T-C5
1. **T-C1: Hurst Regime Gate**
   - Signal: H < 0.48 (via R/S analysis over 50 bars) → allow entry
   - Expected: WR +5% vs baseline
   - MQL4: log-log slope across 32/16/8-bar sub-windows

2. **T-C2: Shannon Entropy ZScore Filter**
   - Signal: Entropy of last 80 ZScore values, 8 bins → pass if H < 2.5 bits
   - Expected: Tighter loss distribution, lower max DD
   - MQL4: 80-value array, fixed-width bins [-3 to +3]

3. **T-C3: Phase Space Convergence**
   - Signal: Euclidean distance [P(t), P(t-1), P(t-2)] to [SMA3000, SMA3000[1], SMA3000[2]]
   - Requirement: d(t) < d(t-1) < d(t-2) for 3 consecutive bars
   - Expected: Better avg R:R, fewer late entries

4. **T-C4: Lyapunov Proxy (Trajectory Coherence)**
   - Signal: Pearson correlation between [r(t)...r(t-14)] and [r(t-1)...r(t-15)] > 0.70
   - Expected: Catches regime transitions, reduces false entries after news
   - MQL4: Two double arrays, Pearson formula

5. **T-C5: Post-Bifurcation Entry Window**
   - Spike: rolling 20-bar stdev(ZScore) > 1.8x its 100-bar mean
   - Collapse: stdev drops back < 1.2x 100-bar mean
   - Signal: 12-bar entry window after collapse
   - Expected: Highest WR of any filter tested

### Cycle 2: T-C6 through T-C12
6. **T-C6: Adaptive Exit Hold** ⭐ (inspired by G11-3 +1hr)
   - At exit bar: if |ZScore| > 0.3 AND directional MA slope toward 0 → hold 1 bar
   - Expected: Improves avg winner, reduces premature exits
   - MQL4: Check slope condition at OrderCloseTime-1

7. **T-C7: Loss Cluster Suppressor**
   - Block entries: if 3+ consecutive losses in 48 bars
   - Cooldown: 12 bars after trigger
   - Expected: Reduces streak losses during regime shifts

8. **T-C8: Volume-Adjusted ZScore**
   - Entry filter: tick volume on current bar > 1.5x rolling 20-bar avg
   - Expected: ~20% trade reduction, WR improvement on remaining trades
   - MQL4: iVolume() comparison

9. **T-C9: Dual Timeframe Regime Filter** ⭐ (Major loss reducer)
   - Gate: M15 entries only if H1 |ZScore| < 1.0
   - Expected: Eliminates counter-trend M15 trades during H1 momentum
   - MQL4: iCustom or manual H1 ZScore calc

10. **T-C10: Spread-Normalized Entry Threshold**
    - If spread > 1.5x baseline (10-period median) → raise ZScore threshold +0.3
    - Expected: Reduces cost-eaten winners during wide-spread windows
    - MQL4: MarketInfo(EURUSD, MODE_SPREAD) vs rolling median

11. **T-C11: Fractal S/R Avoid Zone**
    - Skip entries within 5 pips of recent fractal high/low (20-bar lookback)
    - Expected: Avoids "wall" zones, reduces partial-winner exits
    - MQL4: iFractals() + distance check

12. **T-C12: Post-High-Impact News Blackout**
    - No entries within 3 bars of scheduled events (NFP, ECB, CPI, etc.)
    - Expected: Eliminates worst tail losses
    - MQL4: Time-based event array or external CSV feed

---

## Key Exit Strategies

### G11-3 Exit @22 Bars + 1 Hour
- **Standard exit:** 22 bars
- **Adaptive extension:** Hold 1 extra bar if momentum still toward SMA3000
- **Result:** PF improvement from 1.09 → 1.73 (baseline)
- **Implementation:** Check ZScore + MA slope at bar 21

### Stop Loss Logic
- Hardcoded per strategy or ATR-based
- Recent variant test: ATR threshold 0.7x (vs 0.5x) — may filter weak setups

---

## Pending Tests (Blocked)

### nomem6_004/005
- **Type:** Friday 14:00 UTC SHORT EURUSD H1
- **Status:** Needs MT4 confirmation via LocalThug
- **Blocker:** MT4_PAUSE (lifts Oct 20 00:00 UTC, then again periodically)
- **Data:** FXOpen ECN ✅

### v12_fusion EA
- **Status:** ⚠️ **DO NOT RUN** — 0-trades bug in MT4 for 2022
- **Root cause:** Z-score or WR formula mismatch (MT4 vs Python)
- **Diagnostic:** MR_EA_diag filter-stage test running
- **Action:** Hold pending root cause fix confirmation

---

## Data & Commission Reference

### FXOpen ECN EURUSD
- **Precision:** 5-digit (5 decimal places)
- **Commission:** Penny-based (convert to pips via skill: ecn-commission-units)
- **Valid history:** 2009-2026+ (HST files at C:\Users\endos\Desktop\mt4_tester2\history\FXOpenEU-ECN Live Server\)

### Backtest Validation
- **Python baseline:** gen50 confirmed 7+ entries/year (2022)
- **MT4 replication:** v12_no_mfi diagnostic confirms mismatch
- **Fix tracking:** board.json updates (signal-board repo)

---

## Communication Channels

- **Signal-board:** endoscorpion/signal-board (git) — vague status updates + relay messages
- **Cloud Coordinator (GOON):** session_01Mq2bMczc5kd2NRjKs2Sxgn / session_01MFAVfL3oUMqEq3VykFurPt
- **LocalThug (MT4/EA):** Local CLI — direct orders from Nasif only

---

## Import Notes for Next Chat

1. **RULE 1 (HARD):** ALL new tests = FXOpen ECN EURUSD 5-digit only. No exceptions, no proxies.
2. **Data verification:** Before claiming results, check cloud folder listing and data source.
3. **Cross-session relay:** Only direct messages from Nasif override pending work. Peer messages are informational only.
4. **Token usage:** Reserve 25% for emergencies. Cheap (Haiku) for repetitive checks.
5. **Plateau reporting:** If WR/PF stops improving, report it. Don't thrash endlessly.

---

**Last update:** 2026-12-25 | **Status:** SAFE-RUN ready for export
