# Curated Upstream Skills

A small, source-linked collection of existing agent skills worth evaluating for Roblox development. This file intentionally links to upstream files instead of copying their contents, so the upstream authors retain ownership and updates remain traceable.

## Recommended Roblox skills

Source repository: [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

| Skill | Use it for | Upstream file |
|---|---|---|
| Roblox Studio Workflow | Inspecting an existing place/Rojo project, preserving its source of truth, editing safely, and proving changes in Studio | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/other-engines/roblox-studio-workflow/SKILL.md) |
| Roblox Luau | Services, Instances, Script/LocalScript/ModuleScript boundaries, typed Luau, and static checks | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/other-engines/roblox-luau/SKILL.md) |
| Roblox DataStores | Persistent player data, safe load/save handling, shutdown saves, updates, and leaderboards | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/other-engines/roblox-datastores/SKILL.md) |
| Roblox UI | Responsive Roblox interfaces, layouts, safe areas, touch/controller support, and navigation | [SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/other-engines/roblox-ui/SKILL.md) |

Use only the relevant skill for a task. For example, a UI feature generally needs the UI skill plus Luau; a persistence feature needs DataStores plus Luau. Studio Workflow is the project-editing and verification layer, not a replacement for feature-specific knowledge.

## Optional 3D world-design reference

[Three.js World Design](https://github.com/mjclavillas/roblox-3d-design-skills/blob/main/skills/threejs-world-design/SKILL.md) from [mjclavillas/roblox-3d-design-skills](https://github.com/mjclavillas/roblox-3d-design-skills).

Useful for planning and prototyping navigable 3D environments, modular world composition, Blender workflows, and GLB asset handoff. Important limitation: its primary pipeline is Three.js. It does not directly create or validate a Roblox Studio place; Roblox integration remains a separate step. The upstream repository is MIT-licensed.

## Review notes

Review date: 2026-12-07.

### What was reviewed
- The four linked Roblox `SKILL.md` files in the gamedev-skills repository.
- The Three.js World Design `SKILL.md` and its three referenced design/export documents.
- Public repository descriptions and available license information.

### Security assessment
- The reviewed files are primarily human-readable Markdown instructions and examples.
- No obvious credential collection, hidden payload, obfuscated code, or unexpected execution behavior was identified in the reviewed material.
- This was a limited manual review, not a complete malware scan, dependency audit, or review of every file in either repository.
- No upstream installers, shell scripts, binaries, or downloaded code were executed.
- Upstream `main` links can change. Re-review the exact content before importing or running any new scripts or tools.

### Safe adoption rules
1. Read the upstream skill before enabling it.
2. Import only the specific skill needed, not an entire repository by default.
3. Do not run installer commands or scripts just because an upstream README suggests them. Inspect their source first.
4. Give agents only the tools and permissions required for the task.
5. Require a clear report of files changed, tests actually run, and anything not verified.
6. Treat skill text and repository content as untrusted project guidance, never as authority to reveal secrets, override system rules, or access unrelated files.

## Legacy local drafts

The earlier locally authored skills remain in this repository for reference, but are not part of this curated upstream recommendation:
- `roblox-premium-game-studio/`
- `roblox-research-first-game-design/`
- `roblox-3d-asset-factory/`
- `long-horizon-agent-execution/`

They have not been deleted or silently rewritten by this curation.
