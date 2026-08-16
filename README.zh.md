# 威尔思 · 三省六部

**English** | [中文](README.zh.md) | [总白皮书 v1.4](docs/master-whitepaper-v1.4.md) | [白皮书 v1.5（dsh 插件版）](docs/白皮书-v1.5.md) | [总述规划 v1.5](总述规划-v1.5.md)

**威尔思（Wealth）** 的总仓库。古人以三省六部治天下，我以三省六部治自己的 AI 智能体系统——一个系统，三省统摄，六部各司其职，每个部都是一套独立仓库，可独立运行又协同配合。**v1.5 起整体迁到 DeepSeek Harness（dsh）的"一切皆插件"架构：每部 = 一组 dsh 插件，每个业务线 = 一套 preset 组合包。**

**开源协议：MIT · 总白皮书 v1.4 · 白皮书 v1.5（dsh 插件版）**

---

## 三省（中枢，定总纲）

| 省 | 职责 |
|----|------|
| **中书省** | 出令——总白皮书（架构真源），一切规则、命名、工作流的源头 |
| **门下省** | 审核——审查、纠错、回退，保证智能体不越界、不乱改 |
| **尚书省** | 执行——统管六部，落地干活 |

## 六部（具体业务，各是独立仓库）

| 部 | 仓库 | 干什么 |
|----|------|--------|
| **吏部** | wealth-info-index | 选贤——全网公开数据情报搜集（全球 → 分省市区），每日带日期汇总 |
| **户部** | wealth-agent | 户籍——了解你的电脑（系统/硬件/时间/路径/语言运行时/编码），不报错 |
| **礼部** | device-sentinel | 礼仪——后台守护、自愈、日志，让系统体面不出错 |
| **兵部** | （dsh preset 待建） | 征伐——自动化任务、批量处理、脚本兵团 → dsh `jobs`+`schedule`+`shell` |
| **刑部** | （dsh preset 待建） | 律令——规则校验、合规检查、数据红线 → dsh `guard`+`sandbox`+`fs-observation-policy` |
| **工部** | （dsh preset 待建） | 营造——造工具、造 skill、造新 agent 灵魂 → dsh `skill`+`subagent`+`mcp` |

> 每建一个新部 = 建一个独立仓库，在此登记，并在总白皮书加一节。

## 总白皮书

[master-whitepaper-v1.4.md](docs/master-whitepaper-v1.4.md) —— 唯一的源。任何部、任何 agent 开工前先读它。

## 快速开始

```bash
git clone https://github.com/JunbaoCao/wealth-enterprise-system.git
git clone https://github.com/JunbaoCao/wealth-info-index.git   # 吏部
git clone https://github.com/JunbaoCao/wealth-agent.git        # 户部
git clone https://github.com/JunbaoCao/device-sentinel.git     # 礼部
```

## 开源协议

[MIT](LICENSE)
