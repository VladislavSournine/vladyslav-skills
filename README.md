# vladyslav-skills

Claude Code skills for project scaffolding, analysis, documentation, and release management.

## Install

```bash
git clone git@github.com:VladislavSournine/vladyslav-skills.git ~/.vladyslav-skills
```

Then install the Claude Code plugin:
```bash
claude
# Inside Claude: /plugin marketplace add VladislavSournine/vladyslav-skills
#                /plugin install vladyslav@vladyslav-marketplace
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Superpowers plugin](https://github.com/obra/superpowers) — used by `add-feature`, `fix-bug`, `pre-release-check`
- **MemPalace MCP server** (required for the 5 skills listed below) — long-term cross-session memory. Configure as an MCP server in your Claude Code setup; without it, the skills below will fail when trying to read/write memory. See [`examples/mcp-config.example.json`](examples/mcp-config.example.json) for a copy-paste config block, and [`docs/operations/dependencies.md`](docs/operations/dependencies.md) for install / update / interpreter-pinning steps.
- **Graphify** (optional, not integrated) — code knowledge-graph CLI you can run ad-hoc. See [`docs/operations/dependencies.md`](docs/operations/dependencies.md).

> **Optional global instructions:** [`examples/CLAUDE.example.md`](examples/CLAUDE.example.md) is a sanitized, shareable `~/.claude/CLAUDE.md` that pairs with this plugin (LSP-over-Grep, Minimal Change + "the ladder", Contract-First, Design System Discipline, Code Review, MemPalace usage). Copy the parts you want.

### Skills that require MemPalace 🧠

<!-- mempalace-skills:start -->
`add-feature`, `fix-bug`, `ingest`, `pre-release-check`, `qsave`
<!-- mempalace-skills:end -->

The other skills (`orchestrate`, `init-project`, `swiftui-pro`) work without MemPalace.

### Optional: CodeGraph code index

[CodeGraph](https://github.com/colbymchenry/codegraph) is an **optional** local code index (MCP server — SQLite + FTS5 + tree-sitter, MIT, 100% local, no API keys). When installed and indexed, `ingest`, `add-feature`, and `fix-bug` fetch relevant code + blast-radius in one call instead of many grep/read calls. It is **not required** — without it these skills fall back to grep/Glob/LSP with no change in behaviour, and it is independent of the (required) MemPalace server.

One-time setup — per machine, then per project:

```bash
curl -fsSL https://raw.githubusercontent.com/colbymchenry/codegraph/main/install.sh | sh
codegraph install                    # wire it into Claude Code as an MCP server
cd your-project && codegraph init    # build the local index (.codegraph/, gitignored)
```

Upgrading from ≤ v4.2.0 and seeing duplicate wings (e.g. `swift-Sudoku` vs `swift-sudoku`, or `plugin-foo` vs `foo`)? See [`docs/operations/wing-migration.md`](docs/operations/wing-migration.md) — most users only need to update the plugin.

## Skills

Start with `/vladyslav:orchestrate`; it picks the right skill. Trivial edits need none.

| Skill | Purpose |
|-------|---------|
| `/vladyslav:orchestrate` | **Entry point** — classifies a request, routes it, owns the quality mandate |
| `/vladyslav:init-project` | New project (`minimal` shell or module menu), or Claude structure for an existing one |
| `/vladyslav:ingest` | Existing project: architecture docs and MemPalace records from one scan |
| `/vladyslav:add-feature` | Full feature cycle, Manual or Auto |
| `/vladyslav:fix-bug` | Full bug-fix cycle with a regression test |
| `/vladyslav:swiftui-pro` | SwiftUI/Swift review: iOS 26, Swift 6.2, accessibility, HIG |
| `/vladyslav:pre-release-check` | Checks before a release, plus App Store review for iOS |
| `/vladyslav:qsave` | Save a decision, preference, problem or milestone to MemPalace, zero questions |

**New project:** `init-project → add-feature → pre-release-check`
**Existing project:** `init-project → ingest → add-feature`

Before editing a skill, read `skills/_shared/references/exit-criteria.md`; run `bash scripts/validate-skills.sh` after.

## Stack Support

**Backend:** `python` (default), `go`, `other`, `none`
**Frontend/Mobile:** `flutter`, `swift`, `kotlin`, `other`, `none`

All stacks: CORE (bare AI shell) is always written. Docs / backend-infra / agents are opt-in via the interactive menu. `minimal` mode = CORE only.

## Superpowers Integration

Superpowers skills used by this plugin:

| Superpowers Skill | Used In | When |
|-------------------|---------|------|
| `brainstorming` | `add-feature` | Design phase |
| `writing-plans` | `add-feature` | Planning phase |
| `executing-plans` | `add-feature` | Execution (parallel session) |
| `subagent-driven-development` | `add-feature` | Execution (this session) |
| `dispatching-parallel-agents` | `add-feature` | Parallel components |
| `using-git-worktrees` | `add-feature`, `fix-bug` | Isolated branch |
| `test-driven-development` | `fix-bug` | Regression test + fix |
| `systematic-debugging` | `fix-bug` | Diagnose root cause |
| `requesting-code-review` | `add-feature`, `fix-bug` | After implementation |
| `receiving-code-review` | `add-feature`, `fix-bug` | Process feedback |
| `finishing-a-development-branch` | `add-feature`, `fix-bug` | Merge/PR |
| `verification-before-completion` | `pre-release-check` | Confirms each result traces to output observed this run, before the verdict is printed |
