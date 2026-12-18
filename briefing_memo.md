# Market Briefing Memo: Corporate Credit Spreads (HY & IG OAS) Risk Monitor

**As of 2026-12-16**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-16**, **US High Yield OAS (`BAMLH0A0HYM2`)** stood at **3.89%**, a move of **+0.55 pp** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **64** unusual-move alerts flagged across the 766-trading day window.

## Current dashboard snapshot

- **US High Yield OAS (`BAMLH0A0HYM2`)**: latest **3.89%** (+0.55 pp since end-2023), range 2.59% to 4.61%, currently in **Uptrend** (MA20: 3.68%, MA50: 3.45%).
- **US Investment Grade OAS (`BAMLC0A0CM`)**: latest **1.03%** (-0.01 pp since end-2023), range 0.73% to 1.21%, currently in **Uptrend** (MA20: 0.97%, MA50: 0.92%).
- **US BBB Corporate OAS (`BAMLC0A4CBBB`)**: latest **1.29%** (+0.00 pp since end-2023), range 0.92% to 1.49%, currently in **Uptrend** (MA20: 1.22%, MA50: 1.15%).
- **US CCC & Lower OAS (`BAMLH0A3HYC`)**: latest **13.70%** (+5.19 pp since end-2023), range 6.90% to 14.17%, currently in **Uptrend** (MA20: 13.77%, MA50: 13.37%).
- **10-Year Treasury Yield (`DGS10`)**: latest **4.90%** (+1.02 pp since end-2023), range 3.63% to 5.31%, currently in **Downtrend** (MA20: 4.95%, MA50: 5.01%).

## Extremes and risk alerts

- **US High Yield OAS period low**: 2.59% on **2025-01-22**.
- **US High Yield OAS period high**: 4.61% on **2025-04-07**.
- **Regime thresholds (US High Yield OAS)**: Low <= **2.85**, High > **3.17**.

## What to watch

- Whether High Yield OAS widens above its upper regime threshold, historically a leading warning for equity drawdowns.
- Whether CCC spreads diverge from BBB spreads, signaling selective distress among lower-rated borrowers.

*Data: Federal Reserve Bank of St. Louis (FRED) series BAMLH0A0HYM2, BAMLC0A0CM, BAMLC0A4CBBB, BAMLH0A3HYC, DGS10. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
