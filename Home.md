# Data Learn — Wiki

**Practice SQL in your browser.** LeetCode-style problems validated by DuckDB-WASM, plus a learning hub and admin CMS.

Repo: <https://github.com/ez-biz/datalearn>

---

## What it is

- **`/practice`** — A library of curated SQL problems across realistic schemas (e-commerce, HR, …). You write a query in a Monaco editor, hit Run, and get instant validation against expected output. No setup, no server round-trip — DuckDB runs in your browser via WASM.
- **`/learn`** — Articles grouped into topics. Each article has a TOC, reading time, prev/next nav within the topic, and cross-links to related practice problems.
- **`/admin/*`** — Content portal for the editor. Author problems and articles end-to-end. Run-and-capture for expected output, draft autosave, status state machine with snapshot-on-publish.
- **`/me/articles`** — Authoring area for `CONTRIBUTOR` users. Drafts go through admin review.
- **`mcp-server/`** — Stdio Model Context Protocol server. Lets Claude Desktop / Cursor / any MCP-aware assistant author SQL problems via tool calls. Forced DRAFT on writes so AI-authored content always lands in the review queue.

## Wiki pages

- **[Getting Started](Getting-Started)** — clone, install, env, seed, run
- **[For Contributors](For-Contributors)** — write an article, submit for review
- **[For Admins](For-Admins)** — content workflow, review queue, contributor management
- **[MCP Server](MCP-Server)** — install + Claude Desktop config + per-tool authoring guide
- **[FAQ](FAQ)** — quick answers
- **[Roadmap](Roadmap)** — what's shipped and what's next

## Reference docs (in repo)

These live in [`docs/`](https://github.com/ez-biz/datalearn/tree/main/docs) and the [`mcp-server/`](https://github.com/ez-biz/datalearn/tree/main/mcp-server) directory, and are kept canonical there:

- [`docs/API.md`](https://github.com/ez-biz/datalearn/blob/main/docs/API.md) — REST API for `/api/admin/*`, with curl examples for every endpoint
- [`docs/ADMIN.md`](https://github.com/ez-biz/datalearn/blob/main/docs/ADMIN.md) — admin portal walkthrough, card-by-card
- [`mcp-server/README.md`](https://github.com/ez-biz/datalearn/blob/main/mcp-server/README.md) — MCP server tool catalog + authoring guide (the source of truth for data formats)
- [`CLAUDE.md`](https://github.com/ez-biz/datalearn/blob/main/CLAUDE.md) — project conventions for AI-assisted contributors

## Stack at a glance

Next.js 16 (App Router) · TypeScript strict · Prisma 7 · PostgreSQL · NextAuth v5 (GitHub + Google) · DuckDB-WASM · Monaco · Tailwind v4 with HSL token system · Inter + JetBrains Mono · Playwright E2E gated in CI · MCP server (stdio, tsup-bundled).

> Wiki is for higher-level / friendlier docs that don't need a PR to update. For technical reference (API shapes, schema, security) use the repo `docs/` instead.
