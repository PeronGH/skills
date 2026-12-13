# Skills

Use this repo as your agent skills directory.

Enable the pre-commit hook:

```bash
git config core.hooksPath .githooks
```

Pull the vendored skills, and auto-pull them on future fetches and checkouts:

```bash
git submodule update --init --recursive
git config submodule.recurse true
```

Symlink the skills directory:

```bash
mkdir -p ~/.agents
ln -s "$(realpath skills)" ~/.agents/skills
# Claude Code
ln -s "$(realpath skills)" ~/.claude/skills
# Antigravity
mkdir -p ~/.gemini/config
ln -s "$(realpath skills)" ~/.gemini/config/skills
```

## Global Instructions

Symlink the global instruction files:

```bash
# Claude Code
ln -s "$(realpath global/CLAUDE.md)" ~/.claude/CLAUDE.md
# Codex
ln -s "$(realpath global/CODEX.md)" ~/.codex/AGENTS.md
# Antigravity
ln -s "$(realpath global/GEMINI.md)" ~/.gemini/GEMINI.md
# Pi
ln -s "$(realpath global/PI.md)" ~/.pi/agent/APPEND_SYSTEM.md
```

Edit `global/parts/` — the pre-commit hook rebuilds automatically.

## Preferred Tools

The global instructions assume these CLI tools are available:

```bash
brew install jq yq
```

## Recommended Pi Extensions

```bash
pi install npm:pi-thinking-status
pi install npm:pi-watch-path  # brew install tmux
```

## Available Skills

- [better-skill-creator](skills/better-skill-creator/SKILL.md): write better skills than the default
- [linear](skills/linear/SKILL.md): manage Linear issues from intake through completion
- [rust-coding](skills/rust-coding/SKILL.md): write high-quality Rust code

### Vendored

Symlinked from `vendor/vercel-agent-skills` ([vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)):

- [composition-patterns](skills/composition-patterns/SKILL.md): design reusable React components and APIs
- [react-best-practices](skills/react-best-practices/SKILL.md): React and Next.js performance patterns from Vercel Engineering
- [react-native-skills](skills/react-native-skills/SKILL.md): build and optimize React Native and Expo apps
- [react-view-transitions](skills/react-view-transitions/SKILL.md): animate React UI changes with native view transitions
- [web-design-guidelines](skills/web-design-guidelines/SKILL.md): review web interfaces for accessibility and usability
