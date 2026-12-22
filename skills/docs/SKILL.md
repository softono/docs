---
name: docs
description: >-
  Bootstraps and updates concise, AI-agent-focused Markdown project knowledge in
  docs/ with companion human-facing HTML diagrams in docs/html/ (using
  diagram-design when available), for any language. Adds an AGENTS.md pointer so
  agents read docs/index.md without invoking this skill. Use for first-time
  docs/ generation, updating docs/ after meaningful changes, or fixing stale
  docs.
---

# Docs

Maintain concise project knowledge in `docs/` for AI agents, paired with visual HTML companions for humans in `docs/html/`.

**Core premise:** Store **only** high-level context not easily inferred from the code itself: business rules, invariants, architectural intent, conventions, deployment/infra details, and gotchas.

**Scope:** Invoke this skill to bootstrap `docs/`, update it after meaningful changes, or fix drift. Routine reading uses the `AGENTS.md` pointer block—no skill call needed.

For starter skeletons, `AGENTS.md` pointer, and `docs/html/` index pages, read [templates.md](./references/templates.md).

## Directory Structure

```text
docs/
├── index.md                      # Single root index for all agent .md docs (+ html/index.html)
├── system/                       # Project-wide context (create only what applies)
│   ├── architecture.md           # Intent, boundaries, trade-offs, external integrations
│   ├── tech-stack.md             # Runtime, frameworks, key infra choices & why
│   ├── conventions.md            # Cross-module rules not enforced by linters
│   ├── deployment.md             # Environments, release ordering, infra constraints
│   └── gotchas.md                # Cross-cutting traps & non-obvious behavior
├── modules/
│   └── <module-name>/            # Lowercase kebab-case domain folder
│       └── <topic-or-flow>.md    # <module-name>.md for small modules, or 1 file per topic/flow
└── html/                         # Human-facing visual companions mirroring system/ & modules/
    ├── index.html                # Links to system/index.html and each module's index.html
    ├── system/
    │   ├── index.html            # Lists diagrams inside docs/html/system/
    │   └── <same-stem>.html
    └── modules/<module-name>/
        ├── index.html            # Lists diagrams inside docs/html/modules/<module-name>/
        └── <same-stem>.html
```

In a monorepo, put `docs/` inside each app/service root or prefix module names with the package name if sharing one root `docs/`.

## Rules

1. **Read selectively.** Start at `docs/index.md`, open only relevant `.md` files, and skip `docs/html/`. Read source code directly for symbols, imports, schemas, and routes.
2. **Indexing.** Register every `.md` file directly in the single root `docs/index.md` (do **not** create `index.md` or `overview.md` inside `system/` or `modules/`). For `docs/html/`, keep an `index.html` in each folder (`html/index.html`, `html/system/index.html`, and `html/modules/<module-name>/index.html`) listing that folder's direct entries.
3. **No code duplication or secrets.** Never add file trees, function/class lists, full DB schemas, route catalogs, or large code blocks to `.md` files—reference source paths only and stay under **~200 lines per `.md`**. Never store secrets, tokens, or `.env` values in `.md` or `.html`.
4. **Mirror every `.md` with `.html`.** For each created or meaningfully updated `.md` under `docs/system/` or `docs/modules/`, create or update its companion `.html` under `docs/html/` (use `diagram-design` if available; else self-contained HTML with inline CSS/SVG).
   - Pick a fitting visual (architecture/flow/state/sequence diagram, or a clean map/table for rule lists like `conventions.md` and `gotchas.md`) with a legend, human walkthrough, edge-case callouts, and relative links to its folder's `index.html`, related diagrams, and its paired `.md`.
5. **Meaningful updates only.** Edit docs only when business rules, invariants, conventions, architecture, deployment, or gotchas change—not for refactors, formatting, or renames. Stamp every touched `.md` and `.html` with `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
6. **Keep modules flat and focused.** Start small modules with `<module-name>.md`. When a doc nears ~200 lines or covers 2+ distinct topics/flows, split it into focused lowercase kebab-case `<topic-or-flow>.md` files (with `.html` companions). Prune obsolete rules and delete retired files.
7. **Promote shared rules.** Move rules, invariants, or gotchas spanning **2+ modules** into `docs/system/` (with `.html` companion) and link from affected module docs.
8. **Code is truth.** If code contradicts a doc, follow the code and replace the stale claim in both `.md` and `.html` immediately—never append contradictory notes.

## Workflows

### 1. First-Run Bootstrap (`docs/index.md` missing)

1. **Preserve existing docs.** Leave unrelated files in `docs/` (ADRs, specs, guides) untouched; link them under **Other Docs** if useful.
2. **Detect stack and modules.** Check root manifests (`package.json`, `composer.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) and infra config (`Dockerfile`, CI workflows) without copying secrets. Map lowercase kebab-case domain modules from feature folders and routes.
3. **Write `.md` and `.html` docs.** Using [templates.md](./references/templates.md), create `docs/index.md`, only `docs/system/*.md` files with non-obvious facts, and `docs/modules/<module-name>/` docs grounded in observed code (mark unknowns `TBD`). Create mirroring `docs/html/` pages and per-folder `index.html` files, stamped with `Scope: Initial bootstrap`.
4. **Wire `AGENTS.md`.** Add the pointer block from [templates.md](./references/templates.md) to the project root's `AGENTS.md` (create if missing; append without overwriting; skip if a `## Project Knowledge` section already exists).

### 2. Update After Changes

1. Skip if the change doesn't alter business rules, invariants, conventions, architecture, module boundaries, deployment/infra, or gotchas.
2. Promote rules affecting 2+ modules to `docs/system/` (Rule 7).
3. Update affected `.md` and `.html` files with fresh `Updated:` timestamps, splitting overgrown docs or deleting retired ones (Rule 6).
4. Add, rename, or remove entries in `docs/index.md` and the affected `docs/html/.../index.html` file(s) to match the file tree.

### 3. Fix Drift

When code contradicts a doc, replace the stale claim in both `.md` and `.html` (Rule 8) and refresh `Updated: YYYY-MM-DD HH:MM:SS | Scope: Fix stale <topic>`.

## Validation Checklist

- [ ] No file trees, function lists, full DB schemas, large code blocks, or secrets/env values.
- [ ] Every `.md` is focused (~200 lines max); rules spanning 2+ modules live in `docs/system/`.
- [ ] Every `.md` in `system/` or `modules/` has a mirroring `.html` under `docs/html/`.
- [ ] No `index.md` or `overview.md` exists inside `system/` or `modules/`.
- [ ] `docs/index.md` lists all agent `.md` docs (+ `docs/html/index.html`); each `docs/html/` folder has an `index.html` listing its direct entries.
- [ ] Root `AGENTS.md` has the ``## Project Knowledge (`docs/`)`` pointer block once.
- [ ] All touched `.md` and `.html` files have a fresh `Updated:` stamp, and all relative links/source paths exist.
