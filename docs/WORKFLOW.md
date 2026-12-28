# Contributor & AI Worker Workflow

This repository is designed so multiple interchangeable AI workers can contribute safely over time.

## Before Editing

Every worker must:
1. Run `git status` and confirm the working tree state.
2. Check the current branch (`git branch --show-current`).
3. Review recent commits (`git log -n 5 --oneline`).
4. Read the relevant docs in `docs/` and `AGENTS.md`.

## Rules During Work

- Keep tasks small, scoped, and easy to verify.
- Make atomic commits using conventional-commit style.
- Always save Studio changes to the **Rising Lava Tag** cloud place (`save_place` or `File > Save`) before committing doc updates.
- **Never** force-push, run `git reset --hard`, or rewrite another worker's commits.
- Preserve unrelated existing work.
- Do not add Rojo files, configs, or source-sync tooling.

## Required Handoff Format

Every completed task must report:
1. **Commit hash**
2. **Changed files**
3. **Studio changes made**
4. **Verification performed**
5. **Remaining risks**
6. **Recommended next task**
