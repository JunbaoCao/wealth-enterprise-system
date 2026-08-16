# Departments

Each department is an independent GitHub repo wired together by this master repo.
A department contains **sub-repos**: one or more **agent personas (souls)** and their **skills** (small DeepSeek-Harness-compatible plugins), plus the department's own **business data repos** (e.g. info-index).

## Work Department (干活部门) · agent 仓库
Holds a family of sub-repos: different **agent personas (souls)** and different **skills**.

| Sub-repo | Repo | Role |
|----------|------|------|
| agent 框架 | [wealth-device-inspector](https://github.com/JunbaoCao/wealth-device-inspector) | One-click machine audit (OS/hardware/time/paths/language-runtime) + RAG |
| 后台守护 | [device-sentinel](https://github.com/JunbaoCao/device-sentinel) | Background guardian & self-healing |
| agent 人格/灵魂 | agent-SOUL-* | (to add) individual agent personas / souls |
| skill 小插件 | skill-* | (to add) individual DeepSeek-Harness-compatible skills |

## Learning Department (学习部门) · info-index 仓库
Authority-source intelligence collection. Output is organized **worldwide → by country/region → by province/city/autonomous region**, in **English**. Every `.xlsx` / `.md` summary carries a **date**.

| Sub-repo | Repo | Role |
|----------|------|------|
| info-index | [wealth-info-index](https://github.com/JunbaoCao/wealth-info-index) | Authority-source intelligence collection (world → region → province/city), dated daily summary |
