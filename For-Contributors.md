# For Contributors

You've been promoted to `CONTRIBUTOR` — you can write articles for Data Learn. Here's the loop.

## Where to author

`/me/articles` — your personal authoring area. The top navbar shows a **My articles** link once you have the role.

## Article lifecycle

```
DRAFT      → only you and admins see it
SUBMITTED  → admin queue, you cannot edit
PUBLISHED  → live on /learn for everyone
ARCHIVED   → admin-only
```

Buttons available to you:
- **Save draft** — saves and stays in DRAFT
- **Submit for review** — DRAFT → SUBMITTED, hands off to an admin

You **cannot** publish, approve, or archive directly. That's the admin's job.

If your article is rejected, the admin sends it back to DRAFT with feedback. You'll see a yellow **Reviewer feedback** banner at the top of the editor when you reopen it.

## Writing a good article

The audience is engineers learning SQL/data engineering. Keep these in mind:

- **Lead with the takeaway**, not background. The first paragraph should answer "why do I care."
- **Concrete examples beat abstractions.** A real query against a real schema beats a paragraph of theory.
- **Short paragraphs, scannable headings.** Use `## h2` for major sections, `### h3` sparingly. The TOC sidebar (auto-generated) only shows h2/h3.
- **Tag accurately.** Tags are how readers discover your article from the practice problems. Use existing slugs when they fit (`joins`, `aggregation`, `window-functions`, …).
- **Link to practice problems.** The "Related problems" picker in the editor is search-driven — pick the problems your article actually helps with. Two-way: the problem's workspace will then show your article in its **Read more** panel.
- **Summary matters.** The 1–2 sentence summary appears on topic-page cards and in the article header. Treat it as your headline + subhead.

## Markdown features

The renderer is `react-markdown` + `remark-gfm` + `rehype-slug`. You get:

- Standard CommonMark (headings, lists, quotes, links, images by URL)
- GFM tables, strikethrough, task lists
- Fenced code blocks with syntax highlighting (`vsc-dark-plus` theme):
  ````markdown
  ```sql
  SELECT * FROM customers WHERE country = 'USA'
  ```
  ````
- Inline code with backticks
- Auto-anchor IDs on headings (so the TOC links work)

What's **not** in v1 yet (tracked under [Roadmap](Roadmap)):
- Image upload (you can paste image URLs but there's no drag-drop yet)
- Mermaid diagrams
- Custom callouts / step blocks (BBG-style)
- Series / multi-part articles

## Reading time

Auto-computed from word count (200 wpm) at save and on every PATCH that touches the body. Shown in the article header and on cards.

## What happens after you submit

1. Status flips to **SUBMITTED**, editor goes read-only with a **Locked** banner.
2. The admin sees a queue badge in their nav and a row on `/admin/articles?status=SUBMITTED`.
3. They either:
   - **Approve** → status flips to PUBLISHED, an immutable `ArticleVersion` snapshot is taken, your article appears under `/learn/<topic>/<slug>` immediately.
   - **Reject** → status goes back to DRAFT with `reviewNotes`. You see the banner, edit, resubmit.

## Editing a published article

You can't, directly. Ask the admin to demote it back to DRAFT first. This keeps the snapshot history meaningful.

## Need anything?

Open an issue: <https://github.com/ez-biz/datalearn/issues>
