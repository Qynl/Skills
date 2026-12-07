# Qynl Skills

A practical Roblox game-development skill library. Start with the repository rules, select only the specialist skills relevant to the task, and verify every important claim in the actual project.

## Start here

1. Read [AGENTS.md](AGENTS.md) before making changes.
2. Use [Roblox Production Director](roblox-premium-game-studio/SKILL.md) for a new experience, major upgrade, or cross-discipline coordination.
3. Use [Long-Horizon Agent Execution](long-horizon-agent-execution/SKILL.md) for multi-session projects and resumable delivery.

## Specialist skills

| Skill | Use it when |
|---|---|
| [Research and Preproduction](roblox-research-first-game-design/SKILL.md) | The game concept, reference study, platform choice, or toolchain is still uncertain |
| [Massive World Builder](roblox-massive-world-builder/SKILL.md) | Building huge open worlds with procedural terrain, generated meshes, modular asset kits, deterministic world dressing, and streaming-aware region production |
| [World Design](roblox-world-design/SKILL.md) | Planning maps, hubs, routes, landmarks, and environment composition |
| [3D Asset Factory](roblox-3d-asset-factory/SKILL.md) | Producing and validating meshes, props, modular kits, and environments |
| [Gameplay Systems](roblox-gameplay-systems/SKILL.md) | Implementing interactions, collection, progression, quests, inventory, shops, or rewards |
| [QA and Performance](roblox-qa-performance/SKILL.md) | Testing features, devices, persistence, regressions, and performance |

## Massive World Builder references

The dedicated world-building skill includes:
- [Terrain generation pipeline](roblox-massive-world-builder/references/terrain-generation.md)
- [Mesh and procedural asset pipeline](roblox-massive-world-builder/references/mesh-pipeline.md)
- [Visual quality bar](roblox-massive-world-builder/references/visual-quality-bar.md)

It also references the map-production planning approach in [Qynl/AvenorPlanning](https://github.com/Qynl/AvenorPlanning), especially its region catalogue, POI planning, streaming-first map production, and performance gates. Those documents are planning specifications, not proof of a completed visual map.

## Upstream references

[UPSTREAM_SKILLS.md](UPSTREAM_SKILLS.md) links to selected community Roblox skills for Studio workflow, Luau, DataStores, and UI. These are source references, not copied or automatically trusted dependencies.

## Recommended workflows

### New game
Production Director → Research and Preproduction → Massive World Builder / Gameplay Systems → QA and Performance → Production Director release gate.

### New feature in an existing game
Gameplay Systems → relevant upstream Luau/UI/DataStores reference → QA and Performance. Use Long-Horizon Agent Execution if the work spans sessions.

### World or art upgrade
Massive World Builder → 3D Asset Factory where needed → QA and Performance. Prove one representative terrain tile, district, and reusable asset family before scaling production.

### Bug or performance issue
QA and Performance → inspect and reproduce → fix the root cause → regression test. Do not redesign unrelated systems.

## Templates

- [Feature specification](templates/FEATURE_SPEC.md)
- [Test plan](templates/TEST_PLAN.md)
- [Decision record](templates/DECISION_RECORD.md)

Copy a template into the game project when useful. Do not create empty paperwork for a tiny change.

## Important limits

Skills improve instructions and workflows. They do not grant Roblox Studio access, Blender, external generation tools, MCP connections, publishing permission, compute, or background execution. Agents must verify what is actually available. A compile or static check is not a runtime test. A solo playtest is not multiplayer verification. Mark unavailable checks NOT VERIFIED.

## Legacy drafts

The original local drafts have been upgraded in place. The curated upstream references remain separate so their authors' work and update history stay intact.
