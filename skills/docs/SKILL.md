---
name: docs
description: >-
  Maintains lightweight, AI-agent-focused Markdown project knowledge inside the
  project root's docs/ folder for any language (Node.js, PHP, Python, etc.).
  Use when bootstrapping project documentation, looking up business rules,
  conventions, architecture, deployment details, or gotchas, or updating docs/
  after meaningful behavioral or architectural changes. Assumes a code graph
  handles code structure (symbols, imports, dependencies, schemas, routes).
---

# Docs

Maintain concise, high-signal project knowledge inside the project root's `docs/` folder for AI agents.

**Core premise:** Assume a code graph is already loaded for code structure (symbols, imports, dependencies, schemas, routes). Store **only** high-level context the code graph cannot infer: business rules, architectural intent, conventions, deployment/infra details, and gotchas.

For starter Markdown skeletons, read [templates.md](./references/templates.md).

## Directory Structure

```text
docs/
├── index.md                    # Master index: system links + module map table
├── system/                     # Project-wide context (create only what applies)
│   ├── index.md                # Overview & links to active system docs
│   ├── architecture.md         # Architectural intent, boundaries, trade-offs
│   ├── tech-stack.md           # Runtime, frameworks, key infra choices & why
│   ├── conventions.md          # Non-obvious project conventions & patterns
│   ├── deployment.md           # Environments, CI/CD, infra & release notes
│   └── gotchas.md              # Cross-cutting traps & non-obvious behavior
└── modules/
    └── <module-name>/          # Lowercase kebab-case domain folder
        ├── index.md            # Business rules, invariants, key flows, gotchas
        └── flows.md            # Optional: only for complex multi-step logic
```

## Rules

1. **Read selectively.** Read `docs/index.md` first for business/domain context, then open only the relevant module's `index.md` (and `flows.md` or specific `docs/system/*.md` files if linked). Use the code graph—not `docs/`—for symbol lookup, dependencies, and exact schemas.
2. **Detect on first run.** When `docs/` does not exist yet, detect the stack from root manifests (`package.json`, `composer.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) and map domain modules from feature folders/routes before writing docs.
3. **Never duplicate the code graph.** Do not write file trees, function/class lists, full DB column lists, route catalogs, or large code blocks. Reference source paths only, keep every file concise (**~200 lines max**), and **never** store secrets or `.env` values.
4. **Update only on meaningful changes.** Update affected docs **only** when business rules, conventions, architecture, deployment, or gotchas change. Ignore routine refactors, formatting, renames, or mechanical edits. Every update must add or refresh:
   `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`
5. **Promote shared rules.** If a rule, invariant, or gotcha applies to **2 or more modules**, move it to the appropriate file in `docs/system/` and link to it from each affected module's `index.md`.
6. **Code is the source of truth.** If the code graph or source code contradicts a doc, follow the code and fix the stale doc immediately (with a fresh `> Updated:` line).

## Workflows

### 1. Context Lookup (Before Making Changes)

1. Read `docs/index.md`.
2. Identify the relevant module(s) from the module map table and any linked `docs/system/` files.
3. Read only those `index.md` files (and `flows.md` if present and relevant).
4. Query the code graph for exact symbols, imports, schemas, and routes.
5. If code contradicts a doc, follow the code and flag/fix the stale doc.

### 2. First-Run Bootstrap (When `docs/` Is Missing)

1. Inspect root manifests (`package.json`, `composer.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.) and infra/config files (e.g., `Dockerfile`, `docker-compose.yml`, CI workflows) without reading or copying secret values.
2. Use the code graph (or top-level feature folders and route entrypoints) to identify distinct **domain modules**. Convert folder names to lowercase kebab-case (`docs/modules/<module-name>/`).
3. Create `docs/index.md`, `docs/system/index.md`, and **only** the `docs/system/*.md` files that have real, non-obvious content to record.
4. For each domain module, create `docs/modules/<module-name>/index.md`. Add `flows.md` **only** if the module has complex multi-step business logic (state machines, async sagas, webhook reconciliation, billing lifecycles, etc.).
5. Populate every file using [templates.md](./references/templates.md), keeping facts grounded in observed code and config. Do not invent undocumented business rules—mark unknowns clearly as `TBD` or ask the user.
6. Set `> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap` on created files.

### 3. Updating Docs (After Changes)

1. Check whether the change alters any of:
   - Business rules or invariants
   - Project conventions
   - Architectural intent or module boundaries
   - Deployment, infra, or runtime requirements
   - Non-obvious gotchas
2. If **no** (routine refactor, formatting, test tweak, internal rename with unchanged behavior), do not touch `docs/`.
3. If **yes**:
   - Check whether the new/changed rule spans 2+ modules; if so, place it in `docs/system/` and link to it from each affected module's `index.md` (Rule 5).
   - Update only the affected files; add/update `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <short note>`.
   - If a new domain module was added, create `docs/modules/<module-name>/index.md` and add a row to `docs/index.md`.
   - If a module was removed, delete its doc folder and remove its row from `docs/index.md`.

### 4. Handling Drift

Whenever reading code reveals an outdated doc:
1. Trust the code as truth (Rule 6).
2. Remove or correct the stale claim rather than appending a contradictory note.
3. Update `> Updated: YYYY-MM-DD HH:MM:SS | Scope: Fix stale <topic>`.

## Validation Checklist

Before finishing any `docs/` edit, verify:

- [ ] No file trees, function lists, full DB column lists, or large code blocks were added.
- [ ] No secrets, tokens, passwords, or `.env` values are present.
- [ ] Every modified/created file is concise (~200 lines max).
- [ ] Rules applying to 2+ modules live in `docs/system/` and are linked from module docs.
- [ ] All module folder names are lowercase kebab-case and match the `docs/index.md` module map.
- [ ] Every created/updated file includes `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
- [ ] All internal links and referenced source paths exist.
