# NASDAQ preclose report, 2026-12-01

## 1. Summary
- **Regime:** risk-off (confidence 0.62, fragile). QQQ is still below its 50- and 200-day averages (ret_21 -7.99%) despite a +8.17% 5-day bounce. XLV, XLP, XLY and XLC lead; XLK and SMH lag. ^TNX is near 5.0.
- **Funnel:** the morning funnel stands (2,953 universe → 25 candidates → 8 finalists → 2 recommendations). This session re-checked those 2 with intraday prices: both are confirmed, 0 cancelled, 0 vetoed.
- **Book:** 1.59% invested (15.9 of 1,000 notional units, both in Healthcare) and 98.41% cash. The morning book was 1.64% invested.

## 2. Actions

| Ticker | Action | Weight | Units | Entry zone | Stop | Target | Rating | Confidence |
|---|---|---|---|---|---|---|---|---|
| GMAB | buy-confirm (limit in zone, prefer near 56) | 0.0087 | 8.7 | 55.8 - 57.2 | 53.4 | 64.0 | Overweight | 0.42 |
| IDXX | buy-confirm (limit in zone only, no chase) | 0.0072 | 7.2 | 698.0 - 710.0 | 670.0 | 795.5 | Overweight | 0.38 |
| Cash | - | 0.9841 | 984.1 | - | - | - | - | - |

Both weights equal the engine weights; the PM made no adjustment. Changes from the morning:
- **GMAB:** weight 0.0083 → 0.0087. The risk-officer cut was eased from x0.75 to x0.8 because price is now in the zone. Target 64.15 → 64.0.
- **IDXX:** weight 0.0081 → 0.0072. The cut is still x0.8 and the engine resized it from updated inputs. The zone moved from 696-708 to 698-710.

The regime multiplier is 0.4 and both names are Overweight with confidence below 0.45, so nothing argues for sizing up.

## 3. Current holdings
- No holdings (`state/portfolio.json`: 1,000 cash units, no positions). There are no stop or target checks to run and no holding is near its stop. The risk review raised no held-position alerts.
- For reference if filled: GMAB's last price of 57.17 is 6.6% above its 53.4 stop, and IDXX's 711.23 is 5.8% above its 670 stop.

## 4. Theses

**GMAB (Genmab A/S), Healthcare**
- This is a profitable biotech (operating margin 30.6%, positive FCF, no SEC filings in 10 days) in a strong uptrend above SMA20 53.98, SMA50 45.67 and SMA200 32.80. XLV is a leading sector in a risk-off tape driven by tech.
- The morning chase problem has resolved. Intraday last 57.17, down from the 57.89 prior close on no news, is at the top of the 55.8-57.2 zone. RSI14 has eased to 67.6. R/R is about 1.81 at the last price and 2.42 at the 56.5 midpoint, both above the 1.5 floor. A fill near 56 is still preferred.
- Risks: volume is fading (vol_ratio 0.62), the 64.0 target needs a break of the 59.97 52-week high only about 1.1R away, and the cause of the 29.3M-share 10-28 gap is still unexplained (an M&A pin is possible). Above 57.2 the R/R slides toward the floor, so do not chase.
- **Invalidation:** a daily close below 53.4 (under the 11/24 swing low of 53.57), or a failed test of 59.97 followed by a close back under 55.

**IDXX (IDEXX Laboratories), Healthcare**
- This is a quality compounder (operating margin 32.5%; net income +15.5% and revenue +9.9% YoY) whose Nov 2 post-earnings gap has held. Last 711.23 is above SMA20 696.45, SMA50 603.49 and SMA200 575.59.
- Today's inside session (702.86-717.93, flat against the 709.24 prior close) neither extended nor repaired the Nov 30 heavy-volume reversal from 734.13. R/R to 795.5 is about 2.7 from the 704 mid-zone and about 2.0 at the last price. There is no earnings or filing event before 2027-02-01.
- Risks: price is just above the zone and at the 717.17 mean analyst target, beta is 1.54 in a risk-off regime, forward P/E is about 42 with ^TNX near 5.0, and 734.13 resistance is only about 0.9R away. Take partial profits near 734 if filled.
- **Invalidation:** a daily close below 670 (under the 672.72 10-day swing low and the post-earnings base), or a second heavy-volume rejection at 734.13.

**Portfolio note:** both names are Healthcare, so the book is one correlated defensive-growth bet. At 1.59% combined it is far inside the 30% sector cap. Lessons item 8 (healthcare concentration, GMAB recurrence) is noted. Both entries are limit orders inside the zone only. If either zone is not reached by the close, the order simply does not fill; it is not to be chased tomorrow without a fresh run.

## 5. Rejected and vetoed
- **Vetoed:** none (risk review: 0 vetoes, 2 reductions at x0.8).
- **Rejected this session:** none. The engine kept both morning recommendations.
- **Morning rejections still stand** (not re-assessed this session): PGNY (R/R below 1.5), CDNA (bear won, R/R 1.20), COLM (rejected at the high, R/R about 0.9), CVCO (R/R about 1.0, reversal bar), TGTX (R/R 1.29, single-product risk), CRVL (R/R 0.9, thin liquidity).

## 6. Data notes
- Intraday prices are about 15 minutes delayed. The packets use intraday.last (GMAB 57.17, IDXX 711.23) as the daily close, so today's bar is partial (IDXX volume 243,643 so far).
- There is no `candidates.json` in the preclose run dir. The funnel counts are carried over from the premarket report.
- The regime view is built from price data only, because of Yahoo rate-limit errors earlier in the day. Both name packets report news_status ok (GMAB 3 items, IDXX 16 items, mostly aggregator and title-only RSS).
- GMAB's 10-23 and 10-28 volume spikes are still unexplained by the packet. GMAB's SEC quarterly revenue and net income series are empty.
- IDXX's profile fiftyTwoWeekHigh (739.15) differs from the daily-bar high (734.13). The bar-based level is used.
- No debate was held this session for either name (debate_winner: skipped; the morning debate was a draw for both). Both ratings carry over from the morning research.

This report is not investment advice; decisions and orders are the owner's.
