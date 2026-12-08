# 实践 06：Pi Agent 已有功能分析与需求设计（模块 C）

## 1 基本信息

| 项目 | 内容 |
|---|---|
| 组号 | 第 15 组 |
| 小组仓库 | https://github.com/fishplasma/pi-hunnu-2026 |
| 需求 Issue | https://github.com/fishplasma/pi-hunnu-2026/issues/1 |
| 小组需求文档 | https://github.com/fishplasma/pi-hunnu-2026/blob/main/docs/06-Pi-Agent-feature-proposal.md |
| 基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e`（Pi 1.5.2） |
| 本人分工 | 模块 C：plan 模式、`/goal` 自动续跑、`/status` |

## 2 现状分析

运行方式：通过 `pi-test.ps1` 启动源码版 Pi，模型使用 deepseek。分析依据为 `packages/coding-agent/src/core/tools/index.ts`、`docs/extensions.md`、`docs/sessions.md` 及 `examples/extensions/plan-mode/`。

基线事实：

1. 内置工具 8 个：read、bash、powershell、edit、write、grep、find、ls。
2. 无内置 plan 模式。官方示例 `examples/extensions/plan-mode/` 共 600 行（`index.ts` 405 行，`utils.ts` 195 行），需通过 `-e` 手动加载；依赖未内置的 `questionnaire` 工具；仅禁用 edit 与 write，bash 使用只读白名单，未限制 powershell。
3. 无目标级自动续跑机制。模型每轮结束即停止，需用户再次输入。
4. 无计划或目标状态的聚合视图。`/session` 仅统计当前会话的 token 与费用。

| 用户目标 | 原版操作与实际结果 | 未满足的需求 |
|---|---|---|
| 先获得计划，经确认后执行 | 无内置 plan 模式；官方示例需手动加载，且缺少提问与审批环节 | 计划生成、用户确认、计划持久化 |
| 长任务自动推进 | 每轮结束停止，需人工反复输入 | 目标定义、完成判定、轮次与费用限制 |
| 查看当前计划与目标状态 | 仅能查阅对话记录 | 计划进度与目标状态的统一视图 |

## 3 需求定义

### C1 plan 模式（含 ask_question）

- 使用者与目标：需要在只读条件下分析代码、确认方案后再执行的开发者。
- 触发方式：`/plan` 切换；规划期间模型可调用 `ask_question`；回复以 `Plan:` 编号列表结束。
- 可观察结果：计划生成后显示审批选项（批准 / 退回修改 / 暂不处理）；批准后恢复完整工具，按步骤执行并显示 `[DONE:n]` 进度；计划写入 `.pi/plans/YYYY-MM-DD-<主题>.md`。
- 交付范围：复用官方示例的只读命令白名单与步骤解析；新增 `ask_question` 工具、执行前审批、计划文件与进度同步。
- 实现方式：扩展实现。`registerTool` 注册工具；`tool_call` 拦截越界命令；`before_agent_start` 通过系统提示词注入只读约束；`agent_end` 提取计划并触发审批。
- 验收条件：
  1. 正常：`/plan` 后模型完成只读分析，审批确认后工具恢复，执行进度与计划文件一致。
  2. 边界：缺少 `Plan:` 段时提示重试；执行中断后进度保留并可继续；越界命令被拦截并记录。
  3. 回归：非 plan 模式下工具行为与基线一致；`/compact`、`/fork`、`/tree` 行为不变。

### C2 /goal 自动续跑

- 使用者与目标：需要长时间连续执行、不希望反复确认的用户。
- 触发方式：`/goal <目标>` 启动，`/goal off` 停止；模型通过 `goal_complete` 工具报告完成。
- 可观察结果：显示目标、当前轮次与上限、累计费用；达到完成条件或限制时停止并输出进展。
- 交付范围：`agent_end` 续跑、轮次与费用限制、可选判卷；`-p` 模式通过 `--goal` 启动参数使用。
- 实现方式：`sendUserMessage(..., { deliverAs: "followUp" })` 续跑；`agent_settled` 处理中断与错误；`modelRegistry.complete()` 执行判卷。
- 验收条件：
  1. 正常：`/goal <目标>` 后连续自动推进，轮次递增；模型调用 `goal_complete` 后停止并总结。
  2. 边界：达到轮次或费用限制时停止并报告进展；Escape 与 `/goal off` 立即停止；判卷与模型自述冲突时询问用户。
  3. 回归：未启用 goal 时 `agent_end` 后不发送消息；用户手动输入优先于自动续跑；未加载扩展时无 `/goal`。

### C3 /status

- 使用者与目标：需要随时查看计划进度与目标状态的用户。
- 触发方式：`/status`；`/status off|on` 控制常驻状态栏。
- 可观察结果：显示计划完成度与 goal 状态；两者均未启用时显示空状态。
- 交付范围：一条命令与一个供 plan、goal 共用的状态栏，仅读取二者状态。
- 实现方式：`registerCommand` 与 `ctx.ui.setWidget()`。
- 验收条件：
  1. 正常：plan 执行且 goal 运行时，命令与状态栏显示正确。
  2. 边界：均未启用时显示空状态；状态数据异常时不中断运行。
  3. 回归：仅读取不写入；关闭状态栏不影响 plan 与 goal；未加载扩展时无 `/status`。

## 4 本人贡献

独立完成模块 C 的现状分析、需求定义与验收条件制定，并完成对应实现与验证，详见实践 07、08 记录。
