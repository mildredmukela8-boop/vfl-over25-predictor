# FEN PROFESSIONAL v27.8 — GitHub Pages + Cloudflare Worker

This is the first professional-engine development build. It deliberately retains the existing FEN dark-green visual design, section order, prediction cards, connection workflow, result grading, data warehouse, music player, PWA install behaviour, Realnaps integration and 15 API-key slots. It is a new version, not a redesign.

## What's added in v27.0
- An independent goal-distribution model calculates expected home goals, expected away goals, total expected goals, Over 1.5/2.5/3.5 probabilities, Under 2.5 probability, BTTS probability, scoring-balance and one-sided scoring risk.
- The model uses the existing provider-separated pre-kickoff team profiles, recent attack, opponent concession, available home/away venue splits, and a provider historical scoring prior. It does not use bookmaker odds.
- Professional model diagnostics are saved with posted pick records and displayed inside the existing prediction card design.
- Service-worker cache version bumped to `fen-v27-professional`.
- Gemini + Groq Worker integration and deployment guide are retained.

## Important decision-path boundary
The new probability distribution is labelled provisional and diagnostic. It does not silently replace the existing production gates, lower the 10-match minimum, change the seven-check Signal Monitor, alter the active Under/loss-prevention vetoes, change provider separation, or change pick publication. The existing FEN selection workflow remains authoritative while the new model is validated. Do not describe these provisional estimates as calibrated probabilities.

## Existing workflow retained
Historical evidence → scoring-form entry/continuation/exit → attack-versus-concession matchup → Under 2.5 hard-veto detector → mandatory 7-check Signal Monitor → round ranking and posting caps → publication → result collection/grading → warehouse.

BetPawa and SportyBet histories remain separate. Only settled results strictly before kickoff are used. Odds are supplementary display/grading data, never prediction inputs. Fifteen Realnaps key slots remain.

## Deployment

### GitHub Pages (predictor frontend)
1. Create a GitHub repository and upload/commit the contents of this ZIP to the repository root.
2. In repository Settings → Pages, select **Deploy from a branch**, choose the intended branch and `/ (root)` folder, then save.
3. Wait for GitHub Pages to publish the site. `index.html` is at the repository root; no build command is required.
4. If using a custom domain, configure it in GitHub Pages and use that exact origin in the Worker `ALLOWED_ORIGINS` setting.

### Cloudflare Worker (Gemini + Groq)
The `ai-worker.js` file is a separate backend and must be deployed as a Cloudflare Worker using `AI_WORKER_DEPLOY.md`. Do not publish provider API keys or `AI_ACCESS_TOKEN` in the GitHub repository. Configure secrets in Cloudflare. The frontend's 10-key pools are browser-local unless numbered Worker secrets are used.

### Alternative: Cloudflare Pages frontend
The same repository can also be deployed as a static Cloudflare Pages site with `index.html` at the root and no build command. The Worker remains a separate deployment.

## Validation performed for this build
- All four inline JavaScript blocks pass `node --check`.
- ZIP integrity checked after packaging.
- Probability-model sanity tests cover bounds and basic expected-goal relationships.
- No live Realnaps, Cloudflare Pages, Gemini or Groq deployment test has been performed in this environment.
- The new probability layer has not yet been chronologically calibrated against a genuinely unseen holdout. Its evidence-reliability index is an internal evidence-strength indicator, not a statistical confidence interval.

No hit-rate or profit guarantee is made.

## Under Lab preliminary chronological diagnostic
See `FEN_UNDER_LAB_RESEARCH_NOTE.md` and `FEN_UNDER_LAB_THRESHOLD_AUDIT.csv`. The 70/30 chronological split yielded a 40.0% Under baseline in the 230-match holdout. At a research threshold of 12, 37 matches were flagged and 51.4% finished Under (19 Under, 18 Over). This is too small and noisy to justify a live veto. Under Lab remains shadow-only. The audit covers historical posted picks, not every fixture scanned, so selection bias remains.


## v27.3 All-Fixture Coverage Research
This package adds a retrospective all-fixture coverage investigation and audit exports. It does not change live production gates or promote any new veto. The report documents the missing provider parity and pre-kickoff feature snapshots required before reliable all-fixture learning can be activated.

## v27.4 Immutable Pre-Kickoff Capture
Every fixture evaluated in the active target round now gets a one-time `fen-prekickoff-v1` snapshot in the existing IndexedDB warehouse. It stores provider-specific home/away historical profiles, independent estimate, goal proxy, professional model, Under Lab, signals, learned-rule findings, and all seven Signal Monitor checks. The snapshot is not overwritten by later polling or result grading. Decision/reason changes are appended to a bounded decision history. CSV export includes the snapshot and history fields. Fixtures outside the selected target round continue to receive the existing raw fixture/odds record, but not a feature-evaluation snapshot. See `FEN_COMPLETE_FIXTURE_CAPTURE_v27_5.md`.


## v27.5 Complete Fixture Capture & Experiment Engine
- Every future scheduled fixture returned by each provider feed is now independently evaluated and sent to the existing warehouse, including fixtures outside the selected posting round. The selected target round reuses its final evaluation (including optional Gemini/Groq review); other future rounds receive the same independent FEN evaluation without AI calls.
- Capture is provider-specific and uses the same pre-kickoff cutoff in the historical evaluator. Odds remain audit metadata only.
- The immutable first snapshot is preserved; later decision changes append to decision history. Fixtures with insufficient history are still captured with partial available profiles and explicit DATA-gate failure.
- This improves coverage of fixtures actually returned by the live feed; it cannot capture fixtures absent from the provider API response, nor recover historical pre-kickoff features for old results that were never captured.
- No new loss-prevention or winner-rescue rule is promoted by this build. Experimental rules remain subject to chronological provider-specific validation before activation.


## v27.7 — Ask AI (Gemini + Groq)

Adds a main-screen Ask AI panel that sends questions independently to Gemini and Groq through the authenticated Cloudflare Worker `/ask` endpoint and displays each response separately. This is a research assistant only: it does not change prediction decisions, posting gates, or learned rules. Deploy the updated `ai-worker.js` to enable it; keep `GEMINI_API_KEY`, `GROQ_API_KEY`, and `AI_ACCESS_TOKEN` as Worker secrets. See `AI_WORKER_DEPLOY.md`.


## v27.8 — Gemini + Groq 10-slot key pools
- Adds 10 independently saved Gemini API key slots and 10 Groq API key slots in Settings; the existing 15 Realnaps slots are unchanged.
- Ask AI and automatic candidate review send the two key pools to the authenticated Worker over HTTPS. The Worker rotates to the next key when a key is rejected or hits quota/rate limits. Gemini and Groq rotate independently.
- Optional server-side secret names: `GEMINI_API_KEY_1` … `_10` and `GROQ_API_KEY_1` … `_10`; legacy unnumbered secrets remain supported.
- Browser-entered keys are stored in local storage on that device. For server-side-only key storage, use the numbered Worker secrets and leave the browser slots empty.
- See `AI_WORKER_DEPLOY.md` for deployment and failover details.
