# Game Design — Rising Lava Tag

## Core Game Loop

1. Players spawn onto starting platforms above the lava floor.
2. A round begins and one or more players are designated as chasers; the rest are runners.
3. Lava rises steadily while simultaneous waves of small platforms emerge, creating branching parkour routes.
4. Players chain momentum-focused jumps across temporary platforms to evade or pursue others while older platforms sink or are swallowed by the lava.
5. Tagging transfers or resolves roles according to the provisional tag rules below.
6. The round ends when the win condition is met (e.g., timer expires or only eligible survivors remain), then resets cleanly for the next round.

## Platform-Wave Concept

- Multiple small platforms emerge **together** in frequent waves rather than one at a time.
- Each wave creates branching choices so players can take different risk/reward routes.
- Platforms are temporary opportunities that stay usable only briefly before sinking or being consumed by the lava.
- Spawn logic must avoid completely unreachable gaps or random, unfair dead-ends.

## Lava Behavior

- The floor is lethal rising lava.
- Contact with lava eliminates the player for the current round (or returns them to a spectator/lobby state).
- Lava rise speed scales with match tension so later phases feel more urgent than early rounds.

## Provisional Tag Rules

- Server-authoritative proximity/contact tag check between chaser and runner.
- A brief tag cooldown or immunity window prevents instant double-tags or ping-ponging.
- Exact role rules (infection vs. hot-potato swap vs. round-end elimination) remain open for playtesting.

## Movement Goals

- **Momentum-focused** traversal that rewards maintaining speed across consecutive jumps.
- **Bunny-hop-inspired** jumping feel with responsive **air control** so players can adjust mid-air toward emerging routes.
- **Explicitly no crouch or slide mechanics**—keep controls crisp, readable, and focused on jumping, air steering, and route timing.

## Pace and Pressure

- The game should feel fast, urgent, and reactive.
- Runners and chasers should make near-instant jump and route decisions, rather than safely planning several moves ahead.
- Platforms are temporary opportunities, not long-term safe zones.
- Several platforms should emerge together in frequent waves, creating multiple meaningful route choices.
- Platforms should remain usable only briefly before being swallowed or sinking away.
- Lava should rise fast enough to create constant pressure but leave enough reaction time for a skilled player to spot an emerging route and execute a jump.
- The intended feeling is controlled panic: players are pressured by both the environment and the chaser, but smart movement can still save them.
- Difficulty must come from timing, route selection, and momentum control—not unavoidable deaths or random, unfair spawns.
- Early rounds can be more forgiving; later phases can increase platform turnover and lava pressure.
- Exact values for lava speed, platform lifetime, and wave frequency are future tuning work for the playable prototype.

## Open Design Questions

- Tag mode: classic swap (hot-potato), infection (growing chaser team), or timed elimination?
- Round length and intermission duration.
- Minimum and maximum player counts per lobby.
- How chaser count scales with server population.
- Exact camera/FOV feedback for high-momentum chains.
