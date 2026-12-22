# Docs Templates

Starter skeletons for `docs/`, `docs/html/index.html`, and the `AGENTS.md` pointer block. Omit empty sections, keep every `.md` concise (~200 lines max), and replace `<path>` with the project's real source path (e.g., `src/billing`, `app/Billing`, `internal/billing`).

---

## `AGENTS.md` Pointer Snippet

Add to the project root's `AGENTS.md` during first-run bootstrap (create if missing; append without overwriting; skip if a `## Project Knowledge` section already exists).

```markdown
## Project Knowledge (`docs/`)

- For business rules, invariants, conventions, architecture, deployment, or gotchas, read `docs/index.md` first, then open only the relevant `docs/system/*.md` or `docs/modules/<module-name>/*.md` files.
- Skip `docs/html/` during normal context lookup—those are detailed visual diagrams for humans.
- Use the code graph—not `docs/`—for symbols, imports, dependencies, exact schemas, and routes. Code is the source of truth if a doc conflicts.
- Invoke the `docs` skill only to bootstrap `docs/`, update `docs/` + `docs/html/` after meaningful changes, or fix stale docs—not for routine refactors or formatting.
```

---

## `docs/index.md`

```markdown
# Project Docs

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

High-level project knowledge for AI agents. Use the code graph for symbols, imports, dependencies, exact schemas, and routes.

## System

- [Architecture](./system/architecture.md) — Architectural intent, boundaries, trade-offs.
- [Tech Stack](./system/tech-stack.md) — Runtime, key frameworks, and why they were chosen.
- [Conventions](./system/conventions.md) — Non-obvious cross-module rules and patterns.
- [Deployment](./system/deployment.md) — Environments, release ordering, and infra constraints.
- [Gotchas](./system/gotchas.md) — Shared traps and edge cases.

_(Keep only entries for files that exist.)_

## Module Map

| Module | Docs | Source Path | Covers |
| :--- | :--- | :--- | :--- |
| `<module-name>` | [overview.md](./modules/<module-name>/overview.md) | `<path>` | Short 1-line business responsibility |
| `<module-name>` | [<topic-or-flow>.md](./modules/<module-name>/<topic-or-flow>.md) | `<path>` | Short 1-line topic or flow summary |

## Visual Diagrams (Humans)

- [HTML Diagrams Index](./html/index.html) — Detailed visual system and module diagrams for humans.

## Other Docs (Optional)

- _(Link existing non-skill docs such as ADRs, specs, or user guides here if present.)_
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

- **Runtime / Language:** e.g., Node.js / PHP / Python / Go (manifest: `<manifest>`)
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

Rules spanning 2+ modules that are not already enforced by linters/formatters.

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

Never store secrets, keys, or `.env` values. List variable *names* only if operationally required.

## Environments

- Environment name — purpose, deploy trigger, config/infra path.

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

Cross-cutting traps spanning 2+ modules.

- **Short title:** What surprises engineers/agents, why it happens, and what to do instead (source path).
```

---

## `docs/modules/<module-name>/overview.md`

```markdown
# <Module Name>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

**Source:** `<path>`
**Shared rules:** [conventions.md](../../system/conventions.md) _(link only relevant files; omit if none)_

## Responsibility

1–3 sentences describing the business purpose and what this module owns (and does *not* own, if ambiguous).

## Business Rules & Invariants

- Rule or invariant that must always hold and cannot be inferred from types/symbols alone.

## Key Flows

- Brief summary of main flows (1–2 lines each). Link to `<topic-or-flow>.md` if split out.

## Gotchas

- Module-specific edge cases or historical constraints (source path).
```

---

## `docs/modules/<module-name>/<topic-or-flow>.md` (Optional)

Create when a module doc nears ~200 lines or mixes 2+ distinct topics or multi-step flows (e.g., `order-lifecycle.md`, `webhooks.md`, `rate-limits.md`, `reconciliation.md`).

```markdown
# <Module Name> — <Topic or Flow Name>

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

**Source:** `<path>`
**Module overview:** [overview.md](./overview.md)
**Trigger / Entry:** What starts the flow or where the rule is enforced.
**Guarantees:** Idempotency, ordering, rollback, or invariant expectations.

## Business Rules / Steps

1. Step or rule — business meaning / state transition.
2. Step or rule — failure handling / edge case.

## Edge Cases & Gotchas

- Condition → expected business outcome.
```

---

## `docs/html/index.html`

Self-contained visual index linking every companion diagram under `docs/html/system/` and `docs/html/modules/`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Project Diagrams</title>
  <style>
    :root { color-scheme: light dark; font-family: system-ui, sans-serif; line-height: 1.5; }
    body { max-width: 960px; margin: 0 auto; padding: 2rem 1.25rem; }
    h1, h2 { margin-top: 1.75rem; }
    ul { padding-left: 1.25rem; }
    li { margin: 0.35rem 0; }
    .meta { opacity: 0.7; font-size: 0.9rem; margin-top: 2.5rem; border-top: 1px solid color-mix(in srgb, currentColor 20%, transparent); padding-top: 0.75rem; }
  </style>
</head>
<body>
  <header>
    <h1>Project Diagrams</h1>
    <p>Human-facing visual companions for <a href="../index.md">docs/index.md</a>.</p>
  </header>

  <section>
    <h2>System</h2>
    <ul>
      <li><a href="./system/architecture.html">Architecture</a> — Intent, boundaries, and integrations.</li>
    </ul>
  </section>

  <section>
    <h2>Modules</h2>
    <ul>
      <li><strong>&lt;module-name&gt;:</strong> <a href="./modules/&lt;module-name&gt;/overview.html">Overview</a> — Short description.</li>
    </ul>
  </section>

  <footer class="meta">Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap</footer>
</body>
</html>
```

## Companion Diagram Links & Sections

Each companion HTML page uses these relative links so navigation never breaks:

- From `docs/html/system/<stem>.html`: index is `../index.html`, paired doc is `../../system/<stem>.md`.
- From `docs/html/modules/<module-name>/<stem>.html`: index is `../../index.html`, paired doc is `../../../modules/<module-name>/<stem>.md`.

Include: title + nav links, visual diagram (or clean visual map/table for rule-list docs) with a legend, human-readable walkthrough/rationale, edge-case/gotcha callouts (no secrets), and `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
