# Skills ecosystem

8 skills. Render natively on GitHub.

```mermaid
flowchart LR
    O[orchestrate] --> B1[add-feature]
    O --> B2[fix-bug]
    O --> S1[init-project]
    O --> S2[ingest]
    O --> R[pre-release-check]
    B1 --> SW[swiftui-pro]
    Q[qsave]
```

- **orchestrate** — точка входу, маршрутизує решту
- **init-project, ingest** — старт нового або підхоплення існуючого проекту
- **add-feature, fix-bug, swiftui-pro** — лайфцикл фічі / багфіксу та iOS-ревю
- **pre-release-check** — фінальна перевірка перед релізом
- **qsave** — запис рішення в MemPalace
