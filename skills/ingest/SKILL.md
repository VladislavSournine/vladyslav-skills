---
name: ingest
description: Use on an existing project to scan code once and produce both architecture docs and a MemPalace seed pass.
---

# Ingest

**Type:** Architect

Two scripts scan the project; from that one scan come the architecture docs and the MemPalace records. Use it on first contact with an existing project or after a major refactor. A project fresh from `init-project` has nothing to ingest.

## Step 1: Scan

Apply `<plugin>/skills/_shared/references/verify-pwd.md`. No `CLAUDE.md` → stop and suggest `/vladyslav:init-project`. Two plausible wings → ask which.

```bash
OUT=$(mktemp -d); echo "$OUT"
<plugin>/scripts/scan-architecture.sh   --pwd . > "$OUT/arch.json" &
<plugin>/scripts/gather-seed-signals.sh --pwd . > "$OUT/signals.json" &
wait
```

`arch.json` is the code now: `stacks`, `entry_points`, `routes`, `schema_files`, `deps`, `doc_files`. `signals.json` is history: `git` (themes, `decision_commits`, `most_edited`), `manifests`, `existing_docs`, `adr_files`, `claude_md`.

**Blocker:** a script that failed, or empty `stacks` on a project that has code → investigate; don't write docs from an empty scan.

## Step 2: Check the wing

Search it for "architecture", "decision" and "stack"; ignore records whose paths no longer exist. Empty → seed fully. Already has records → **ask**: re-seed, add only new, or skip.

## Step 3: Docs and records

Independent once Step 2 is settled. Docs may go to a `sonnet` subagent; record extraction stays in the main session.

**Docs:**
- `docs/architecture/system.md` — 2–4 paragraphs specific to this codebase. If it would fit any project on the same framework, rewrite it.
- `docs/architecture/api.md` — only if routes were found: `method | path | handler file`
- `docs/architecture/db-schema.sql` — only if `schema_files` is non-empty

Merge into existing files; user-written text survives verbatim (check deletions in `git diff`). Touch no other docs. CodeGraph can enrich the narrative: `<plugin>/skills/_shared/references/codegraph.md`.

**Records**, shaped per `<plugin>/skills/_shared/references/mempalace-record.md`, about 10–20, fewer if that's all there is:
- `decision` — architecture and stack choices with rationale (unknown → `<unknown — confirm with team>`), and a pointer per ADR
- `problem` — recurring bug classes, not individual fixes
- `milestone` — releases, first commit

Skip whatever a re-scan would reveal. Run `mempalace_check_duplicate` before each write, one at a time. Relationship facts also go to `mempalace_kg_add`.

## Step 4: Verify and report

Run 3–5 searches a future session would plausibly type, without quoting the records. Rewrite any record that doesn't surface.

Add or update only this section of `CLAUDE.md`:

```markdown
## Memory

This project has been ingested into MemPalace. Wing: `<wing-name>`.
Before scanning the codebase, search the wing: `mempalace_search wing=<wing-name>`.
Last ingested: <YYYY-MM-DD>.
```

Report: wing · stacks · route and schema counts · each doc created / merged / unchanged · records by room · duplicates skipped · searches passed · anything unmet.

Next steps: `/vladyslav:add-feature`.
