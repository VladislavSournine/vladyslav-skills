# Self-heal: no CLAUDE.md

Used by `orchestrate`, `add-feature` and `fix-bug` when `verify-pwd.md` finds no `CLAUDE.md`. Each step needs its own yes.

1. Ask: "AI-оболонки в цьому проєкті нема. Збудувати зараз, щоб продовжити? (y/n)"
   - **No** → stop; suggest `/vladyslav:init-project`.
   - **Yes** → run the scaffolder. `status: error` → report it and stop.

     ```bash
     <plugin>/scripts/attach-project.sh --pwd . --plugin-root <plugin> --domain "" --private-mode no
     ```

2. Ask: "Наповнити доки + карту коду через ingest? Сканує код і сіє MemPalace — кілька хвилин. (y/n)" Yes → run `vladyslav:ingest`, then return to the calling skill.
3. Only if the `codegraph` CLI is installed, ask: "Побудувати CodeGraph-індекс коду (`codegraph init`)? (y/n)"
