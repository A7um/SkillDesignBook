# 第四部分 · 第 7 章：精选 Skill 体系 — 当 Skill 凑成一套方法论

ClawHub 下载量前 1,000 的 Skill（第 4、6 章）展示的是 **市场会装什么**。还有一类仓库展示的是 **资深作者整包交付什么**：可组合的 Skill、强制走的工作流、插件式分发，以及教 Agent 怎么用其他 Skill 的 meta-skill。

这一章**刻意不做** ClawHub 频次分析。它记录的是值得当范本读的精选体系 — 即便它们不在下载榜里，也值得读，因为它们定义了多个 Skill 如何拼成一套长期运行的 Agent 方法论。

### 来源

| 体系 | URL | 展示了什么 |
|------|-----|-----------|
| Superpowers（Jesse Vincent / obra） | [github.com/obra/superpowers](https://github.com/obra/superpowers) | 可组合工作流 Skill、强制调用、Skill 版 TDD、跨 harness 插件安装 |
| Superpowers 发布文 | [blog.fsck.com/2025/10/09/superpowers](https://blog.fsck.com/2025/10/09/superpowers/) | 设计意图：先 spec 再写码、子 Agent 执行、证据优先于口头承诺 |
| Addy Osmani agent-skills | [github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 19 个生命周期 Skill（define → plan → build → verify → review → ship） |
| OpenAI Agents SDK skills | [github.com/openai/openai-agents-python/.agents/skills](https://github.com/openai/openai-agents-python/tree/main/.agents/skills) | 仓库级强制 Skill + AGENTS.md 触发 |
| OpenAI curated skills | [github.com/openai/skills](https://github.com/openai/skills) | 厂商维护的 Skill 目录 |
| mgechev skills-best-practices | [github.com/mgechev/skills-best-practices](https://github.com/mgechev/skills-best-practices) | 路由测试、skillgrade 评估、写作指南 |
| VoltAgent awesome-agent-skills | [github.com/VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 跨厂商 Skill 索引 |
| Agent Skills spec | [agentskills.io/specification](https://agentskills.io/specification) | 跨生态共用的 SKILL.md 格式 |

---

## 7.1 「体系」和单个 Skill 差在哪

**单个 Skill** 回答一个被路由到的任务（「部署 staging」「审查一个 skill」「同步文档」）。

**Skill 体系** 在此基础上多了：

1. **编排** — Skill 按固定顺序交接（设计 → 计划 → 执行 → 审查 → 收尾）。
2. **强制关卡** — harness 或 bootstrap skill 在动手**之前**就逼你查 Skill，而不是当成可选优化。
3. **Meta-skill** — 教你怎么写、测、调用其他 Skill 的 Skill（`writing-skills`、`using-superpowers`）。
4. **分发** — 通过插件市场（Claude、Codex、Cursor、Copilot）一次装整包，而不是一个个文件拷。

本书 ClawHub 模式（第 4 章）仍然适用于每个 SKILL.md 内部。精选体系展示的是怎么把这些文件 **串** 起来。

---

## 7.2 Superpowers — 可组合工作流的参考架构

[Superpowers](https://github.com/obra/superpowers) 是目前采用最广的开源 **Agent 开发方法论**，完全由 Skill 构成。它以插件形式装在 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI、OpenCode、Factory Droid 上 — 同一套 Skill 文件，按 harness 做适配。

### 默认工作流链

Superpowers 不靠模型「记住流程」。Skill 按序激活：

| 阶段 | Skill | 强制什么 |
|------|-------|---------|
| 1 | `brainstorming` | 设计写清并获批之前，不许写实现 |
| 2 | `using-git-worktrees` | 隔离分支 + 干净的测试基线 |
| 3 | `writing-plans` | 拆成小步的任务，带文件路径和验收方式 |
| 4 | `subagent-driven-development` 或 `executing-plans` | 每个任务派子 Agent + 两阶段审查（先 spec，再质量） |
| 5 | `test-driven-development` | 实现过程中走 RED-GREEN-REFACTOR |
| 6 | `requesting-code-review` | 任务之间做 code review |
| 7 | `finishing-a-development-branch` | 合并 / PR / 丢弃的决策 |

**设计立场：** Agent 做任何任务前先查相关 Skill。工作流是强制的，不是建议 — [`using-superpowers`](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md) 里写得很直白：

> If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

Skill 冲突时的优先级：**用户指令（AGENTS.md / CLAUDE.md）> Superpowers skills > 默认 system prompt。**

### 值得抄的模式

**可组合流水线 + 终态。** 每个工作流 Skill 只点名**一个**允许接棒的 Skill。`brainstorming` 结束时调用 `writing-plans` — 不是「也许跑个 plan skill」。这样模型跳不过阶段。

**Description = 只写触发（CSO）。** Superpowers 的 [`writing-skills`](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md) 文档化了 *Claude Search Optimization*：description 只写**何时**加载 Skill，绝不概括工作流。测试表明，description 里一旦写「任务间做 code review」，Agent 就只 review 一次，而不会去读正文里的两阶段流程图。

```yaml
# ❌ Description 概括了工作流 — Agent 可能跳过正文
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ✅ 只写触发
description: Use when executing implementation plans with independent tasks in the current session
```

**跨 Skill 引用，但不强制预加载。** 必需依赖用命名空间文本，不用 `@` 文件链接：

```markdown
**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development
```

`@` 语法会强制加载文件，在需要之前就把 context 烧掉。

**TDD 用在 Skill 写作上。** `writing-skills` 把写 Skill 当成 RED-GREEN-REFACTOR：先让子 Agent 在**没有** Skill 的情况下跑压力场景（基线），写最少 Skill 正文，再跑到合规，最后堵 rationalization 漏洞。铁律：**没有 failing test，就不写 Skill** — 改已有 Skill 也一样。

**Subagent-driven development。** [`subagent-driven-development`](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md) 每个计划任务派一个全新子 Agent，然后先跑 spec 合规审查，再跑代码质量审查 — 顺序不能反。控制器传完整任务文本；子 Agent 不再读计划文件。

**Rationalization 对照表。** 纪律类 Skill 带显式表格，把 Agent 的借口映射到反驳 — 和 ClawHub 头部 Skill 的「Never...」块同构，但针对的是 *跳过 Skill 本身*。

### 什么时候该细读 Superpowers

- 你在为同一套 Agent harness **写不止一个 Skill**。
- 你需要**强制**流程（TDD、先设计后写码、审查关卡），不是可选提示。
- 你通过**插件市场**分发，希望用户一条安装路径搞定。

---

## 7.3 其他精选栈（同一思路，不同形态）

### Addy Osmani — 生命周期工程 Skill

[agent-skills](https://github.com/addyosmani/agent-skills) 把 **19 个 Skill** 沿软件生命周期打包：定义需求、计划、实现、验证、审查、发布。每个 Skill 可独立路由；合在一起像一门课，但没有 Superpowers 那种单独的 bootstrap skill（如 `using-superpowers`）。

**要点：** 你可以**按生命周期阶段给 Skill 命名**并互相链接，拼出方法论，不一定非要正式插件壳。

### OpenAI Agents SDK — 仓库级强制 Skill

[openai-agents-python](https://github.com/openai/openai-agents-python) 在 `.agents/skills/` 下放 Skill，并在 [AGENTS.md](https://github.com/openai/openai-agents-python/blob/main/AGENTS.md) 里列 **强制用法**：代码变更时跑验证、改 API 前用 implementation-strategy、交接时生成 PR 摘要。

**要点：** Skill 定义 *怎么做*；AGENTS.md 定义 *何时做*。精选体系常这样分工 — Superpowers 把「何时」嵌在 `using-superpowers` 里；OpenAI 嵌在 AGENTS.md 里。

### OpenAI 精选目录

[github.com/openai/skills](https://github.com/openai/skills) 是厂商维护的目录（imagegen、doc、gh-fix-ci 等）— 单个高质量 Skill，而不是一条工作流链。和 Superpowers 对比：**目录 vs 方法论**。

### 社区索引

[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) 和 [mgechev/skills-best-practices](https://github.com/mgechev/skills-best-practices) 聚合各厂商 Skill。找范本用它们；看**体系级**接线，读 Superpowers / Osmani / OpenAI SDK。

---

## 7.4 对比 — ClawHub 头部 Skill vs 精选体系

| 维度 | ClawHub 前 1,000（第 4–6 章） | 精选体系（本章） |
|------|------------------------------|-----------------|
| **证据** | 下载频次、语料 regex | 作者意图、跨 harness 采用、插件安装 |
| **分析单位** | 单个 SKILL.md | 整包 + 交接图 |
| **路由** | 每个 Skill 的 description | Bootstrap skill + AGENTS.md + 市场钩子 |
| **测试** | 往往较随意 | Superpowers：压力场景 + 子 Agent 基线 |
| **最适合** | 挖模式、摘范本句 | 端到端方法论设计 |
| **风险** | 流行 ≠ 质量 | 实证较少；必须读一手来源 |

**两个镜头都要用。** 第 4 章告诉你野地里重复的 *形状* 长什么样。本章告诉你作者控整包时，刻意的 *体系* 长什么样。

---

## 7.5 精选体系里的新模式（Q–T）

这些模式在 Superpowers 和同辈仓库里很强。它们**尚未**在 ClawHub 5-skill 阈值上验证；写进本章是因为精选体系靠采用度当参考级，不靠 ClawHub 排名。

### 模式 Q：可组合工作流流水线

**是什么：** Skill 排成有序流水线，终态明确 — 每个 Skill 只点名唯一允许的下一个 Skill（例如 `brainstorming` → `writing-plans` → `subagent-driven-development` → `finishing-a-development-branch`）。

**证据：** Superpowers 基础工作流；Osmani 生命周期顺序；OpenAI 交接链（implementation-strategy → code-change-verification → pr-draft-summary）。

**何时用：** 多步 Agent 工作，主要失败模式是跳阶段。

### 模式 R：CSO Description（只写触发）

**是什么：** Description **只**含「Use when…」触发和症状 — 绝不概括 Skill 工作流。流程写在正文里，逼 Agent 必须读。

**证据：** Superpowers [`writing-skills`](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md) 里文档化并测试过。

**何时用：** 正文有分支流程图或多阶段审查的 Skill — 在 description 里概括流程会导致走捷径。

### 模式 S：命名空间 Skill 引用

**是什么：** 跨 Skill 依赖写成 `namespace:skill-name`，带 **REQUIRED SUB-SKILL** 标记 — 不用 `@path` 强制加载。

**证据：** Superpowers 全库的 `superpowers:test-driven-development` 模式。

**何时用：** 10+ 文件的 Skill 生态，eager loading 会吃光 context。

### 模式 T：压力测试式写作（Skill 版 TDD）

**是什么：** 发布或改 Skill 前，在压力（时间、沉没成本、权威）下让子 Agent 跑场景（**没有** Skill）；记录 rationalization；写最少 Skill 正文；再测到合规。

**证据：** Superpowers `writing-skills` + `testing-skills-with-subagents` 参考。

**何时用：** 强制纪律的 Skill（TDD、安全审查、发布关卡），Agent 会 rationalize 跳过规则。

---

## 7.6 清单 — 搭建你自己的精选体系

**架构：**
- [ ] 一层 bootstrap 或 AGENTS.md，定义 Skill **何时**强制
- [ ] 每个工作流 Skill 点名允许的后继（终态或下一个 Skill）
- [ ] 用户/项目指令覆盖系统 Skill（优先级表写清楚）

**Description：**
- [ ] 每条 description 以「Use when…」开头 — YAML 里不写工作流摘要
- [ ] 症状和触发尽量与具体技术无关，除非 Skill 本身是领域专用

**交叉链接：**
- [ ] 必需 Skill 用命名空间引用，不用 `@` 文件路径
- [ ] 可选深度放在 `references/`，并写清「在第 N 步再读」的关卡

**质量：**
- [ ] 纪律类 Skill 有 rationalization 对照表
- [ ] 新建/改过的 Skill 合并前用基线场景测过
- [ ] 每个 harness 有插件/安装说明（Cursor、Codex、Claude 等）

**分发：**
- [ ] 单一市场入口或文档化安装路径
- [ ] 版本/changelog 对回访 Agent 可见（第 4 章模式 I）

---

## 7.7 本章怎么保持更新

精选体系变得比 ClawHub 排名快。以下情况应刷新本章：

- 引用的仓库在默认链里加了新的 **强制工作流 Skill**
- 插件安装路径变了（市场 URL、CLI 命令）
- 某个精选模式出现在 **3+ 个独立体系**里（再考虑用 ClawHub 频次证据升格到第 4 章）

ClawHub 数据跑 `scripts/research.py`；更新本章时读 Superpowers、Osmani、OpenAI SDK 的一手来源。完整两层更新流程见 [UPDATE_GUIDE.md](../../UPDATE_GUIDE.md)。
