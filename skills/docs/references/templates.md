# Docs Templates

Starter skeletons for files inside `docs/`. Keep every file concise (~200 lines max). Omit sections that have nothing non-obvious to say, and never duplicate what the code graph already provides.

---

## `docs/index.md`

```markdown
# Project Docs

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

High-level project knowledge for AI agents. Use the code graph for symbols, imports, dependencies, exact schemas, and routes.

## System

- [System Index](./system/index.md)
- [Architecture](./system/architecture.md)
- [Tech Stack](./system/tech-stack.md)
- [Conventions](./system/conventions.md)
- [Deployment](./system/deployment.md)
- [Gotchas](./system/gotchas.md)

_(Keep only links to system files that exist.)_

## Module Map

| Module | Docs | Source Path | Responsibility |
| :--- | :--- | :--- | :--- |
| `<module-name>` | [index.md](./modules/<module-name>/index.md) | `src/<path>` | Short 1-line business responsibility |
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

## Key Flows

- Brief summary of main flows (1–2 lines each). Link to [flows.md](./flows.md) if complex multi-step logic exists.

## Gotchas

- Module-specific edge cases or historical constraints (reference source path).
```

---

## `docs/modules/<module-name>/flows.md` (Optional)

Create **only** for complex multi-step logic (state machines, retries, webhook reconciliation, multi-service transactions).

```markdown
# <Module Name> — Complex Flows

> Updated: YYYY-MM-DD HH:MM:SS | Scope: Initial bootstrap

## <Flow Name>

**Trigger:** What starts the flow (reference source path).
**Guarantees:** Idempotency, ordering, rollback, or compensation expectations.

1. Step description — business rule/state transition.
2. Step description — failure handling / edge case.

### Edge Cases

- Condition → expected business outcome.
```
