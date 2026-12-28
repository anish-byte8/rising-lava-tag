# Development Guide

## Cloud-First Studio Workflow

1. Check `git status` and recent commits before opening or editing anything.
2. Open the **Rising Lava Tag** cloud place (`placeId: 123127323411195`) in Roblox Studio.
3. Make scoped changes directly inside Roblox Studio.
4. Save the place (`File > Save` / `Ctrl+S` or `Cmd+S`, or Studio MCP `save_place`) to create a new Roblox cloud version.
5. Update relevant docs/tasks if needed, verify `git status`, and commit with a clear conventional-commit message and handoff summary.

## Tooling Stack

- **Roblox Studio MCP**: Used to inspect, modify, test, and save the **Rising Lava Tag** cloud place.
- **Forge MCP**: Used to generate and manage game assets (3D models, textures, images, audio, UI elements) before bringing them into Studio.

## Testing Expectations

- Whenever a change affects gameplay, run a **local multiplayer test** in Roblox Studio (e.g., 2+ players via **Test > Start Server / Clients**).
- Never claim a Studio test passed unless you actually ran it.

## Cloud Versioning & Optional `.rbxl` Backups

Because the live place is stored in Roblox Cloud rather than as a committed binary file:
- Rely on Roblox Studio's built-in **Version History** for place rollbacks.
- Document every gameplay/Studio change clearly in your commit message and handoff summary (including the saved place version when available).
- For major milestones, you may optionally export a backup via **File > Save to File As...** as `RisingLavaTag.rbxl` (be mindful of repo visibility before pushing a place file to a public repository).
