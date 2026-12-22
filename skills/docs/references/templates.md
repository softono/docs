# Docs Templates

Starter skeletons for `docs/`, `docs/html/` index pages, and the `AGENTS.md` pointer block. Omit empty sections, stay under ~200 lines per `.md`, and replace `<path>` with the real source path (e.g., `src/billing`, `app/Billing`, `internal/billing`).

---

## `AGENTS.md` Pointer Snippet

Add to the project root's `AGENTS.md` on bootstrap (create if missing; append without overwriting; skip if `## Project Knowledge` already exists).

```markdown
## Project Knowledge (`docs/`)

- For business rules, invariants, conventions, architecture, deployment, or gotchas, read `docs/index.md` first, then open only the relevant `docs/system/*.md` or `docs/modules/<module-name>/*.md` files.
- Skip `docs/html/` during normal context lookup—those are detailed visual diagrams for humans.
- Read source code directly—not `docs/`—for symbols, imports, dependencies, exact schemas, and routes. Code is the source of truth if a doc conflicts.
- Invoke the `docs` skill only to bootstrap `docs/`, update `docs/` + `docs/html/` after meaningful changes, or fix stale docs—not for routine refactors or formatting.
```

---

## `docs/index.md`

```markdown
# Project Docs

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

High-level project knowledge for AI agents. Read source code directly for symbols, imports, dependencies, exact schemas, and routes.

## System

- [Architecture](./system/architecture.md) — Intent, boundaries, trade-offs.
- [Tech Stack](./system/tech-stack.md) — Runtime, key frameworks, and why.
- [Conventions](./system/conventions.md) — Non-obvious cross-module rules.
- [Deployment](./system/deployment.md) — Environments, release ordering, infra constraints.
- [Gotchas](./system/gotchas.md) — Shared traps and edge cases.

_(Keep only entries for files that exist.)_

## Module Map

| Module | Docs | Source Path | Covers |
| :--- | :--- | :--- | :--- |
| `<module-name>` | [<topic-or-flow>.md](./modules/<module-name>/<topic-or-flow>.md) | `<path>` | 1-line responsibility, topic, or flow summary |

## Visual Diagrams (Humans)

- [HTML Diagrams Index](./html/index.html) — Visual system and module diagrams for humans.

## Other Docs (Optional)

- _(Link existing ADRs, specs, or guides here; omit section if none.)_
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

Cross-module rules not enforced by linters/formatters.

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

## `docs/modules/<module-name>/<topic-or-flow>.md`

Use `<module-name>.md` for small modules, or split into lowercase kebab-case topic/flow files (e.g., `order-lifecycle.md`, `webhooks.md`, `rate-limits.md`). No `index.md` or `overview.md`. Include only applicable metadata lines.

```markdown
# <Module Name> _(or `<Module Name> — <Topic or Flow>` when split)_

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

**Source:** `<path>`
**Shared rules:** [conventions.md](../../system/conventions.md) _(omit if none)_
**Related:** [<other-topic>.md](./<other-topic>.md) _(omit if none)_
**Trigger / Entry:** What starts the flow or enforces the rule. _(flows only)_
**Guarantees:** Idempotency, ordering, rollback, or invariants. _(flows only)_

## Responsibility & Scope

1–3 sentences on what this module or topic owns (and does *not* own, if ambiguous).

## Business Rules / Steps

- Rule, invariant, or numbered step not obvious from types/symbols alone.

## Edge Cases & Gotchas

- Condition → expected business outcome or trap (source path).
```

---

## `docs/html/` Index Pages

Keep an `index.html` in each `docs/html/` folder listing only that folder's direct entries:

- `docs/html/index.html` — links to `./system/index.html` and each `./modules/<module-name>/index.html`.
- `docs/html/system/index.html` — links to each diagram in `docs/html/system/` (and back to `../index.html`).
- `docs/html/modules/<module-name>/index.html` — links to each diagram in that module folder (and back to `../../index.html`).

Root `docs/html/index.html` skeleton (reuse the same layout for `system/index.html` and `modules/<module-name>/index.html`):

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
      <li><a href="./system/index.html">System Diagrams</a> — Architecture, stack, conventions, deployment, and gotchas.</li>
    </ul>
  </section>

  <section>
    <h2>Modules</h2>
    <ul>
      <li><a href="./modules/&lt;module-name&gt;/index.html">&lt;module-name&gt;</a> — Short description.</li>
    </ul>
  </section>

  <footer class="meta">Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap</footer>
</body>
</html>
```

## Companion Diagram Links & Sections

- From `docs/html/system/<stem>.html`: folder index is `./index.html`, root index is `../index.html`, paired doc is `../../system/<stem>.md`.
- From `docs/html/modules/<module-name>/<stem>.html`: folder index is `./index.html`, root index is `../../index.html`, paired doc is `../../../modules/<module-name>/<stem>.md`.

Include: title + nav links, visual diagram (or map/table for rule lists) + legend, human walkthrough, edge-case callouts (no secrets), and `Updated: YYYY-MM-DD HH:MM:SS | Scope: <note>`.
