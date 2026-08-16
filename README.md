# Wealth · Three Departments & Six Ministries

**English** | [中文](README.zh.md) | [Master Whitepaper v1.4](docs/master-whitepaper-v1.4.md) | [Whitepaper v1.5 (dsh plugin)](docs/白皮书-v1.5.md) | [Planning v1.5](总述规划-v1.5.md)

**Wealth** master repository. The ancients governed an empire with *Three Departments and Six Ministries*; I govern my own AI-agent system the same way — one system, three departments preside, six ministries each do their own job. Each ministry is an independent repo that runs alone yet cooperates. **Since v1.5, the whole system moves onto the DeepSeek Harness (dsh) "everything-is-a-plugin" architecture: each ministry = a set of dsh plugins, each business line = a preset bundle.**

**License: MIT · Master whitepaper v1.4 · Whitepaper v1.5 (dsh plugin)**

---

## Three Departments (the core, set the rules)

| Department | Role |
|------------|------|
| **Zhongshu (中书)** | Issue — the master whitepaper (single source of truth): all rules, naming, workflow |
| **Menxia (门下)** | Review — audit, correct, roll back; keep agents from overstepping |
| **Shangshu (尚书)** | Execute — governs the six ministries, gets work done |

## Six Ministries (business, each an independent repo)

| Ministry | Repo | What it does |
|----------|------|--------------|
| **Libu (吏)** | wealth-info-index | Talent/scouts — public-data intelligence worldwide → by region, dated daily summary |
| **Hubu (户)** | wealth-agent | Household — know your own machine (OS/hardware/time/paths/runtime/encoding), no errors |
| **Lubu (礼)** | device-sentinel | Rites — background guardian, self-healing, logs |
| **Bingbu (兵)** | (dsh preset TBD) | Warfare — automation, batch jobs, script armies → dsh `jobs`+`schedule`+`shell` |
| **Xingbu (刑)** | (dsh preset TBD) | Justice — rule-check, compliance, data red-lines → dsh `guard`+`sandbox`+`fs-observation-policy` |
| **Gongbu (工)** | (dsh preset TBD) | Works — build tools, skills, new agent souls → dsh `skill`+`subagent`+`mcp` |

> Each new ministry = a new independent repo, registered here, plus a section in the master whitepaper.

## Master Whitepaper

[master-whitepaper-v1.4.md](docs/master-whitepaper-v1.4.md) — the single source of truth. Every ministry, every agent reads it before starting work.

## Quick start

```bash
git clone https://github.com/JunbaoCao/wealth-enterprise-system.git
git clone https://github.com/JunbaoCao/wealth-info-index.git   # Libu
git clone https://github.com/JunbaoCao/wealth-agent.git        # Hubu
git clone https://github.com/JunbaoCao/device-sentinel.git     # Lubu
```

## License

[MIT](LICENSE)
