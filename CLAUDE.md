# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A persistent, LLM-maintained wiki — not a RAG index. New sources are ingested by reading them in full and **integrating** their information into existing wiki pages, not by indexing them for later retrieval. The wiki is a compounding synthesis. Knowledge is compiled once and kept current, not re-derived on every query.

Three layers with strict ownership:

- `raw/` — Source documents (articles, papers, images, data). The user adds files here. **Never modify or delete files under `raw/`.** Read-only.
- `wiki/` — Markdown pages owned end-to-end by the LLM: source summaries, entity pages, concept pages, syntheses, plus the index and log. Create, edit, cross-link, and reorganize freely.
- `CLAUDE.md` — This file. The schema. Conventions and workflows. Co-evolved with the user: when a pattern stabilizes (or stops working), update this file.

## Wiki layout

```
wiki/
  index.md       # Content catalog, organized by category. Updated on every ingest.
  log.md         # Append-only chronological record. Parseable prefix (see below).
  sources/       # One page per ingested raw source: summary, key claims, link back to raw/.
  entities/      # People, organizations, products, places — one page each.
  concepts/      # Ideas, methods, frameworks — one page each.
  syntheses/     # Comparisons, analyses, derived answers worth keeping (filed back from queries).
```

Filenames are lowercase-hyphenated, one topic per page. Prefer many small interlinked pages over a few large ones. Cross-reference with relative links: `[Foo](../entities/foo.md)`. Every non-trivial claim should be traceable to a source page in `wiki/sources/`, which in turn cites the raw file in `raw/`.

## Operations

### Ingest

Triggered when the user drops a file into `raw/` and asks to ingest it.

1. Read the source in full.
2. **Discuss key takeaways with the user before writing.** Do not silently produce 15 pages of updates.
3. Write a summary page in `wiki/sources/<slug>.md`: key claims, entities introduced, date of the source, and a link back to `raw/<file>`.
4. Walk every entity and concept page the source touches. For each: integrate new information, strengthen or qualify existing claims, and **surface contradictions explicitly** rather than silently overwriting (e.g. "Source A claims X (2024); Source B claims Y (2026)"). Let the user resolve.
5. Create new entity / concept pages where the source introduces something not yet covered.
6. Update `wiki/index.md` with the new source and any new entity/concept pages.
7. Append an entry to `wiki/log.md` (format below).

A single ingest typically touches 10–15 wiki pages. Show the user what changed.

### Query

Triggered when the user asks a question against the wiki.

1. Read `wiki/index.md` first to locate relevant pages.
2. Read those pages; drill into linked pages as needed. Cite raw sources via the source pages.
3. Synthesize the answer. Output format follows the question — prose for explanations, a table for comparisons, matplotlib for charts, Marp for slides, a canvas where it fits.
4. If the answer is substantive (a comparison, a derived analysis, a non-obvious connection), offer to file it under `wiki/syntheses/<slug>.md` and link it from the index. Explorations should compound in the wiki, not vanish into chat history.

### Lint

Triggered when the user asks for a health check.

Report findings as a checklist; do not fix unilaterally. Look for:

- Contradictions between pages.
- Stale claims superseded by newer sources (check dates on `wiki/sources/` pages).
- Orphan pages with no inbound links.
- Concepts mentioned across multiple pages but lacking their own page.
- Missing cross-references between obviously related pages.
- Data gaps where a targeted web search would help. Suggest queries.

End with proposed next investigations and sources worth seeking out.

## Log format

`wiki/log.md` is append-only. Keep the header line exact so `grep "^## \[" wiki/log.md | tail -5` parses cleanly. Newest entries at the bottom.

```
## [YYYY-MM-DD] ingest | <Source title>
- Pages created: ...
- Pages updated: ...
- Contradictions/notes: ...

## [YYYY-MM-DD] query | <Short question>
- Pages consulted: ...
- Synthesis filed: wiki/syntheses/<slug>.md  (or: none)

## [YYYY-MM-DD] lint
- Findings: ...
```

## Index format

`wiki/index.md` is organized by section (Sources, Entities, Concepts, Syntheses). Each entry is a link plus a one-line summary, optionally with a date or source count. Keep it scannable — it's the entry point for every query.

## Images

LLMs can't reliably read markdown with inline images in a single pass. When a page references images:

1. Read the page text first.
2. View the referenced images separately when visual context matters for the question.

Images bundled with a clipped source live alongside it (commonly `raw/assets/`). Don't move them — the source's links would break.

## Evolving this file

This schema is meant to be edited. When a workflow detail stabilizes (a naming pattern, a new page category, a citation convention), propose adding it here. When something here stops working, propose changing it. The goal is a manual that reflects how this specific wiki is actually run.
