# For Admins

You have the keys. This page is the operator's overview — the deeper walkthrough lives at [`docs/ADMIN.md`](https://github.com/ez-biz/datalearn/blob/main/docs/ADMIN.md).

## Admin areas (`/admin/*`)

| Path | Purpose |
|---|---|
| `/admin` | Overview |
| `/admin/problems` | Problem CRUD with status tabs (Draft/Beta/Published/Archived) |
| `/admin/schemas` | Read-only schema list with DDL preview |
| `/admin/topics` | Topic CRUD |
| `/admin/articles` | Article CRUD with status tabs (Draft/In review/Published/Archived). Queue badge = count of SUBMITTED |
| `/admin/tags` | Tag list with usage counts |
| `/admin/reports` | Inbox of user-submitted problem reports |
| `/admin/contributors` | List users by role; promote USER ↔ CONTRIBUTOR; ADMIN promotion is psql-only |
| `/admin/api-keys` | Generate / revoke bearer tokens for `/api/admin/*` automation |

The nav surfaces unread counts as small accent-colored badges (Articles in-review, open Reports).

## Authoring problems

Workflow:

1. `/admin/problems/new`
2. Pick or inline-create a schema (DDL + INSERT statements)
3. Paste your **canonical solution SQL**
4. Click **Run & capture** — runs the solution against the schema in your browser via DuckDB-WASM, captures the rows as `expectedOutput` JSON
5. Set difficulty, ordered flag, hints, tags
6. Save as DRAFT, click **Submit for review**, then **Approve** (or just save as PUBLISHED if you trust yourself)

The `expectedOutput` field is **read-only by default** — the captured value is the source of truth. Tick "Override manually" if you really need to hand-edit (warning: easy to drift from the solution).

> **Schema gotcha:** use `DOUBLE` not `DECIMAL` for currency. DuckDB-WASM's Arrow→JSON returns raw integer mantissas for DECIMAL and breaks validation. Learned the hard way.

## Authoring articles

Same shape as problems, in `/admin/articles/new`:

- Title / slug / topic / status / summary
- Markdown body with **Write ↔ Preview** toggle
- Tag picker + Related problems picker (search-driven multi-select)
- Save draft / Submit for review / Approve / Reject / Archive (contextual buttons)

You can author end-to-end in admin OR use `/me/articles` (which contributors also use). Same form essentially, but `/me/articles` doesn't show admin-only buttons.

## Approval queue

`/admin/articles?status=SUBMITTED` is your inbox. The nav badge tells you when there's something waiting.

For each submitted article:
- **Approve** → status flips to PUBLISHED, an immutable `ArticleVersion` snapshot is captured (title, content, summary, tags, related problems, who published, when)
- **Reject** → prompts for `reviewNotes`, flips back to DRAFT with the notes attached. The contributor sees the feedback banner on their next edit.
- **Archive** → for previously-published content you want to take down without deleting

Snapshots only fire on transitions **to** PUBLISHED. Editing a published article does not bump the version. To bump intentionally: demote to DRAFT, edit, re-publish.

## Contributor management

`/admin/contributors`:
- Search by email or name
- Filter by role
- One-click **Make contributor** / **Revoke**
- ADMIN role changes are **deliberately UI-blocked** — use `psql` for that. This is the foot-gun guard so you can't lock yourself out.

```bash
# Promote someone to ADMIN
psql "$DATABASE_URL" -c "UPDATE \"User\" SET role='ADMIN' WHERE email='...';"
```

## Reports inbox

`/admin/reports` is where users send "this problem looks broken" feedback. Sorted by unresolved first. **Mark resolved** when you've fixed it (or decided not to). Reports are rate-limited to 5/hour/user to prevent flooding.

## API keys

`/admin/api-keys` for external automation. Plaintext is shown **once** at creation — copy it immediately. Defaults to 90-day expiry, capped at 365 days. Send as `Authorization: Bearer <key>` to any `/api/admin/*` endpoint.

The full API reference (curl examples for every endpoint, all payload shapes, error responses) is in [`docs/API.md`](https://github.com/ez-biz/datalearn/blob/main/docs/API.md).

## Operational checklist

When something feels off:
- **Migration drift** between local and CI → `npx prisma migrate status`
- **Article not appearing on `/learn`** → check `status=PUBLISHED` (DRAFT/SUBMITTED/ARCHIVED 404 to anonymous viewers)
- **Article not appearing under a problem's "Read more"** → confirm it's in `relatedProblems` for that problem (cross-link is explicit, not tag-derived)
- **CI failing on a typecheck** → most often a hand-written union type (e.g. role) that didn't get widened when an enum changed; import from `@prisma/client` instead

## Related reading

- Card-by-card editor walkthrough: [`docs/ADMIN.md`](https://github.com/ez-biz/datalearn/blob/main/docs/ADMIN.md)
- REST API reference: [`docs/API.md`](https://github.com/ez-biz/datalearn/blob/main/docs/API.md)
- Project conventions: [`CLAUDE.md`](https://github.com/ez-biz/datalearn/blob/main/CLAUDE.md)
