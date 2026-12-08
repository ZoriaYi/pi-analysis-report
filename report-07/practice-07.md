# 实践 07：GitHub Projects 协作开发（模块 C）

## 1 任务与分工

小组为第 15 组，看板：https://github.com/orgs/fishplasma/projects/1 。本人负责模块 C「自主执行闭环」，对应以下任务 Issue：

| Issue | 内容 | 状态 |
|---|---|---|
| #7 | plan 模式：只读约束、执行前审批、计划落盘、`ask_question` 工具 | 已随 PR #9 关闭 |
| #8 | `/goal` 自动续跑：完成判定、轮次与费用限制、判卷 | 已随 PR #9 关闭 |
| #10 | `/status`：计划与目标状态汇总、常驻状态栏开关 | 已实现，Issue 待关闭 |

## 2 实现

- 工作分支：`course/prev-zyy`
- 实现提交：`9343fedfdcf459aed3d19b859c917e3191b399e2`
- 功能 PR：https://github.com/fishplasma/pi-hunnu-2026/pull/9 （Closes #7, Closes #8, Refs #1）
- 合并提交：`62bd96f8786a6861740850342e38c9b6bb7235af`（2026-12-05 合入 main）

实现方式为纯扩展，不修改 Pi 源码，共 14 个文件：

| 文件 | 职责 |
|---|---|
| `index.ts` | 装配 plan、goal、status 模块，共享一个状态栏 |
| `ask-question.ts` | `ask_question` 工具：选项与自由输入，非交互模式下降级 |
| `plan-mode.ts` | `/plan` 状态机：只读限制、审批、执行进度、会话恢复 |
| `plan-utils.ts` | 官方示例的步骤解析与 bash 白名单（原样复用） |
| `plan-file.ts` | `.pi/plans/` 计划文件的读写与解析 |
| `goal.ts` | `/goal` 续跑、`goal_complete`、轮次与费用限制 |
| `goal-judge.ts` | `--verify` 判卷模型调用 |
| `status-command.ts` | `/status` 命令与状态栏开关 |
| `status-view.ts` | 单一状态栏的多分段视图 |
| `notice.ts` | 计划批准、执行完成、goal 结束的通知条目 |
| `messages.ts` | 助手消息读取与费用统计 |
| `README.md`、`tsconfig.json` | 使用说明与独立类型检查配置 |

测试文件：`packages/coding-agent/test/autonomy-extension.test.ts`，共 27 个用例。

设计决策：

1. 约束与执行提示通过系统提示词 sections 注入，退出对应模式后自动移除，无需额外清理会话消息。
2. plan 模式额外禁用 powershell。官方示例仅处理 bash 白名单，而 powershell 没有只读命令集，属于未覆盖项。
3. goal 续跑在 `agent_end` 中发送 followUp 消息，中断与错误处理放在 `agent_settled`，避免与 Pi 自身的重试和压缩重试流程冲突。

## 3 验证

| 项目 | 结果 |
|---|---|
| 自动化测试 | 27/27 通过（faux provider，不调用真实 API） |
| 类型检查 | `npx tsc -p .pi/extensions/autonomy` 通过 |
| 格式检查 | 14 个文件通过 biome |
| 真实模型验证 | deepseek-v4-pro：`-p "<目标>" --goal` 在一次 prompt 内完成 4 次模型请求，创建文件并调用 `goal_complete` 后停止；`-p "<任务>" --plan` 在 `.pi/plans/` 生成草稿 |

复现命令：

```powershell
cd packages/coding-agent
node ../../node_modules/vitest/dist/cli.js --run test/autonomy-extension.test.ts

.\pi-test.bat -p "创建 autonomy-smoke.txt，内容一行 hello。完成后调用 goal_complete 汇报" --goal
.\pi-test.bat -p "列出仓库根目录文件，给出两步整理计划" --plan
```

说明：CLI 将未知 `--` 旗标之后的第一个非旗标参数识别为旗标值，因此非交互模式下 `--goal` 与 `--plan` 必须置于提示词之后。

## 4 评审与合并状态

PR #9 已合入 main。截至本记录更新时，PR 与需求 Issue 下没有评审评论，尚未记录另一位组员按复现步骤执行的验证结果。该部分需由组内成员补充。
