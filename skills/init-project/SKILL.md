---
name: init-project
description: Use when creating a new project, or adding Claude Code structure to an existing one. Never overwrites existing files.
---

# Init Project

**Type:** Engineer (light)

Bash scripts do the scaffolding; you ask the questions first and report after. `<plugin>` is two levels above this skill's base directory.

## Step 1: New or existing?

Run `ls -A`. Code, a language manifest, or git history → **existing** (Step 3). Empty or only `.git/` → **new** (Step 2). Anything else → show the contents and ask. Ask every question before running any script.

## Step 2: New project

Ask for the name and the mode: `minimal` (bare shell) or `interactive` (module menu). Then:

```bash
<plugin>/scripts/modules/core.sh --pwd <pwd> --plugin-root <plugin> --name <name>
```

In interactive mode, offer three multi-selects with nothing preselected, and run only what was ticked. Every module takes `--pwd <pwd> --plugin-root <plugin>`:

| Group | Options → script in `<plugin>/scripts/modules/` |
|---|---|
| Docs | prd + planning → `docs.sh` · design system → `design-system.sh` (also `--name <name>`) · architecture → `architecture.sh` |
| Backend | `docker.sh` · `postgres.sh` · `redis.sh` · `alembic.sh` · backend skeleton → `backend-skeleton.sh` |
| Agents | `architect-reviewer`, `backend-engineer`, `qa-reviewer`, `release-manager` → `agents.sh --agents "<csv>"` |

Then ask: "Які ключові фічі плануєш в цьому проекті? Розіб'ємо на MVP-фази в `ROADMAP.md`". With an answer, write and commit `ROADMAP.md`: `## Phase N: <Name>`, a one-sentence `**Done when:**` naming a shippable outcome, and `- [ ]` tasks. No answer → skip it.

## Step 3: Existing project

1. Show the stacks from `<plugin>/scripts/detect-stack.sh .` and ask what's missing (python, go, flutter, swift, kotlin, or other: label, directory, gitignore entries).
2. Ask for the domain (optional) and private mode: gitignore the AI files (`CLAUDE.md`, `.claude/`, `docs/plans/`)?
3. Run:

```bash
<plugin>/scripts/attach-project.sh --pwd <pwd> --plugin-root <plugin> \
    [--additional-stacks "python,go"] \
    [--other-stacks "label:dir:ignore1,ignore2;label2:dir2:ignore3"] \
    --domain "<domain or empty>" --private-mode <yes|no>
```

It adds only missing files and appends to `.gitignore`.

## Step 4: Report

Each script prints JSON: `status`, `files_written`, `files_skipped`, `warnings`, `error`. On `status: error`, stop, say what failed and what was already written; don't retry automatically.

**Exit criteria:** no pre-existing file changed except appended lines (`.gitignore`, and `docker-compose.yml` / `.env` from the backend modules).

Report files written, files preserved, warnings, and one next step: existing project → `/vladyslav:ingest`; new → `/vladyslav:add-feature`. Never start it automatically.
