# Browser and External Research Playbook

Use Freebuff's browser when the current surface exposes it. Browser access is not universal across Desktop, Cloud, CLI, and mobile.

## Research protocol

1. Translate the question into a decision the project must make.
2. Search primary documentation first: official engine docs, API references, release notes, platform policy, and vendor docs.
3. Use secondary sources for independent context, examples, and known pitfalls.
4. Record source title, URL, publication/update date when visible, and the exact claim supported.
5. Separate confirmed facts, reasonable inference, and unknowns.
6. Check whether the information applies to the actual Roblox/Luau version and target environment.
7. Prototype or test uncertain behavior rather than trusting a page description.
8. Summarise only findings that change the implementation decision.

## Browser interaction quality

Where tools exist, use DOM inspection for structure, screenshot/viewport for appearance, and console/network inspection for runtime failures. These are separate forms of evidence.

- A DOM tree is not a visual review.
- A screenshot does not prove interaction behavior.
- HTTP 200 does not prove an application flow works.
- Seeing a sign-in page does not mean authentication succeeded.
- Never bypass authentication, access controls, or user consent.
- Never enter passwords, one-time codes, payment details, or private credentials into agent prompts. Let the user handle sensitive entry.

## Roblox research checklist

- Official Creator Hub API and engine behavior.
- Current platform policies and moderation rules.
- Client/server security guidance.
- DataStore and MemoryStore constraints.
- StreamingEnabled and performance guidance.
- Device/input differences.
- Asset permissions, provenance, and licensing.
- Version compatibility for Rojo, Wally, Studio plugins, and MCP bridges.

## Deliverable

Produce a compact research brief:
- Decision question.
- Sources and dates.
- Confirmed facts.
- Conflicting or uncertain evidence.
- Consequences for architecture.
- Recommended small proof-of-concept.
- What still needs runtime verification.

Do not research endlessly. Stop when the decision is supported well enough to build a testable slice.
