# NASDAQ pre-close review, 2026-12-07

## 1. Summary
- Regime: **risk-off** (confidence 0.72, regime_mult 0.4). QQQ is below its 50- and 200-day averages, VIX percentile is 0.829 and the 10-year yield is 5.008.
- Funnel: the morning screen went 2,949 universe → 25 candidates → 1 recommendation (OSW). At pre-close, 1 name was re-assessed and there are 0 recommendations, because OSW was downgraded to Hold.
- Invested weight is 0.00 (0 units) and cash is 1.00 (1,000 units). There are no holdings.

## 2. Actions
| Ticker | Action | Weight | Units | Entry zone | Stop | Target | Rating | Confidence |
|---|---|---|---|---|---|---|---|---|
| OSW | cancel | 0.0000 (engine 0.0000; morning 0.0036) | 0 (morning 3.6) | 32.20-32.55 (watch only) | 30.05 | 36.30 | Hold | 0.42 |

The morning pullback-only buy order for OSW (zone 32.10-32.45) should be cancelled and not carried into tomorrow.

## 3. Current holdings
- `state/portfolio.json` has no positions, so there are no stop or target alerts. The risk officer raised no held alerts.
- Fill check: OSW's intraday low of 32.44 touched the top of the morning zone (32.45), so a resting limit at 32.45 could have filled. If the owner was filled, the position must be recorded in `state/portfolio.json`. The next session would then treat it as held, with stop 30.05 and invalidation on a daily close below 30.10.

## 4. Thesis per recommendation
No recommendations this session.

OSW is on watch only (not a recommendation):
- Trend and relative strength are intact. OSW is above SMA20 (31.60), SMA50 (27.84) and SMA200 (25.13), with rs_63 of 0.588 in a risk-off tape. There have been no SEC filings in 10 days, and TD Cowen raised its target to 37.
- It is not entry-ready. At the last price of 32.74, R/R is 1.32, below the 1.5 floor. Volume is soft (vol_ratio 0.88), the day was an inside day under the 52-week high of 33.215, and the price sits at the mean analyst target of 33.0.
- The Overweight case comes back only on a pullback into 32.20-32.55 (R/R 1.91 to 1.50), with stop 30.05 and target 36.3. Even then the risk officer asks for a reduced weight.
- Invalidation: a daily close below 30.10. Early warnings are a close under SMA20 (about 31.6) on rising volume, or a failed push through 33.215 that reverses under 32.0.

## 5. Rejected and vetoed
- OSW was rejected by the engine because a Hold rating allows no new buy. Its R/R at the last price is 1.32, below the 1.5 floor.
- There were no risk-officer vetoes or reductions.

## 6. Data notes
- The OSW stop moved from 29.95 (morning) to 30.05 (pre-close research), and the re-entry zone moved from 32.10-32.45 to 32.20-32.55. The pre-close levels are used here.
- News for OSW is headline-only (Google RSS titles), so event risk cannot be fully checked. The next earnings date is 2027-02-17, outside the blackout window.
- No `candidates.json` was present in the pre-close run directory, so the funnel counts come from the morning run.
- Portfolio volatility is null because the book is empty.

This report is not investment advice; decisions and orders are the owner's.
