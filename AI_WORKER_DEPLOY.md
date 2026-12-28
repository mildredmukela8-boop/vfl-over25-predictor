# FEN Gemini + Groq Worker deployment

This Worker is separate from the static Cloudflare Pages app. The app keeps the existing 15 Realnaps key slots untouched and adds 10 Gemini plus 10 Groq key slots. The same Worker supports automatic candidate review (`/review`) and Ask AI (`/ask`). AI keys entered in FEN are stored in that browser profile and sent to the authenticated Worker over HTTPS; alternatively, configure server-side Worker secrets.

## 1. Create the Worker

In Cloudflare Dashboard → Workers & Pages → Create → Worker, create a Worker named (for example) `fen-ai-review`. Replace its starter code with `ai-worker.js` and deploy.

## 2. Add Worker secrets

Worker → Settings → Variables and Secrets → Add secret:

- `GEMINI_API_KEY_1` through `GEMINI_API_KEY_10` — optional server-side Gemini slots
- `GROQ_API_KEY_1` through `GROQ_API_KEY_10` — optional server-side Groq slots
- Legacy `GEMINI_API_KEY` and `GROQ_API_KEY` remain supported as fallback keys
- `AI_ACCESS_TOKEN` — create a long random password/token; this is a separate access token, not either provider key

Optional plain-text variables:

- `GEMINI_MODEL` (default `gemini-2.5-flash`)
- `GROQ_MODEL` (default `llama-3.3-70b-versatile`)
- `ALLOWED_ORIGINS` — comma-separated exact hosted FEN origin(s), e.g. `https://your-fen.pages.dev`. During initial setup `*` is allowed by default; restrict it to your Pages origin after confirming the deployed hostname.

Redeploy after setting secrets/variables if the dashboard requests it.

## 3. Configure FEN

Open FEN → Settings → AI second-opinion protection:

- AI Worker URL: your Worker base URL, e.g. `https://fen-ai-review.<your-subdomain>.workers.dev`
- AI access token: the exact value configured as `AI_ACCESS_TOKEN`
- Test AI connection. It should report both providers configured.
- Enable dual-AI review and Save AI settings.

Enter up to 10 Gemini keys and 10 Groq keys in their separate FEN Settings sections. Each has Save and Erase controls plus Save all and Test key pools. Keys are stored in this browser local storage and sent to your authenticated Worker over HTTPS with each Ask AI/review request; do not use a shared/public device. For server-side-only storage, leave browser slots empty and configure the numbered Worker secrets instead. Never place provider keys in the public HTML/ZIP or chat.

## Ask AI — Gemini + Groq

The app also includes an **Ask AI** panel on the main screen. It sends the same question independently to both providers through the authenticated Worker `/ask` endpoint and displays their answers separately. The panel is for research, explanation, and brainstorming; it does not alter FEN predictions, approve picks, or activate filters. Questions are limited to 4,000 characters. Both provider responses must succeed for the panel to display a paired answer. Each provider has an independent rotation cursor and 60-second cooldown for keys that return authentication, quota, or rate-limit errors. The Worker tries the next key for that provider; Gemini and Groq rotation do not affect one another. If every key for either provider fails, the paired request fails closed.

## Behaviour and safeguards

- FEN's independent, odds-free historical engine remains the primary decision engine.
- Gemini and Groq review only candidates already approved by FEN; they receive pre-kickoff team-form summaries and FEN gate outputs, not market odds.
- Each provider returns PASS or BLOCK independently. Either BLOCK vetoes the candidate.
- If either provider is unavailable, errors, or returns malformed output, the candidate is NO BET (fail-closed) while AI mode is enabled.
- With AI mode disabled, existing v26.3 behaviour is unchanged.
- AI decisions and brief reasons are attached to the pick record for audit.
- This is an advisory risk filter, not a calibrated probability model or a guarantee of improved hit rate. Keep AI disabled until connection testing succeeds; validate chronologically before relying on it.


## Ten-key failover behaviour
- Gemini slots and Groq slots are separate pools; each can hold up to 10 keys.
- On HTTP 429, quota/rate-limit responses, or key-authentication failures (401/403), the Worker moves to the next key for that provider and retries the same request.
- A failing key is held in a 60-second in-memory cooldown; rotation state is best-effort per active Worker isolate and may reset when Cloudflare replaces an isolate. This is automatic request failover, not a promise that provider quota limits are pooled across projects.
- Keys in browser slots are local to that browser/device. To share pools across devices, configure numbered Worker secrets instead.
- A successful HTTP response with a model/configuration error does not rotate keys; fix the model/configuration rather than burning through the pool.
