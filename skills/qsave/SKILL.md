---
name: qsave
description: Quick-save the latest decision/problem/milestone to MemPalace with zero questions — derives everything from the current conversation. Use for a fast mid-session capture, or accept it when offered at task completion.
---

# QSave

**Type:** Engineer (light)
**Requires:** MemPalace MCP server

Save one record to the project's wing without asking questions. The assistant may offer it when a task ends with something worth recording, but writes only after the user accepts.

1. **Wing.** Use the one the user named ("qsave to ops"), otherwise the output of `<plugin>/scripts/derive-wing.sh` (`<plugin>` is two levels above this skill's base directory). Ask in one line only if the directory is clearly not a project.
2. **Content.** Use what the user supplied; otherwise the single most salient item of the conversation. Room: `decision` (default), `preference`, `problem`, or `milestone`. Nothing worth saving → say so and stop; don't invent a record.
3. **Write** with `mempalace_add_drawer` (`added_by: vlad`), shaped per `<plugin>/skills/_shared/references/mempalace-record.md`. Check that paths in `[FILES]` exist. The `[WHAT]` line must make sense to someone who wasn't in this conversation.
4. **Confirm** in one line, only after a successful write: `qsaved → wing:<wing>  room:<room>  "<slug>"`

MemPalace unreachable → one-line warning, never block.
