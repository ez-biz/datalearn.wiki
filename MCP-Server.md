# MCP Server

A stdio [Model Context Protocol](https://modelcontextprotocol.io) server that lets an MCP-aware assistant (Claude Desktop, Cursor, etc.) author SQL problems on Data Learn through structured tool calls instead of hand-written REST scripts.

The canonical install + tool reference lives at [`mcp-server/README.md`](https://github.com/ez-biz/datalearn/blob/main/mcp-server/README.md). This page is the friendly orientation.

---

## What it gives you

Once installed, any MCP-aware assistant can use natural-language requests like:

> "Create a MEDIUM problem on the orders schema about window functions. Use the existing `orders` schema if it exists; show me the expectedOutput for an existing problem first so you match the shape."

…and the AI will chain `list_schemas` → `list_problems` → `get_problem` → `create_problem` for you. The new problem lands as a DRAFT in `/admin/problems` for your review before going live.

## The 9 tools

| Tool | What it does |
|---|---|
| `list_topics`, `create_topic` | Article topics (problems use tags, not topics). |
| `list_tags`, `create_tag` | Problem tags. |
| `list_schemas`, `create_schema` | SQL schemas (DDL + seed in one `sql` string). |
| `list_problems` | Minimal projection of all problems; supports `difficulty` filter. |
| `get_problem` | Full record by slug — including `expectedOutput` and `solutionSql`. |
| `create_problem` | Author a new problem. **Always lands as DRAFT.** |

## Safety model

- **The Bearer key authenticates with full admin scope.** v1's tool surface is restricted to topics/tags/schemas/problems, but the *key itself* can call any `/api/admin/*` route. Treat it as a full admin credential.
- **`create_problem` cannot publish.** The MCP tool input schema deliberately omits `status`; the handler hardcodes `status: "DRAFT"` after spreading user input. Even if an AI tries to set `status: "PUBLISHED"`, it gets stripped and forced to DRAFT — verified end-to-end in `scripts/mcp-e2e-test.mjs`.
- **Reads expose answer keys.** `get_problem` returns `expectedOutput` and `solutionSql` (the reference solution). Anyone holding the API key sees them.
- **HTTP is only allowed for localhost.** `DATALEARN_BASE_URL=http://anything-else` is rejected at construction time, so a misconfigured prod entry can't leak the key over plaintext.
- **5xx upstream messages are masked.** Errors like database stack traces logged to stderr but the MCP client only sees `upstream error (HTTP <status>)`.

## Quick install (local development)

```bash
cd mcp-server
npm install
npm run build
```

Generate a Bearer key at `http://localhost:3000/admin/api-keys` (sign in as ADMIN first), then add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "datalearn-local": {
      "command": "node",
      "args": ["/abs/path/to/datalearn/mcp-server/dist/index.js"],
      "env": {
        "DATALEARN_API_KEY": "dl_live_local_…",
        "DATALEARN_BASE_URL": "http://localhost:3000"
      }
    }
  }
}
```

Restart Claude Desktop. The 9 tools appear under the `datalearn-local` namespace.

You can keep a parallel `datalearn` entry pointing at production with a different key to flip between environments without restarting. See [`mcp-server/README.md`](https://github.com/ez-biz/datalearn/blob/main/mcp-server/README.md#local-development) for the side-by-side pattern.

## Authoring guide (data formats)

The full source-of-truth field-by-field reference is in [`mcp-server/README.md`](https://github.com/ez-biz/datalearn/blob/main/mcp-server/README.md#authoring-guide--exact-data-formats). Highlights:

- **`slug`** — kebab-case, regex `^[a-z0-9]+(?:-[a-z0-9]+)*$`. Used in URLs.
- **`difficulty`** — `"EASY"` | `"MEDIUM"` | `"HARD"` (uppercase, no `"BEGINNER"` etc.).
- **`expectedOutput`** — JSON-stringified array of row objects. Keys must exactly match the column names your reference solution returns. Numbers as JSON numbers, not strings. Dates serialize as `"YYYY-MM-DD"`.
- **`ordered: true`** — set when the problem requires `ORDER BY`. The validator compares arrays positionally; otherwise it compares as a set.
- **Schema source — exactly one of:** `schemaId` (reference an existing schema; reuse beats duplication) or `schemaInline` (`{ name, sql }` to create a new one in the same call). Use `DOUBLE` not `DECIMAL` for currency; DuckDB-WASM's Arrow→JSON path returns raw integer mantissas for `DECIMAL`.
- **`tagSlugs`** — must reference *existing* tags. Call `list_tags` first; create the tag if missing before referencing it.
- **`status`** — **not accepted at the tool layer.** The MCP server forces DRAFT.

## Verification

Before merging changes that touch `mcp-server/` or `lib/admin-validation.ts`:

```bash
# In one terminal:
npm run dev

# In another:
node scripts/mcp-e2e-test.mjs
```

The harness seeds a temporary API key, drives all 9 tools over real stdio JSON-RPC, asserts (among other things) that smuggling `status: "PUBLISHED"` into `create_problem` still results in a DRAFT, then revokes the key and deletes its test records. 14/14 checks pass on `main`.

## Limits in v1

- **Articles are not in v1.** Use the `/me/articles` (contributors) or `/admin/articles` (admins) UI for now. v2 will add `create_article` / `submit_article` / `approve_article` MCP tools.
- **No problem updates.** Edit DRAFTs in `/admin/problems` after `create_problem` lands them. Update tools land in v2.
- **Stdio only.** No remote MCP transport — Claude Desktop launches the binary as a subprocess. HTTP/SSE remote MCP is on the v2 roadmap.
- **No npm package.** Currently a sibling project in this repo. Extraction to `@datalearn/mcp` happens when external collaborators need it.

See the [Roadmap](Roadmap) for the full MCP v2 plan.
