# 实践 06｜Pi Agent 已有功能分析与需求设计（个人记录 · 模块 C）

- 组号：第 15 组（小组组织：https://github.com/fishplasma ）
- 小组仓库：https://github.com/fishplasma/pi-hunnu-2026
- 需求 Issue：https://github.com/fishplasma/pi-hunnu-2026/issues/1
- 小组 06 提交：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/521
- 小组需求文档：https://github.com/fishplasma/pi-hunnu-2026/blob/main/docs/06-Pi-Agent-feature-proposal.md
- 基线提交号：`c3cc91632d0a1950fb122605b190233f2aa0006e`（Pi 1.5.2）
- 本人分工：模块 C「自主执行闭环」——C1 plan 模式、C2 `/goal` 自动续跑、C3 `/status`

本文是个人视角的项目记录，完整需求分析见上方小组需求文档与需求 Issue。

## 一、任务一：运行原版，记录现状

启动方式：仓库自带 `pi-test.ps1`（→ `node --import packages/coding-agent/src/experimental/source-resolver.ts packages/coding-agent/src/cli.ts`），模型 Provider 为 deepseek。核对过的源码与文档：`packages/coding-agent/src/core/tools/index.ts`、`docs/extensions.md`、`docs/sessions.md`、`examples/extensions/plan-mode/`。

与模块 C 直接相关的基线事实：

- 内置工具共 8 个：`read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find`、`ls`。
- 没有内置 plan 模式（README 明说 Pi 刻意不做，留给扩展生态）；官方示例 `examples/extensions/plan-mode/`（`index.ts` 405 行 + `utils.ts` 195 行）需手动 `-e` 加载，且依赖一个并未内置的 `questionnaire` 工具；它只禁用 `edit`/`write`，`bash` 走只读白名单，但没有处理 `powershell`。
- 没有 goal 自动续跑：模型做一步就停，只能由用户手动敲"继续"。
- 没有 `/status` 之类的计划/目标聚合视图；`/session` 只显示当前会话的 token 与费用。

| 用户想完成什么 | 原版如何操作，实际结果是什么 | 哪些需求还无法完成，遇到了什么问题 |
|---|---|---|
| 长任务先出计划、人工确认后再执行 | README 明说没有 plan 模式；官方示例要手动 `-e` 加载，且依赖未内置的 `questionnaire`；只禁 `edit`/`write`，未处理 `powershell`；计划不落盘、无审批环节 | 无内置 plan 模式；无法在规划中由模型向用户提问细化边界；计划无法保存与复盘；Windows 上 `powershell` 是只读缺口 |
| 长任务让 Pi 自己跑完 | 模型每轮做完就停，用户需盯着敲"继续"（或 `Alt+Enter` 排队）；没有"目标""轮次""预算"的概念 | 无自动续跑循环；无完成判定，也没有轮次/费用上限兜底 |
| 随时看清当前计划到哪步、目标跑到第几轮 | 只能翻聊天记录；`/session` 只给当前会话统计 | 无计划/目标状态视图，也没有常驻提示 |

## 二、任务二：需求分析（本人负责模块 C）

小组按数据来源分为 A（模型的信息入口）、B（会话与 Git 数据消费）、C（自主执行闭环）三块，本人负责 C。

### C1 plan 模式（含 `ask_question`）

- **谁在什么场景需要什么**：想让 Pi 先只读探索、把方案讲清楚、人工确认后再动手的开发者。
- **触发方式**：`/plan` 切换；进入后模型可用 `ask_question` 向用户提问；回复以 `Plan:` 编号列表收尾。
- **用户看到什么**：计划产出后弹出审批（批准 / 退回修改 / 暂不处理）；批准后恢复完整工具、按步执行，widget 显示 `[DONE:n]` 进度；计划落盘 `.pi/plans/YYYY-MM-DD-<主题>.md`。
- **交付范围**：消化官方 plan 示例的只读白名单与步骤解析，新增三件事——`ask_question` 工具、执行前审批、计划落盘与进度同步；不做 bash 白名单重写。
- **实现思路**：纯扩展（`.pi/extensions/autonomy/`）。`pi.registerTool()` 注册 `ask_question`；`tool_call` 拦截越界命令；`before_agent_start` 通过系统提示词 `sections` 注入只读约束；`agent_end` 提取计划并弹出审批。
- **验收条件**
  1. 正常：`/plan` 后让模型分析代码 → 审批界面确认 → 工具恢复并按步执行，widget 与 `.pi/plans/` 文件同步显示进度。
  2. 边界：模型未输出 `Plan:` 段时提示重试；执行中 Escape 后进度保留、可继续；白名单拦截 `rm`/`git push` 等并记录。
  3. 回归：不进入 plan 模式时工具行为与基线一致；`/compact`、`/fork`、`/tree` 不受影响。

### C2 `/goal` 自动续跑

- **谁在什么场景需要什么**：长任务不想盯着敲"继续"的用户。
- **触发方式**：`/goal <目标>` 启动、`/goal off` 停止；模型侧注册 `goal_complete` 工具显式报告完成。
- **用户看到什么**：widget 常驻显示目标、第 N 轮/上限、累计花费；完成或触顶停止并汇报最近进展。
- **交付范围**：`agent_end` 续跑 + 轮次/费用双上限 + 可选判卷；`-p` 非交互模式用 `--goal` 启动参数，同样受上限保护。
- **实现思路**：`pi.on("agent_end")` 中 `pi.sendUserMessage(..., { deliverAs: "followUp" })` 续跑；`agent_settled` 处理中断/出错收尾；`ctx.modelRegistry.complete()` 做判卷。
- **验收条件**
  1. 正常：`/goal 修复所有 lint 错误` 后连续多轮自动推进，widget 轮次递增；模型调 `goal_complete` 后停止并总结。
  2. 边界：达到轮次或费用上限自动停并汇报进度；Escape 或 `/goal off` 立即停止且不残留续跑消息；判卷与自报冲突时询问用户。
  3. 回归：goal 未激活时 `agent_end` 后不自动发任何消息；手动排队消息优先；不加载扩展时无 `/goal`。

### C3 `/status`

- **谁在什么场景需要什么**：想随时看清"计划到哪步、goal 跑到第几轮"的用户。
- **触发方式**：`/status`；`/status off|on` 开关常驻 widget。
- **用户看到什么**：计划完成度 + goal 状态；两者都未激活时显示空态。
- **交付范围**：一条命令 + 一个与 plan/goal 共用的 widget，只读自产状态。
- **实现思路**：`pi.registerCommand()` + `ctx.ui.setWidget()`。
- **验收条件**
  1. 正常：plan 执行中 + goal 运行时，命令与 widget 均正确显示。
  2. 边界：都未激活显示空态；状态文件损坏不崩溃。
  3. 回归：只读不写；关闭 widget 不影响 plan/goal 运行；不加载扩展时无 `/status`。

## 三、本人贡献

主笔模块 C 的现状分析、需求与验收条件，并据此完成实现（见实践 07、08 记录）：`ask_question` 工具、plan 审批与计划落盘、`/goal` 续跑与上限保护、`/status` 与共享 widget，共 14 个文件、27 个自动化测试。
