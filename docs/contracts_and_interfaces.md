# Contracts and Interfaces (Source of Truth)

This document defines the exact function signatures, dataclasses, and schemas each module must implement. Unit tests will mock these contracts.

## Common Types
```python
from dataclasses import dataclass
from datetime import date
from typing import Optional, List, Dict, Any
import pandas as pd

PriceFrame = pd.DataFrame  # index: pd.DatetimeIndex (tz-naive), cols: see below

# PriceFrame columns (required):
# - close_adj: float
# - volume: float (optional for some ETFs, but preferred)
# optional: open, high, low (floats)
```

### Dataclasses
```python
@dataclass
class TickerMeta:
    """Thin metadata about a symbol, used for labeling and basic filters.

    - symbol: canonical ticker string (e.g., "URA").
    - name: human-readable security or fund name.
    - exchange/sector/industry: optional descriptors if available.
    - last_close: latest adjusted close (helps with price filter).
    - addv60: average daily dollar volume over the last ~60 trading days.
    """
    symbol: str
    name: Optional[str] = None
    exchange: Optional[str] = None
    sector: Optional[str] = None
    industry: Optional[str] = None
    last_close: Optional[float] = None
    addv60: Optional[float] = None  # used by liquidity filters

@dataclass
class StructurePts:
    """Structural points that define the half-pipe pattern for one series.

    - left_peak_date/price: the major high before the big decline (left wall).
    - trough_date/price: the major low after the decline (bottom/base area).
    - current_date/price: the most recent date and adjusted close we analyze.
    """
    left_peak_date: date
    left_peak_price: float
    trough_date: date
    trough_price: float
    current_date: date
    current_price: float

@dataclass
class PatternMetrics:
    """Shape metrics derived from `StructurePts` and the smoothed log-price.

    - drawdown_pct: (left_peak - trough) / left_peak
    - recovery_pct: (current - trough) / trough
    - unfinished_gap_pct: (left_peak - current) / left_peak
    - trough_basing_days: days price remained in a band near the trough
    - curvature_coef: quadratic coefficient (>0 implies convex / U-shape)
    """
    drawdown_pct: float
    recovery_pct: float
    unfinished_gap_pct: float
    trough_basing_days: int
    curvature_coef: float

@dataclass
class Indicators:
    """Momentum indicators evaluated at a given date (or last row).

    - ma100: 100-day moving average value
    - ma100_slope: daily slope/derivative of the 100DMA
    - price_above_ma100: convenience boolean for gating
    """
    ma100: float
    ma100_slope: float
    price_above_ma100: bool

@dataclass
class IndicatorParams:
    """Parameters controlling indicator computation and trigger gating.

    - smoothing_*: method and hyperparameters for noise reduction.
    - *_min: threshold gates for validity of an unfinished half-pipe.
    - curvature_pos: require positive curvature (convex U-shape).
    - require_*: momentum gates (price above MA, positive slope).
    - persistence_days: consecutive days gates must hold before first trigger.
    - cooldown_days: suppress new triggers for this many days after one fires.
    """
    smoothing_method: str = "savgol"
    smoothing_window: int = 31
    smoothing_polyorder: int = 2
    drawdown_min: float = 0.40
    basing_days_min: int = 60
    recovery_min: float = 0.30
    unfinished_gap_min: float = 0.10
    curvature_pos: bool = True
    require_price_above_ma100: bool = True
    require_ma100_slope_pos: bool = True
    persistence_days: int = 3
    cooldown_days: int = 60

@dataclass
class ScoreParams:
    """Weights for composite score used for ranking, not gating.

    The weights should sum to ~1.0; gates still decide trigger eligibility.
    """
    w_drawdown: float = 0.25   # reward deeper prior decline
    w_recovery: float = 0.25   # reward stronger right-side rise
    w_gap: float = 0.20        # reward still being below left peak (unfinished)
    w_curvature: float = 0.15  # reward convex shape
    w_basing: float = 0.10     # reward time spent basing near trough
    w_momentum: float = 0.05   # small boost if momentum gate passes

@dataclass
class FilterRules:
    """Filters to prune symbol lists before scanning.

    - min_price: enforce a minimum adjusted close (avoid pennies).
    - min_addv: minimum average daily dollar volume (liquidity).
    - min_years: require sufficient history for multi-year shapes.
    """
    min_price: float = 3.0
    min_addv: float = 10_000_000.0
    min_years: int = 3

@dataclass
class StratRules:
    """Backtest strategy rules for entries/exits.

    - entry_timing: enter at signal close or next open.
    - time_stop_days: maximum holding period.
    - target_reclaim_left_peak: exit when left-peak is reclaimed.
    - trend_break_ma100_days: exit if below 100DMA for N days.
    - hard_stop_pct: protective stop from entry price.
    """
    entry_timing: str = "close"  # or "next_open"
    time_stop_days: int = 252
    target_reclaim_left_peak: bool = True
    trend_break_ma100_days: int = 10
    hard_stop_pct: float = -0.20

@dataclass
class TickerResult:
    """Per-symbol snapshot at as-of date used for results/triggers CSVs.

    - pts: structural points
    - metrics: shape metrics
    - indicators: momentum snapshot
    - composite_score: for ranking and Top-N plots
    - unfinished_flag: whether left peak not yet reclaimed
    - trigger_date: most recent trigger (if any)
    """
    symbol: str
    asof_date: date
    pts: StructurePts
    metrics: PatternMetrics
    indicators: Indicators
    composite_score: float
    unfinished_flag: bool
    trigger_date: Optional[date]

@dataclass
class BacktestEvent:
    """One completed trade generated by the strategy runner.

    Captures entry/exit, rule used, holding period, return and max drawdown.
    """
    symbol: str
    trigger_date: date
    entry_date: date
    entry_price: float
    exit_date: date
    exit_price: float
    exit_rule: str
    hold_days: int
    return_pct: float
    max_drawdown_pct: float

@dataclass
class BacktestResult:
    """Aggregate backtest output with full event log and summary stats."""
    events: List[BacktestEvent]
    summary: Dict[str, Any]
```

## Module Contracts

### DataProvider (interface)
```python
class DataProvider:
    def get_price_history(self, symbol: str, start: Optional[date] = None, end: Optional[date] = None) -> PriceFrame:
        """Returns daily adjusted OHLCV with at least 'close_adj' and 'volume'. Index = DatetimeIndex."""
        raise NotImplementedError

    def get_metadata(self, symbol: str) -> TickerMeta:
        """Returns metadata used for filtering (e.g., ADDV)."""
        raise NotImplementedError
```

### UniverseProvider
```python
class UniverseProvider:
    def load(self, name: str) -> List[str]:
        """Load symbols from data/universes/<name>.csv (expects columns: symbol,name)."""
        ...

    def apply_filters(self, symbols: List[str], rules: FilterRules, dp: DataProvider) -> List[str]:
        """Filter by price, ADDV, and history length."""
        ...
```

### Preprocessor
```python
class Preprocessor:
    def to_log(self, df: PriceFrame) -> PriceFrame: ...
    def smooth(self, df: PriceFrame, method: str = "savgol", window: int = 31, polyorder: int = 2) -> PriceFrame: ...
    def validate(self, df: PriceFrame, min_years: int = 3) -> None: ...
```

### PatternDetector
```python
class PatternDetector:
    def find_structure(self, df: PriceFrame) -> StructurePts:
        """Find left_peak (max before trough), trough (global min), and current."""
        ...

    def compute_metrics(self, df: PriceFrame, pts: StructurePts, params: IndicatorParams) -> PatternMetrics:
        """Compute drawdown, recovery, unfinished gap, basing days, curvature (quad fit on smoothed log)."""
        ...
```

### MomentumFilter
```python
class MomentumFilter:
    def compute_daily(self, df: PriceFrame, window: int = 100) -> PriceFrame:
        """Return df with columns ma100, ma100_slope, price_above_ma100 (bool)."""
        ...

    def passes(self, row: pd.Series, require_above: bool = True, require_slope_pos: bool = True) -> bool:
        ...
```

### Indicator (no look-ahead)
```python
class Indicator:
    def compute(self, df: PriceFrame, params: IndicatorParams) -> pd.DataFrame:
        """
        Returns IndicatorFrame with columns:
          - close_adj, smoothed, ma100, ma100_slope, price_above_ma100
          - left_peak_date, left_peak_price, trough_date, trough_price
          - drawdown_pct, recovery_pct, unfinished_gap_pct, trough_basing_days, curvature_coef
          - passes_momentum, unfinished_flag, composite_score, trigger (0/1)
        """
        ...
```

### Scorer
```python
class Scorer:
    def score(self, metrics: PatternMetrics, passes_momentum: bool, params: ScoreParams) -> float: ...
```

### Backtester
```python
class Backtester:
    def forward_returns(self, df: PriceFrame, triggers: List[date], horizons: List[int]) -> pd.DataFrame: ...
    def run_strategy(self, df: PriceFrame, indicator: pd.DataFrame, rules: StratRules) -> BacktestResult: ...
```

### Plotter
```python
class Plotter:
    def symbol_overview(self, df: PriceFrame, indicator: pd.DataFrame, pts: StructurePts, outpath: str) -> None: ...
    def top_board(self, results: List[TickerResult], outpath: str, top_n: int = 20) -> None: ...
```

### Reporter
```python
class Reporter:
    def write_results(self, results: List[TickerResult], outdir: str) -> str: ...
    def write_triggers(self, results: List[TickerResult], outdir: str) -> str: ...
    def write_indicator(self, symbol: str, ind: pd.DataFrame, outdir: str) -> str: ...
    def write_backtest(self, bt: BacktestResult, outdir: str) -> dict: ...
```

## Column Schemas (IndicatorFrame)
- index: date
- columns:
  - close_adj, smoothed
  - ma100, ma100_slope, price_above_ma100
  - left_peak_date, left_peak_price, trough_date, trough_price
  - drawdown_pct, recovery_pct, unfinished_gap_pct, trough_basing_days, curvature_coef
  - passes_momentum, unfinished_flag, composite_score, trigger
