# GitHub deployment — FEN v27.8

## Repository contents
The repository root contains the static FEN predictor (`index.html`), PWA assets (`manifest.webmanifest`, `icon.svg`, `sw.js`), the separate Gemini/Groq Cloudflare Worker (`ai-worker.js`), Worker deployment instructions, and supporting research/audit notes and CSVs.

## Publish the predictor with GitHub Pages
1. Create a new GitHub repository.
2. Upload the complete contents of this archive to the repository root (not an extra nested folder).
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select your branch (usually `main`) and folder `/ (root)`, then save.
5. Wait for the Pages deployment to finish and open the published site.

No Node build, package installation, or build command is required for the static frontend.

## Deploy the AI backend separately
GitHub Pages does not run `ai-worker.js`. Deploy that file as a Cloudflare Worker by following `AI_WORKER_DEPLOY.md`. Add `AI_ACCESS_TOKEN` and Gemini/Groq provider keys as Cloudflare Worker secrets. Never commit API keys, access tokens, or `.env` files.

## Configure the app
In FEN Settings, enter the Worker URL and matching `AI_ACCESS_TOKEN`. Add up to 10 Gemini and 10 Groq keys in their respective pools, or configure numbered server-side Worker secrets. The existing 15 Realnaps slots are unchanged.

## Important limitations
- The static app and Worker are separate deployments.
- GitHub Pages deployment does not automatically deploy or configure the Worker.
- API quotas remain subject to each provider's project/account limits; multiple keys do not necessarily multiply a shared project's quota.
- Live provider and production-host testing must be performed after deployment.
