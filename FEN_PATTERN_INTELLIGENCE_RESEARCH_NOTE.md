# FEN Pattern Intelligence Laboratory — v27.2 Research Report
Date: 28 December 2026

## Scope
Re-evaluated the 203 provider-specific contrastive rules in `FEN_v26_2_symmetric_contrastive_updated_rules.csv` against the 765-pick historical warehouse. Source rows were sorted chronologically by kickoff and split independently within each provider: first 70% development, final 30% holdout. BetPawa and SportyBet were never pooled for rule evaluation. No market odds were used in the rule matching.

## Dataset and baselines
- BetPawa: 537 picks (375 development, 162 holdout). Holdout losses: 64/162 (39.5%).
- SportyBet: 228 picks (159 development, 69 holdout). Holdout losses: 29/69 (42.0%).
- Overall: 765 posted picks, 334 Under 2.5 losses and 431 Over 2.5 wins.
- This is a posted-pick sample, not every fixture scanned by FEN; selection bias applies.

## What was tested
For each rule, tested the original base condition and the base condition intersected with its first one, two, or three selected contrastive guards. Guards are inclusive feature ranges. Evaluated unique fixtures flagged by the union of all rules at each depth, to avoid counting the same fixture repeatedly. Each fixture outcome is counted once per provider and period.

## Chronological results — unique fixtures caught
| Provider | Rule depth | Period | Flagged | Under losses | Over winners wrongly flagged | Loss rate |
|---|---:|---|---:|---:|---:|---:|
| BetPawa | Base | Dev | 154 | 132 | 22 | 85.7% |
| BetPawa | 1 guard | Dev | 142 | 129 | 13 | 90.8% |
| BetPawa | 2 guards | Dev | 130 | 121 | 9 | 93.1% |
| BetPawa | 3 guards | Dev | 118 | 116 | 2 | 98.3% |
| BetPawa | Base | Holdout | 51 | 21 | 30 | 41.2% |
| BetPawa | 1 guard | Holdout | 44 | 19 | 25 | 43.2% |
| BetPawa | 2 guards | Holdout | 24 | 10 | 14 | 41.7% |
| BetPawa | 3 guards | Holdout | 11 | 5 | 6 | 45.5% |
| SportyBet | Base | Dev | 95 | 71 | 24 | 74.7% |
| SportyBet | 1 guard | Dev | 85 | 68 | 17 | 80.0% |
| SportyBet | 2 guards | Dev | 75 | 67 | 8 | 89.3% |
| SportyBet | 3 guards | Dev | 70 | 64 | 6 | 91.4% |
| SportyBet | Base | Holdout | 44 | 17 | 27 | 38.6% |
| SportyBet | 1 guard | Holdout | 36 | 15 | 21 | 41.7% |
| SportyBet | 2 guards | Holdout | 19 | 7 | 12 | 36.8% |
| SportyBet | 3 guards | Holdout | 11 | 5 | 6 | 45.5% |

## Interpretation
1. The rules show strong development-set concentration, especially after adding more guards. This is not reproduced in the chronological holdout.
2. On BetPawa holdout, the three-guard union catches only 5 of 64 losses (7.8% loss coverage) while wrongly flagging 6 of 98 winners (6.1% winner exclusion). Its 45.5% loss rate is only 5.9 percentage points above the 39.5% baseline and is based on 11 fixtures.
3. On SportyBet holdout, the three-guard union catches 5 of 29 losses (17.2% loss coverage) and wrongly flags 6 of 40 winners (15.0% winner exclusion). Its 45.5% loss rate is only 3.5 points above the 42.0% baseline and is based on 11 fixtures.
4. The two-guard SportyBet holdout is worse than baseline (36.8% vs 42.0%). More guards do not guarantee better generalization.
5. The high development precision is a warning for target-specific overfitting. Narrow ranges may memorize a few loss profiles rather than capture stable pre-kickoff mechanisms.
6. Some rule conditions and their guards constrain the same feature (for example a base upper bound combined with a guard interval). Such intersections can create extremely narrow matches and must not be treated as independent confirmation.
7. The source file's prior `test_old_*` fields are not a substitute for this independent chronological evaluation.

## Decision
**Do not activate any of the 203 rules as production vetoes.** Do not let Gemini/Groq or market odds override this conclusion. The current Pattern Intelligence work remains research-only. The existing FEN production gates and v27.1 Under Lab shadow status remain unchanged.

## Next research requirements
- Expand from posted picks to all scanned fixtures, including rejected and missed candidates, to reduce selection bias.
- Run rolling-origin tests, not one fixed split only.
- Require minimum support per provider and period; report confidence intervals.
- Use the symmetric comparison explicitly: target losses caught, target winners rescued, non-target losses/intruders excluded, and winners wrongly blocked.
- De-duplicate correlated rules into pattern families; test family-level coverage rather than unioning hundreds of overlapping rules.
- Prefer mechanistic combinations (attack support, defensive suppression, venue fit, blanking/under tendency) that remain stable across later windows.
- Any proposed veto must show meaningful incremental loss capture while preserving winners on unseen data, then run in shadow mode before production.
