# Half-Pipe Screener (Design Docs)

Purpose: Detect, visualize, and backtest an "unfinished half-pipe" pattern on historical prices. Provide an indicator that "triggers" when the right side begins to recover but remains below the prior left peak.

- Start with design-first, TDD using `unittest`.
- Data source for prototype: yfinance (pluggable `DataProvider`).
- Initial symbol list ("universe"): `SeedExamples` → URA, BABA, COIN.

Key docs:
- `docs/architecture.md` – full architecture and UML diagrams
- `docs/outputs_spec.md` – CSV schemas and file outputs
- `docs/testing_strategy.md` – TDD plan, fixtures, and coverage
- `docs/diagrams/` – standalone Mermaid sources

Next steps after design sign-off:
- Scaffold modules and tests (no external calls in unit tests)
- Implement indicator and plots, then add backtest module

Tip: Set this folder as your active workspace in the IDE: `C:\Users\josep\CascadeProjects\halfpipe-screener\`
