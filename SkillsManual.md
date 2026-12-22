# Skills Manual

Короткий гайд: що робить кожен скіл і коли його викликати. Встановлення та залежності — у [README.md](README.md), будова плагіна — у [docs/architecture/system.md](docs/architecture/system.md).

## Скіли

Якщо не знаєш, який потрібен, — `/vladyslav:orchestrate`. Дрібні правки робляться без скіла.

| Скіл | Коли |
|---|---|
| `orchestrate` | Точка входу: класифікує запит і передає в потрібний скіл |
| `init-project` | Новий проект з нуля або Claude-структура для існуючого; наявні файли не перезаписує |
| `ingest` 🧠 | Існуючий проект: архітектурні доки + записи в MemPalace за один прохід |
| `add-feature` 🧠 | Нова фіча: дизайн → контракт → план → код і тести → ревю → merge → доки |
| `fix-bug` 🧠 | Баг: діагностика → регресійний тест → фікс → ревю → merge → доки |
| `swiftui-pro` | Ревю SwiftUI/Swift; `add-feature` викликає його сам, якщо змінені Swift-файли |
| `pre-release-check` 🧠 | Перед релізом: задачі, тести, конфіги, доки, переклади, для iOS — App Store review |
| `qsave` 🧠 | Записати рішення, проблему, вподобання чи milestone без питань (`qsave to ops: ...`) |

🧠 — потрібен MemPalace MCP server.

Документацію (README, user stories, test plan) просто попроси звичайним запитом. Стан задачі при компресії контексту Claude Code зберігає сам.

## Manual чи Auto в `add-feature`

- **Manual** — зупинка після кожної фази. Для нетипових або ризикових фіч.
- **Auto** — після апруву плану все йде без зупинок до merge у development-гілку.

Апрув завжди за тобою: дизайн, контракт, план, роадмап, merge в `main`. Auto також зупиняється, якщо зачеплено понад 2 файли поза планом, змінено read-only файл чи контракт, або gate не пройшов після двох спроб ремонту.

## Робочі сценарії

- **Новий проект:** `init-project → add-feature → pre-release-check`
- **Існуючий проект:** `init-project → ingest → add-feature`

### Сценарій E: Рефакторинг (без зміни поведінки)

Рефакторинг — особливий випадок: **тести мають бути НАПИСАНІ ДО початку**, щоб підтвердити що поведінка не змінилась. Blast Radius Rule тут критичний — легко почати з "одного класу" і закінчити переписаним модулем.

```
cd ~/Project
/superpowers:using-git-worktrees     # ізольована гілка refactor/<scope>
mempalace_search wing=<project>      # перевірити чи є попередні рішення по цьому коду
/superpowers:brainstorming           # ЧИ потрібен рефакторинг? Що конкретно болить?
# якщо тести відсутні — спочатку попроси написати characterization tests
/superpowers:test-driven-development # покриття того що буде рефакториться
/superpowers:writing-plans           # atomic кроки, кожен залишає код working
/superpowers:dispatching-parallel-agents  # якщо кроки незалежні
/pr-review-toolkit:code-simplifier   # для cleanup після рефакторингу
/superpowers:requesting-code-review  # обов'язково, рефакторинг = високий ризик регресій
/superpowers:finishing-a-development-branch
```

**Ключові правила для рефакторингу:**
- **Ніколи не міксуй рефакторинг з новою поведінкою** — окремі коміти / окремі PR.
- **Тести мають проходити після кожного коміту** — rollback point на кожному кроці.
- **Blast Radius** — якщо "один клас" перетворюється в "переписування модуля", STOP і спитай чи це все ще виправдано.
- **Записати рішення в MemPalace ПІСЛЯ** — майбутні сесії мають знати чому було зроблено саме так.

### Сценарій F: Міграція бази даних

Міграція бази — найвищий ризик в будь-якому workflow: незворотні зміни, downtime, цілісність даних. Contract-First тут обов'язковий — схема це контракт.

```
cd ~/Project
/superpowers:using-git-worktrees     # ізоляція гілки migration/<description>
mempalace_search wing=<project>      # попередні міграції, gotchas, rollback patterns
/superpowers:brainstorming           # схема + стратегія (online/offline, backfill, shadow writes)
# Contract-First: write the schema change as explicit contract
/superpowers:writing-plans           # має включати rollback plan і data validation step
/superpowers:test-driven-development # міграційні тести: up, down, data integrity, concurrent writes
/vladyslav:add-feature               # якщо міграція пов'язана з новою фічею
/owasp-security                      # перевірка на injection в нових queries
/pr-review-toolkit:code-reviewer     # code review з фокусом на data safety
/vladyslav:pre-release-check         # ОБОВ'ЯЗКОВО перед релізом міграцій
/superpowers:finishing-a-development-branch
```

**Ключові правила для міграцій:**
- **Zero-downtime за замовчуванням** — експансивні зміни (додати колонку nullable, backfill, зробити not-null) замість руйнівних.
- **Завжди writable rollback** — `down` міграція має бути перевірена на реальних даних, не тільки на schema.
- **Shadow writes / dual-read** для критичних змін — міграція даних через період "обидві колонки живі".
- **Тести на concurrent writes** — міграція під навантаженням ≠ міграція на dev.
- **Backup перед запуском** — очевидно, але записати в плані явно.
- **Записати повний migration record в MemPalace** як `problem` + `decision`: що мігрували, чому такий підхід, які виникли gotchas, скільки займе rollback.

---

## Довідка по зовнішніх бібліотеках (LSP / Context7 / WebFetch)

Три різних джерела знань — кожне вирішує свою задачу. Використовую **перший ліворуч що відповідає питанню**:

| Задача | Інструмент | Чому саме цей |
|---|---|---|
| Де визначена функція/клас/символ у **моєму** коді? | **LSP** (`getDefinition`) | Миттєво, точно, без текстового шуму |
| Хто викликає цю функцію? | **LSP** (`getReferences`) | Розуміє scope, не матчить рядки і коментарі |
| Який тип/сигнатура? | **LSP** (`getHover`) | Повна type info, дешево по токенах |
| Є компіл-помилки? | **LSP** (`getDiagnostics`) | Без запуску білда |
| Як правильно викликати функцію з **зовнішньої** бібліотеки (React, SwiftUI, FastAPI, Ktor)? | **Context7** | Актуальна документація навіть якщо моє training data застаріло |
| Який синтаксис в конкретній версії (Prisma 6, AI SDK v6, Vercel config)? | **Context7** | Version-специфічний контент |
| Apple DocC / Human Interface Guidelines / WWDC tutorials | **WebFetch** на `developer.apple.com/...` | Context7 тонкий по цьому контенту |
| Android developer guides (Material 3, Jetpack best practices) | **WebFetch** на `developer.android.com/...` | Те саме — бібліотечні API в Context7 є, довгі гайди частково |
| Рішення які я вже приймав в цьому проекті | **MemPalace** (`mempalace_search wing=<project>`) | Внутрішня пам'ять, не зовнішні доки |
| Загальні блоги, StackOverflow, обговорення | **WebSearch** | Остання лінія — коли решта не допомагає |

**LSP встановлено для:** Swift, Python, TypeScript/JavaScript, Kotlin, Lua. Для інших мов (Dart, Shell) — Grep.

**Context7 вже увімкнений** (`context7@claude-plugins-official`) — працює через MCP tools `resolve-library-id` + `query-docs`. Не плутай з vladyslav-скілами.

**Правило бренда:** якщо я збираюсь Grep по всій репі щоб "зрозуміти як працює X" — STOP. Якщо X — мій код → LSP. Якщо X — зовнішня бібліотека → Context7. Якщо X — рішення минулого → MemPalace.

---

## Зовнішні джерела

- `swiftui-pro` — на основі [twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) (MIT)
- `swiftui-pro/references/ios-hig.md` — на основі [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills) (MIT)

### Android Agent Skills (defer до появи Android проекту)

**Джерело:** [krutikJain/android-agent-skills](https://github.com/krutikJain/android-agent-skills) (MIT)
**Статус:** задокументовано, не інтегровано — немає Android проектів

34 скіли для Android/Compose розробки:

| Категорія | Скіли |
|---|---|
| Compose | compose-foundations, compose-state-effects, compose-performance, compose-accessibility, compose-xml-interoperability |
| Архітектура | architecture-clean, state-management, modularization, navigation-deeplinks |
| DI & Storage | di-hilt, room-database, local-persistence-datastore |
| Мережа | networking-retrofit-okhttp, serialization-offline-sync |
| Тести | testing-unit, testing-ui |
| Дизайн | material3-design-system, mobile-frontend-design |
| CI/CD | ci-cd-release-playstore, gradle-build-logic, gradle-build-performance |
| Інше | kotlin-core, coroutines-flow, security-best-practices, performance-observability, workmanager-notifications |

**Коли інтегрувати:** при старті першого Android проекту — клонувати репо, створити `skills/android-pro/` аналогічно `swiftui-pro`, зареєструвати команди.
