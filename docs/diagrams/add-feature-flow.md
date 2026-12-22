# add-feature lifecycle

Режим визначає лише, де потік зупиняється на апрув. Апруви: дизайн, контракт, план, роадмап (якщо фіча багатофазна), merge у `main` і будь-який guard rail.

```mermaid
flowchart TD
    A([add-feature]):::start --> S0["Setup: CLAUDE.md, wing, mode, project docs"]
    S0 --> S1["1. Describe the feature<br/>branch / worktree"]
    S1 --> S2{{"2. Design"}}:::approval
    S2 --> S3{{"3. Contract"}}:::approval
    S3 --> S4{{"4. Roadmap, if multi-phase"}}:::approval
    S4 --> S5{{"5. Plan + file lists"}}:::approval
    S5 --> Q{Mode}
    Q -- Manual --> M["Chunks: tests + code<br/>review and stop after each"]
    M --> MG["Whole branch: gate, review,<br/>owasp-security"]
    MG --> MF["finishing-a-development-branch"]
    Q -- Auto --> L["Batch: tests agent + code agent<br/>same feature worktree, disjoint files"]
    L --> G{"Gate + review + security"}
    G -- "quality failure, max 2 repairs" --> L
    G -- "guard rail" --> STOP["STOP + ask"]:::stop
    G -- pass --> C[Commit]
    C -- next batch --> L
    C -- done --> W["Whole-branch review<br/>merge to development branch"]
    MF --> S7
    W --> S7["7. Docs, MemPalace, report"]
    S7 --> MAIN{{"Merge to main?"}}:::approval

    classDef start fill:#d0f0d0,stroke:#006600,color:#003300
    classDef approval fill:#fde7c2,stroke:#a87000,color:#5a3a00
    classDef stop fill:#ffd0d0,stroke:#aa0000,color:#660000
```
