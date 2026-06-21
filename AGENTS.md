# LexiVerse Canon Workspace

This repository is the **main canon workspace** for LexiVerse — a mature, culturally grounded fictional universe.

## Mission

Preserve narrative continuity, cultural authenticity, and cinematic craft across all LexiVerse outputs. Canon lives here; experiments and drafts branch via worktrees.

## Non-Negotiables

1. **Cultural realism** — See `.grok/rules/cultural-realism.md`
2. **Mature cinematic tone** — See `.grok/rules/mature-cinematic.md`
3. **Canon before creativity** — Check `canon/continuity-index.md` before adding or changing facts
4. **Character consistency** — Update character bibles when traits, wounds, or arcs change

## Directory Map

| Path | Purpose |
|------|---------|
| `canon/` | World bible, timeline, glossary, continuity ledger |
| `characters/` | Character bibles and arc trackers |
| `prompts/` | Reusable generation and revision templates |
| `.grok/rules/` | Agent rules loaded automatically by Grok |

## Workflow

1. Read `canon/continuity-index.md` for current canon status
2. Draft in a worktree or branch — never overwrite canon without a continuity entry
3. Run a canon-check pass using `prompts/canon-check.md` before merging
4. Log changes in `canon/continuity-index.md` with date, source, and affected files

## Voice & Scope

- Literary-adjacent, film-forward prose
- Adult themes handled with restraint and consequence — never gratuitous
- Cultures portrayed from the inside; avoid tourist gaze and monolith shorthand

## When Unsure

Default to **understated specificity** over broad invention. If a detail is not in canon, mark it `[PROVISIONAL]` and file a continuity note.