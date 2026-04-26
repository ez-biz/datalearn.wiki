# Roadmap

What's shipped, what's planned. Last reviewed 2026-04-26.

## Shipped

### v0.1 — foundation
- In-browser SQL execution via DuckDB-WASM
- Server-side validation with float epsilon + ordered/unordered comparison
- Practice problem library (~25 problems across 3 schemas)

### v0.2 — UI revamp + brand
- LeetCode-inspired workspace: tabbed Description / Schema / Hints / History on the left, editor + Results / Verdict on the right
- Hand-rolled shadcn-style primitives, Tailwind v4 token system, dark mode
- Inter + JetBrains Mono via `next/font`
- Custom Data Learn brand + logo

### v0.3 — engagement loop
- Per-user submission tracking
- Solved checkmarks on `/practice`, "Solved" badge on workspace
- Submission history with code recall
- `/profile` stats with by-difficulty breakdown
- ⌘↵ run, ⌘⇧↵ submit, draft autosave

### v0.4 — admin content portal
- `/admin/*` UI for problem authoring with Run-and-capture
- REST API at `/api/admin/*` with session OR bearer-key auth
- API keys with default 90-day expiry, capped at 365
- Capture-fresh gate (locked expectedOutput, save blocked when solution drifts from capture)

### v0.5 — security hardening
- Removed `expectedOutput` and `solutionSql` from public listings (was leaking the answer key)
- Removed `allowDangerousEmailAccountLinking` from GitHub provider (account-takeover surface)
- CSRF gate on `/api/admin/*` session path (Origin header check)
- Per-user submission rate limit, anonymous report rate limit
- Security headers in `next.config.ts` (X-Frame-Options DENY, Referrer-Policy, X-Content-Type-Options, HSTS in prod)

### v0.6 — Learn CMS
- Full admin CMS at `/admin/topics` and `/admin/articles`
- Approval queue (DRAFT → SUBMITTED → PUBLISHED with Approve/Reject)
- `ArticleVersion` snapshots on publish
- Cross-linking between articles and problems (explicit M:N, not tag heuristics)
- Reading polish: TOC sidebar, reading time, prev/next within topic

### v0.7 — Contributor role
- `CONTRIBUTOR` role between USER and ADMIN
- `/me/articles` for contributor authoring with strict ownership gates
- `/admin/contributors` for grant/revoke
- ADMIN role changes deliberately UI-blocked (psql-only)

### Infrastructure
- E2E test harness with Playwright (30 tests, ~2s)
- CI gating every PR (Postgres service container, build + tests)
- Project guide for AI contributors at `CLAUDE.md`

## Planned

### Learn v2 — ByteByteGo-format support
The biggest unblocker for high-quality learning content.
- **Image upload** with drag-and-drop, stored under `/public/articles/<slug>/`
- **Mermaid diagram blocks** (text-defined, render natively)
- Custom markdown extensions:
  - Numbered **Step** blocks with side-rail
  - **Insight** callouts (`> 💡 …`)
  - **Diagram** component with caption
- Wider article column with custom CSS for the format
- **Series** model (`Series`, `seriesId`, `seriesOrder`) with prev/next within series
- Cover image + summary card layout
- Image lightbox

### Practice — discoverability
- **Tag filter on `/practice`** — tag chips become clickable filters
- "Related problems" panel on the workspace (currently only "Read more" articles)
- **Topic-grouped browse** alongside difficulty-grouped browse

### Practice — content scale
- More problems — current set is 11 PUBLISHED + 12 seeded DRAFTs
- Curated learning paths (problem sequences building on each other)
- Hints for the existing problems (the field exists, content doesn't)

### Account
- **Streaks** + per-day activity calendar on `/profile`
- "Recommended next problem" based on solved/attempted state
- Email digests for new content

### Admin / ops
- **Bulk import** API for problem onboarding from a CSV/JSON file
- **API key scopes** (read-only vs write, problems-only vs articles-only)
- **Content snapshot viewer** UI (the data is captured in `ArticleVersion` and `ProblemVersion`; no UI yet)
- Sentry / error tracking
- Analytics (page views per problem, pass rate, etc.)

### Possibly
- Public deploy (Vercel + Neon) — currently dev-only
- A landing page with screenshots optimized for sharing
- Open Graph image generation (auto cover for shared problem URLs)
- Anonymous query playground (run SQL on a default schema with no problem attached)

## Won't do (intentionally)

- Generic Python / generic-language playground — Data Learn is narrow on purpose
- Live collaboration / shared sessions
- Built-in social (comments, follows) — friction outweighs value at this scale
- Custom themes — single emerald-primary theme keeps the brand tight
