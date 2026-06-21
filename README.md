# LexiVerse

Main **canon workspace** for the LexiVerse fictional universe.

## Quick Start

```powershell
cd ~/lexiverse
grok inspect          # verify rules load
grok -w lexiverse     # start a worktree session
```

## Structure

```
lexiverse/
├── AGENTS.md                 # Project instructions (Grok auto-loads)
├── .grok/rules/
│   ├── cultural-realism.md   # Cultural authenticity rules
│   └── mature-cinematic.md   # Mature cinematic craft rules
├── canon/
│   ├── continuity-index.md   # Master change ledger
│   ├── timeline.md
│   ├── world-bible.md
│   └── glossary.md
├── characters/
│   ├── _template-character-bible.md
│   ├── protagonists/
│   └── supporting/
└── prompts/
    ├── scene-generation.md
    ├── character-voice.md
    ├── revision-pass.md
    └── canon-check.md
```

## Workflow

1. Read `canon/continuity-index.md`
2. Draft in a worktree or branch
3. Run `prompts/canon-check.md` before merging
4. Log changes in the continuity index

## Rules

All agents working in this repo must follow **cultural-realism** and **mature-cinematic** rules in `.grok/rules/`.