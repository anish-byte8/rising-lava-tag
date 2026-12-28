# Rising Lava Tag

A fast-paced multiplayer Roblox parkour-tag game where players traverse emerging platforms above lethal rising lava. Platforms appear in simultaneous waves, offer branching routes, and quickly sink back into the lava—forcing reactive, momentum-focused movement with bunny-hop-inspired air control and no crouch or slide mechanics.

## Status

**Foundation stage** — repository structure, documentation, and contributor workflow are initialized. Gameplay systems have not been implemented yet.

## Opening the Place in Roblox Studio

1. Open Roblox Studio.
2. Open `RisingLavaTag.rbxl` from the root of this repository (if it has not yet been exported from the cloud place, use **File > Save to File As...** in Studio to save it here as `RisingLavaTag.rbxl`).
3. Work directly in Roblox Studio—this project is **Studio-first** and does not use Rojo.

## Repository Structure

```text
rising-lava-tag/
├── AGENTS.md              # Short, practical rules for AI workers
├── README.md              # Project overview and quickstart
├── RisingLavaTag.rbxl     # Game source of truth (once saved locally)
└── docs/
    ├── ARCHITECTURE.md    # Planned services and client/server responsibilities
    ├── DECISIONS.md       # Lightweight decision log
    ├── DEVELOPMENT.md     # Local Studio-first workflow and testing notes
    ├── GAME_DESIGN.md     # Core loop, mechanics, and pace principles
    ├── TASKS.md           # Prioritized milestone roadmap
    └── WORKFLOW.md        # Interchangeable-worker git and handoff process
```

## Commit Expectations

- Use [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `chore:`, `docs:`, `feat:`, `fix:`).
- Keep commits small, atomic, and scoped to a single task.
- Always save `RisingLavaTag.rbxl` in Studio before committing gameplay changes.
- Because `.rbxl` diffs are binary and limited, write clear commit messages and handoff notes describing what changed in Studio.
