# Scoring Formula and Gates

Two layers:
1) Binary gates for “unfinished half-pipe” validity.
2) Continuous score to rank candidates.

## Binary Gates (default thresholds)
- drawdown_pct ≥ 0.40
- trough_basing_days ≥ 60
- recovery_pct ≥ 0.30
- unfinished_gap_pct ≥ 0.10
- curvature_coef > 0 (convex)
- momentum: price_above_ma100 AND ma100_slope > 0
- persistence: all gates hold for k=3 consecutive days
- cooldown: suppress re-triggers for c=60 days after a trigger

## Continuous Score
Let weights be `w_dd, w_rec, w_gap, w_curv, w_base, w_mom` (default 0.25, 0.25, 0.20, 0.15, 0.10, 0.05).

Normalization functions:
- dd_n = min(drawdown_pct / 0.90, 1.0)         # cap at 90% drawdown
- rec_n = min(recovery_pct / 1.50, 1.0)        # cap at +150% off trough
- gap_n = min(unfinished_gap_pct / 0.50, 1.0)  # cap at 50% below left-peak
- base_n = min(trough_basing_days / 180, 1.0)  # cap basing at 180 days
- curv_n = sigmoid(6 * curvature_coef)         # squashes to (0,1); curvature>0 helpful
- mom_n = 1.0 if passes_momentum else 0.0

Score:
```
score = (
  w_dd*dd_n + w_rec*rec_n + w_gap*gap_n + w_curv*curv_n + w_base*base_n + w_mom*mom_n
)
```

Sigmoid definition:
```
sigmoid(x) = 1 / (1 + exp(-x))
```

Notes:
- Parameters are configurable; weights sum to 1 by default.
- The score is used for ranking and for selecting Top-N plots.
- Gates determine trigger eligibility; the score does not override gates.
