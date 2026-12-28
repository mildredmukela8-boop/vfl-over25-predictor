# FEN PROFESSIONAL v27.0 — Under Detection Lab research note

## Scope
A shadow-only Under 2.5 risk score was added to the existing FEN prediction card. It combines expected-goal weakness, low recent scoring, defensive suppression, recent Under frequency, blanking risk, scoring reliability, venue Over support, one-sided scoring dependence, and Under streaks. Odds are not inputs.

## Historical diagnostic
Dataset: `FEN_v26_2_all_picks_765.csv` (765 posted picks, 334 losses in the separately supplied losses file; pick outcomes in the 765-row file imply a 43.7% Under/loss rate). Chronological split: first 70% (535 fixtures) for development; final 30% (230 fixtures) as holdout.

| Score threshold | Development picks flagged | Development Under rate | Holdout picks flagged | Holdout Under rate |
|---:|---:|---:|---:|---:|
| 8 | 154 | 52.6% | 59 | 42.4% |
| 12 | 78 | 55.1% | 37 | 51.4% |
| 16 | 25 | 56.0% | 9 | 55.6% |
| 20 | 22 | 54.5% | 5 | 60.0% |
| 24 | 9 | 77.8% | 1 | 0.0% |

Holdout baseline Under rate was 40.0%. Threshold 12 produced 37 flagged fixtures with 19 Under outcomes and 18 Over outcomes. This is a small exploratory sample, not proof of a reliable veto. Thresholds 16 and 20 have very small holdout counts. The high threshold collapsed to one holdout case and failed to identify a loss.

## Decision
The Under Lab remains **SHADOW ONLY**. No candidate is allowed to block a live FEN pick. The 12-point threshold is used only to label research candidates for later review, not as a production veto. We must test provider-separated cohorts, winner rescue, loss exclusion, false positives, false negatives, and later chronological windows before promotion.

## Known limitations
- This audit is on the historical posted-pick sample, not every fixture considered by FEN. Selection bias is therefore present.
- The supplied history is finite and the holdout contains only 230 fixtures; the threshold-16/20 groups are tiny.
- Score weights and cutoffs are provisional and require further validation.
- No claim of improved live hit rate or calibrated probability is made.
