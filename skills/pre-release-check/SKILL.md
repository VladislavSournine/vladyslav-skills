---
name: pre-release-check
description: Use before any production deployment. Verifies tasks, tests, configs, docs, translations, and iOS Apple-review readiness.
---

# Pre-Release Check

**Type:** Engineer (light)

A script runs five deterministic checks; iOS projects also get an App Store review. `<plugin>` is two levels above this skill's base directory.

## Step 1: Run the checks

No `CLAUDE.md` → stop and suggest `/vladyslav:init-project`. No `docs/plans/tasks.md` → ask: create a stub or abort. A missing file never means "no open tasks".

```bash
<plugin>/scripts/pre-release-checks.sh --pwd <pwd> --plugin-root <plugin> \
    [--test-cmd "<cmd>"] [--test-timeout <seconds>]
```

Pass `--test-cmd` whenever `CLAUDE.md` documents test commands, and always for monorepos or an Xcode project outside the repo root: auto-detection only looks at the root, and bare `xcodebuild test` has no scheme. Chain suites with `&&`. The default timeout is 300 s; raise it for full iOS builds.

It writes `docs/release/pre-release-report-<date>.md` (and drafts a missing `docs/release/changelog.md`) and prints JSON: `overall`, `platform`, `needs_apple_check`, `report_file`, and `checks[]` for `tasks`, `tests`, `config`, `docs`, `translations`, each with `result`, `severity`, `evidence`.

**Blocker:** the script failed → report that. Don't redo the checks by hand and present them as equivalent.

## Step 2: Apple review (`needs_apple_check: true` only)

Apply `<plugin>/skills/pre-release-check/references/ios-apple-check.md` with the `apple-appstore-reviewer` skill. Append the outcome to the report file as a sixth check, `apple_review`.

## Step 3: Verdict

Run `superpowers:verification-before-completion`: every result must trace to output from this run, not an older report.

Print one line per check with its result and evidence (skipped checks marked skipped), then the overall verdict with a one-line reason and the report path. **The overall verdict is the worst single result; never soften it.** On FAIL, list the blockers to fix before re-running. If translations are missing, remind the user that this is the phase to add them.
