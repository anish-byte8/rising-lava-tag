# Decision Log

Lightweight record of key architectural and workflow decisions.

| Date | Decision | Rationale |
| --- | --- | --- |
| 2026-12-28 | **Cloud-first Studio workflow** | The **Rising Lava Tag** Roblox cloud place (`placeId: 123127323411195`) is the live source of truth; Studio saves create Roblox cloud versions. |
| 2026-12-28 | **No Rojo** | Explicitly avoid Rojo installation, configs, or source-sync tooling to keep the workflow simple and Studio-native. |
| 2026-12-28 | **GitHub for docs & history** | Track docs, decisions, roadmap, and optional milestone `.rbxl` snapshots in `github.com/anish-byte8/rising-lava-tag`. |
| 2026-12-28 | **Interchangeable workers** | Standardized docs, scoped commits, and handoff notes let any AI worker pick up the next task safely. |
| 2026-12-28 | **Server authority** | Server controls tags, eliminations, lava progression, platform waves, and round outcomes. |
| 2026-12-28 | **MCP tooling stack** | Use **Roblox Studio MCP** for Studio development/saves and **Forge MCP** for creating game assets. |
