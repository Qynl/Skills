# Mission Mode Recipes

Mission mode is designed for goals with observable finish lines. It is not a magic quality switch and should not be used to judge subjective visual taste by itself.

## How it works

The documented flow uses `/mission`. After the agent's turn ends with nothing queued, a judge model in a fresh context decides whether to continue or stop. The judge sees the transcript and tool names, not the underlying file contents, and does not edit files or run commands. It may write the next prompt or choose a loaded skill.

Consequences:
- The agent must state exact evidence in its final turn.
- The judge cannot independently inspect a diff or test output that the agent never surfaced.
- Vague "done" messages can cause premature stopping.
- If a turn ends with an error, Mission stops rather than retrying automatically.
- The documented effort setting is 1–5, with a rough time target; it is guidance, not a guarantee.

## Good mission goals

Use a goal with:
1. Deliverable.
2. Scope.
3. Observable acceptance criteria.
4. Required checks.
5. Explicit exclusions.
6. Stop condition for user decisions or missing permissions.

Example:
```text
/mission
Implement the inventory save/load reliability fix in this project.

Done means:
- Existing profiles are never overwritten after a failed load.
- Retry behavior is bounded and observable.
- Unit/integration tests cover successful load, failed load, retry, and recovery.
- All relevant tests pass.
- The final diff is reviewed and project state is updated.

Do not touch production player data or deploy. Stop and ask if a destructive migration is required.
```

## Poor mission goals

Avoid:
- "Make the whole game amazing."
- "Keep improving until perfect."
- "Use every subagent and tool."
- "Make it 100x better."

These have no objective finish line and may continue too long or stop for the wrong reason.

## Roblox mission templates

### Feature implementation
```text
/mission
Build [feature] for [player-visible outcome].

Acceptance:
- [observable behavior]
- [edge case]
- [server/client ownership requirement]
- [UI feedback state]
- [test proving behavior]

Run available checks, repair failures, review the final diff, update project state, and report any NOT VERIFIED runtime checks. Do not publish.
```

### Test hardening
```text
/mission
Increase reliable test coverage for [system].

Acceptance:
- Critical happy paths and failure paths have tests.
- Tests fail when the known regression is reintroduced.
- Relevant suite passes.
- No tests are weakened or skipped to manufacture a pass.
- Test evidence is recorded.
```

### Build and release preparation
```text
/mission
Prepare a release candidate for [version].

Acceptance:
- Reproducible build completes.
- Required static and automated tests pass.
- Asset manifest and version metadata are consistent.
- Known issues and unverified checks are documented.
- Rollback instructions exist.

Do not publish, spend, or change production data.
```

## When not to use Mission

- Exploratory ideation.
- Open-ended visual polish.
- Tasks where the user must approve each design choice.
- Work that depends on a credential or external approval.
- A broken environment where the next turn will error until a human fixes it.

Use normal Build/Plan conversation for subjective exploration. Use Mission for measurable completion.

## Mission handoff format

Every turn should explicitly report:
- Work completed this turn.
- Files changed.
- Commands/tools run and exact outcomes.
- Tests passed, failed, or not run.
- Remaining acceptance criteria.
- Exact blocker, if any.
- Next action.

Do not rely on the judge to infer progress from vague prose.
