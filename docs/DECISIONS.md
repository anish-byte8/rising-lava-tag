# Decision Log

Lightweight record of key architectural and workflow decisions.

| Date | Decision | Rationale |
| --- | --- | --- |
| 2026-12-28 | **Studio-first workflow** | All gameplay scripts and assets live directly in `RisingLavaTag.rbxl` inside Roblox Studio. |
| 2026-12-28 | **No Rojo** | Explicitly avoid Rojo installation, configs, or source-sync tooling to keep the workflow simple and Studio-native. |
| 2026-12-28 | **GitHub version history** | Track `RisingLavaTag.rbxl` and Markdown docs in a private GitHub repository (`rising-lava-tag`). |
| 2026-12-28 | **Interchangeable workers** | Standardized docs, scoped commits, and handoff notes let any AI worker pick up the next task safely. |
| 2026-12-28 | **Server authority** | Server controls tags, eliminations, lava progression, platform waves, and round outcomes. |
