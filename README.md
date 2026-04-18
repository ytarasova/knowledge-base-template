# knowledge-base-template

An LLM-maintained personal knowledge base, scaffolded from [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## What this is

Three layers:

- **`raw/`** — source documents you drop in (articles, PDFs, notes, clippings). Immutable — the LLM reads but never modifies.
- **`wiki/`** — markdown pages the LLM creates and maintains. Entity pages, topic summaries, cross-references, synthesis.
- **`CLAUDE.md`** — the schema. Tells the LLM how to operate the wiki: how to ingest, query, lint, and file answers back.

Two index files at the root:

- **`index.md`** — content catalog. Every wiki page listed with a one-line hook.
- **`log.md`** — append-only chronological record of ingests, queries, lint passes, decisions.

## Why this pattern

Standard RAG rediscovers knowledge from scratch on every query. This pattern accumulates it. The wiki is a compounding artifact — cross-references already exist, contradictions already flagged, synthesis already done. The LLM does the bookkeeping that humans abandon wikis over.

## How to use

1. **Clone or use as template.** Rename, adapt.
2. **Customize `CLAUDE.md`** — say what domain this knowledge base covers, what page types make sense, any conventions specific to your use case. Co-evolve it with the LLM as you learn.
3. **Drop sources into `raw/`** — articles, PDFs, meeting notes, book chapters, chat logs, whatever.
4. **Tell the LLM to ingest** — it reads the source, updates the wiki, logs the event, updates the index.
5. **Query the wiki** — ask questions; good answers get filed back as wiki pages.
6. **Lint periodically** — ask the LLM to check for contradictions, stale claims, orphans.

## Workflow

Open your LLM agent (Claude Code, Codex, OpenCode) on one side and [Obsidian](https://obsidian.md/) on the other pointed at the repo. The LLM makes edits based on your conversation; you browse the results in real time — following links, checking graph view, reading updated pages. Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase.

## Credit

Pattern by Andrej Karpathy: [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (2026-04-04).
