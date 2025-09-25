# Vertical Slice Plan (SeedExamples First)

Goal: Deliver an end-to-end, indicator-only slice on URA/BABA/COIN using fixtures, with plots and CSVs, then add backtest.

Step 1 – Test scaffolding
- Create `tests/` skeleton and fixtures for URA/BABA/COIN.
- FakeDataProvider that reads fixture CSVs; unit tests mock the provider.

Step 2 – Preprocessor + Detector
- Implement log transform and Savitzky–Golay smoothing.
- Implement `find_structure` and `compute_metrics` on fixtures.

Step 3 – Momentum + Scoring
- Implement MA100, slope, and `passes()`.
- Implement scoring formula from `docs/scoring_formula.md`.

Step 4 – Indicator
- Implement per-day computation with persistence/cooldown.
- Write per-symbol indicator CSVs.

Step 5 – Reporting + Plotting
- Implement results/triggers writers and symbol overview PNG plot.

Step 6 – CLI wrapper
- Add `scan` command to run the slice on SeedExamples from fixtures.

Step 7 – Backtest (optional for slice)
- Implement forward returns + basic strategy runner.

Exit criteria
- All acceptance criteria in `docs/acceptance_criteria.md` satisfied.
