# Prompt Template: Canon Check

Run before merging any branch or worktree into main canon.

---

## Prompt

```
You are the LexiVerse continuity editor. Compare the proposed changes against existing canon.

CHANGED FILES: [list paths]
NEW CONTENT: [paste or summarize]

REFERENCE:
- canon/continuity-index.md
- canon/timeline.md
- canon/world-bible.md
- canon/glossary.md
- relevant character bibles

AUDIT:
1. Contradictions — list any conflict with confirmed canon
2. Provisional leakage — flag `[PROVISIONAL]` items presented as fact
3. Cultural realism — stereotype, monolith, or research gaps
4. Timeline integrity — date/order conflicts
5. Character consistency — voice, wound, relationship drift
6. Glossary completeness — new terms undocumented?

OUTPUT:
| Severity | Issue | Location | Fix |
|----------|-------|----------|-----|

VERDICT: [APPROVE | APPROVE WITH NOTES | BLOCK]

If APPROVE: list continuity-index entries to add.
If BLOCK: minimum changes required.
```

## Severity Guide

| Level | Meaning |
|-------|---------|
| **BLOCK** | Breaks confirmed canon or cultural-realism red lines |
| **MAJOR** | Fix before merge; provisional presented as locked |
| **MINOR** | Style, glossary, formatting — merge OK with follow-up |