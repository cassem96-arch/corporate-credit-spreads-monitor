# RESULTS: Corporate Credit Spreads (HY & IG OAS) Risk Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-02 to 2026-12-16** (766 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **870**
- Holiday / all-missing rows dropped: **11**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **28**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **766**

## Period summary (2024-01-02 to 2026-12-16)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| US High Yield OAS (`BAMLH0A0HYM2`) | 3.34% | 3.89% | +0.55 pp | 2.59% (2025-01-22) | 4.61% (2025-04-07) | 64 | Uptrend |
| US Investment Grade OAS (`BAMLC0A0CM`) | 1.04% | 1.03% | -0.01 pp | 0.73% (2026-01-22) | 1.21% (2025-04-09) | 57 | Uptrend |
| US BBB Corporate OAS (`BAMLC0A4CBBB`) | 1.29% | 1.29% | +0.00 pp | 0.92% (2026-05-29) | 1.49% (2025-04-09) | 52 | Uptrend |
| US CCC & Lower OAS (`BAMLH0A3HYC`) | 8.51% | 13.70% | +5.19 pp | 6.90% (2025-01-23) | 14.17% (2026-11-25) | 65 | Uptrend |
| 10-Year Treasury Yield (`DGS10`) | 3.88% | 4.90% | +1.02 pp | 3.63% (2024-09-16) | 5.31% (2026-10-05) | 48 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| US High Yield OAS | 2024 | 259 | 3.34% | 2.92% | -0.42 pp | 23 | 15 | 8 |
| US High Yield OAS | 2025 | 258 | 2.92% | 2.81% | -0.11 pp | 16 | 12 | 4 |
| US High Yield OAS | 2026 | 249 | 2.81% | 3.89% | +1.08 pp | 25 | 14 | 11 |
| US Investment Grade OAS | 2024 | 259 | 1.04% | 0.82% | -0.22 pp | 22 | 13 | 9 |
| US Investment Grade OAS | 2025 | 258 | 0.82% | 0.79% | -0.03 pp | 16 | 9 | 7 |
| US Investment Grade OAS | 2026 | 249 | 0.79% | 1.03% | +0.24 pp | 19 | 13 | 6 |
| US BBB Corporate OAS | 2024 | 259 | 1.29% | 1.02% | -0.27 pp | 18 | 12 | 6 |
| US BBB Corporate OAS | 2025 | 258 | 1.02% | 1.01% | -0.01 pp | 15 | 9 | 6 |
| US BBB Corporate OAS | 2026 | 249 | 1.01% | 1.29% | +0.28 pp | 19 | 12 | 7 |
| US CCC & Lower OAS | 2024 | 259 | 8.51% | 7.46% | -1.05 pp | 21 | 12 | 9 |
| US CCC & Lower OAS | 2025 | 258 | 7.46% | 8.85% | +1.39 pp | 20 | 14 | 6 |
| US CCC & Lower OAS | 2026 | 249 | 8.85% | 13.70% | +4.85 pp | 24 | 17 | 7 |
| 10-Year Treasury Yield | 2024 | 259 | 3.88% | 4.58% | +0.70 pp | 20 | 14 | 6 |
| 10-Year Treasury Yield | 2025 | 258 | 4.58% | 4.18% | -0.40 pp | 12 | 5 | 7 |
| 10-Year Treasury Yield | 2026 | 249 | 4.18% | 4.90% | +0.72 pp | 16 | 8 | 8 |

## Regime analysis (US High Yield OAS terciles)

Tercile cut points computed from `BAMLH0A0HYM2` over the analysis window: Low <= **2.85**, Medium, High > **3.17**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| US High Yield OAS | Low | 259 | 2.74% | -0.00 pp | +0.03 pp | 16 | 6.2% |
| US High Yield OAS | Medium | 260 | 3.02% | -0.00 pp | +0.05 pp | 25 | 9.6% |
| US High Yield OAS | High | 247 | 3.42% | +0.01 pp | +0.07 pp | 23 | 9.3% |
| US Investment Grade OAS | Low | 259 | 0.78% | -0.00 pp | +0.01 pp | 13 | 5.0% |
| US Investment Grade OAS | Medium | 260 | 0.85% | -0.00 pp | +0.01 pp | 23 | 8.8% |
| US Investment Grade OAS | High | 247 | 0.97% | +0.00 pp | +0.01 pp | 21 | 8.5% |
| US BBB Corporate OAS | Low | 259 | 0.98% | -0.00 pp | +0.01 pp | 13 | 5.0% |
| US BBB Corporate OAS | Medium | 260 | 1.07% | -0.00 pp | +0.01 pp | 20 | 7.7% |
| US BBB Corporate OAS | High | 247 | 1.20% | +0.00 pp | +0.01 pp | 19 | 7.7% |
| US CCC & Lower OAS | Low | 259 | 8.65% | -0.00 pp | +0.05 pp | 16 | 6.2% |
| US CCC & Lower OAS | Medium | 260 | 8.90% | -0.00 pp | +0.07 pp | 25 | 9.6% |
| US CCC & Lower OAS | High | 247 | 10.12% | +0.02 pp | +0.11 pp | 24 | 9.7% |
| 10-Year Treasury Yield | Low | 259 | 4.44% | +0.00 pp | +0.03 pp | 18 | 7.0% |
| 10-Year Treasury Yield | Medium | 260 | 4.29% | +0.00 pp | +0.04 pp | 14 | 5.4% |
| 10-Year Treasury Yield | High | 247 | 4.35% | -0.00 pp | +0.05 pp | 16 | 6.5% |
