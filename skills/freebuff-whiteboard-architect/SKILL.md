---
name: freebuff-whiteboard-architect
description: Create and maintain editable Freebuff whiteboards for system architecture, gameplay loops, data flow, dependencies, risks, and state machines. Use when a visual, editable explanation materially improves complex work.
---

# Freebuff Whiteboard Architect

## Mission
Turn complex system behavior into a clear, editable whiteboard that remains aligned with the implementation.

## Required workflow
1. Read `WHITEBOARD_DESIGN_PLAYBOOK.md`.
2. Discover actual whiteboard tools and supported operations in this session.
3. If unavailable, state that clearly and offer a Mermaid/Markdown fallback only when acceptable.
4. Define the board's single question and audience.
5. Choose a consistent visual grammar and legend.
6. Map actors, systems, decisions, data stores, trust boundaries, and state transitions.
7. Use bound arrows where supported.
8. Add failure, retry, timeout, disconnect, and recovery paths where relevant.
9. Label ownership and authoritative state.
10. Run board checks, review warnings, and export only when useful.
11. Return the editable board identifier/link if the tool provides one.
12. Update it when implementation changes.

## Roblox-specific standard
For multiplayer systems, visibly separate client, server, persistence, and external boundaries. Mark every client-originated value as untrusted until validated. Show the authoritative owner of every consequential state.

## Do not
- Claim a board was created when only text was produced.
- Use hundreds of nodes to look impressive.
- Treat the board as implementation or test evidence.
- Hide unresolved risks or contradictory flows.
