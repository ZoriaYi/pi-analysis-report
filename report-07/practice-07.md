# 实践 07｜GitHub Projects 协作开发（个人记录 · 模块 C）

- 组号：第 15 组
- 小组仓库：https://github.com/fishplasma/pi-hunnu-2026
- 小组看板：https://github.com/orgs/fishplasma/projects/1
- 需求 Issue：https://github.com/fishplasma/pi-hunnu-2026/issues/1
- 本任务 Issue：
  - #7 增强 plan 模式（计划落盘与执行前审批，含 ask_question 工具）https://github.com/fishplasma/pi-hunnu-2026/issues/7
  - #8 实现 goal 自动续跑 https://github.com/fishplasma/pi-hunnu-2026/issues/8
  - #10 实现 /status 状态汇总与常驻开关 https://github.com/fishplasma/pi-hunnu-2026/issues/10
- 功能 PR：https://github.com/fishplasma/pi-hunnu-2026/pull/9 （Closes #7, Closes #8, Refs #1）
- 工作分支：`course/prev-zyy`
- 实现提交：`9343fedfdcf459aed3d19b859c917e3191b399e2`
- 合并提交：`62bd96f8786a6861740850342e38c9b6bb7235af`（2026-12-05 合入 `main`）

## 一、任务拆分与认领

小组按模块 A/B/C 分工，本人负责模块 C「自主执行闭环」。看板上的三条任务 Issue 均指派给本人，交付物写明为 `.pi/extensions/autonomy/` 下的功能实现 PR。

| Issue | 交付物 | 状态 |
|---|---|---|
| #7 plan 模式 + `ask_question` | 功能实现 PR | 已随 PR #9 完成并关闭 |
| #8 `/goal` 自动续跑 | 功能实现 PR | 已随 PR #9 完成并关闭 |
| #10 `/status` 状态汇总 | 功能实现 PR | 实现已随 PR #9 合入；Issue 待关闭 |

## 二、完成的工作

纯扩展实现，不改 Pi 源码，共 14 个文件（约 2,172 行新增）：

```
.pi/extensions/autonomy/
├── index.ts          装配入口，plan/goal/status 共享一个 widget
├── ask-question.ts   ask_question 工具（选项 + 自由输入；无界面降级）
├── plan-mode.ts      /plan：只读门禁、审批、执行进度、会话恢复
├── plan-utils.ts     官方示例的步骤解析与 bash 白名单（原样复制）
├── plan-file.ts      .pi/plans/ 计划文件读写与解析
├── goal.ts           /goal 续跑、goal_complete、轮次/费用上限
├── goal-judge.ts     --verify 判卷模型调用
├── status-command.ts /status 与 widget 开关
├── status-view.ts    单 widget 多分段视图
├── notice.ts         通知卡片（只显示，不进模型上下文）
├── messages.ts       助理消息读取与花费统计
├── README.md         用法、验收步骤与设计取舍
└── tsconfig.json     独立类型检查
packages/coding-agent/test/autonomy-extension.test.ts   27 个用例
```

关键实现点：

- 只读约束与执行提示通过系统提示词 `sections`（`autonomy-plan` / `autonomy-goal`）注入，退出后自动消失；同一次 prompt 内的续跑不触发 `before_agent_start`，因此批准计划的执行指令改由 `agent_settled` 发出，保证新段落在下一个请求生效。
- plan 的 bash 白名单逐字复用官方示例，额外禁用无只读白名单的 `powershell`（Windows 缺口）。
- goal 续跑挂在 `agent_end`（`deliverAs: "followUp"`），中断与出错收尾挂在 `agent_settled`，避免与 Pi 自身的重试机制抢跑，也不会把续跑消息残留在队列里。

## 三、评审与合并

- 开发分支 `course/prev-zyy`，未直接修改 `main`；PR #9 以 `Closes #7`、`Closes #8`、`Refs #1` 关联任务与需求。
- 2026-12-05 合入 `main`，合并提交 `62bd96f`。
- **待补**：PR #9 目前没有组内评审评论（项目要求由另一位组员运行至少一个用例并留意见）。补齐方式是请组员按 PR 中的复现步骤跑一条用例并评论，之后在本记录追加链接。

## 四、验证结果

| 项目 | 结果 |
|---|---|
| 自动化测试 | 27/27 通过（faux provider，不调真实 API） |
| 扩展类型检查 | `npx tsc -p .pi/extensions/autonomy` 通过 |
| 格式/静态检查 | 14 个文件通过 biome |
| 真实模型冒烟（deepseek-v4-pro） | `-p "<目标>" --goal` 一次 prompt 内连续 4 次模型请求，写文件并调用 `goal_complete` 汇报后停止；`-p "<任务>" --plan` 只读探索后在 `.pi/plans/` 生成草稿 |
| 交互验收 | 审批弹窗、widget 渲染、判卷确认框由组内复验（见实践 08） |

复现：

```powershell
cd packages/coding-agent
node ../../node_modules/vitest/dist/cli.js --run test/autonomy-extension.test.ts

.\pi-test.bat -p "创建 autonomy-smoke.txt，内容一行 hello。完成后调用 goal_complete 汇报" --goal
.\pi-test.bat -p "列出仓库根目录文件，给出两步整理计划" --plan
.\pi-test.bat   # 交互验收：/plan、/goal、/status off
```

注意：CLI 会把未知 `--` 旗标后的第一个非旗标参数当作其值，非交互模式必须写成 `pi -p "文本" --goal`（旗标在后）。

## 五、课程作业 Issue（个人提交，待粘贴）

> 标题：`实践课7：Pi Agent小组协作开发 [zouyanyi]`

```markdown
- 组号：第 15 组
- 小组 Project 看板：https://github.com/orgs/fishplasma/projects/1
- 实践 06 的小组需求 Issue：https://github.com/fishplasma/pi-hunnu-2026/issues/1
- 我负责的任务 Issue：
  - https://github.com/fishplasma/pi-hunnu-2026/issues/7
  - https://github.com/fishplasma/pi-hunnu-2026/issues/8
  - https://github.com/fishplasma/pi-hunnu-2026/issues/10
- 我的贡献：负责模块 C「自主执行闭环」，完成 plan 模式（ask_question、只读门禁、执行前审批、计划落盘、进度跟踪）、/goal 自动续跑（轮次/费用上限、判卷、-p 模式保护）、/status 与共享 widget；共 14 个文件与 27 个自动化测试，PR #9 已合入 main。
- 贡献证据：
  - PR：https://github.com/fishplasma/pi-hunnu-2026/pull/9
  - 实现提交：https://github.com/fishplasma/pi-hunnu-2026/commit/9343fedfdcf459aed3d19b859c917e3191b399e2
  - 测试：https://github.com/fishplasma/pi-hunnu-2026/blob/main/packages/coding-agent/test/autonomy-extension.test.ts
```

提交位置：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues
