---
name: docs
description: >-
  Bootstraps and updates concise, AI-agent-focused Markdown project knowledge in
  docs/ with companion human-facing HTML diagrams in docs/html/ (using
  diagram-design when available), for any language. Adds an AGENTS.md pointer so
  agents read docs/index.md without invoking this skill. Use for first-time
  docs/ generation, updating docs/ after meaningful changes, or fixing stale
  docs. Assumes a code graph handles code structure.
---

# Docs

Maintain high-signal project knowledge in the project root's `docs/` folder for AI agents, paired with visual HTML companions for humans in `docs/html/`.

**Core premise:** Assume a code graph handles code structure (symbols, imports, dependencies, schemas, routes). Record **only** what the code graph cannot infer: business rules, invariants, architectural intent, conventions, deployment/infra details, and gotchas.

**Scope:** Invoke this skill to bootstrap `docs/`, update it after meaningful changes, or fix drift. Routine reading happens via the `AGENTS.md` pointer block—no skill call needed.

For starter skeletons, the `AGENTS.md` pointer, and the `docs/html/index.html` template, read [templates.md](./references/templates.md).

## Directory Structure

```text
docs/
├── index.md                      # Single root index for all agent .md docs (+ html/index.html)
├── system/                       # Project-wide context (create only what applies)
│   ├── architecture.md           # Intent, boundaries, key trade-offs, external integrations
│   ├── tech-stack.md             # Runtime, frameworks, key infra choices & why
│   ├── conventions.md            # Cross-module rules not enforced by linters
│   ├── deployment.md             # Environments, release ordering, infra constraints
│   └── gotchas.md                # Cross-cutting traps & non-obvious behavior
├── modules/
│   └── <module-name>/            # Lowercase kebab-case domain folder
│       ├── overview.md           # Responsibility, business rules, invariants, gotchas
│       └── <topic-or-flow>.md    # Optional: split out distinct topics or complex flows
└── html/                         # Human-facing visual companions mirroring system/ & modules/
    ├── index.html                # Single visual index for all HTML diagrams
    ├── system/<same-stem>.html
    └── modules/<module-name>/<same-stem>.html
```

In a monorepo, either place `docs/` inside each app/service root or prefix module names with the package name if sharing one root `docs/`.

## Rules

1. **Read selectively.** Start at `docs/index.md` and open only the `.md` files relevant to the task. Skip `docs/html/` during agent context lookup. Use the code graph for symbols, imports, schemas, and routes.
2. **Single root index.** Register every `.md` file in `docs/index.md` and every `.html` file in `docs/html/index.html`. Do **not** create per-folder `index.md` or `index.html` files inside `system/` or `modules/`.
3. **No code-graph duplication or secrets.** Never put file trees, function/class lists, full DB column lists, route catalogs, or large code blocks in `.md` files—reference source paths only and keep each `.md` concise (**~200 lines max**). Never store secrets, tokens, or `.env` values in `.md` or `.html`.
4. **Pair `.md` with human `.html` diagrams.** When creating or meaningfully updating a `.md` file under `docs/system/` or `docs/modules/`, create or update its mirroring `.html` file under `docs/html/`.
   - Use the `diagram-design` skill when available; otherwise write self-contained HTML with inline CSS/SVG.
   - Match the visual to the content: architecture/flow/state/sequence diagram for flows and systems, or a clean visual map/table for rule lists (e.g., `conventions.md`, `gotchas.md`).
   - Include fuller human narrative, a legend for diagrams, edge-case callouts, and relative links to `docs/html/index.html`, related diagrams, and the paired `.md` file.
5. **Update only on meaningful changes.** Touch docs only when business rules, invariants, conventions, architecture, deployment, or gotchas change—not for routine refactors, formatting, or renames. Refresh `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>` in every touched `.md` and `.html` file.
6. **Keep modules simple and focused.** Keep small modules in `overview.md` alone. Split out `<topic-or-flow>.md` (with its `.html` companion) when a doc nears ~200 lines or mixes 2+ distinct topics or multi-step flows. Prune obsolete rules and delete retired topic files rather than keeping dead docs.
7. **Promote shared rules.** If a rule, invariant, or gotcha spans **2+ modules**, move it to `docs/system/` (with its `.html` companion) and link to it from each affected module doc.
8. **Code is the source of truth.** If code contradicts a doc, follow the code and replace the stale claim in both `.md` and `.html` immediately (do not append contradictory notes).

## Workflows

### 1. First-Run Bootstrap

Use when `docs/index.md` does not exist yet.

1. **Preserve existing docs.** If `docs/` already contains unrelated files (ADRs, specs, user guides), leave them untouched and optionally link them from `docs/index.md`.
2. **Detect stack and modules.** Read root manifests (`package.json`, `composer.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) and infra config (e.g., `Dockerfile`, CI workflows) without copying secret values. Use the code graph (or feature folders/routes) to map lowercase kebab-case domain modules.
3. **Create `.md` docs.** Create `docs/index.md`, only the `docs/system/*.md` files with non-obvious facts, and `docs/modules/<module-name>/overview.md` (splitting out `<topic-or-flow>.md` only when warranted). Use [templates.md](./references/templates.md), stay grounded in observed code, and mark unknowns as `TBD` instead of inventing rules.
4. **Create `.html` companions.** Generate mirroring diagrams under `docs/html/` and list all of them in `docs/html/index.html` using the skeleton in [templates.md](./references/templates.md).
5. **Stamp freshness.** Set `Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap` on created `.md` and `.html` files.
6. **Wire `AGENTS.md`.** Add the pointer block from [templates.md](./references/templates.md) to the project root's `AGENTS.md` (create if missing; append if present without overwriting; skip if a `## Project Knowledge` section already exists).

### 2. Update After Changes

1. Ask whether the change alters business rules, invariants, conventions, architecture, module boundaries, deployment/infra, or gotchas. If **no**, stop.
2. Promote rules affecting 2+ modules to `docs/system/` (Rule 7).
3. Update only affected `.md` files and their companion `.html` files, refreshing `Updated:` timestamps.
4. Split overgrown docs (> ~200 lines) or delete docs for removed topics/modules (Rule 6), and remove stale entries from both `docs/index.md` and `docs/html/index.html`.

### 3. Fix Drift

When reading code reveals an outdated doc: trust the code (Rule 8), replace the stale claim in both `.md` and `.html`, and refresh `Updated: YYYY-MM-DD HH:MM:SS | Scope: Fix stale <topic>`.

## Validation Checklist

Before finishing any edit:

- [ ] No file trees, function lists, full DB schemas, large code blocks, or secrets/env values were added.
- [ ] Every `.md` file is focused and concise (~200 lines max); rules spanning 2+ modules live in `docs/system/`.
- [ ] Every `.md` under `docs/system/` or `docs/modules/` has a mirroring `.html` companion under `docs/html/`.
- [ ] No per-folder `index.md` or `index.html` exists inside `system/` or `modules/`.
- [ ] `docs/index.md` lists every agent `.md` file (plus `docs/html/index.html`), and `docs/html/index.html` lists every HTML diagram.
- [ ] Root `AGENTS.md` contains the ``## Project Knowledge (`docs/`)`` pointer block without duplication.
- [ ] Every created/updated `.md` and `.html` file has a refreshed `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
- [ ] All relative links and referenced source paths exist.
