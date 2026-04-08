# ContentStrategy

AI-powered content strategy knowledge base, inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern.

## How It Works

```
raw/       → Drop raw content ideas, notes, articles, inspiration
wiki/      → AI compiles into structured, cross-linked wiki pages
output/    → AI generates content pieces (posts, threads, scripts, articles)
analysis/  → AI analyzes themes, gaps, and pipeline health
```

## Workflow

1. **Drop** raw ideas into `raw/`
2. **Ingest** — AI reads raw material, creates wiki pages, tags themes, cross-links
3. **Generate** — AI synthesizes wiki knowledge into content pieces in `output/`
4. **Analyze** — AI scans for gaps, stale ideas, and theme coverage
5. **Lint** — Periodic health check across the entire knowledge base

## Key Principle

> "The correct way to use LLMs is not Q&A, it's compilation." — Andrej Karpathy

You feed the raw ideas. The AI maintains the knowledge base, generates content, and keeps everything connected.

See `CLAUDE.md` for the full schema and rules.
