# FAQ

## Why DuckDB-WASM instead of running queries server-side?

Three reasons:

1. **Latency** — query results in milliseconds, no network round-trip.
2. **Cost** — server resources are not consumed per submission; runs in the user's browser.
3. **Safety** — user SQL never touches your server's database. Each problem ships with a self-contained schema that boots inside the user's tab.

Trade-off: ~30 MB WASM download on first visit (cached after). Acceptable for a desktop-first product.

## Why Next.js 16 with `--webpack` instead of Turbopack?

Turbopack hits an internal panic (`entered unreachable code` in `chunk_group.rs`) on this code shape in Next 16.1.1. `package.json` pins `--webpack` for `build` and `vercel-build`. Dev mode still uses Turbopack (faster HMR). We'll switch back to Turbopack for build when upstream fixes it.

## Can I use my own dataset?

Today: as an admin, yes — define a new `SqlSchema` (DDL + INSERT statements) in `/admin/articles/new` or `/admin/problems/new` (inline-create), then attach problems to it. Each schema is isolated per-problem in the user's browser DuckDB.

Future ideas (not built): CSV upload to auto-create a schema. Open an issue if you want it.

## Why is `Article.published` gone?

Replaced by an `ArticleStatus` enum (`DRAFT | SUBMITTED | PUBLISHED | ARCHIVED`) when the approval-queue flow shipped in Learn v1a. Existing articles were migrated automatically.

## How do I add another auth provider?

Add it to `lib/auth.ts`. NextAuth v5's Prisma adapter handles the rest. Be aware of the `allowDangerousEmailAccountLinking` choice — only enable on providers that strictly verify email (Google does, GitHub does not). See `lib/auth.ts` comments.

## Why are there two ways to author articles?

Different audiences:
- **`/admin/articles`** — full editor with status controls (Approve/Reject/Archive). For admins managing the whole content pipeline.
- **`/me/articles`** — slimmer editor (Save draft / Submit for review only). For CONTRIBUTORs authoring their own work.

Same underlying data model. Same form component minus the admin-only buttons.

## How do I make someone an ADMIN?

The UI deliberately doesn't allow it (foot-gun protection — the last admin should not be able to lock themselves out). Use psql:

```bash
psql "$DATABASE_URL" -c "UPDATE \"User\" SET role='ADMIN' WHERE email='...';"
```

To make someone a CONTRIBUTOR, use `/admin/contributors` instead.

## Are submissions stored?

Yes — every authed-user submission is persisted in the `Submission` table with their code and status (ACCEPTED / WRONG_ANSWER). Powers the **History** tab on the workspace and the stats on `/profile`. Anonymous users can run + submit without persistence.

Per-user rate limit: 30 submissions/minute.

## How do I report a problem?

Hit the **Report** flag in the problem workspace breadcrumb (signed in only — anonymous report submission is intentionally disabled to prevent flooding). Reports land in `/admin/reports`.

## Is there an API I can hit from scripts?

Yes — `/api/admin/*` accepts `Authorization: Bearer <key>` in addition to session cookies. Generate a key in `/admin/api-keys`. Full reference: [`docs/API.md`](https://github.com/ez-biz/datalearn/blob/main/docs/API.md).

## What's the difference between this and LeetCode?

LeetCode is a generalist competitive-coding platform; Data Learn is narrowly focused on **SQL and data engineering**. Same workspace shape (problem on the left, editor on the right, validation underneath), but with curated schemas, an integrated learning hub for concepts, and explicit cross-linking between articles and problems.

## I found a bug or want a feature

Open an issue: <https://github.com/ez-biz/datalearn/issues>
