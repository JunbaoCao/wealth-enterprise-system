# wealth-enterprise-system · 威尔思企业系统（总仓）

**English** | [中文](README.zh.md)

**威尔思企业系统** —— 一个系统，多个部门。这是**总仓库**：只放**导航 / 总白皮书**，并把每个**部门仓库**作为独立的 GitHub 项目串起来。

> **架构**：总仓是指针，指向各部门的独立仓库。每个部门都是自包含、可独立运行的 agent 框架。总仓是让它们协同的胶水。

**开源协议：MIT · 总白皮书：v1.4**

---

## 系统

```
wealth-enterprise-system（本总仓）
├── README.md              ← 本导航
├── README.zh.md
├── docs/
│   └── master-whitepaper-v1.4.md   ← 唯一真源（总白皮书）
└── departments/           ← 指向各部门仓库
    ├── info-index/        → JunbaoCao/wealth-info-index        （信息检索业务）
    ├── device-inspector/  → JunbaoCao/wealth-agent             （设备/智能体工程）
    └── ... （后续扩容）
```

## 各部门

| 部门 | 仓库 | 干什么 | 状态 |
|------|------|--------|------|
| **info-index**（信息检索） | [JunbaoCao/wealth-info-index](https://github.com/JunbaoCao/wealth-info-index) | 权威来源情报搜集（全球、分省市区），每日汇总 .md | active |
| **device-inspector**（设备监察） | [JunbaoCao/wealth-agent](https://github.com/JunbaoCao/wealth-agent) | 一键机器审计（OS/硬件/时间/路径/语言运行时）+ RAG | active |
| **sentinel**（守护） | [JunbaoCao/device-sentinel](https://github.com/JunbaoCao/device-sentinel) | 后台守护与自愈 | active |

> 后续部门会继续加进总仓并串起来。

## 部门如何协作

每个部门都是可独立运行的仓库。总仓：
- 放**总白皮书**（规则/命名/工作流的唯一真源），
- **链接**每个部门，方便 `git clone` 任一个，
- 说明部门如何**协同**（共享命名、数据流、RAG、守护）。

## 快速开始

克隆总仓，再克隆你需要的部门：
```bash
git clone https://github.com/JunbaoCao/wealth-enterprise-system.git
git clone https://github.com/JunbaoCao/wealth-info-index.git
git clone https://github.com/JunbaoCao/wealth-agent.git
```

## 开源协议

[MIT](LICENSE)
