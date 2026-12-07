# NASDAQ premarket, 2026-12-07

## Summary
- Regime: **risk-off** (confidence 0.72). QQQ, SPY and IWM are all below their 50- and 200-day averages, tech and semis lead the decline, and defensives (XLP, XLV, XLU) lead.
- Funnel: 2,949 universe → 2,843 with history → 976 liquid → 60 info pool → 25 candidates → 8 researched finalists → 1 recommendation (OSW).
- Invested 0.36% (3.6 units of 1,000), cash 99.64%. The minimum cash floor is 10%.

## Actions
| Ticker | Action | Weight | Units | Entry zone | Stop | Target | Rating | Confidence |
|---|---|---|---|---|---|---|---|---|
| OSW | buy (pullback only) | 0.36% | 3.6 | 32.10-32.45 | 29.95 | 36.30 | Overweight | 0.42 |

The engine weight is 0.0036, and the PM did not adjust it. Sizing is Kelly-bound, then scaled by the risk-off multiplier of 0.4, the Overweight conviction multiplier of 0.6 and a 0.75 cut from the risk officer. The loss at the stop is about 0.03% of the portfolio.

## Current holdings
- The book has no positions (all 1,000 units are in cash), so there are no stop or target alerts. The risk review raised no held alerts.

## Thesis
**OSW (OneSpaWorld), Consumer Cyclical / Leisure**
1. Earnings drive the uptrend: Q3 net income was up 16% YoY with margins expanding and low dilution risk. The stock holds above SMA20/50/200 near its all-time high while QQQ is risk-off, which is real non-tech relative strength.
2. No earnings, filing or binary event falls before 2027-02-17, and the name adds no AI or semis concentration.
3. It is extended (RSI 67, up about 47% in 63 days, at the mean analyst target of about 33.0, rich valuation, slowing revenue growth). Reward/risk is about 1.7 at 32.30 and only about 1.2 at the last price of 32.84, so this is a small starter that should be filled only on a pullback.
- **Invalidation:** a daily close below 30.10 (the 20-day swing low). An early warning is a close back under the 20-day SMA near 31.5 on rising volume. If the entry does not fill by 32.45, skip it.

## Rejected and vetoed
The risk officer vetoed nothing. The 7 names below were rejected because a Hold rating allows no new buy:
- **AZTA**: reward/risk is about 1.3 at the last price, with resistance at 51.46, fading volume and a rich valuation.
- **CDNA**: reward/risk is about 0.86 to 90.87, with beta about 2.5, insider selling and a risk-off tape.
- **CRCT**: reward/risk is about 1.39 at 9.32, price is about double the mean analyst target, insiders keep selling and the name is tech in a tech-led decline.
- **GDYN**: it is extended, priced above the analyst target, the stop sits only about 0.85 ATR away and reward/risk to the first resistance is about 1.4.
- **KOD**: reward/risk is about 1.1, cash runway is short with high dilution risk, and volume is fading.
- **PGNY**: reward/risk is about 1.17 at the last price, Barclays downgraded it, insiders are selling and the same gap-hold setup has lagged when listed before.
- **XNCR**: the target needs a breakout through 43.29 with no catalyst, reward/risk to the high is about 1.4 and short interest is 22%.

## Data notes
- The OSW recommendation is priced at the 32.30 entry. The last close of 32.84 is above the entry zone, so the buy depends on a pullback that may not happen.
- OSW news evidence is headline-only, and several of its headlines are option-chain or unrelated listings (for example HGV). The risk officer cited this in the 0.75 cut.
- `sector` and `industry` are null for the first 7 candidates in candidates.json (including GDYN and CRCT); the data provider's info endpoint returned authorization errors during screening. Research cards supplied sectors for the finalists.
- Candidate headline feeds are noisy (option-chain pages, ticker collisions such as KOD/crypto, XERS/"Gen Xers", VRDN.CN), so news input was weak across the funnel.
- `state/portfolio.json` has `as_of: null` and no positions, so the book was treated as all cash at 1,000 units.

This report is not investment advice; decisions and orders are the owner's.
