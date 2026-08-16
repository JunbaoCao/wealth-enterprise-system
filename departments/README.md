# Departments

Each department is an independent GitHub repo wired together by this master repo.
A department contains **sub-repos**: one or more **agent personas (souls)** and their **skills** (small DeepSeek-Harness-compatible plugins), plus the department's own **business data repos** (e.g. info-index).

## Working departments

### Work Department (干活部门) · agent 仓库
Holds a family of sub-repos: different **agent personas (souls)** and different **skills**.

| Sub-repo | Role |
|----------|------|
| wealth-agent | Agent engineering framework (v1.4): device/time/path/language-runtime audit + RAG |
| device-sentinel | Background guardian & self-healing |
| agent-SOUL-* | (to add) individual agent personas / souls |
| skill-* | (to add) individual DeepSeek-Harness-compatible skills |

### Learning Department (学习部门) · info-index 仓库
Authority-source intelligence collection. Output is organized **worldwide → by country/region → by province/city/autonomous region**, in **English**. Every `.xlsx` / `.md` summary carries a **date**.

| Sub-repo | Role |
|----------|------|
| wealth-info-index | Authority-source intelligence collection (world → region → province/city), dated daily summary |
