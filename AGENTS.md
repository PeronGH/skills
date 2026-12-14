# Project Guide

See [README.md](README.md) for setup, symlink layout, and the list of skills.

## Structure

- `global/`: Source files for global agent instructions. `global/Makefile` concatenates `global/header.md`, an optional per-harness `global/header-<harness>.md`, and numbered `global/parts/*.md` into generated outputs (`AGENTS.md`, `CLAUDE.md`, `CODEX.md`, `GEMINI.md`, `PI.md`). Always edit the headers or parts, never the generated files. Each generated file must stay within both limits: 75 lines and 6,000 characters.
- `skills/`: Agent skills. Custom skills live in subdirectories here; vendored skills are symlinks into git submodules under `vendor/`.

## Committing

Stage only source changes and commit directly. Do not run `make` or manually stage the generated files in `global/` beforehand — `.githooks/pre-commit` rebuilds and stages them automatically on commit.
