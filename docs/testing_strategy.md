 # Testing Strategy (unittest + TDD)

 Principles:
 - No network in unit tests; rely on fixtures and mocks.
 - Pure functions for core logic; small, testable modules.
 - Deterministic outputs (PNGs/CSVs) for integration tests.

 ## Structure
 - `tests/unit/` – fine-grained tests per module
 - `tests/integration/` – end-to-end flows with fixtures
 - `tests/fixtures/` – price data CSVs for URA, BABA, COIN

 ## Running tests
 ```bash
 python -m unittest discover -b
 ```

 ## Unit tests (examples)
 - DataProvider
   - Fake provider returns `PriceFrame` from fixtures. Validate interface.
 - Preprocessor
   - `to_log` correctness; smoothing retains trend; edge cases (NaNs, short history).
 - PatternDetector
   - Detects U-shape on synthetic data; rejects monotonic; basing duration logic.
 - MomentumFilter
   - MA calculations, slope sign, `passes()` logic.
 - Indicator
   - No look-ahead; persistence/cooldown state machine; first trigger correctness.
 - Scorer
   - Monotonicity: deeper drawdown + recovery → higher score.
 - Plotter
   - Renders without error; required layers present (axes/lines/markers).
 - Reporter
   - Column names and schema validation.

 ## Integration tests (fixtures only)
 - Indicator-only run on URA/BABA/COIN -> outputs:
   - `out/results_SeedExamples_*.csv`
   - `out/triggers_SeedExamples_*.csv`
   - `out/indicator/SeedExamples/<symbol>.csv`
   - `out/plots/SeedExamples/*.png`
 - Backtest on fixture series -> events/forward_returns/summary CSVs created.

 ## Test naming examples
 - `test_pattern_detector_finds_u_shape_on_synthetic.py`
 - `test_indicator_emits_trigger_with_persistence.py`
 - `test_reporter_writes_expected_columns.py`

 ## CI considerations
 - Keep plots small and deterministic.
 - Limit fixtures to reasonable size (e.g., 10–15 years daily).
