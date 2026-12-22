# Exit criteria and anti-gaming

## When a step needs exit criteria

Write `**Exit criteria:**` or `**Blocker:**` where a step can look finished without being finished: tests, review, security, merges, overwriting user files, memory writes. Skip them where they would only restate the instruction.

- **Exit criteria** — a state someone else could check without having watched the work.
- **Blocker** — a condition that forbids proceeding, and what to do instead.

State results, not keystrokes. Don't restate what a delegated skill already documents.

## Anti-gaming

Never acceptable, in a skill, a subagent or a repair attempt:

- deleting, skipping or `xfail`-ing a failing test
- weakening an assertion, or narrowing its inputs until it stops covering the failure
- reducing the scope given to a reviewer or security checker so a finding disappears
- adding `# noqa`, `eslint-disable`, `@ts-ignore` or an equivalent suppression
- restating a criterion more loosely so the current state satisfies it
- reporting a step as met because the remaining gap is small

If the criterion itself seems wrong, that is an escalation to the user, not a repair.
