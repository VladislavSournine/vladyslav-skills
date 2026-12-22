# System Architecture

## Skill Taxonomy

The plugin uses three Engineer/Architect patterns. Picking the right one for a new skill is the most important design decision:

### Architect
- **Where it runs:** Interactive in Opus main session, top to bottom.
- **When to use:** The skill makes semantic decisions on existing code, composes narratives, synthesises across multiple inputs, or coordinates parallel subagent dispatches.
- **Examples:** `orchestrate`, `add-feature`, `fix-bug`, `ingest`, `swiftui-pro`.

> **`orchestrate` is the routing layer, not a pipeline.** It sits above the other skills: it classifies a raw request, announces the chosen route, and delegates via the `Skill` tool. It implements no pipeline of its own and contains no `Agent(` dispatch — which is why the Architect `model=` rule has nothing to check in it. Trivial work is routed to "no skill, act inline" on purpose; wrapping a one-line edit in a full pipeline would violate the ladder rule in `~/.claude/CLAUDE.md`. Activation is a short trigger in the user's global `CLAUDE.md`, keeping the logic versioned here rather than in an untested instructions file.
- **Internal dispatch:** Allowed via `Agent(..., model="sonnet")` for executor work (write tests / write impl) or `Agent(..., model="opus")` for judgment (design, deep analysis, code review, security checks). When used, the dispatch is explicit and per-step — not a wholesale subagent that owns the whole skill body.

### Engineer (light) — bash-driven
- **Where it runs:** Pre-flight Q&A in Opus main, then a bash script does the work, then a summary is rendered.
- **When to use:** The skill's body is fundamentally deterministic — `mkdir`, `cp`, `sed`, `git init`, grep, file detection, JSON shaping. No LLM thinking is required for the mechanical part.
- **Examples:** `init-project` (new project: `scripts/modules/*`; existing project: `attach-project.sh`), `pre-release-check` (calls `pre-release-checks.sh`).
- **Performance impact:** Eliminates ~8 minutes and ~40k tokens per invocation versus the v2.x Heavy Engineer pattern, because the scaffold step is now a 1-second bash run instead of a Sonnet subagent grinding through file writes.

### Engineer (light) — Opus inline
- **Where it runs:** Pre-flight Q&A + LLM-driven generation, all in Opus main, with no Sonnet subagent dispatch.
- **When to use:** The skill needs LLM for content generation (translating code/PRD into product-language stories, test plans, READMEs) but the generation is one synthesis pass over known inputs to known output paths — no orchestration, no allowlist enforcement, no YAML return contract.
- **Examples:** `qsave`.

### Heavy Engineer (deprecated)
Pre-flight Q&A in Opus main + Sonnet subagent dispatch for the body + YAML return contract + allowlist enforcement.

This pattern existed through v2.3.x. **As of v3.1.0, no skill in the plugin uses it.** v4.6.0 deleted the contract artifacts (`subagent-preamble.md`, `yaml-return.md`, `present-summary.md`, `scripts/parse-yaml-return.sh`) after two major versions with no consumer — git history preserves them if the pattern ever returns.

## Skill Layout

Each skill lives at `skills/<name>/`. Two layouts are in use:

### Flat layout

Default for short skills (≤ ~250 lines):

```
skills/<name>/
  SKILL.md
```

### Modular layout

For skills with stack/variant-specific instructions that should load on demand:

```
skills/<name>/
  SKILL.md            # thin orchestrator
  references/         # variant-specific fragments (loaded only when relevant)
    <variant>.md      # e.g. auto-mode.md, ios-apple-check.md, discover-section.md
  assets/             # file templates copied verbatim into projects
```

Currently in modular layout: `init-project`, `add-feature`, `pre-release-check`. The shared `_shared/references/` directory hosts cross-skill references.

Templates shared across multiple skills stay at the repo-root `templates/` (currently only `templates/DesignSystem.md`, written by the `init-project` design-system module).

## Shared references (`skills/_shared/references/`)

Six cross-skill references, all with active consumers — `check_orphan_references` in `validate-skills.sh` fails the build if any loses its last one. (The three Heavy-Engineer contract references — `subagent-preamble.md`, `yaml-return.md`, `present-summary.md` — were removed in v4.6.0 after two major versions with no consumer.)

| Reference | Active in | Purpose |
|---|---|---|
| `exit-criteria.md` | `add-feature`, `fix-bug` | When a step needs `**Exit criteria:**` / `**Blocker:**` (only where it can look done without being done), plus the Anti-gaming list binding every subagent and repair attempt. |
| `mempalace-record.md` | MemPalace-writing skills | Required record shape: `[WHAT] [WHY] [FILES] [DATE]` plus room-type rules and wing canonicalisation. |
| `self-heal-shell.md` | 3 skills (`orchestrate`, `add-feature`, `fix-bug`) | Inline bootstrap offered when `CLAUDE.md` is missing, so a Step 0 check does not dead-end the run. |
| `codegraph.md` | 3 skills (`ingest`, `add-feature`, `fix-bug`) | Optional code-index accelerator: detection and usage contract, with grep/LSP fallback. Never a hard dependency. |
| `verify-pwd.md` | 4 skills (`orchestrate`, `add-feature`, `fix-bug`, `ingest`) | Setup contract: `CLAUDE.md` presence check + canonical wing derivation. Skills reference this instead of inlining the 11-22-line block. |
| `orchestration-conventions.md` | `orchestrate`, `fix-bug` | Dispatch contract: `Skill` vs `Agent` vs `Workflow`, model tiers (`opus`/`sonnet`/`haiku`), and what is / is not safe to parallelize. Skills point here instead of repeating it inline. |

## Helper Scripts (`scripts/`)

Fifteen POSIX-portable bash helpers (macOS + Linux, no python/node dependency). Each has a one-line synopsis at the top of its file. Skills consume their JSON output rather than re-implementing the same `find` / `grep` / `awk` in instructions.

| Script | Used by | Purpose |
|---|---|---|
| `detect-stack.sh` | `init-project`, `scan-architecture`, `pre-release-checks` | Probes pwd → JSON `{ios, swift, flutter, kotlin, android, python, go, node, web, backend, plugin, ui, docker}` |
| `derive-wing.sh` | (callable by any skill — `_shared/mempalace-record.md` documents the algorithm) | Canonical MemPalace wing name (case-preserving basename, hyphens for whitespace/underscores/dots). Eliminates case-mismatch bugs. |
| `write-stub.sh` | `attach-project.sh` | Idempotent placeholder Markdown writer: `# Title\n\n*to be filled*\n` |
| `init-git-repo.sh` | none (legacy — `core.sh` inlines `git init`) | Idempotent `git init` + initial commit; safe to call on existing repos. |
| `grep-replace-me.sh` | `pre-release-checks` | Quote-safe placeholder grep with consistent excludes. |
| `section-status.sh` | none (legacy — `discover` was removed in v5.0.0) | Scans `start-project.md` for filled vs pending sections. |
| `changelog-from-git.sh` | `pre-release-checks` | Drafts a Markdown CHANGELOG section from `git log` (human edits before commit). |
| `check-plan-scope.sh` | `quality-gate.sh` (scope check delegate) | Verifies the diff stays within the approved plan (files, contract hash, read-only globs). |
| `quality-gate.sh` (v4.6.0) | `add-feature` (both modes), `fix-bug` | Per-task "done" gate: tests + diff hygiene (conflict markers, placeholders, debugger leftovers) + secret shapes + optional plan scope → JSON; exit code is the gate. Tested by `test-quality-gate.sh`. |
| `validate-skills.sh` | run directly before committing | Static validator: frontmatter, cross-references, Architect `model=`, orphan references, README↔MemPalace sync. Tested by `test-validate-skills.sh`. |
| `scripts/modules/core.sh` + `scripts/modules/*.sh` | `init-project` | Modular adaptive scaffolder. `core.sh` always writes the bare AI shell (CLAUDE.md, .claude/settings.json, .gitignore, .remember/). Optional modules (docs, backend-infra, agents, etc.) run only when selected via the interactive menu. |
| `attach-project.sh` (v3.1.0) | `init-project`, `self-heal-shell.md` | Auto-detect stack + skip-if-exists scaffolder for existing projects. |
| `pre-release-checks.sh` (v3.1.0) | `pre-release-check` | Runs 5 cross-platform release checks (tasks, tests, config, docs, translations) → JSON. |
| `scan-architecture.sh` (v3.2.0) | `ingest` | Stack + entry points + routes (FastAPI/Flask/Express/Go stdlib) + schemas + deps → JSON. |
| `gather-seed-signals.sh` (v3.3.0) | `ingest` | Git signals (themes, decision commits, most-edited files) + package manifests + existing docs + ADR paths + CLAUDE.md presence → JSON. Companion to `scan-architecture.sh` for the `ingest` skill. |

## Lifecycle Hooks

Three Claude Code lifecycle hooks registered in `.claude/settings.json`. Hook scripts live in `.claude/hooks/` and must be portable bash (no python/node — `python3` on macOS without Xcode license fails silently).

| Hook | Script | Purpose | Failure mode |
|------|--------|---------|--------------|
| `SessionStart` | `session-start.sh` | One-line stdout reminder of the MemPalace wing for this project. Always exits 0. | Never blocks. |
| `PostToolUse` (matcher: `Edit\|Write\|MultiEdit`) | `lint-skill-frontmatter.sh` | Validates SKILL.md frontmatter (`name`, `description`, `Type:`) on every edit to `skills/**/SKILL.md`. | Exits 2 with stderr message — model corrects the edit. |
| `Stop` | `check-docs-sync.sh` | Before Claude stops a turn, blocks if plugin internals changed without matching doc updates. Loop-safe via `stop_hook_active`. | Exits 2 with reminder; model continues working. |

Hook scripts must be (a) idempotent, (b) under ~200 ms, (c) failing closed only when the failure is meaningful.

## Skill loading

Skills ship without `commands/` wrappers. A plugin skill is slash-invocable as `/vladyslav:<name>` by itself, and the `Skill` tool delivers its body and base directory directly. Before v7.0.0 every skill had a same-named command that told the model to find and read `SKILL.md`, a workaround for Claude Code 2.1.138. While it existed, the `Skill` tool loaded the wrapper instead of the skill, costing an extra lookup on every call.

`<plugin>` in a skill body means the plugin root, two levels above the skill's base directory.

There is no compaction-state skill: Claude Code summarises the task itself when it compacts.
