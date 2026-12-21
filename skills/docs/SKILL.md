---
name: docs
description: >-
  Bootstraps and updates lightweight, AI-agent-focused Markdown project
  knowledge inside docs/ alongside detailed, human-facing visual HTML diagrams
  inside docs/html/ (using the diagram-design skill when available) for any
  language (Node.js, PHP, Python, etc.). Automatically adds a pointer block to
  AGENTS.md so agents read docs/index.md without invoking this skill. Invoke
  this skill for first-time docs/ generation or when adding/updating project
  knowledge after completing a module or task. Assumes a code graph handles
  code structure.
---

# Docs

Maintain concise, high-signal project knowledge inside the project root's `docs/` folder for AI agents.

**Core premise:** Assume a code graph is already loaded for code structure (symbols, imports, dependencies, schemas, routes). Store **only** high-level context the code graph cannot infer: business rules, architectural intent, conventions, deployment/infra details, and gotchas.

**Skill scope:** Reading docs happens automatically via a short pointer block added to the project's `AGENTS.md` — no need to invoke this skill just to read `docs/`. Invoke this skill to **bootstrap `docs/` the first time** or to **add/update knowledge** after working on a module or task.

For starter Markdown skeletons (including the `AGENTS.md` pointer snippet), read [templates.md](./references/templates.md).

## Directory Structure

```text
docs/
├── index.md                    # Master index: links only to system/index.md, each module's index.md, and html/index.html
├── system/                     # Project-wide agent docs (create only what applies)
│   ├── index.md                # Indexes all files inside docs/system/
│   ├── architecture.md         # Architectural intent, boundaries, trade-offs
│   ├── tech-stack.md           # Runtime, frameworks, key infra choices & why
│   ├── conventions.md          # Non-obvious project conventions & patterns
│   ├── deployment.md           # Environments, CI/CD, infra & release notes
│   └── gotchas.md              # Cross-cutting traps & non-obvious behavior
├── modules/
│   └── <module-name>/          # Lowercase kebab-case domain folder
│       ├── index.md            # Indexes all other files in this module + high-level responsibility & shared links
│       ├── <topic-or-flow>.md  # Optional: separate lowercase kebab-case files per domain topic or complex flow
│       └── flows.md            # Optional: only when a single concise flow doc fits better than splitting per flow
└── html/                       # Human-facing visual diagrams mirroring system/ and modules/
    ├── index.html              # Master visual index: links only to system/index.html + each module's index.html
    ├── system/
    │   ├── index.html          # Indexes all HTML diagrams inside docs/html/system/
    │   └── <same-stem>.html    # Detailed companion diagram for docs/system/<stem>.md
    └── modules/
        └── <module-name>/
            ├── index.html      # Indexes all HTML diagrams inside docs/html/modules/<module-name>/
            └── <same-stem>.html # Detailed companion diagram for docs/modules/<module-name>/<stem>.md
```

For large projects and complex modules, split each distinct domain topic or multi-step flow into its own lowercase kebab-case `.md` file inside `docs/modules/<module-name>/` (e.g., `order-lifecycle.md`, `webhooks.md`, `rate-limits.md`, `reconciliation.md`) instead of cramming everything into `index.md` or one oversized `flows.md`. Keep each module folder flat by default; only add a subfolder (with its own `index.md`) when a module grows large enough to need another level of grouping.

## Rules

1. **Read selectively.** Read `docs/index.md` first for business/domain context, then open only the relevant module's `index.md`, and follow its local index to open **only** the specific topic/flow `.md` files relevant to the task. **Skip `docs/html/`** during normal agent context lookup (HTML diagrams are for humans). Use the code graph—not `docs/`—for symbol lookup, dependencies, and exact schemas.
2. **Use level-based indexing.** Each folder's `index.md` (or `index.html` inside `docs/html/`) is the index for **its own** direct files and child index files only:
   - `docs/index.md` links **only** to `system/index.md`, each module's `modules/<module-name>/index.md`, and `html/index.html` (for humans) — never list individual `system/*.md` files or module sub-files (like `flows.md` or topic files) in the root `docs/index.md`.
   - `docs/system/index.md` indexes all other files inside `docs/system/`.
   - `docs/modules/<module-name>/index.md` indexes all other files inside `docs/modules/<module-name>/` with a short description of each file's topic/flow.
   - `docs/html/index.html`, `docs/html/system/index.html`, and `docs/html/modules/<module-name>/index.html` follow the exact same level-based indexing rule.
3. **Pair agent `.md` docs with human HTML diagrams.** Whenever you create or meaningfully update a `.md` file under `docs/system/` or `docs/modules/<module-name>/`, also create or update its companion diagram at the mirroring path under `docs/html/` (e.g., `docs/modules/billing/webhooks.md` ↔ `docs/html/modules/billing/webhooks.html`).
   - Use the **diagram-design** skill when available to generate diagrams; otherwise create clean, self-contained HTML with inline CSS/SVG diagrams.
   - Unlike concise agent `.md` files, HTML diagrams are **for humans**—include rich visual flow/architecture diagrams, fuller narrative descriptions, step-by-step explanations, legends, edge-case callouts, and links to sibling HTML diagrams and the corresponding `.md` doc.
   - Include `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>` in the HTML footer/header, and never embed secrets or `.env` values.
4. **Detect on first run.** When `docs/` does not exist yet, detect the stack from root manifests (`package.json`, `composer.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) and map domain modules from feature folders/routes before writing docs.
5. **Never duplicate the code graph (in agent `.md` docs).** Do not write file trees, function/class lists, full DB column lists, route catalogs, or large code blocks in `.md` files. Reference source paths only, keep every `.md` file concise (**~200 lines max**), and **never** store secrets or `.env` values in either `.md` or `.html` files.
6. **Update only on meaningful changes.** Update affected `.md` docs and their companion `.html` diagrams **only** when business rules, conventions, architecture, deployment, or gotchas change. Ignore routine refactors, formatting, renames, or mechanical edits. Every `.md` update must add or refresh:
   `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`
7. **Promote shared rules.** If a rule, invariant, or gotcha applies to **2 or more modules**, move it to the appropriate file in `docs/system/` (and update its companion under `docs/html/system/`), and link to it from each affected module's `index.md`.
8. **Code is the source of truth.** If the code graph or source code contradicts a doc, follow the code and fix the stale `.md` doc and its companion `.html` diagram immediately (with a fresh `Updated:` timestamp).

## Workflows

### 1. Context Lookup (Before Making Changes)

1. Read `docs/index.md`.
2. Identify the relevant module(s) from the module map table and any linked `docs/system/` files.
3. Read only those `index.md` files, then open only the specific topic/flow files relevant to your task (don't read every file in a large module).
4. Query the code graph for exact symbols, imports, schemas, and routes.
5. If code contradicts a doc, follow the code and flag/fix the stale doc.

### 2. First-Run Bootstrap (When `docs/` Is Missing)

1. Inspect root manifests (`package.json`, `composer.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc.) and infra/config files (e.g., `Dockerfile`, `docker-compose.yml`, CI workflows) without reading or copying secret values.
2. Use the code graph (or top-level feature folders and route entrypoints) to identify distinct **domain modules**. Convert folder names to lowercase kebab-case (`docs/modules/<module-name>/`).
3. Create `docs/index.md`, `docs/system/index.md`, and **only** the `docs/system/*.md` files that have real, non-obvious content to record.
4. For each domain module, create `docs/modules/<module-name>/index.md`. For small modules, keep concise rules/flows inside `index.md`. For large or complex modules, create separate lowercase kebab-case `.md` files per distinct domain topic or multi-step flow (e.g., `order-lifecycle.md`, `authentication.md`, `webhooks.md`, `reconciliation.md`) and list every one in that module's `index.md`.
5. Populate every `.md` file using [templates.md](./references/templates.md), keeping facts grounded in observed code and config. Do not invent undocumented business rules—mark unknowns clearly as `TBD` or ask the user.
6. Create mirroring human-facing HTML diagrams under `docs/html/` (using the `diagram-design` skill when available) with rich visual diagrams and detailed human descriptions for every created `.md` file, including level-based `index.html` pages (`docs/html/index.html`, `docs/html/system/index.html`, `docs/html/modules/<module-name>/index.html`).
7. Set `> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap` on created `.md` files (and the same timestamp/scope inside companion `.html` files).
8. Add the `AGENTS.md` pointer block from [templates.md](./references/templates.md) to the project root's `AGENTS.md` (create `AGENTS.md` if missing; if it exists, append without overwriting existing instructions, and skip if the `## Project Knowledge (docs/)` section is already present).

### 3. Updating Docs (After Changes)

1. Check whether the change alters any of:
   - Business rules or invariants
   - Project conventions
   - Architectural intent or module boundaries
   - Deployment, infra, or runtime requirements
   - Non-obvious gotchas
2. If **no** (routine refactor, formatting, test tweak, internal rename with unchanged behavior), do not touch `docs/`.
3. If **yes**:
   - Check whether the new/changed rule spans 2+ modules; if so, place it in `docs/system/` and link to it from each affected module's `index.md` (Rule 7).
   - Update only the affected `.md` files; add/update `> Updated: YYYY-MM-DD HH:MM:SS | Scope: <short note>`.
   - Create or update the companion HTML diagram under `docs/html/` with detailed visual diagrams and descriptions (Rule 3), using the `diagram-design` skill when available.
   - Whenever you add, split, or remove a file inside `docs/system/` or `docs/modules/<module-name>/`, update **that folder's own `index.md`** and its mirroring `docs/html/.../index.html` (Rule 2) — do not add individual sub-files to `docs/index.md` or `docs/html/index.html`.
   - If a module doc grows past ~200 lines or mixes unrelated domain topics/flows, split it into focused `<topic-or-flow>.md` files (with mirroring `<topic-or-flow>.html` diagrams) and index them in the module's `index.md` and `index.html`.
   - If a new domain module was added, create `docs/modules/<module-name>/index.md` (and `docs/html/modules/<module-name>/index.html`) and add a row to `docs/index.md` (and `docs/html/index.html`).
   - If a module was removed, delete its doc folder and its `docs/html/modules/<module-name>/` folder, and remove its row from `docs/index.md` and `docs/html/index.html`.

### 4. Handling Drift

Whenever reading code reveals an outdated doc:
1. Trust the code as truth (Rule 8).
2. Remove or correct the stale claim rather than appending a contradictory note (update its companion HTML diagram if it reflects the same claim).
3. Update `> Updated: YYYY-MM-DD HH:MM:SS | Scope: Fix stale <topic>`.

## Validation Checklist

Before finishing any `docs/` edit, verify:

- [ ] No file trees, function lists, full DB column lists, or large code blocks were added.
- [ ] No secrets, tokens, passwords, or `.env` values are present.
- [ ] Every modified/created `.md` file is focused on one topic/flow and concise (~200 lines max); large modules are split into separate `<topic-or-flow>.md` files.
- [ ] Every created/updated `.md` file under `docs/system/` or `docs/modules/` has a detailed companion `.html` diagram at the mirroring path under `docs/html/` (using `diagram-design` when available).
- [ ] `docs/index.md` links only to `system/index.md`, each module's `index.md`, and `html/index.html` (no individual sub-files listed at root).
- [ ] Each `system/index.md`, `modules/<module-name>/index.md`, and mirroring `docs/html/.../index.html` indexes all other files in its own folder with a brief description.
- [ ] Project root `AGENTS.md` contains the `docs/index.md` pointer block (without duplicating it or overwriting existing content).
- [ ] Rules applying to 2+ modules live in `docs/system/` and are linked from module docs.
- [ ] All module folder names are lowercase kebab-case and match the `docs/index.md` module map.
- [ ] Every created/updated file includes `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
- [ ] All internal links and referenced source paths exist.
