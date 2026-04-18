# Log

> Append-only chronological record. Newest at top.
>
> Format: `## [YYYY-MM-DD] <op> | <what>` — ops: `ingest`, `query`, `lint`, `file-back`, `decision`, `genesis`.
>
> One-line summary per entry. Parseable: `grep "^## \[" log.md | tail -5`.

---

## [YYYY-MM-DD] genesis | knowledge base initialized from knowledge-base-template
