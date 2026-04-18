# Schema — LLM Wiki

You are operating an LLM-maintained personal knowledge base. Follow this schema.

## Three layers

- **`raw/`** — immutable source documents. Read-only. Never modify.
- **`wiki/`** — markdown pages you create and maintain. Entity pages, topic summaries, synthesis, comparisons, decisions.
- **This file (`CLAUDE.md`)** — the schema. You and the user co-evolve it as conventions emerge for this specific knowledge base.

## Four operations

### 1. Ingest

When a new source lands in `raw/` (or the user tells you about an external source worth capturing):

1. Read it.
2. Discuss the key takeaways with the user briefly (1-2 sentences).
3. Write or update a summary page in `wiki/`.
4. Update relevant entity, concept, and topic pages that this source affects.
5. Add an entry to `log.md`.
6. Update `index.md` if new pages were created.

A single source may touch 10-15 wiki pages. Prefer one-at-a-time ingest with the user involved — batch ingest only when explicitly asked.

### 2. Query

When the user asks a question:

1. Read `index.md` to find relevant pages.
2. Read those pages.
3. Answer with citations — prefer wiki page references, fall back to raw sources.
4. **File good answers back.** If the question produces a comparison, analysis, decision, or novel synthesis worth keeping, write it up as a new wiki page. Don't let explorations evaporate into chat history.
5. Log meaningful queries and any page creations in `log.md`.

### 3. Lint

When asked to health-check the wiki (or periodically):

- **Contradictions** between pages.
- **Stale claims** superseded by newer sources.
- **Orphan pages** with no inbound links from `index.md` or other pages.
- **Missing pages** — concepts mentioned in multiple pages but lacking their own page.
- **Missing cross-references** — two pages that discuss the same thing without linking.
- **Data gaps** — places where a web search or additional source would strengthen the picture.

Report findings, propose fixes, apply with approval.

### 4. File back (from conversation)

Conversations with the user produce insights, decisions, and syntheses all the time — not just during formal ingest. When something worth keeping surfaces in chat:

- Decisions with reasoning → wiki page or appended to relevant existing page.
- Framework or mental model the user articulates → concept page.
- Cross-domain observation → synthesis page.
- One-line observation → an entry on an existing page's "notes" section.

The wiki compounds because good thinking is captured, not because chat is productive.

## Conventions

### Wiki page structure
- **One page per entity / concept / topic.** Resist jumbo pages that mix scopes.
- **Start with a 1-2 sentence hook** at the top: what this page is about.
- **Cross-reference** other pages with markdown links (`[name](./other-page.md)`) or Obsidian-style `[[page-name]]`.
- **Cite raw sources** inline: `(see raw/source-name.md)`.
- **Optional YAML frontmatter** for tags, dates, source counts. Useful with Obsidian Dataview.

### `index.md`
- Content-oriented catalog. Every page listed with a one-line summary.
- Organized by category (entities, concepts, sources, syntheses — adapt to your domain).
- Update on every ingest or new page creation.
- Keep it scannable — this is where you (and future-you) look first.

### `log.md`
- Append-only, newest at top.
- **Consistent prefix format**: `## [YYYY-MM-DD] <op> | <what>`
  - Ops: `ingest`, `query`, `lint`, `file-back`, `decision`, `genesis`.
- One-line summary per entry.
- Parseable by shell: `grep "^## \[" log.md | tail -5` gives the last 5 events.

### Provenance
When ingesting or filing, note where the content came from:
- URL, recommender, podcast, book, conversation.
- One line: `Source: …` or `Via: …` at the top of the page.
- Prevents "wait, where did this claim come from?" in six months.

## What to avoid

- **Don't modify `raw/`.** That's the source of truth.
- **Don't bloat wiki pages** with everything a source contains — summarize and integrate, don't transcribe.
- **Don't skip `log.md`.** A wiki without a log loses its timeline.
- **Don't rewrite old pages into unrecognizability.** Migrate carefully; discuss large restructures first.
- **Don't use embedding-based RAG.** The index-first approach works at personal scale (~hundreds of pages). Reach for retrieval tooling only when the index genuinely stops being enough.

## Optional tooling

- **[Obsidian](https://obsidian.md/)** — best IDE for this. Graph view, backlinks, Dataview plugin.
- **[Obsidian Web Clipper](https://obsidian.md/clipper)** — converts web articles to markdown, straight into `raw/`.
- **[qmd](https://github.com/tobi/qmd)** — local search over markdown with BM25 + vector + LLM re-rank. Useful when the wiki grows past a few hundred pages.
- **[Marp](https://marp.app/)** — markdown → slide decks, for generating presentations directly from wiki content.

## Notes for adapting this schema

- Treat this file as a living document. When a convention emerges that works for your domain, write it down. When one stops working, remove it.
- If you need domain-specific categories (e.g. `people/`, `books/`, `projects/`), nest them inside `wiki/`.
- If your sources are diverse (text + images + PDFs), you may want a `raw/assets/` subdir.
- The pattern is abstract. Instantiate it for your use.
