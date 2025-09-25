# Config and CLI

## Config dataclasses (config.py)
```python
from dataclasses import dataclass
from typing import List

@dataclass
class ScanParams:
    universe: str = "SeedExamples"
    asof: str = "today"  # ISO date or "today"
    smoothing_method: str = "savgol"
    smoothing_window: int = 31
    smoothing_polyorder: int = 2
    drawdown_min: float = 0.40
    basing_days_min: int = 60
    recovery_min: float = 0.30
    unfinished_gap_min: float = 0.10
    require_price_above_ma100: bool = True
    require_ma100_slope_pos: bool = True
    persistence_days: int = 3
    cooldown_days: int = 60
    plots_enabled: bool = True
    interactive_plots: bool = False
    top_n_plots: int = 20
    threads: int = 4

@dataclass
class BacktestParams:
    horizons: List[int] = (21, 63, 126, 252)
    entry_timing: str = "close"
    time_stop_days: int = 252
    target_reclaim_left_peak: bool = True
    trend_break_ma100_days: int = 10
    hard_stop_pct: float = -0.20
```

## CLI (cli.py)
```
# Indicator-only scan
python -m halfpipe.cli scan --universe SeedExamples --asof today --plots true --top-n 20

# Backtest using indicator
python -m halfpipe.cli backtest --universe SeedExamples --asof today \
  --entry close --time-stop 252 --hard-stop -0.2 --trend-break 10

# Parameters (selected)
--smoothing-window 31 --smoothing-polyorder 2 \
--drawdown-min 0.40 --basing-days-min 60 --recovery-min 0.30 --unfinished-gap-min 0.10 \
--require-above-ma100 true --require-ma100-slope-pos true \
--persistence 3 --cooldown 60 --threads 4
```

## File Locations
- Universes: `data/universes/<name>.csv`
- Outputs: `out/` (results, triggers, indicator CSVs, plots, backtest)
