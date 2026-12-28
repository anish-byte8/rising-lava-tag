# Architecture

Rising Lava Tag uses a **cloud-first / Studio-first** architecture with all scripts living inside the **Rising Lava Tag** Roblox cloud place (`placeId: 123127323411195`). There is no Rojo or external source-sync pipeline.

## Intended Future Studio Services

| Service | Responsibility |
| --- | --- |
| **RoundService** | Round lifecycle (intermission, active, ending), timers, win conditions, resets |
| **LavaService** | Lava height progression, phase speed scaling, lethal contact detection |
| **PlatformService** | Simultaneous platform-wave spawning, route reachability checks, lifecycle/sinking |
| **TagService** | Role assignment (runner/chaser), tag validation, cooldowns, elimination tracking |
| **MovementService** | Momentum, bunny-hop timing, and air-control feel (no crouch or slide) |
| **HUDController** | Client UI for round timer, role status, lava height/warning, and minimal feedback |

## Client / Server Responsibilities

- **Server (`ServerScriptService`)**: Owns round state, lava progression, platform waves, role assignments, tag validation, eliminations, and win outcomes.
- **Client (`StarterPlayerScripts` / `StarterGui`)**: Renders HUD, visual/audio feedback, and responsive local movement feel while respecting server validation.
- **Shared (`ReplicatedStorage`)**: RemoteEvents/RemoteFunctions, shared constants, and the central configuration `ModuleScript`.

## Server Authority

The server is strictly authoritative for:
- Tag registration and cooldown enforcement
- Lava eliminations
- Round start, end, and winner determination

Clients may request or predict movement feel, but must never decide tags, eliminations, or round outcomes.

## Configuration Rule

All tunable gameplay settings (lava rise speeds, platform wave frequency, platform lifetime, jump/air-control parameters, tag cooldowns, round durations) must live in a **central configuration `ModuleScript`** in `ReplicatedStorage` rather than being hardcoded across scripts.
