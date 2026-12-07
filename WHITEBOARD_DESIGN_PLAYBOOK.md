# Whiteboard and Design Board Playbook

Use the actual Freebuff whiteboard/design-board tools when exposed. Do not silently substitute a static image, Mermaid diagram, or Markdown sketch when the user requested an editable board.

## Two different artifacts

- **Whiteboard = how it works.** System maps, gameplay loops, dependencies, data flow, state machines, decision trees, risks, and task relationships.
- **Design board = how it looks.** UI screens, frames, reusable components, visual hierarchy, layout systems, and design tokens.

The documented whiteboard supports editable notes, shapes, bound arrows, sections, votes, and stickers, with a documented limit of up to 800 elements. Design boards support frames and components, with a documented limit of up to 40 boards. Export options include PNG, SVG, PDF, tokens, and React + Tailwind. Re-check current limits before large boards.

## When to create a board

Create one when it reduces ambiguity or helps coordinate multiple systems. Do not create a board for a one-line bug or a tiny isolated change.

Good triggers:
- A new game or major feature with several interacting systems.
- A multiplayer loop with client/server ownership.
- A world containing regions, routes, progression gates, and events.
- A UI with multiple screens and reusable components.
- A complex refactor with dependency and migration risks.
- A multi-agent project where everyone needs the same visual source of truth.

## Whiteboard workflow

1. **Discover tools.** Inspect the current tool list for whiteboard creation, reading, editing, validation/checks, and export. If absent, report that editable whiteboard creation is unavailable in this session.
2. **Set the question.** Give the board one purpose, e.g. "How does a catch move from client input to server-authoritative inventory?"
3. **Choose a grammar.** Use consistent shapes for systems, decisions, data stores, actors, external services, and risks. Add a small legend.
4. **Map the happy path.** Show actors, events, state transitions, and ownership.
5. **Map failure paths.** Include retries, invalid requests, timeouts, disconnects, rollback, and recovery where relevant.
6. **Connect arrows.** Prefer bound arrows so relationships remain attached when elements move.
7. **Group by boundary.** Use sections for client, server, persistence, content, and external services.
8. **Label ownership.** Mark authoritative state, responsible service, and trust boundary.
9. **Challenge the board.** Ask an independent reviewer to find missing edges, circular dependencies, race conditions, and ambiguous ownership.
10. **Run board checks.** Use the actual board checks if available; resolve warnings or explain accepted exceptions.
11. **Export and link.** Export a reviewable snapshot when useful, but preserve the editable board as the source of truth.
12. **Keep it current.** Update the board when architecture changes; do not let it drift from code.

## Roblox architecture board checklist

- Player/client input and local presentation.
- Server validation and authoritative state.
- Remote/event boundaries and rate limits.
- Services and module ownership.
- Data persistence and failure recovery.
- Content/configuration sources.
- UI state and feedback.
- Multiplayer replication and lifecycle cleanup.
- Analytics/telemetry only where appropriate.
- Test points and failure scenarios.

## Design board workflow

1. Confirm target devices, screen sizes, orientation, input methods, and accessibility needs.
2. Define tokens before detailed screens: spacing, type scale, colour roles, radii, elevation, and interaction states.
3. Create a small set of representative frames before duplicating patterns.
4. Build reusable components and variants, not one-off copies.
5. Include loading, empty, error, disabled, selected, focused, and success states.
6. Check hierarchy, readability, safe areas, touch targets, contrast, and responsive behavior.
7. Run board checks and inspect exports.
8. If exporting React + Tailwind or tokens, inspect generated output and integrate it intentionally. It is not automatically Roblox UI code.
9. For Roblox, translate the design into a documented ScreenGui/component spec and implement it in Luau. Never imply web React output runs natively in Roblox.

## Board handoff contract

Every board handoff states:
- Board title and purpose.
- Editable board link/identifier if returned by the tool.
- Main design decisions.
- Open questions and unresolved risks.
- Export paths/formats actually produced.
- Related code/spec files.
- Last-reviewed date or commit.
- What has and has not been implemented.

## Quality rule

A beautiful board is not a working feature. A working feature is not automatically visually polished. Track design approval, implementation, runtime behavior, and visual review as separate states.
