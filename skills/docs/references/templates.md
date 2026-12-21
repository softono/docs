# Docs Templates

Starter skeletons for files inside `docs/` and the pointer block for `AGENTS.md`. Keep every file concise (~200 lines max). Omit sections that have nothing non-obvious to say, and never duplicate what the code graph already provides.

---

## `AGENTS.md` Pointer Snippet

Add this block to the project root's `AGENTS.md` during first-run bootstrap (append if the file already exists; skip if already present).

```markdown
## Project Knowledge (`docs/`)

- For project-wide or module-level business context (rules, invariants, conventions, architecture, deployment, gotchas), check `docs/index.md` first, then open only `docs/system/index.md` or the relevant `docs/modules/<module-name>/index.md` (and only the specific topic/flow files you need).
- Skip `docs/html/` during normal context lookup — those HTML diagrams are detailed visual companions for humans.
- Use the code graph—not `docs/`—for symbols, imports, dependencies, exact schemas, and routes. Code is the source of truth if a doc conflicts.
- Invoke the `docs` skill **only** for first-time `docs/` generation or when adding/updating knowledge (and companion `docs/html/` diagrams) after meaningful changes (business rules, conventions, architecture, deployment, or gotchas). Do not touch `docs/` for routine refactors or formatting.
```

---

## `docs/index.md`

```markdown
# Project Docs

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

High-level project knowledge for AI agents. Use the code graph for symbols, imports, dependencies, exact schemas, and routes.

## System

- [System Index](./system/index.md) — Cross-cutting architecture, tech stack, conventions, deployment, and gotchas.

_(Link only to `system/index.md` here; list individual `system/*.md` files inside `docs/system/index.md`.)_

## Module Map

| Module | Docs | Source Path | Responsibility |
| :--- | :--- | :--- | :--- |
| `<module-name>` | [index.md](./modules/<module-name>/index.md) | `src/<path>` | Short 1-line business responsibility |

_(Link only to each module's `index.md` here; list other module files inside that module's `index.md`.)_

## Visual Diagrams (Humans)

- [HTML Diagrams Index](./html/index.html) — Detailed visual system and module diagrams for humans.
```

---

## `docs/system/index.md`

```markdown
# System Overview

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

Cross-cutting rules and context that apply across 2+ modules.

## Contents

- [Architecture](./architecture.md) — Architectural intent, boundaries, trade-offs.
- [Tech Stack](./tech-stack.md) — Runtime, key frameworks, and why they were chosen.
- [Conventions](./conventions.md) — Non-obvious project rules and patterns.
- [Deployment](./deployment.md) — Environments, release flow, and infra constraints.
- [Gotchas](./gotchas.md) — Shared traps and edge cases.

_(Keep only entries for files that exist.)_
```

---

## `docs/system/architecture.md`

```markdown
# Architecture

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

## Intent & Boundaries

- Why the system is structured this way.
- Key boundaries between modules/services and what may cross them.

## Key Decisions & Trade-offs

- **Decision:** Short rationale and known trade-off.

## External Integrations

- Service name — purpose, reliability/retry expectation, source path (no credentials).
```

---

## `docs/system/tech-stack.md`

```markdown
# Tech Stack

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

High-level runtime and tooling choices (exact versions live in root manifests).

- **Runtime / Language:** e.g. Node.js / PHP / Python (manifest: `package.json`)
- **Framework(s):** Name + brief reason/constraint if non-obvious
- **Data / Storage:** Engine(s) + high-level role (no full schemas)
- **Messaging / Cache / Queues:** Purpose + operational constraint
- **Testing / Build:** Notable commands or constraints
```

---

## `docs/system/conventions.md`

```markdown
# Conventions

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

Only rules that apply to 2+ modules and are not already enforced by linters/formatters.

## Naming & Organization

- Non-obvious domain naming rules.

## Error Handling & Validation

- Expected cross-module behavior and status/error semantics.

## Security / Auth / Tenancy

- High-level invariants (e.g., tenant scoping, auth boundaries). Never list secrets.
```

---

## `docs/system/deployment.md`

```markdown
# Deployment

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

Never store secrets, keys, or `.env` values. Document variable *names* only if operationally required.

## Environments

- Environment name — purpose, deploy trigger, config/infra source path.

## Release & Migration Notes

- Ordering requirements (e.g., run migrations before switching traffic).
- Rollback constraints or zero-downtime gotchas.

## Required External Setup

- Queues, cron schedules, webhooks, or infra dependencies.
```

---

## `docs/system/gotchas.md`

```markdown
# System Gotchas

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

Cross-cutting traps that apply to 2+ modules.

- **Short title:** What surprises engineers/agents, why it happens, and what to do instead (reference source path).
```

---

## `docs/modules/<module-name>/index.md`

```markdown
# <Module Name>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

**Source:** `src/<path>`
**Shared rules:** Link any relevant `../../system/*.md` files.

## Responsibility

1–3 sentences describing the business purpose and what this module owns (and explicitly does *not* own, if ambiguous).

## Business Rules & Invariants

- Rule or invariant that must always hold and cannot be inferred from types/symbols alone.

## Module Docs

| File | Covers |
| :--- | :--- |
| [<topic-or-flow>.md](./<topic-or-flow>.md) | Short 1-line summary of the domain topic or flow |

_(List **every** other `.md` file in this module folder here. Omit this section if `index.md` is the only file. If this module has a child subfolder, link only to its `<subfolder>/index.md`.)_

## Key Flows

- Brief summary of main flows (1–2 lines each). Link to the dedicated `<topic-or-flow>.md` (or `flows.md`) file if detailed steps exist.

## Gotchas

- Module-specific edge cases or historical constraints (reference source path).
```

---

## `docs/modules/<module-name>/<topic-or-flow>.md` (Optional)

For large or complex modules, create **one focused lowercase kebab-case `.md` file per distinct domain topic or complex multi-step flow** (e.g., `order-lifecycle.md`, `webhooks.md`, `rate-limits.md`, `reconciliation.md`, or `flows.md` when a single file is enough). Always register it in the module's `index.md` — never in root `docs/index.md`.

```markdown
# <Module Name> — <Topic or Flow Name>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

**Module:** [index.md](./index.md)
**Trigger / Entry:** What starts the flow or where the rule is enforced (reference source path).
**Guarantees:** Idempotency, ordering, rollback, or invariant expectations.

## Business Rules / Steps

1. Step or rule — business meaning / state transition.
2. Step or rule — failure handling / edge case.

## Edge Cases & Gotchas

- Condition → expected business outcome.
```

---

## `docs/html/` Companion Diagrams (For Humans)

Mirror every `.md` file under `docs/system/` and `docs/modules/<module-name>/` with a corresponding `.html` file under `docs/html/`. Prefer generating diagrams with the **`diagram-design`** skill when installed; otherwise write clean, self-contained HTML with inline CSS/SVG diagrams.

Every companion HTML page should include:

- **Title & Navigation:** Breadcrumb/links back to parent `index.html`, sibling diagrams, and the corresponding `.md` file.
- **Visual Diagram(s):** Clear architecture, flow, state, or sequence diagram(s) with a legend explaining shapes/colors/arrows.
- **Detailed Description:** Fuller human-readable narrative explaining *why* the design works this way, step-by-step walkthroughs, ownership boundaries, and failure/recovery paths.
- **Edge Cases & Gotchas Callouts:** Highlighted traps, invariants, and operational notes (never include secrets or `.env` values).
- **Freshness Footer:** `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.

Level-based `index.html` pages:

- `docs/html/index.html` — Links only to `system/index.html` and each module's `modules/<module-name>/index.html`.
- `docs/html/system/index.html` — Cards/links for all HTML diagrams inside `docs/html/system/`.
- `docs/html/modules/<module-name>/index.html` — Cards/links for all HTML diagrams inside `docs/html/modules/<module-name>/`.
