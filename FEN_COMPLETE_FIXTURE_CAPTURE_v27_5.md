# FEN v27.5 — Complete Fixture Capture & Immutable Pre-Kickoff Records

## Purpose
Every future scheduled fixture returned by each provider feed is independently evaluated and receives a durable, provider-separated pre-kickoff snapshot in the existing IndexedDB warehouse, including fixtures outside the selected posting round. The snapshot is captured once and is never replaced by later scans or result updates.

## Captured snapshot
- Provider/feed and fixture identity: ID, season, week, slot, teams and kickoff UTC.
- Capture timestamp and schema version (`fen-prekickoff-v1`).
- Team historical profiles for both sides, including recent scoring/conceding, Over/Under, blanks, exact-two and venue splits as supplied by the profile builder.
- FEN independent Over estimate and goal proxy.
- Professional goal-distribution model output and Under Detection Laboratory output.
- Under-risk score, signal flags, adaptive veto/boost signals and learned-rule findings.
- Seven Signal Monitor checks and the complete gate list.
- Odds at capture are retained as audit metadata only; they are not passed into the independent model or used as prediction inputs.

## Decision and result integrity
- `pre_kickoff_snapshot` is written only when absent. Later scans do not replace it.
- `decision_history` appends timestamped decision/reason changes (last 30 retained) without changing the original snapshot.
- Result-feed grading continues to update result fields on the same warehouse row; it does not overwrite the pre-kickoff snapshot.
- CSV export now includes `capture_schema`, `capture_id`, `pre_kickoff_captured_at`, `pre_kickoff_snapshot`, and `decision_history`.
- Existing provider-specific row keys remain `provider:fixture_id`, so BetPawa and SportyBet do not share histories.

## Scope and limitations
This captures every future scheduled fixture returned in the current provider feed response. It cannot capture fixtures omitted by the provider API, and it cannot reconstruct genuine pre-kickoff features for historical fixtures that were never captured. The selected target round reuses its final evaluation (including optional AI review); other rounds receive the independent FEN evaluation without AI calls. No production gate, score threshold, ranking, posting cap, model, or UI layout was changed. No experimental rule was promoted to production. The warehouse still requires the user to keep collection enabled and retain browser IndexedDB data; exporting periodic CSV backups is recommended.

## Validation
- JavaScript syntax checked across all inline script blocks.
- Static checks confirm the snapshot is created only if absent and the evaluator is called for every future scheduled fixture returned by each provider feed on each scan.
- IndexedDB schema is unchanged; new fields are additive properties on existing rows.
- ZIP integrity checked.
- No live API or browser IndexedDB end-to-end test was possible in this build environment.
