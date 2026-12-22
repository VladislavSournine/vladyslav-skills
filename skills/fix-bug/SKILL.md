---
name: fix-bug
description: Use when fixing a bug in a production project. Full cycle: diagnose, fix, regression test, review, docs.
---

# Fix Bug

**Type:** Architect

Diagnose → regression test → fix → review → merge → docs. Runs superpowers skills via the `Skill` tool and owns the gates between them. The anti-gaming rules in `<plugin>/skills/_shared/references/exit-criteria.md` bind every repair attempt.

## Step 0: Setup

1. Apply `<plugin>/skills/_shared/references/verify-pwd.md`; no `CLAUDE.md` → `<plugin>/skills/_shared/references/self-heal-shell.md`.
2. Read what exists of `CLAUDE.md`, `docs/architecture/system.md`, `docs/architecture/api.md`, `docs/plans/tasks.md`.
3. Have a concrete symptom, with expected vs observed behaviour. "It's broken" → ask before touching code.
4. Isolate the work on `fix/<short-description>` via `superpowers:using-git-worktrees`.

## Step 1: Diagnose

Run `superpowers:systematic-debugging`. Locate code with CodeGraph (`<plugin>/skills/_shared/references/codegraph.md`) or, for a broad search, the haiku scout in `<plugin>/skills/_shared/references/orchestration-conventions.md`. The scout locates; you name the cause.

**Exit criteria:** a root cause at a `file:line`, the causal chain to the symptom, and one observation no competing hypothesis explains. "Probably" means keep looking.

## Step 2: Direct fix or plan?

Give your read, including criticality (a one-liner in auth or payments may deserve a plan), and ask: "Фіксити напряму, чи спершу короткий план?" A plan covers root cause, exact change, files, and test approach, sized to the fix. The approved file list is the scope; going beyond it needs a new approval.

## Step 3: Regression test and fix

Run `superpowers:test-driven-development`, then:

```bash
bash <plugin>/scripts/quality-gate.sh --pwd . --test-cmd "<test command>"
```

(add `--base <ref>` if the fix spans commits)

**Exit criteria:** the new test fails on the unfixed code and passes on the fixed code; the gate exits 0; the diff stays in scope.
**Blocker:** a test that passes on unfixed code doesn't reproduce the bug. A fix at the symptom site instead of the root cause → back to Step 1.

## Step 4: Review and security

On the complete fix diff: `superpowers:requesting-code-review` (handle feedback with `superpowers:receiving-code-review`) and `owasp-security` (fallback: `Agent(subagent_type: "pr-review-toolkit:silent-failure-hunter", model: "opus")`).

**Blocker:** an unresolved HIGH finding the user hasn't accepted; injection risk, secrets, missing authZ on a mutation, or a silent catch. Fix the cause and re-run on the same range.

## Step 5: Merge, record, report

1. `superpowers:finishing-a-development-branch`. PRs target `develop`.
2. Update, naming anything skipped and why: `docs/product/user-stories.md`, `docs/testing/manual-qa.md` (a check for this bug), `docs/plans/tasks.md`.
3. MemPalace `problem` record, after `mempalace_check_duplicate`:

   ```
   [WHAT] баг <опис>
   [ROOT CAUSE] <причина>
   [FIX] <що змінено>
   [FILES] <список>
   [REGRESSION TEST] <файл::тест>
   [DATE] <today>
   ```

Report: bug · root cause · fix · regression test · review and security dispositions · where it was merged · docs updated · anything unmet. A partial fix is reported as partial.

Next steps: `/vladyslav:pre-release-check` before shipping.
