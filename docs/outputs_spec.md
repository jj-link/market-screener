# Outputs Specification

This file defines every artifact the app writes to disk, with paths and columns. All outputs are deterministic.

## Conventions
- Root output directory: `out/`
- `<universe>` is the symbol list name, e.g., `SeedExamples`.
- `<yyyymmdd>` is the as-of date for the scan (local time).

---

## 1) Results (one row per symbol)
- **Path**: `out/results_<universe>_<yyyymmdd>.csv`
- **Purpose**: Snapshot of key metrics per symbol at as-of date.

Columns:
- `symbol`
- `asof_date`
- `left_peak_date`, `left_peak_price`
- `trough_date`, `trough_price`
- `current_price`
- `drawdown_pct`, `recovery_pct`, `unfinished_gap_pct`
- `trough_basing_days`, `curvature_coef`
- `ma100`, `ma100_slope`, `price_above_ma100`, `passes_momentum`
- `unfinished_flag`
- `composite_score`
- `trigger_date`  (most recent trigger if any)

---

## 2) Triggers (subset where indicator fired)
- **Path**: `out/triggers_<universe>_<yyyymmdd>.csv`
- **Purpose**: Symbols whose indicator triggered on or before `asof_date`.

Columns:
- `symbol`
- `trigger_date`
- `composite_score`
- `unfinished_gap_pct`, `drawdown_pct`, `recovery_pct`
- `trough_basing_days`
- `passes_momentum`

---

## 3) Indicator Daily (per symbol)
- **Path**: `out/indicator/<universe>/<symbol>.csv`
- **Purpose**: Daily time series for diagnostics and visualization.

Columns (daily):
- `date`, `close_adj`, `smoothed`
- `ma100`, `ma100_slope`, `price_above_ma100`
- `left_peak_date`, `left_peak_price`, `trough_date`, `trough_price`
- `drawdown_pct`, `recovery_pct`, `unfinished_gap_pct`, `trough_basing_days`, `curvature_coef`
- `passes_momentum`, `unfinished_flag`, `composite_score`, `trigger` (0/1)

---

## 4) Plots
- **Directory**: `out/plots/<universe>/`
- **Files**:
  - `<rank>_<symbol>.png`  — Annotated chart with price + smoothed curve, 100DMA, left-peak, trough, current, trigger markers.
  - `top_candidates.png`   — Bar chart of top scores (optional).
  - `*.html`               — Interactive Plotly variants when enabled.

Notes:
- Rank is the position by `composite_score` (1 = highest).
- PNGs are produced by default; HTML files are emitted when interactive mode is on.

---

## 5) Backtest Outputs (when backtesting is enabled)

### 5.1 Events log
- **Path**: `out/backtest/events_<universe>_<yyyymmdd>.csv`
- **Purpose**: Strategy trades with entries/exits and performance.

Columns:
- `symbol`, `trigger_date`, `entry_date`, `entry_price`
- `exit_date`, `exit_price`, `exit_rule`
- `hold_days`, `return_pct`, `max_drawdown_pct`

### 5.2 Forward-returns table
- **Path**: `out/backtest/forward_returns_<universe>_<yyyymmdd>.csv`
- **Purpose**: Signal quality snapshot ignoring exit logic; forward returns from trigger date.

Columns:
- `symbol`, `trigger_date`
- `fwd_21d`, `fwd_63d`, `fwd_126d`, `fwd_252d`

### 5.3 Summary
- **Path**: `out/backtest/summary_<universe>_<yyyymmdd>.csv`
- **Purpose**: Aggregated stats (hit rate, average/median return, pct_up, avg_time_to_peak, etc.).

---

## 6) Cache (optional)
- **Directory**: `out/cache/`
- **Purpose**: Optional cached price pulls per symbol to speed up reruns.

---

## Validation
- Column names and types are enforced by the Reporter and tested via `tests/unit/test_reporter_*.py`.
- The last row of each per-symbol Indicator CSV must reconcile with the corresponding row in Results CSV.
