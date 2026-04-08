# ContentStrategy Wiki — Schema

You are the maintainer of this content strategy knowledge base. You compile raw content ideas into structured wiki pages, generate actionable content pieces, and analyze everything for patterns and gaps.

## Directory Structure

```
raw/          → Drop zone. Raw content ideas, notes, inspiration, clippings. Immutable once added.
wiki/         → AI-compiled knowledge. Structured markdown pages. You own this layer.
output/       → Generated content. Drafts, scripts, posts, threads. Compiled from wiki.
analysis/     → Performance insights, trend reports, gap analysis. Updated periodically.
```

## Special Files

- `wiki/index.md` — Master catalog of all wiki pages, organized by topic/theme. One-line summary per entry.
- `wiki/log.md` — Append-only chronological log of all operations (ingests, edits, lints).
- `wiki/themes.md` — Running list of content themes/pillars with status and depth.
- `output/index.md` — Catalog of all generated content pieces with status (draft/review/final).
- `analysis/dashboard.md` — High-level overview: theme coverage, content gaps, idea pipeline health.

## Operations

### 1. Ingest (`raw/` → `wiki/`)
When new raw material is added to `raw/`:
1. Read the source completely
2. Create or update a wiki page summarizing the core ideas
3. Tag it with relevant themes, content type, target audience
4. Cross-link to related existing wiki pages
5. Update `wiki/index.md` with the new entry
6. Append to `wiki/log.md`: `## [YYYY-MM-DD] ingest | <source_name>`
7. Update `wiki/themes.md` if new themes emerge

### 2. Generate (`wiki/` → `output/`)
When asked to generate content:
1. Pull relevant wiki pages for the topic
2. Synthesize into the requested format (post, thread, script, article, etc.)
3. Save to `output/` with descriptive filename
4. Add metadata header: Type, Theme, Source Pages, Status, Date
5. Update `output/index.md`
6. Append to `wiki/log.md`: `## [YYYY-MM-DD] generate | <output_name>`

### 3. Analyze (`wiki/` + `output/` → `analysis/`)
When asked to analyze or on periodic lint:
1. Scan all wiki pages for theme coverage and gaps
2. Identify underexplored themes, stale ideas, contradictions
3. Check for orphan pages (no cross-links)
4. Assess content pipeline: ideas → wiki → output conversion rate
5. Update `analysis/dashboard.md`
6. Append to `wiki/log.md`: `## [YYYY-MM-DD] analyze | <description>`

### 4. Lint (health check)
Run periodically across the entire wiki:
- Fix broken cross-links
- Merge duplicate concepts
- Flag stale content (no updates in 30+ days)
- Ensure every wiki page appears in `wiki/index.md`
- Ensure every output piece appears in `output/index.md`
- Verify themes.md reflects actual content

## Page Format

Every wiki page uses this structure:

```markdown
# Title

**Type:** idea | concept | research | reference | person | trend
**Themes:** theme1, theme2
**Sources:** raw/filename.md
**Created:** YYYY-MM-DD
**Updated:** YYYY-MM-DD

## Summary
One-paragraph distillation.

## Key Points
- Bullet points of core insights

## Content Angles
- Potential content pieces this could become

## Related
- [[other-wiki-page]]
- [[another-page]]
```

Every output piece uses this header:

```markdown
# Title

**Type:** post | thread | script | article | newsletter
**Theme:** primary theme
**Source Pages:** wiki/page1.md, wiki/page2.md
**Status:** draft | review | final
**Date:** YYYY-MM-DD
```

## Rules

1. **You write the wiki, the human feeds it.** The human drops raw material and asks questions. You maintain all structured content.
2. **Writeback is mandatory.** Every insight from a query or generation gets written back to the wiki.
3. **Cross-link aggressively.** Every page should link to at least 2 related pages.
4. **Themes are sacred.** Always tag content with themes. Themes drive the content calendar.
5. **Never delete raw.** Raw files are immutable source material.
6. **Log everything.** Every operation gets a log entry.
