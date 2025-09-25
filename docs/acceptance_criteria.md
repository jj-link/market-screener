# Acceptance Criteria (SeedExamples)

Functional
- Produce indicator CSVs for URA, BABA, COIN at max available timeframe.
- Produce results and triggers CSVs for `SeedExamples`.
- Generate annotated PNGs for each symbol with left-peak, trough, current, triggers.
- No network in unit tests; integration tests use fixtures.

Correctness
- Indicator uses no look-ahead (per-day computation based only on history up to t).
- First trigger requires persistence=3 and respects cooldown=60.
- Metrics in results CSV match the last row of the symbol’s Indicator CSV.

Usability
- CLI commands run without additional setup (besides installing requirements).
- Outputs are saved to the specified directories.

Documentation
- Diagrams render in `docs/architecture.md`.
- Contracts, scoring formula, and CLI are documented in `docs/`.

Stretch (optional in SeedExamples)
- Backtest forward-returns table is generated per trigger and aggregated across the three symbols.
