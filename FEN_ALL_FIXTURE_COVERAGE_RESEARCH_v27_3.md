# FEN All-Fixture Coverage Investigation — v27.3 Research

## Scope and data handling
Three VFL warehouse snapshots were inspected: 2026-12-27 (two snapshots) and 2026-12-28. They contain 19,030 rows but only 11,330 distinct fixture keys after de-duplication. Duplicate keys were consolidated by latest non-null snapshot values. Results are present for 11,300 distinct fixtures; 30 remain without a final total-goals result.

The sample spans 2026-12-25 through 2026-12-28. This is a useful all-fixture coverage audit, but it is not a clean prospective experiment: snapshots overlap, feeds differ in available fields, and the historical export does not preserve every pre-kickoff profile field for every fixture.

## All-fixture outcome coverage
| Provider | Distinct fixtures | Results known | Over 2.5 rate | Independent p_over available |
|---|---:|---:|---:|---:|
| BetPawa | 8,020 | 8,010 | 57.54% | 3,480 |
| SportyBet | 3,310 | 3,290 | 54.07% | 0 |
| Total | 11,330 | 11,300 | 56.53% | 3,480 |

The export is asymmetric: it contains independent `p_over` estimates for 3,480 BetPawa fixtures, but none for SportyBet. It therefore cannot support a fair cross-provider model comparison or a full independent-engine audit yet.

## Independent estimate diagnostic (BetPawa only)
Among the 3,480 fixtures with `p_over`, the observed Over 2.5 rate was 58.27%, while mean model probability was 49.12%. Brier score was 0.272. This is weak calibration and indicates substantial underestimation on this slice.

| Model probability band | Fixtures | Observed Over 2.5 |
|---|---:|---:|
| ≤0.30 | 532 | 52.63% |
| 0.30–0.40 | 546 | 57.14% |
| 0.40–0.50 | 630 | 60.63% |
| 0.50–0.60 | 722 | 57.20% |
| 0.60–0.70 | 669 | 61.29% |
| 0.70–0.80 | 329 | 60.18% |
| >0.80 | 42 | 64.29% |

The bins are not monotonic. High estimated probabilities do not reliably separate Over outcomes from the lower bands. Raising the probability threshold does not solve this: at p≥0.70, 371 fixtures had a 60.6% Over rate; at p≥0.80, only 42 fixtures had a 64.3% Over rate. These are descriptive results, not a tuned threshold recommendation.

## Posted vs rejected candidates
Among the scored rows with a recorded verdict:
- `no_bet`: 3,331 fixtures; 58.09% Over 2.5.
- `post`: 139 fixtures; 62.59% Over 2.5.

This shows that the no-bet population is not a pool of obvious Under matches. Most rejected fixtures still finished Over 2.5, which means rejection-reason analysis and winner rescue are essential. However, the export's verdict rows are not a complete, uniform snapshot of all scanned candidates, so this comparison must not be interpreted as the causal effect of the gates.

## Important limitations
1. The 11,330 distinct fixtures are the deduplicated coverage universe from these three snapshots, not a guarantee of the entire FEN scan universe.
2. Only 3,480 have `p_over`; only BetPawa has that field in this export.
3. Detailed team profile inputs (`comb_gf5`, venue profiles, history counts and several older guard fields) are empty in these snapshots. This prevents a proper loss-vs-winner feature-intersection audit on the full fixture population.
4. The snapshot records include fields that may be written after fixture completion. Only kickoff-time-safe inputs should be used in future model training.
5. No new veto, threshold, or production rule is justified by this audit.

## Engineering decision
Do not promote the current probability output or any new Under veto from this evidence. Keep the existing production gates unchanged. The next data requirement is a pre-kickoff immutable scan record for **every fixture**, including provider, fixture key, timestamp, team-history feature snapshot, independent probability, every gate pass/fail and exact rejection reason; then append the final result later without rewriting the original pre-kickoff row. SportyBet must emit the same feature schema as BetPawa.

This is the next priority because it enables symmetric chronological analysis: identify losing fixtures that were rejected, winners wrongly rejected, losses that passed, and winner-specific rescue conditions—without confusing missing data with a negative signal.
