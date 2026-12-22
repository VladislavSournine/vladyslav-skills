# Verify working directory

First step of `orchestrate`, `add-feature`, `fix-bug` and `ingest`.

1. `CLAUDE.md` must exist at the project root. If not: `orchestrate`, `add-feature` and `fix-bug` offer the bootstrap in `self-heal-shell.md`; `ingest` stops and suggests `/vladyslav:init-project`.
2. Derive the MemPalace wing with `<plugin>/scripts/derive-wing.sh` and use it for every read and write in the run.
3. Check every absolute path returned by a MemPalace search with `test -e`. A dead path marks the record `[STALE]`: report it, never act on it.

`<plugin>` is the plugin root: two levels above the calling skill's base directory.
