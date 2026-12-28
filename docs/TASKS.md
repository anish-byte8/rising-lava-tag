# Roadmap & Tasks

Prioritized milestones for Rising Lava Tag. Keep tasks small and check them off only after verification and commit.

## Foundation

- [ ] Export/save blank `RisingLavaTag.rbxl` at the repository root (if not yet saved locally).
- [ ] Configure GitHub remote (`origin`) and push `main` once `gh` / auth is available.

## First Gameplay Milestones

- [ ] **Arena blockout**: Basic vertical shaft/arena bounds, spawn area, and sightlines.
- [ ] **Lava hazard**: Rising lava part with phase-driven speed and server-authoritative elimination.
- [ ] **Simultaneous platform waves**: Central config ModuleScript + wave spawner that creates multiple branching, temporary platforms per wave.
- [ ] **Tag loop**: Role assignment (runner/chaser), server-authoritative tag validation with cooldown, and round end/reset.
- [ ] **Movement prototype**: Momentum-focused jump and bunny-hop-inspired air control (explicitly no crouch or slide).
- [ ] **HUD**: Minimal UI showing round state/timer, player role, and lava pressure warning.
- [ ] **Multiplayer testing**: Local Studio 2+ player verification of lava, waves, tag transfer, and round reset.
