# Skill Format

A skill is a reusable package of instructions and optional resources for a recurring kind of task.

## Frontmatter

```yaml
---
name: skill-name
description: "What it does and when to use it. Add boundaries if scope could overlap."
---
```

- `description` is the trigger. State what the skill does and when to use it, front-loading key trigger terms — descriptions share a prompt budget across installed skills and may be truncated. Include negative boundaries ("do not use for ...") when scope could overlap with other skills or general tasks.
- For manual-only workflows or skills with side effects (deploys, destructive actions, sending messages), avoid broad auto-triggering; require explicit invocation where the harness supports it (e.g., `disable-model-invocation: true`).
- Stick to standard fields (`name`, `description`, and optional `license`, `compatibility`, `metadata`, `allowed-tools`) for cross-tool portability; add tool-specific fields only when targeting a specific harness.
- Use lowercase letters, digits, and hyphens for `name`. Keep it short and match the parent folder name.

## Files

```
skill-name/
├── SKILL.md      — ideally under 100 lines; hard limit 200
├── scripts/      — deterministic checks and repetitive tasks
├── references/   — niche knowledge the model lacks
└── assets/       — templates, fonts, etc.
```

- Put critical validations and repetitive mechanical steps in `scripts/` instead of relying on prose.
- Put guidance that matters only after a script runs in that script's output or error message, not in SKILL.md.
- Link `references/` directly from SKILL.md, say when to read each, and avoid deep chains.
- Do not add auxiliary docs like `README.md`, `CHANGELOG.md`, or installation notes.
