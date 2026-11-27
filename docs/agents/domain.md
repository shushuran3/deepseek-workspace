# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Layout: multi-context

This repo is **multi-context**. Each sub-context owns a `GLOSSARY.md`, and a single `GLOSSARY-MAP.md` at the repo root points at them; it is the presence of that root map that marks a repo as multi-context.

Neither file exists yet. They are created lazily by `/domain-modeling` the first time a term is actually written down: that run creates the root `GLOSSARY-MAP.md` plus one `GLOSSARY.md` per context, and keeps the map pointing at each of them. Their absence today is expected — do not create empty placeholder glossaries, and do not report the gap as a problem.

## Before exploring, read these

- **`GLOSSARY-MAP.md`** at the repo root if it exists: it points at one `GLOSSARY.md` per context. Read each one relevant to the topic.
- **`GLOSSARY.md`** at the repo root (legacy single-context layout; still honoured if it appears).
- **`docs/adr/`**: read ADRs that touch the area you're about to work in. In multi-context repos, also check `src/<context>/docs/adr/` for context-scoped decisions.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Multi-context repo (this repo's layout — presence of `GLOSSARY-MAP.md` at the root):

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← system-wide decisions
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← context-specific decisions
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

Single-context repo (for contrast — not this repo):

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in the relevant `GLOSSARY.md` — the one the root `GLOSSARY-MAP.md` points at for the context you're touching. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Legacy file names

Older versions of this skill used `CONTEXT.md` and `CONTEXT-MAP.md`. Those names are obsolete: the current vocabulary is `GLOSSARY.md` and `GLOSSARY-MAP.md`. If a `CONTEXT*.md` file is ever found here, rename it to its `GLOSSARY` counterpart and update the references in this file.

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
