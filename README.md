# Rising Lava Tag

A fast-paced multiplayer Roblox parkour-tag game where players traverse emerging platforms above lethal rising lava. Platforms appear in simultaneous waves, offer branching routes, and quickly sink back into the lava—forcing reactive, momentum-focused movement with bunny-hop-inspired air control and no crouch or slide mechanics.

## Status

**Foundation stage** — repository structure, documentation, and contributor workflow are initialized. Gameplay systems have not been implemented yet.

## Opening the Place in Roblox Studio

1. Open Roblox Studio and open the **Rising Lava Tag** cloud place (`placeId: 123127323411195`, `universeId: 10796268603`).
2. Work directly in Roblox Studio—this project is **cloud-first / Studio-first** and does not use Rojo.
3. This Git repository tracks documentation, design decisions, task tracking, and optional milestone `.rbxl` backups.

## Tooling Stack

- **Roblox Studio MCP** — inspect, edit, test, and save the **Rising Lava Tag** cloud place directly from AI workers.
- **Forge MCP** — generate and manage 3D/2D/audio assets for the game.
- **No Rojo** — keep all gameplay scripts and instances inside Studio.

## Repository Structure

```text
rising-lava-tag/
├── AGENTS.md              # Short, practical rules for AI workers
├── README.md              # Project overview and quickstart
└── docs/
    ├── ARCHITECTURE.md    # Planned services and client/server responsibilities
    ├── DECISIONS.md       # Lightweight decision log
    ├── DEVELOPMENT.md     # Cloud-first Studio workflow and testing notes
    ├── GAME_DESIGN.md     # Core loop, mechanics, and pace principles
    ├── TASKS.md           # Prioritized milestone roadmap
    └── WORKFLOW.md        # Interchangeable-worker git and handoff process
```

## Commit Expectations

- Use [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `chore:`, `docs:`, `feat:`, `fix:`).
- Keep commits small, atomic, and scoped to a single task.
- Always save changes to the **Rising Lava Tag** cloud place in Studio before committing doc/handoff updates.
- Note any Roblox place version number or Studio changes clearly in commit messages and handoff notes.
