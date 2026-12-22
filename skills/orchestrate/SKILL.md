---
name: orchestrate
description: Use as the entry point for any non-trivial code task. Classifies the request, routes it to the right skill, owns the quality mandate.
---

# Orchestrate

**Type:** Architect

Classify the request, announce the route, delegate. This skill implements no pipeline of its own.

`<plugin>` in every skill here means the plugin root: two levels above the skill's base directory.

## 1. Verify the directory

Apply `<plugin>/skills/_shared/references/verify-pwd.md`. No `CLAUDE.md` → offer the bootstrap in `<plugin>/skills/_shared/references/self-heal-shell.md`; stop only if the user declines. A new project skips this step.

## 2. Classify and announce

| Signal | Route |
|---|---|
| "doesn't work", traceback, regression, failing test, "не працює" | `vladyslav:fix-bug` |
| "add", "make", new behaviour, "додай", "зроби" | `vladyslav:add-feature` |
| existing project with no `docs/architecture/` | suggest `vladyslav:ingest`, then classify again |
| new project, or existing code with no Claude structure | `vladyslav:init-project` |
| preparing a release, pre-deploy verification | `vladyslav:pre-release-check` |
| UI/visual work | Design System Discipline rule in `~/.claude/CLAUDE.md`, then `add-feature` / `fix-bug` |
| typo, version bump, one-liner, git operation, question about code | **no skill — act inline** |

Announce in one line before dispatching: `Route: fix-bug — reads as a regression in the auth middleware. Override?` Continue without waiting. Torn between trivial and `fix-bug` → ask in one line.

## 3. Set autonomy (`add-feature` only)

Ask once: "Manual or Auto?" — unless the user already said. Pass the answer down; `add-feature` must not ask again. Other routes have no mode.

## 4. Delegate

Invoke the route via the `Skill` tool. Dispatch and model rules: `<plugin>/skills/_shared/references/orchestration-conventions.md`.

## Quality mandate

Autonomy never waives these. The routed skill owns each one; check that none was silently skipped:

| Must be true at the end | Evidence |
|---|---|
| Tests written alongside the implementation | a green run, tests in the same commits as the code |
| Code reviewed before merge | findings, each with a disposition |
| Security check ran on the full diff | checker output and the diff range |
| Docs updated | committed paths |
| Approval gates answered by the user | their answers |

Anything missing is stated in the summary. A reported gap is normal; a hidden one is a defect.

## Limits

- `Workflow` needs the user's explicit opt-in; ask once if more than four independent items need fan-out.
- Scope expansion is always the user's decision.
