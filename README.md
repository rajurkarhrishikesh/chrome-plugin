# ReviewLens AI

A Chrome extension (Manifest V3, side panel) that summarizes customer reviews on **Amazon.in** and
**Flipkart**. It works on its own: the analysis engine (written in Go) is compiled to WebAssembly
and runs inside the extension, so no server, account or API key is needed and reviews never leave
the browser. The same engine can optionally run as a REST server to add OpenAI summaries.

Open a product page, click the ReviewLens icon (or right-click → *Analyze reviews with ReviewLens AI*),
check the detected product and press **Summarize Reviews**. The dashboard shows an AI verdict,
sentiment, what customers love and dislike, complaint frequency, long-term reliability, real
customer media and the review excerpts behind every conclusion.

<p>
  <img src="docs/images/sidepanel-dashboard.png" width="300" alt="Dashboard (light)">
  <img src="docs/images/sidepanel-dashboard-dark.png" width="300" alt="Dashboard (dark)">
  <img src="docs/images/sidepanel-start.png" width="300" alt="Start screen with demo products">
</p>

**Honest by design.** ReviewLens analyzes only reviews that are visible in your own browser (or
that you paste), always states the sample size and collection date, never claims to have read
all reviews, and returns *Insufficient data* when the sample is too small. It never bypasses
CAPTCHAs, sign-in walls or anti-bot protections, never calls private shop APIs, and never invents
reviews, counts or video links.

## Quick start

Requirements to build: **Go 1.25+**, **Node.js 20+**. To run: **Chrome 116+**.

```powershell
cd extension
npm install
npm run build                  # compiles the Go engine to WebAssembly and outputs extension/dist
npm run package                # optional: release/reviewlens-ai-<version>.zip for the Chrome Web Store
```

1. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select
   `extension/dist`.
2. Pin ReviewLens AI and click its icon. On any non-shop tab the panel offers three **demo
   products** (earbuds → *Buy with caution*, mixer grinder → *Not recommended*, desk lamp →
   *Insufficient data*). They run the full pipeline on clearly labelled synthetic reviews.
3. On a real Amazon.in or Flipkart product page, the panel shows the detected product; press
   **Summarize Reviews** to analyze the reviews visible on that page.
4. To go beyond the handful of reviews a product page shows, open the product's "See all reviews"
   page (`/product-reviews/…` or `/portal/customer-reviews/…`). While the dashboard is open it is
   *live*: reviews that appear as you scroll or click "Show more reviews" are merged into the
   summary automatically (**Pause** turns this into an explicit "Add N reviews" button).
   ReviewLens never loads more reviews by itself.

Nothing else needs to run. Collected reviews and summaries are kept in `chrome.storage.local`
(the 40 most recent products), so reviews gathered across several review pages add up and cached
summaries survive closing the panel.

## Optional: ReviewLens server (OpenAI, Postgres)

The built-in engine uses the deterministic heuristic analyzer. OpenAI needs an API key, which must
not ship inside an extension; to use it, run the same code as a server and choose
**Settings → Analysis engine → ReviewLens server**:

```powershell
cd backend
go run ./cmd/server            # http://localhost:8080
```

Copy `backend/.env.example` to `backend/.env` (it is git-ignored) and set what you need:

| Feature | Setting | Without it |
|---------|---------|------------|
| OpenAI summaries | `OPENAI_API_KEY`, optional `OPENAI_MODEL` (default `gpt-4o-mini`) | Deterministic heuristic analyzer |
| YouTube lookup (API only, not shown in the extension) | `YOUTUBE_API_KEY` (YouTube Data API v3) | `youtubeReviews` reports *Not checked* |
| PostgreSQL | `DATABASE_URL` (`docker compose up -d` starts one) | In-memory storage |
| Sample data | `MOCK_REVIEWS_ENABLED=false` to disable | — |

With OpenAI enabled, invalid or failed model responses fall back to the heuristic analyzer
(`AI_FALLBACK_TO_HEURISTIC`), and the dashboard shows which analyzer produced the result.
Keys are read only by the backend and never logged; the extension never sees them.

## How reviews are collected

| Source | What happens |
|--------|--------------|
| **Page** (default) | The content script reads reviews already rendered on the page you are viewing. Product pages show only a few top reviews — open the product's *All reviews* page (and further pages) and press Summarize again; reviews are merged, so the sample grows. |
| **Paste** | When reviews can't be read (CAPTCHA, sign-in, unknown layout), paste review text. Highlight text and use the context menu to pre-fill it. |
| **Mock** | Settings → *Mock data mode* runs the pipeline on synthetic data for any product, clearly labelled as mock data. |

Amazon and Flipkart provide no public review APIs and prohibit automated extraction, so
ReviewLens never fetches shop pages itself. If a page shows a CAPTCHA or requires sign-in, ReviewLens says
so and offers the paste alternative; it does not try to get around it.

## Development

```powershell
# Side panel in a normal browser tab with a Chrome API shim and fake pages
cd extension
npm run dev        # http://localhost:5173/sidepanel.html?page=amazon|flipkart|captcha|unsupported

# Backend with readable logs
cd backend
$env:LOG_FORMAT="text"; go run ./cmd/server
```

Regenerate the bundled offline demo after changing the analyzer or API shape:

```powershell
cd backend
go run ./cmd/export-demo -out ../extension/src/mocks/offline-demo.json
```

Sample API requests: [`docs/api-examples.http`](docs/api-examples.http) · API reference:
[`docs/api.md`](docs/api.md) · Architecture: [`docs/architecture.md`](docs/architecture.md).

### Tests

```powershell
cd backend;   go test ./...      # providers, analyzers, guardrails, OpenAI/YouTube fakes, API integration
cd extension; npm test           # adapters vs. HTML fixtures, side panel, backend contract, and the
                                 # real WebAssembly engine run in Node (after `npm run build`)
cd extension; npm run test:e2e   # builds, loads dist/ into real Chrome with all outside network
                                 # blocked, runs the demo through the built-in engine, checks that
                                 # state persists, and saves screenshots
```

The Postgres repository test runs when `TEST_DATABASE_URL` is set, for example
`postgres://reviewlens:reviewlens@localhost:5432/reviewlens?sslmode=disable`.

## Project layout

```
backend/
  cmd/server          HTTP server (graceful shutdown, slog)
  cmd/wasm            the same API compiled to WebAssembly for the extension's built-in engine
  cmd/export-demo     writes the extension's offline demo from real API responses
  internal/api        router, middleware (request ID, recovery, logging, CORS, body limit, timeout), envelope
  internal/services   product detection, review collection, summaries, media, preferences
  internal/providers  Amazon / Flipkart page capture, manual input, mock datasets
  internal/ai         statistics, heuristic + OpenAI analyzers, prompt, guardrails
  internal/media      customer media availability, YouTube Data API client
  internal/repository Postgres and in-memory stores
  migrations/         SQL schema, embedded and applied at startup
extension/
  src/adapters        Amazon / Flipkart site adapters (DOM → product, reviews, media hints)
  src/background      service worker: side panel behaviour, context menu
  src/content         content script answering snapshot requests
  src/components      side panel UI (detection view, dashboard cards, settings)
  src/hooks, services API client (zod-validated), built-in engine loader, Chrome bridge, settings
  scripts/            engine build, Web Store packaging, real-Chrome e2e test
  tests/              Vitest suites and synthetic HTML fixtures
docs/                 architecture, implementation plan, API reference, sample requests
```

## Production notes

* The published extension needs no server. Its CSP allows only `'wasm-unsafe-eval'` (required to
  run WebAssembly); there is no `eval` and no remote code, and host access is limited to
  Amazon.in and Flipkart.
* If you offer the optional server, serve it over **HTTPS** (the extension refuses non-HTTPS API
  URLs other than `localhost`) and replace `chrome-extension://*` in `CORS_ALLOWED_ORIGINS` with
  your published extension ID. Use `DATABASE_URL` for persistence; migrations run at startup.
* Shop markup changes over time. Adapters use several selector fallbacks and text heuristics,
  and the panel reports which fields could not be read rather than guessing.

## Privacy

With the built-in engine, nothing leaves the browser: reviews are read only when you press
**Summarize Reviews**, analyzed locally, and stored in `chrome.storage.local`. Reviewer names,
profile links, browsing history and cookies are never read. If you switch to a ReviewLens server,
the extension sends it the product details and the visible review text, ratings and dates, and
optionally (if you enable sync) a random install ID with your theme, mock-mode flag and language.
