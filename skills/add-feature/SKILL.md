---
name: add-feature
description: Use when adding a feature to a production project. Full cycle: brainstorm, plan, implement, docs.
---

# Add Feature

**Type:** Architect

Idea → design → contract → plan → implementation → docs. Runs superpowers skills via the `Skill` tool and owns the gates between them. The anti-gaming rules in `<plugin>/skills/_shared/references/exit-criteria.md` bind every subagent and repair attempt.

## Step 0: Setup

1. Apply `<plugin>/skills/_shared/references/verify-pwd.md`; no `CLAUDE.md` → `<plugin>/skills/_shared/references/self-heal-shell.md`.
2. Mode, unless `orchestrate` or the user already gave one: **Manual** (stop after every phase) or **Auto** (after the plan is approved, run through merge to the development branch, stopping only on a guard rail). Never default to Auto silently.
3. Read what exists of `CLAUDE.md`, `docs/architecture/system.md`, `docs/architecture/api.md`, `docs/product/prd.md`, `docs/plans/tasks.md`. No `docs/architecture/` → suggest `/vladyslav:ingest`.

Explore code with CodeGraph when available: `<plugin>/skills/_shared/references/codegraph.md`.

## Step 1: Describe the feature

State it as something a user can do afterwards ("users can reset their password by email"), not as an implementation. If the request doesn't allow that, ask.

Then isolate the work: `superpowers:using-git-worktrees`, or a plain `feature/<name>` branch if the project doesn't use worktrees.

## Step 2: Design — user approves

Look for `docs/roadmap/<slug>.md` or a `ROADMAP.md` with matching unchecked items. If found, ask: "Знайшов роадмап `<slug>`. Продовжуємо з наступної незакінченої фази?" Yes → that phase is the scope; skip brainstorming.

Otherwise run `superpowers:brainstorming`. Stop when the design is approved and return here for the contract — do not let it continue into planning.

## Step 3: Contract — user approves

3–10 lines: types / signatures / schema · one input-output example · error and edge cases. Save it in the design doc or `docs/plans/<feature>-contract.md` and read it out in full. A contract with no error cases is incomplete.

Auto mode: put the contract in its own file and record its baseline — `shasum -a 256 <contract> | awk '{print $1}' > <contract>.sha256`. The gate compares against it. Delete the `.sha256` after the last batch.

## Step 4: Roadmap, if multi-phase

When the design has ≥3 distinct subsystems, ≥5 major tasks, or the user talks in phases, ask whether to split it. If yes, write `docs/roadmap/<slug>.md` (exists → ask: overwrite or `-v2`), commit it, and plan Phase 1 only:

```markdown
# Roadmap: <Feature Name>

> Created: YYYY-MM-DD

## Phase 1: <Name>
**Done when:** <one sentence naming an outcome, not the task list>

- [ ] Task 1
```

## Step 5: Plan — user approves

Run `superpowers:writing-plans` with the contract and design. Every task names its contract piece, its tests, and the files it creates or modifies. Show three lists: files created · files modified · read-only reference. They are the scope baseline; send back a task with no tests or no file list.

In Auto mode, commit the design, contract and plan before the first batch (not the `.sha256`); left uncommitted, they count as files outside the plan.

The user already chose the mode, so skip the execution choice `writing-plans` offers at the end.

## Step 6: Implement, review, merge

**Auto:** follow `<plugin>/skills/add-feature/references/auto-mode.md`, then go to Step 7.

**Manual:**

1. Execute with `superpowers:subagent-driven-development` (default), `superpowers:dispatching-parallel-agents` for independent chunks, or `superpowers:executing-plans`. Tests and code go together, both derived from the contract.
2. After each chunk: `Agent(subagent_type: "pr-review-toolkit:code-reviewer", model: "opus")` on that chunk. Resolve HIGH findings before the next chunk, then stop for the user. A file outside the plan's lists, or a changed read-only file → stop and ask.
3. When all chunks are done, on the whole branch:
   - `bash <plugin>/scripts/quality-gate.sh --pwd . --base $(git merge-base HEAD <dev-branch>) --test-cmd "<test command>"` exits 0
   - `superpowers:requesting-code-review`, handling feedback with `superpowers:receiving-code-review`
   - `owasp-security` on the branch diff
   - Swift files changed → `vladyslav:swiftui-pro`
4. `superpowers:finishing-a-development-branch`. PRs target `develop`.

**Blocker:** a red gate, or an unresolved HIGH or security finding the user hasn't accepted. Never merge to `main` without an explicit yes.

## Step 7: Record and report

Update, naming anything skipped and why: the roadmap checkboxes (phase done → `**Status: Complete ✓**`), `docs/product/user-stories.md`, `docs/architecture/api.md` if endpoints changed, `docs/plans/tasks.md`, and a MemPalace `decision` record (`<plugin>/skills/_shared/references/mempalace-record.md`; `mempalace_check_duplicate` first).

Report: feature and mode · key design decisions · files touched vs planned · tests and their result · review and security findings with dispositions · guard rails hit · where it was merged · docs updated · anything unmet. Don't add translations yet.

Next steps: `/vladyslav:pre-release-check` before shipping.
