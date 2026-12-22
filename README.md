# Agent Skills

A shareable Git repository of reusable AI agent skills following the standard `skills/<name>/SKILL.md` layout.

Repository: https://github.com/softono/docs

## Available Skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| `docs` | [`skills/docs/`](./skills/docs/SKILL.md) | Maintains concise AI-agent Markdown knowledge in `docs/`, human-facing HTML diagrams in `docs/html/`, and an `AGENTS.md` pointer alongside a code graph. |

## Usage & Installation

### Option 1: Copy into a project (workspace-scoped)

Copy a skill folder into your target project's `.agents/skills/` directory (check it into VCS to share with your team):

```bash
cp -r skills/docs /path/to/your-project/.agents/skills/docs
```

PowerShell:

```powershell
Copy-Item -Recurse skills\docs C:\path\to\your-project\.agents\skills\docs
```

### Option 2: Install globally (machine-local)

Copy a skill folder into your global agent skills directory:

- **Antigravity:** `~/.gemini/config/skills/docs`
- **Universal `.agents`:** `~/.agents/skills/docs`

### Option 3: `skills` CLI

```bash
npx skills add https://github.com/softono/docs --skill docs
```

## Repository Layout

```text
.
├── README.md
└── skills/
    └── docs/
        ├── SKILL.md
        └── references/
            └── templates.md
```

## Adding More Skills

Create a new folder under `skills/<skill-name>/` with:

- `SKILL.md` — YAML frontmatter (`name`, `description`) and concise instructions
- Optional subdirectories: `references/`, `scripts/`, `examples/`, `resources/`

Update the **Available Skills** table above when adding a new skill.
