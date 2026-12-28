# AGENTS.md — Rising Lava Tag

Short rules for any AI worker contributing to this repository.

## Source of Truth

- `RisingLavaTag.rbxl` at the repository root is the gameplay source of truth.
- This project is **Studio-first** and does **not use Rojo**. Do not install, configure, reference, or create Rojo files.

## Read First

Before making changes, inspect:
- `git status`, current branch, and recent commits (`git log -n 5 --oneline`)
- [docs/WORKFLOW.md](docs/WORKFLOW.md) — rules and required handoff format
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — planned services and server authority
- [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md) — core loop, movement goals, and pace principles
- [docs/TASKS.md](docs/TASKS.md) — prioritized roadmap
- [docs/DECISIONS.md](docs/DECISIONS.md) — locked project decisions

## Working Rules

- Keep tasks small, scoped, and atomic.
- Always save Studio changes to `RisingLavaTag.rbxl` before committing.
- Run appropriate verification (local multiplayer test in Studio for gameplay changes) and never claim a test passed unless you actually ran it.
- Preserve unrelated existing work; never force-push, hard reset, or rewrite history.
- Use conventional-commit messages and end every task with the handoff format from `docs/WORKFLOW.md`.
