# Freebuff Capability Playbook

This is the runtime-adaptation guide for the documented Freebuff surfaces. It supplements, never overrides, `AGENTS.md`. Re-check the official docs and the current session because features, plan gates, and tool availability can change.

## The capability stack

Freebuff is not one uniform environment. Distinguish:
- **Model:** reasoning and tool-selection capability.
- **Agent harness:** role, instructions, context, skills, and available tools.
- **Runtime/surface:** Desktop, CLI, Cloud, or mobile companion.
- **Workspace:** local folder or hosted project copy.
- **Connected capabilities:** subagents, browser, terminal, whiteboards/designs, MCP servers, integrations, Sites, and persistence.

Never infer one layer from another. A model that can reason about Blender does not prove Blender is installed. A connected integration does not mean its account is authorised for every action.

## Mandatory capability audit

At the start of substantial work, inspect the current tool catalogue and project settings. Record each item as AVAILABLE, UNAVAILABLE, UNKNOWN, or NEEDS USER APPROVAL.

| Capability | Proof to obtain |
|---|---|
| Project instructions | Confirm AGENTS.md is loaded; Desktop may have project instructions disabled |
| Skills | List/load exact relevant skills; distinguish account and project skills |
| Subagents | Inspect spawn, wait, message, inspect, cancel, concurrency, model routing, and workspace semantics |
| Whiteboards | Discover create/read/edit/export operations and supported element types |
| Design boards | Discover board/frame/component editing, checks, and export operations |
| Browser | Open a harmless page, inspect DOM, screenshot, viewport, console/network if exposed |
| Terminal | Read current directory and run a harmless version/status command |
| Files | Confirm search/read/write scope and whether files are local or cloud copies |
| MCP | Discover configured servers, connection state, approved tools, and scopes |
| Integrations | List connected apps and search their available tools; never assume accounts are connected |
| Mission | Confirm /mission is available and define a checkable finish line |
| Roblox Studio / Blender | Verify actual app and bridge access with a tiny non-destructive proof |
| Persistence | Confirm where checkpoints survive and whether jobs survive session end |
| Publishing | Verify preview vs production and ask before public release |

Do not test capabilities by making destructive changes. Keep secrets and personal data out of capability probes.

## Route work to the right surface

- **Plan mode:** inspect, research, define architecture and acceptance criteria. Treat it as read-only.
- **Build mode:** make approved project changes and run checks.
- **Desktop:** useful for local project files and local applications; it is not a security sandbox.
- **Cloud:** useful for hosted workspaces and Sites; do not assume desktop MCP servers or local files are visible.
- **CLI:** useful for repeatable terminal workflows and project-local MCP configuration.
- **Mobile:** monitor and respond; do not assume parity with desktop tools.

## Choose the capability by job

| Job | Primary capability | Supporting capability |
|---|---|---|
| Explore a complex system | Whiteboard | Researcher + Architect |
| Plan visual UI | Design board | UI/UX + World Artist |
| Parallel independent investigations | Subagents | Orchestrator |
| Long checkable implementation | Mission | QA + test evidence |
| Validate external references | Browser | Researcher |
| Control a 3D/game tool | MCP | Asset/World specialist |
| Work with external project data | Integrations | Researcher / release owner |
| Inspect app behavior | Browser + terminal | QA |
| Preserve multi-session progress | Project state files | Mission only where finish line is objective |

## Evidence rule

For each capability actually used, record:
1. The operation attempted.
2. The tool or UI surface actually invoked.
3. The returned evidence or artifact.
4. Any limitations or skipped checks.

A diagram described in Markdown is not a created whiteboard. A screenshot is not an editable design board. A browser page load is not proof every interaction works. A connected MCP server is not proof the target application is running.

## Freebuff Sites

For companion websites or dashboards, read `FREEBUFF_SITES_DEPLOYMENT_PLAYBOOK.md` and load `skills/freebuff-sites-engineer/SKILL.md`. Sites is a Workers-compatible web hosting environment with separate Preview and Production environments, optional database/storage/auth/realtime resources, and platform quotas. Verify current compatibility and limits. A published Preview is internet-reachable; ask before publishing Preview or Production, and require explicit approval for Production. Sites does not host Roblox experiences or replace Roblox DataStores.

## Official documentation

- [Working with the agent](https://docs.freebuff.page/working-with-the-agent/)
- [Whiteboards and designs](https://docs.freebuff.page/whiteboards-and-designs/)
- [Mission mode](https://docs.freebuff.page/mission-mode/)
- [MCP servers](https://docs.freebuff.page/mcp-servers/)
- [Integrations](https://docs.freebuff.page/integrations/)
- [Project instructions and rules](https://docs.freebuff.page/project-rules/)
- [CLI](https://docs.freebuff.page/cli/)
