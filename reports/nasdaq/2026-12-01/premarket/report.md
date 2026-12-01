# NASDAQ premarket report, 2026-12-01

## 1. Summary
- **Regime:** risk-off (confidence 0.62, fragile). QQQ is below its 50- and 200-day averages (ret_21 -7.99%) despite a +8.17% 5-day bounce. Tech and semis lag; XLV, XLP, XLY and XLC lead.
- **Funnel:** 2,953 universe → 2,848 with history → 989 liquid → 60 info pool → 25 candidates → 8 finalists → 2 recommendations (6 rejected as Hold, 0 vetoed).
- **Book:** 1.64% invested (16.4 of 1,000 notional units, both in Healthcare) and 98.36% cash.

## 2. Actions

| Ticker | Action | Weight | Units | Entry zone | Stop | Target | Rating | Confidence |
|---|---|---|---|---|---|---|---|---|
| GMAB | buy (limit in zone only) | 0.0083 | 8.3 | 55.8 - 57.2 | 53.4 | 64.15 | Overweight | 0.42 |
| IDXX | buy (limit in zone only) | 0.0081 | 8.1 | 696.0 - 708.0 | 670.0 | 795.5 | Overweight | 0.38 |
| Cash | - | 0.9836 | 983.6 | - | - | - | - | - |

Both weights equal the engine weights; the PM made no adjustment. The risk officer already cut them (GMAB x0.75, IDXX x0.8). The regime multiplier is 0.4 and both ratings are Overweight with sub-0.45 confidence, so nothing argues for sizing up.

## 3. Current holdings
- No holdings (`state/portfolio.json`: 1,000 cash units, no positions). There are no stop or target checks to run and no held-position alerts.

## 4. Theses

**GMAB (Genmab ADS), Healthcare**
- A profitable biotech (operating margin 30.6%, strong FCF, low dilution risk) in a clean uptrend above SMA20/50/200. XLV is a leading sector while tech drives the risk-off tape.
- The 55.8-57.2 pullback zone near the 11/25-11/27 consolidation gives 2.47 R/R from 56.5 to 64.15. There is no earnings date or binary event before 2027-02-10.
- Risks: it is overbought (RSI14 70.7, 7.5% above SMA20) on fading volume, the cause of the 10-28 gap is unexplained, and the target needs a break of the 59.97 52-week high. Pre-market 57.55 is above the zone (R/R 1.39 at the 57.89 close fails the 1.5 rule), so do not chase.
- **Invalidation:** a daily close below 53.4, or a failed test of 59.97 followed by a close back under 55.

**IDXX (IDEXX Laboratories), Healthcare**
- A quality compounder (operating margin 32.5%, net income +15.5% YoY) whose Nov 2 post-earnings gap has held. It closed 709.24, above SMA20/50/200.
- From the 702 mid-zone, R/R to 795.5 against 670 is about 2.9. There is no earnings or filing event before 2027-02-01.
- Risks: the Nov 30 bar was a roughly 2x-volume failed breakout from 734.13, price sits at the 717.17 mean analyst target, forward P/E is about 42 with ^TNX near 5.0, and beta is 1.54. Consider partial profits near 734.
- **Invalidation:** a daily close below 670 (under the 672.72 10-day swing low and the post-earnings base).

**Portfolio note:** both names are Healthcare, so the book is one correlated defensive-growth bet. At 1.64% combined it is far inside the 30% sector cap. Lessons item 8 (healthcare concentration, GMAB recurrence) is noted.

## 5. Rejected and vetoed
- **PGNY**: Hold. R/R is about 1.46 at the close and 1.40 pre-market (below 1.5). Re-rate if price trades into 35.9-36.5 and holds 34.94.
- **CDNA**: Hold (bear won). R/R is 1.20 at the close and 0.86 pre-market, beta 2.49, valuation is rich and decelerating.
- **COLM**: Hold (bear won). Rejected at the 81.6 high, price is above the 73.0 mean target, and R/R to resistance is about 0.9.
- **CVCO**: Hold (bear won). R/R is about 1.0 at the last price, with a reversal bar at the 719.55 high and a wide stop.
- **TGTX**: Hold. R/R is 1.29 pre-market and 1.18 at the close. It has single-product risk and 27% short interest. Re-rate on a fill at or below 67.55.
- **CRVL**: Hold. R/R is 0.9 at the last price, it was rejected at the 94.79 high on 1.5x volume, and liquidity is thin.
- **Vetoed:** none.
- **Dropped at triage (17):** XERS, SLN, UPBD, SNY, ROIV (overbought or extended); KYMR (extended, large stock offering, insider selling); SGRY (pending buyout); MRNA, ULCC (risk too wide); AZTA, KOD (extended or unconfirmed); AMPH, CRCT, TRUP (thin liquidity, redundancy or insider selling); ADMA (22.6% off its high); GCT, FLYW (tech, a lagging sector).

## 6. Data notes
- Some Yahoo info and news fetches were rate-limited (HTTP 401/429) during the screen. Several candidates have null sector/industry or revenueGrowth fields (for example UPBD, CRCT, KOD), and PGNY's news coverage was thin (Google RSS 429). The regime view is built from price data only.
- **No sentiment cards were produced this run**, so the ratings rest on technical, fundamental and news-headline evidence without a sentiment input.
- GMAB's technical card wrongly placed the pre-market quote inside the entry zone. The risk review caught this, and the call above uses the corrected reading (57.55 is above 57.2).
- The cause of GMAB's 10-28 gap and the CRVL 11/25 gap drivers are unverified (RSS titles only).

This report is not investment advice; decisions and orders are the owner's.
