# Development Guide

## Studio-First Local Workflow

1. Check `git status` and recent commits before opening or editing anything.
2. Open `RisingLavaTag.rbxl` in Roblox Studio.
3. Make scoped changes directly inside Roblox Studio.
4. Save the place (`File > Save` / `Ctrl+S` or `Cmd+S`) to `RisingLavaTag.rbxl` before committing.
5. Verify `git status` and review changed files after work.
6. Commit with a clear conventional-commit message and handoff summary.

## Testing Expectations

- Whenever a change affects gameplay, run a **local multiplayer test** in Roblox Studio (e.g., 2+ players via **Test > Start Server / Clients**).
- Never claim a Studio test passed unless you actually ran it.

## Working with `.rbxl` Diffs

`RisingLavaTag.rbxl` is a binary Roblox place file, so Git cannot show line-by-line script diffs in normal `git diff` output. Because of this:
- Keep each commit focused on a single logical change.
- Write specific commit messages stating which Studio services, objects, or scripts changed.
- Include the full handoff summary required in [docs/WORKFLOW.md](WORKFLOW.md).
