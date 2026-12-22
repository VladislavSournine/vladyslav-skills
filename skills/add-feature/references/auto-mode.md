# Add Feature — Auto Mode

Replaces the Manual half of `SKILL.md` Step 6. Auto removes the stops, never the checks.

## Guard rails — stop and ask

- More than 2 files touched outside the plan (1–2 → note in the report)
- Any read-only reference file modified
- The contract changed during execution
- An agent reports `SCOPE EXPANSION REQUIRED`
- A quality failure still red after 2 repair attempts

The first four are scope questions: escalate immediately, never self-repair, including when one appears during a repair.

## For each batch

**1. Implement.** Split the task's file list into tests and implementation, no path on both. Dispatch two agents in one message, `subagent_type: "general-purpose"`, `model: "sonnet"`: A writes the tests, B the implementation. Both work directly in the feature worktree. Do **not** pass `isolation: "worktree"`: their changes would land in separate checkouts the gate never sees. Independent tasks may run together if their file lists don't overlap.

Each prompt carries the contract, the design, the task, and:

> You may only create or modify: `<this agent's files>`. If you need another file, stop and report `SCOPE EXPANSION REQUIRED: <path> — <reason>`. Never modify the contract `<path>`. Don't run the full suite or commit; the other half may not exist yet.

**2. Gate.** Write the batch's file list (plus the contract and its `.sha256`) to a temp file, and read-only globs to another:

```bash
bash <plugin>/scripts/quality-gate.sh --pwd <feature worktree> --test-cmd "<test command>" \
  --plan-list <plan file> --contract <contract path> --readonly-globs <globs file>
```

`hygiene`, `secrets`, `tests` are quality checks; `scope` maps to the guard rails.

**3. Review.** Stage only the plan's files, then on the staged diff:
- `Agent(subagent_type: "pr-review-toolkit:code-reviewer", model: "opus")` — bugs, silent failures, convention violations; high confidence only
- `owasp-security` (fallback: `Agent(subagent_type: "pr-review-toolkit:silent-failure-hunter", model: "opus")`)
- `vladyslav:swiftui-pro` if Swift files changed

**4. Repair, at most twice.** For a quality failure, a HIGH finding or a security finding: dispatch a `sonnet` agent with the failure verbatim, the contract and the same file list. Then re-run the gate and the check that failed. The test itself looks wrong → escalate, don't change it. After the second failure, report the original failure, each attempt's diff, and ask: fix and retry / reopen plan / abort.

**5. Commit** once everything is green on exactly the staged code, and every task has its tests.

## Finish

1. One `opus` review of the whole branch against the development branch for cross-commit problems: inconsistencies, partial refactors, dead code. Fix, re-run the gate.
2. Merge into the development branch with a merge commit, unless the project's `CLAUDE.md` says otherwise. No approval needed.
3. Do **not** merge to `main`. After the report, ask: "Merge to main now? (yes / not yet / never on auto)". "Never" → save it as a preference for this project.
