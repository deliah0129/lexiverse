# LexiVerse

Main **canon workspace** for the LexiVerse fictional universe.

## Quick Start

```powershell
cd ~/Projects/lexiverse
grok inspect                    # verify rules load (expect 5 instruction files)
code lexiverse.code-workspace   # open in VS Code / Cursor
```

Say **start** in a Grok session here to run the CYOA host flow (see `prompts/sources/`).

## Structure

```
lexiverse/
├── AGENTS.md                      # Project instructions (Grok + Cursor auto-load)
├── lexiverse.code-workspace       # One-click workspace open
├── .grok/rules/                   # Grok agent rules
│   ├── cultural-realism.md
│   └── mature-cinematic.md
├── .cursor/rules/                 # Cursor mirror (same rules)
├── canon/
│   ├── continuity-index.md        # Master change ledger
│   ├── timeline.md
│   ├── world-bible.md
│   └── glossary.md
├── characters/
│   ├── _template-character-bible.md
│   ├── protagonists/              # Lexi, Seungmin, Taehyung
│   └── supporting/                # Rina, Mina, antagonist pool
└── prompts/
    ├── master-prompt-v2.md        # Distilled generation rules
    ├── scene-generation.md
    ├── character-voice.md
    ├── revision-pass.md
    ├── canon-check.md
    └── sources/                   # Full Canon Master + Master Prompt copies
```

## Workflow

1. Read `canon/continuity-index.md`
2. Draft in a worktree or branch
3. Run `prompts/canon-check.md` before merging
4. Log changes in the continuity index

## Rules

All agents working in this repo must follow **cultural-realism** and **mature-cinematic** rules in `.grok/rules/`.