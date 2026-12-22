# fix-bug lifecycle

```mermaid
flowchart TD
    A([fix-bug]):::start --> S0["Setup: CLAUDE.md, wing, docs, symptom<br/>fix/ branch or worktree"]
    S0 --> S1["1. Diagnose<br/>systematic-debugging<br/>root cause at file:line"]
    S1 --> S2{{"2. Direct fix or plan?"}}:::approval
    S2 --> S3["3. Regression test fails first,<br/>then minimal fix<br/>quality-gate.sh green"]
    S3 --> S4["4. Code review + owasp-security<br/>on the full diff"]
    S4 -- findings --> S3
    S4 -- clean --> S5["5. Merge / PR to develop<br/>docs, MemPalace, report"]
    S5 --> END([Done]):::start

    classDef start fill:#d0f0d0,stroke:#006600,color:#003300
    classDef approval fill:#fde7c2,stroke:#a87000,color:#5a3a00
```
