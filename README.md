# Corporate Credit Spreads (HY & IG OAS) Risk Monitor

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Tracks ICE BofA option-adjusted spreads (OAS) across U.S. Investment Grade, BBB, High Yield, and distressed CCC-rated corporate bonds alongside the 10-year Treasury benchmark to spot credit-market stress early.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-16`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-02 to 2026-12-16)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **766 trading days** analyzed (`2024-01-02` to `2026-12-16`), with **0** missing values remaining after cleaning.
- **US High Yield OAS (`BAMLH0A0HYM2`)**: latest **3.89%** (+0.55 pp vs end-2023), currently in **Uptrend**.
- **Period range for US High Yield OAS**: low of **2.59%** (2025-01-22) to high of **4.61%** (2025-04-07).
- **Unusual-move alerts**: **64** flagged for `BAMLH0A0HYM2` (|change| > 2x prior 20-period std dev).
- **US Investment Grade OAS (`BAMLC0A0CM`)**: latest **1.03%** (-0.01 pp since end-2023).
- **US BBB Corporate OAS (`BAMLC0A4CBBB`)**: latest **1.29%** (+0.00 pp since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `BAMLH0A0HYM2` | US High Yield OAS | Daily, percent | [BAMLH0A0HYM2](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) | 2026-12-18 04:45 CT | 2023-12-18 to 2026-12-16 |
| `BAMLC0A0CM` | US Investment Grade OAS | Daily, percent | [BAMLC0A0CM](https://fred.stlouisfed.org/series/BAMLC0A0CM) | 2026-12-18 04:45 CT | 2023-12-18 to 2026-12-16 |
| `BAMLC0A4CBBB` | US BBB Corporate OAS | Daily, percent | [BAMLC0A4CBBB](https://fred.stlouisfed.org/series/BAMLC0A4CBBB) | 2026-12-18 04:45 CT | 2023-12-18 to 2026-12-16 |
| `BAMLH0A3HYC` | US CCC & Lower OAS | Daily, percent | [BAMLH0A3HYC](https://fred.stlouisfed.org/series/BAMLH0A3HYC) | 2026-12-18 04:45 CT | 2023-12-18 to 2026-12-16 |
| `DGS10` | 10-Year Treasury Yield | Daily, percent | [DGS10](https://fred.stlouisfed.org/series/DGS10) | 2026-12-18 04:45 CT | 1962-01-02 to 2026-12-16 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `US High Yield OAS` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
