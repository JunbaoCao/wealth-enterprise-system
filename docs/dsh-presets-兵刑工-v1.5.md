---
type: 部级插件配置
version: 1.5
date: 2026-08-14
owner: 威尔思会计师事务所
scope: 兵部 / 刑部 / 工部 的 dsh 插件 preset 配置
---

# 威尔思 · 兵刑工三部 dsh 插件配置 v1.5

> 本文件把 v1.4 里"待建"的兵/刑/工三部，落成**可直接放进 dsh profile 的 `cordis.patch.yml` 配置**。
> 语法参照 dsh 官方 `dsh-base` 组合包（`packages/bundle/base/cordis.patch.yml`）的真实写法：**每行 = 一个 `insert` 行，含 `id` + `name`（`@deepseek-ai/xxx`）+ 可选 `config`/`disabled`**。
> 用法：把下面每一节的 `insert` 块并入你 profile 的 `cordis.patch.yml`（或做成独立 bundle 包，`package.json` 里声明 `dsh.bundle.patch`）。看实际启动树：`dsh --profile web --dump-config`。

---

## 〇. 前置：dsh 组合包怎么写

一个可发布的组合包（bundle）结构：

```
wealth-gongbu/              ← 工部包（例）
  package.json              ← 声明 "dsh": { "bundle": { "patch": "./cordis.patch.yml" } }
  cordis.patch.yml          ← 本文件的 insert 行
  README.md                 ← 给同行看的说明
```

组合包插入的内容**永远可被上层 patch**。所以：**兵/刑/工三部各做一个独立 bundle 包，总仓 profile 按顺序叠放**，就是你的"三省六部 dsh 插件树"。

---

## 一、兵部（自动化 / 批量 / 脚本兵团）

> 职责：征伐——把重复劳动脚本化、批量处理、定时任务、子代理兵团。
> 对应 dsh 插件族：`jobs` `schedule` `shell` `subprocess` `workflow` `subagent` `todo` `spill`。

### 1.1 最小必装（进 profile 的 cordis.patch.yml）

```yaml
- insert:
    # 后台任务 + 定时
    - id: jobs
      name: '@deepseek-ai/dsh-jobs-local'
    - id: tool-jobs
      name: '@deepseek-ai/dsh-tool-jobs'

    # 定时/到期提醒（会话内排期，原生于会话日志）
    - id: schedule
      name: '@deepseek-ai/dsh-schedule'

    # shell 执行（Windows 走 pwsh，非 Windows 走 bash）
    - id: shell-env
      name: '@deepseek-ai/dsh-shell-env'
    - id: tool-pwsh
      name: '@deepseek-ai/dsh-tool-pwsh'
      disabled: !!js process.platform !== 'win32'
    - id: tool-bash
      name: '@deepseek-ai/dsh-tool-bash'
      disabled: !!js process.platform === 'win32'

    # 子进程（批量转换/外部命令）
    - id: subprocess
      name: '@deepseek-ai/dsh-subprocess-local'

    # 批量编排（workflow / ralph 新鲜子代理循环）
    - id: workflow-worker-thread
      name: '@deepseek-ai/dsh-workflow-worker-thread'
      config:
        provider: spawn
    - id: tool-workflow
      name: '@deepseek-ai/dsh-tool-workflow'
    - id: tool-ralph
      name: '@deepseek-ai/dsh-tool-ralph'
      config:
        subagentProvider: spawn
        maxRounds: 64

    # 待办跟踪
    - id: tool-todo
      name: '@deepseek-ai/dsh-tool-todo'
      config:
        allowParallelInProgress: true

    # 超长工具输出落盘（批量结果大时兜底）
    - id: spill-local
      name: '@deepseek-ai/dsh-spill-local'
    - id: spill-policy
      name: '@deepseek-ai/dsh-spill-policy'
      config:
        maxInlineBytes: 50000
```

### 1.2 兵部典型任务

- 批量把 `xls → csv`：`tool-pwsh` + `subprocess` 起本地脚本。
- 到期提醒（回款/续办/证照到期）：`schedule` 建会话内排期，到期进该会话跟进队列。
- 月度报表汇总：`tool-jobs` 后台跑，`tool-todo` 盯进度。

---

## 二、刑部（规则校验 / 合规 / 数据红线）

> 职责：律令——机器不许越界，敏感数据不许上云，写敏感区必须人确认。
> 对应 dsh 插件族：`guard` `sandbox` `fs-observation-policy` `interaction/user-approval` `permission-presets` `tool-ask-user`。

### 2.1 最小必装（进 profile 的 cordis.patch.yml）

```yaml
- insert:
    # 沙箱：文件权限边界
    - id: sandbox
      name: '@deepseek-ai/dsh-sandbox-local'
    - id: sandbox-policy
      name: '@deepseek-ai/dsh-sandbox-policy'
      config:
        mode: !!js process.env.DSH_PERMISSION_MODE ?? 'workspace-write'
        workspaceRoot: !!js process.cwd()
    - id: fs-observation-policy
      name: '@deepseek-ai/dsh-fs-observation-policy'
    - id: fs-sandbox
      name: '@deepseek-ai/dsh-fs-sandbox'

    # 审批：写敏感区/危险动作前必问人
    - id: approval
      name: '@deepseek-ai/dsh-user-approval'
      config:
        policy: !!js "(process.env.DSH_PERMISSION_MODE ?? 'workspace-write') === 'danger-full-access' ? 'never' : 'ask'"
    - id: permission
      name: '@deepseek-ai/dsh-permission-presets'
      config:
        presets:
          read-only:
            sandbox: read-only
            approval: ask
          workspace-write:
            sandbox: workspace-write
            approval: ask
          danger-full-access:
            sandbox: danger-full-access
            approval: never
    - id: tool-ask-user
      name: '@deepseek-ai/dsh-tool-ask-user'

    # 防重复/防超时
    - id: repeat-tool-reminder
      name: '@deepseek-ai/dsh-repeat-tool-reminder'
      config:
        thresholds: [3, 5, 8]
    - id: timeout-policy
      name: '@deepseek-ai/dsh-tool-call-timeout-policy'

    # 合规知识检索（刑部查口径/准则）
    - id: session-query-sqlite
      name: '@deepseek-ai/dsh-session-query-sqlite'
      config:
        path: ':memory:'
        openAt: first-search
```

### 2.2 刑部红线落地（对应白皮书 v1.5 §4 机器约束）

- **原始数据根只读**：给 `fs-observation-policy` 设只读规则，`guard` 拦截对 D: wealth数据资产 / F盘 的写删。
- **敏感数据不上云**：`session-telemetry` 保持 `DISABLED`（默认即关）；本机嵌入走本地模型，绝不接云端 RAG。
- **写报告前必审**：`approval` 策略 `ask`，人确认才放行。

---

## 三、工部（造工具 / 造 skill / 造新 agent 灵魂）

> 职责：营造——把业务能力铸成 skill、工具、新 agent 灵魂，并对外发布。
> 对应 dsh 插件族：`skill` `preset` `mcp` `subagent` `extensions` `api` `sdk`。

### 3.1 最小必装（进 profile 的 cordis.patch.yml）

```yaml
- insert:
    # skill 运行时：加载业务 skill（审计/税务/合规/管理各一个）
    - id: skill
      name: '@deepseek-ai/dsh-skill'
    - id: skill-filesystem
      name: '@deepseek-ai/dsh-skill-filesystem'
    - id: skill-badge
      name: '@deepseek-ai/dsh-skill-badge'
      disabled: true
    - id: tool-skill
      name: '@deepseek-ai/dsh-tool-skill'

    # agent 人设：三省六部的灵魂
    - id: persona
      name: '@deepseek-ai/dsh-persona'

    # 子代理兵团：把活儿派给子 agent（审计员/记账员/情报员）
    - id: subagent
      name: '@deepseek-ai/dsh-subagent'
    - id: subagent-spawn-in-process
      name: '@deepseek-ai/dsh-subagent-spawn-in-process'
      config:
        providerName: spawn
    - id: tool-subagent
      name: '@deepseek-ai/dsh-tool-subagent'
      config:
        provider: spawn
        toolName: subagent
        backgroundMode: continuable

    # MCP 对接外部模板软件（鼎信诺/开源模板）与知识库
    - id: mcp-client
      name: '@deepseek-ai/dsh-mcp-client'

    # 对外发布/服务化（做成 SaaS 时启用）
    - id: api-gateway
      name: '@deepseek-ai/dsh-api-gateway'
    - id: sdk-server
      name: '@deepseek-ai/dsh-sdk-server'
```

### 3.2 工部要铸的四件法宝（对应业务线）

| 业务线 preset 包 | 铸什么 skill |
|-----------------|-------------|
| **wealth-audit** | 审计底稿 skill + 抽凭核对 skill + 报告 skill |
| **wealth-accounting** | 报表/科目 skill + 汇算清缴 skill |
| **wealth-compliance** | 法规/准则检索 skill + 口径校验 skill |
| **wealth-mgmt** | 项目/工时/回款 skill + 到期提醒 skill |

---

## 四、三部合成一套 preset（发布给同行的一键包）

把三部配好、再叠业务线，做成一个**总 preset 包** `wealth-suite`，同行 `dsh` 装上即有六部能力：

```yaml
# wealth-suite 组合包 cordis.patch.yml（顺序叠放 = 插件树）
- insert:
    # 三省（中枢）
    - id: goal
      name: '@deepseek-ai/dsh-goal'
    - id: goal-round-driver
      name: '@deepseek-ai/dsh-goal-round-driver'
    - id: command-goal
      name: '@deepseek-ai/dsh-command-goal'
    - id: plan-mode
      name: '@deepseek-ai/dsh-plan-mode'
      config:
        section: |   # 三省"门下审核"模式提示词（审查/纠错/回退，先探明再动手）
              You are in plan/review mode. Inspect before acting. Non-mutating reads,
              searches, and checks first. Do not edit, write, or commit. Surface findings,
              correct, or roll back. Then exit plan mode.

    # 六部
    - id: libu-web        # 吏部 情报
      name: '@deepseek-ai/dsh-web'
      config:
        searchProvider: deepseek-official
    - id: hubu-context    # 户部 了解电脑
      name: '@deepseek-ai/dsh-context-time'
    - id: lubu-session    # 礼部 日志/守护
      name: '@deepseek-ai/dsh-session-persistence-jsonl'
    # 兵部/刑部/工部 见上文 §1/§2/§3 各行
```

> 发布动作：每部/每业务线 = 独立 bundle 包 → 总仓 profile 叠放 → 加 `dsh-plugin` topic → GitHub 发布（README 写明"威尔思的审计/账务/合规/管理 dsh 插件包"）。

---

*end of dsh-presets 兵刑工 v1.5 · 威尔思（Wealth）会计师事务所 · MIT License · 配套 白皮书-v1.5.md、总述规划-v1.5.md*