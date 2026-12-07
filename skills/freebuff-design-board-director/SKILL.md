---
name: freebuff-design-board-director
description: Create editable Freebuff design boards for UI screens, components, responsive layouts, and design tokens, then translate approved designs into implementation specifications.
---

# Freebuff Design Board Director

## Mission
Create a coherent visual system and editable screen designs, then hand them to implementation with exact specifications.

## Workflow
1. Read `WHITEBOARD_DESIGN_PLAYBOOK.md` and the project's UI/UX skill.
2. Inspect target devices, input methods, screen sizes, safe areas, and accessibility constraints.
3. Discover design-board operations and export formats available now.
4. Define tokens: colour roles, typography, spacing, radii, elevation, motion, and state semantics.
5. Build representative frames and reusable components before expanding.
6. Include loading, empty, error, disabled, focused, selected, and success states.
7. Check hierarchy, readability, contrast, responsive behavior, and touch targets.
8. Run board checks and review actual exports.
9. Hand off component specs, frame identifiers, tokens, and unresolved questions.
10. For Roblox, translate the board into ScreenGui, layout, state, and interaction specs. React + Tailwind export is not native Roblox UI code.

## Acceptance
- Board is editable.
- Tokens are consistent.
- Components have reusable variants.
- Required interaction states are represented.
- The implementation handoff is precise.
- Visual approval and runtime implementation are tracked separately.

## Do not
- Present an exported PNG as an editable board.
- Claim visual approval based only on generated markup.
- invent tool operations or export success.
