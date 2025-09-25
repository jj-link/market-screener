# Architecture and Diagrams

This document captures the complete design for the Half-Pipe Screener. It is source-of-truth for modules, interfaces, data flows, and outputs.

## Glossary
- Universe: the list of symbols to scan in a run (e.g., `SeedExamples`, `SP500`).

## Repository layout (planned)
```
src/halfpipe/
  data_provider.py
  universe.py
  preprocess.py
  pattern.py
  indicator.py
  momentum.py
  score.py
  backtest.py
  plotting.py
  report.py
  service.py
  cli.py
  config.py

data/universes/
  SeedExamples.csv

out/
  results_*.csv, triggers_*.csv
  indicator/<universe>/<symbol>.csv
  plots/<universe>/*.png, *.html
  backtest/events_*.csv, forward_returns_*.csv, summary_*.csv

tests/
  unit/, integration/, fixtures/
```

## System Overview (components)
```mermaid
graph LR
  CLI[CLI / Scripts] --> Service[ScreenerService]
  Service --> Univ[UniverseProvider]
  Service --> DP[DataProvider]
  Service --> Pre[Preprocessor]
  Service --> Det[PatternDetector]
  Service --> Mom[MomentumFilter]
  Service --> Ind[Indicator]
  Service --> Scr[Scorer]
  Service --> BT[Backtester]
  Service --> Plot[Plotter]
  Service --> Rep[Reporter]

  DP -. pluggable .- YF[YFinanceDataProvider]
  Univ -->|CSV lists| DataFiles[(data/universes/*.csv)]
  Rep -->|CSV| OutCSV[(out/*.csv)]
  Plot -->|PNGs/HTML| OutPlots[(out/plots/)]
  BT -->|reports| OutBT[(out/backtest/)]
```

## Core Class Diagram
```mermaid
classDiagram
  direction LR

  class DataProvider {
    <<interface>>
    +get_price_history(symbol: str, start: date|None, end: date|None) : PriceFrame
    +get_metadata(symbol: str) : TickerMeta
  }
  class YFinanceDataProvider {
    +get_price_history(...)
    +get_metadata(...)
    -_session
  }
  DataProvider <|.. YFinanceDataProvider

  class UniverseProvider {
    +load(name: str) : list~str~
    +apply_filters(symbols: list~str~, rules: FilterRules, dp: DataProvider) : list~str~
  }

  class Preprocessor {
    +to_log(df: PriceFrame) : PriceFrame
    +smooth(df: PriceFrame, method: str="savgol", **kwargs) : PriceFrame
    +validate(df: PriceFrame, min_years: int) : None
  }

  class PatternDetector {
    +find_structure(df: PriceFrame) : StructurePts
    +compute_metrics(df: PriceFrame, pts: StructurePts, params) : PatternMetrics
  }

  class MomentumFilter {
    +compute(df: PriceFrame, windows: MomWindows) : Indicators
    +passes(ind: Indicators, params: MomParams) : bool
  }

  class Indicator {
    +compute(df: PriceFrame, params) : IndicatorFrame
  }

  class Scorer {
    +score(metrics: PatternMetrics, ind: Indicators, params) : float
    +unfinished(metrics: PatternMetrics, params) : bool
  }

  class Backtester {
    +forward_returns(df: PriceFrame, triggers: list~date~, horizons: list~int~) : ForwardReturns
    +run_strategy(df: PriceFrame, indicator: IndicatorFrame, rules: StratRules) : BacktestResult
  }

  class Plotter {
    +symbol_overview(df: PriceFrame, ind: IndicatorFrame, pts: StructurePts, outpath: str) : None
    +top_board(results: list~TickerResult~, outpath: str) : None
  }

  class Reporter {
    +write_results(results: list~TickerResult~, outdir: str) : str
    +write_triggers(results: list~TickerResult~, outdir: str) : str
    +write_indicator(symbol: str, ind: IndicatorFrame, outdir: str) : str
    +write_backtest(bt: BacktestResult, outdir: str) : dict
  }

  class ScreenerService {
    +run(universe: str, params: ScanParams) : ScanResult
    +indicator_only(universe: str, params) : ScanResult
  }

  ScreenerService --> DataProvider
  ScreenerService --> UniverseProvider
  ScreenerService --> Preprocessor
  ScreenerService --> PatternDetector
  ScreenerService --> MomentumFilter
  ScreenerService --> Indicator
  ScreenerService --> Scorer
  ScreenerService --> Backtester
  ScreenerService --> Plotter
  ScreenerService --> Reporter
```

## Indicator State Machine
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Candidate : gates pass on day t
  Candidate --> Idle : gates fail before persistence met
  Candidate --> Triggered : gates hold for k days
  Triggered --> Cooldown : emit trigger at t0
  Cooldown --> Idle : after c days or gates fail
```

## Sequences

### Scan a symbol list
```mermaid
sequenceDiagram
  autonumber
  participant CLI
  participant Service as ScreenerService
  participant Univ as UniverseProvider
  participant DP as DataProvider
  participant Pre as Preprocessor
  participant Det as PatternDetector
  participant Mom as MomentumFilter
  participant Ind as Indicator
  participant Scr as Scorer
  participant Plot as Plotter
  participant Rep as Reporter

  CLI->>Service: run(universe, params)
  Service->>Univ: load(universe)
  Univ-->>Service: symbols[]
  loop for symbol in symbols (parallelized)
    Service->>DP: get_price_history(symbol, None, today)
    DP-->>Service: PriceFrame
    Service->>Pre: to_log + smooth + validate
    Pre-->>Service: PriceFrame_smoothed
    Service->>Det: find_structure + compute_metrics
    Det-->>Service: StructurePts + PatternMetrics
    Service->>Mom: compute + passes?
    Mom-->>Service: Indicators + bool
    Service->>Ind: compute daily indicator + triggers
    Ind-->>Service: IndicatorFrame
    Service->>Scr: score(metrics, indicators)
    Scr-->>Service: composite_score, unfinished_flag
    alt plots enabled
      Service->>Plot: symbol_overview(...)
      Plot-->>Service: ok
    end
  end
  Service->>Rep: write_results + write_triggers
  Rep-->>CLI: paths to CSV/plots
```

### Backtest
```mermaid
sequenceDiagram
  autonumber
  participant BT as Backtester
  participant Ind as Indicator
  participant Rules as StratRules

  BT->>Ind: indicator frame with trigger column
  Ind-->>BT: Trigger dates list
  BT->>Rules: apply entry/exit rules
  Rules-->>BT: trades/events
  BT->>BT: compute returns, forward returns, summary
  BT-->>Caller: BacktestResult (events, summary)
```

## Data Types (schemas)
- PriceFrame: index=date; columns: close_adj, volume, optional open/high/low
- StructurePts: left_peak_date, left_peak_price, trough_date, trough_price, current_date, current_price
- PatternMetrics: drawdown_pct, recovery_pct, unfinished_gap_pct, trough_basing_days, curvature_coef
- Indicators: ma100, ma100_slope, price_above_ma100
- IndicatorFrame: daily table with above metrics + trigger flag

## Defaults (tunable)
- Smoothing: Savitzky–Golay window=31, polyorder=2
- Trigger gates: drawdown≥40%, basing≥60d, recovery≥30%, unfinished≥10%, curvature>0, price>100DMA & slope>0
- Indicator: persistence=3, cooldown=60
- Backtest: entry=close on trigger, exit=reach left-peak OR 252d time stop; protective stop -20%, trend break=100DMA below 10d
