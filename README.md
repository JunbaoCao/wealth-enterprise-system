# wealth-enterprise-system · Wealth Enterprise System (Master)

[中文](README.zh.md) | **English**

**Wealth Enterprise System** — one system, many departments. This is the **master repository**: it only holds the **navigation / master whitepaper** and wires up each **department repo** as a separate GitHub project.

> **Architecture**: a meta-repo that points to each department's own repo. Each department is a self-contained, independently-runnable agent-framework. The master repo is the glue that makes them collaborate.

**License: MIT · Master whitepaper: v1.4**

---

## The System

```
wealth-enterprise-system (this master repo)
├── README.md              ← this navigation
├── README.zh.md
├── docs/
│   └── master-whitepaper-v1.4.md   ← single source of truth
└── departments/           ← links to each department repo
    ├── info-index/        → JunbaoCao/wealth-info-index        (info-retrieval business)
    ├── device-inspector/  → JunbaoCao/wealth-agent             (device/agent engineering)
    └── ... (more to come)
```

## Departments

| Department | Repo | What it does | Status |
|-----------|------|--------------|--------|
| **info-index** (信息检索) | [JunbaoCao/wealth-info-index](https://github.com/JunbaoCao/wealth-info-index) | Authority-source intelligence collection (worldwide, per-region), daily .md summary | active |
| **device-inspector** (设备监察) | [JunbaoCao/wealth-agent](https://github.com/JunbaoCao/wealth-agent) | One-click machine audit (OS/hardware/time/paths/language-runtime) + RAG | active |
| **sentinel** (守护) | [JunbaoCao/device-sentinel](https://github.com/JunbaoCao/device-sentinel) | Background guardian & self-healing | active |

> More departments will be added and wired in here over time.

## How the departments collaborate

Each department is an independent repo that can run on its own. The master repo:
- holds the **master whitepaper** (the single source of truth for rules/naming/workflow),
- **links** each department so a user can `git clone` any of them,
- documents how the departments **coordinate** (shared naming, data flow, RAG, guardian).

## Quick start

Clone the master, then clone any department you need:
```bash
git clone https://github.com/JunbaoCao/wealth-enterprise-system.git
git clone https://github.com/JunbaoCao/wealth-info-index.git
git clone https://github.com/JunbaoCao/wealth-agent.git
```

## License

[MIT](LICENSE)
