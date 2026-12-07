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
| [Gameplay Systems](roblox-gameplay-systems/SKILL.md) | Implementing interactions, collection, progression, quests, inventory, shops, or rewards |
| [World Design](roblox-world-design/SKILL.md) | Planning maps, hubs, routes, landmarks, and environment composition |
| [3D Asset Factory](roblox-3d-asset-factory/SKILL.md) | Producing and validating meshes, props, modular kits, and environments |
| [QA and Performance](roblox-qa-performance/SKILL.md) | Testing features, multiplayer, devices, persistence, regressions, and performance |

## Upstream references

[UPSTREAM_SKILLS.md](UPSTREAM_SKILLS.md) links to selected community Roblox skills for Studio workflow, Luau, DataStores, and UI. These are source references, not copied or automatically trusted dependencies.

## Recommended workflows

### New game
Production Director → Research and Preproduction → World Design / 3D Asset Factory / Gameplay Systems → QA and Performance → Production Director release gate.

### New feature in an existing game
Gameplay Systems → relevant upstream Luau/UI/DataStores reference → QA and Performance. Use Long-Horizon Agent Execution if the work spans sessions.

### World or art upgrade
World Design → 3D Asset Factory → QA and Performance. Prove the blockout and one representative asset family before producing lots of content.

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
