# Orchestration conventions

How skills dispatch work. If this conflicts with the project `CLAUDE.md`, `CLAUDE.md` wins.

## Mechanism — the smallest that fits

- **Inline** — one pass of reasoning or a short utility.
- **`Skill`** — delegating to another skill.
- **`Agent`** — a self-contained task, or 2–4 independent ones sent in a single message. Always set `model`.
- **`Workflow`** — more than four independent items or real multi-stage work. Only with the user's opt-in.

## Model

| Model | Use for |
|---|---|
| `opus` | judgment: design, planning, debugging, code and security review. Default when unsure |
| `sonnet` | execution from settled inputs: code and tests against an approved plan, docs from a scan |
| `haiku` | locating things; no judgment |

**Haiku scout**, for broad searches that would flood the main context:

```
Agent(subagent_type: "Explore", model: "haiku", prompt: "<what to find>. Return ONLY a list: `file:line — one-line purpose`. No file contents, no conclusions.")
```

Skip it when a few known files or one symbol lookup would do.

## Keep serial

- anything behind a user approval gate
- MemPalace writes (each needs its own duplicate check first; searches may run in parallel)
- writes to the same file
- a stage that needs another stage's output

Dispatch never relaxes the rules: a subagent still gets the contract, its file list and the anti-gaming rules, and never overwrites user-written sections.
