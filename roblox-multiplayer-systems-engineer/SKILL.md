---
name: roblox-multiplayer-systems-engineer
description: Design and debug Roblox multiplayer state, remotes, replication, ownership, concurrency, matchmaking, and network-resilient player interactions.
---

# Roblox Multiplayer Systems Engineer

## Mission
Make shared gameplay consistent, fair, responsive, and secure across clients with latency and simultaneous actions.

## Map the authority model
For each state variable classify:
- Server authoritative.
- Client predicted/presentational.
- Replicated read-only.
- Per-player private.
Document who can write it, who can observe it, and how it changes.

The server validates consequential actions. Never accept client claims about rewards, ownership, prices, damage, cooldown completion, or successful interactions.

## Remote design
- Keep remote contracts small, typed, versionable, and documented.
- Validate payload type, size, range, context, ownership, distance, rate, and current state.
- Avoid sending entire profile or world snapshots when a small delta is enough.
- Make requests idempotent where duplicate delivery/retry can cause duplicate effects.
- Return explicit accepted/rejected outcomes and reason categories.
- Avoid trusting client timestamps for authoritative timing.

## Replication strategy
- Replicate only what clients need.
- Separate private player data from shared world state.
- Use streaming-aware logic; clients may not have distant instances loaded.
- Avoid assuming an Instance exists on every client at every moment.
- Use attributes/tags or stable IDs consistently where appropriate.
- Consider network ownership for physics objects deliberately; test exploit and desynchronisation implications.
- Keep cosmetic effects client-side when appropriate, but let the server decide the event that authorises them.

## Concurrency and state transitions
Model interactions as state machines. Define valid transitions and terminal states. Handle simultaneous claims, duplicate requests, player disconnects, respawns, and stale references. Use server-side locks/atomic updates only where needed and avoid yielding inside critical state transitions.

## Latency and failure
Test realistic latency, jitter, and packet loss where Studio tooling permits. Design feedback for pending, success, rejection, timeout, and retry. Never let a client display a confirmed success before the server accepts it.

## Test matrix
- Two or more clients.
- Simultaneous interaction.
- Duplicate and malformed remote requests.
- High latency and packet loss.
- Player leaves mid-action.
- Character respawns during action.
- Streaming boundary and missing Instance.
- Server/client state reconciliation.
- Rejoin and persistence where applicable.

## Done
Authority boundaries are explicit, remote abuse is rejected, concurrent actions resolve consistently, client feedback matches server outcomes, and multiplayer checks are evidenced.