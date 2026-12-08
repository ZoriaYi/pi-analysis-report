# 实践 08｜集成验收与演示（个人记录 · 模块 C）

## 一、固定版本

| 项目 | 值 |
|---|---|
| 课程版基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e`（Pi 1.5.2） |
| 模块 C 实现提交 | `9343fedfdcf459aed3d19b859c917e3191b399e2`（分支 `course/prev-zyy`） |
| 交付版本（合并后 `main`） | `62bd96f8786a6861740850342e38c9b6bb7235af`（PR #9，2026-12-05 合入） |
| 需求 Issue | https://github.com/fishplasma/pi-hunnu-2026/issues/1 |
| 功能 PR | https://github.com/fishplasma/pi-hunnu-2026/pull/9 |
| 任务 Issue | #7、#8、#10 |

## 二、环境、安装与启动

- 操作系统：Windows 10；Node.js v24.22.3；Pi 1.5.2（源码运行）。
- 模型：`~/.pi/agent/settings.json` 配置 `deepseek` / `deepseek-v4-pro`，`auth.json` 中已配置该 Provider 凭据。
- 扩展加载：扩展位于小组仓库 `.pi/extensions/autonomy/`，项目本地自动发现（目录在信任列表中），无需 `-e`；`/reload` 可热重载。
- 启动方式：

```powershell
.\pi-test.bat                      # 交互模式
.\pi-test.bat -p "<目标文本>" --goal  # 非交互 goal（旗标必须放在提示词之后）
.\pi-test.bat -p "<任务描述>" --plan  # 非交互 plan（无界面时产出草稿，不弹审批）
```

- 示例输入与预期结果（与扩展 README 一致）：
  - `/plan` + “分析 packages/tui/src 并给出整理计划” → 只读探索 → 审批 → 执行时 widget 显示 `[x]/[ ]` 进度，`.pi/plans/` 生成对应文件。
  - `/goal 修复 README 里的错别字` → 自动多轮推进，模型调用 `goal_complete` 后停止并总结。
  - `/status` 显示当前计划与 goal；`/status off` 后 widget 关闭但两者照常运行。

## 三、三类用例与结果

证据类型说明：**自动化** = `packages/coding-agent/test/autonomy-extension.test.ts`（faux provider，不调真实 API）；**真实模型** = deepseek-v4-pro 实测；**待复验** = 需要交互界面或由非主要实现者执行。

| 用例 | 做什么 | 实际结果 | 证据 |
|---|---|---|---|
| 正常使用 | `/plan` 全流程：只读规划 → 审批“批准并执行” → 按步执行并标记 `[DONE:n]` | 规划轮禁用 `edit`/`write`/`powershell`；审批后工具恢复；widget 显示 1/2、2/2；计划文件状态由 draft → executing → complete | 自动化 |
| 正常使用 | `/goal <目标>` 自动推进直至 `goal_complete` | `-p "<目标>" --goal` 真实模型在一次 prompt 内连续 4 次模型请求，创建文件并调用 `goal_complete` 后停止；跨 run 的自动续跑分支由自动化用例覆盖 | 真实模型 + 自动化 |
| 正常使用 | `/plan` 在非交互模式产出计划并落盘 | `-p "<任务>" --plan` 只读探索后生成 `.pi/plans/2026-12-03-<主题>.md`，状态 draft | 真实模型 |
| 边界情况 | plan 模式中执行 `git push` 等越界命令 | 命令被拦截并提示；计划文件 `## Blocked commands` 记录该命令；`echo hi` 正常放行 | 自动化 |
| 边界情况 | 模型回复缺少 `Plan:` 段 | 自动要求重试一次；仍缺失则仅通知用户，不弹审批 | 自动化 |
| 边界情况 | 执行中按 Escape 中断 | 进度保留（0/2 或已完成部分）；下一次输入从剩余步骤继续，不残留在上一个 prompt 的续跑消息 | 自动化 |
| 边界情况 | `/goal --max-turns 2` 达到轮次上限 | 两轮后停止，卡片与通知汇报最近进展 | 自动化 |
| 边界情况 | `/goal --max-cost 0` 达到费用预算 | 停止并汇报花费 | 自动化 |
| 边界情况 | `/goal off` / Escape 停止 goal | 立即停止，不再发送续跑消息 | 自动化 |
| 边界情况 | `--verify` 判卷不通过 | 询问用户：继续推进或接受完成；两种选择均按预期收敛 | 自动化 |
| 边界情况 | `-p` 无界面模式 | `ask_question` 降级为“自行假设并继续”；审批跳过、草稿保留；`/goal` 命令拒绝启动并提示改用 `--goal` | 自动化 |
| 回归验证 | 不加载扩展启动 | `pi --no-extensions -p "Reply with the single word: ok"` 正常返回 `ok`；扩展命令均未注册 | 真实运行 |
| 回归验证 | plan/goal 结束后不残留提示段 | 自动化断言：结束后系统提示词中不再包含 `Plan mode is active` 与 `A goal is active` | 自动化 |
| 回归验证 | 官方 plan 示例行为 | 步骤解析与 bash 白名单为原样复制，官方示例与其测试未被修改 | 代码审查 |

自动化测试汇总：27/27 通过。扩展独立类型检查通过，14 个文件通过 biome。

## 四、未完成项（如实记录）

1. **组内复验尚未留痕**：实践 08 要求由非主要实现者重新运行并记录结果，目前 PR #9 与需求 Issue #1 下均无评审/复验评论。需要组员按上表任选一条“正常使用”与一条“边界情况”执行并评论，随后在本记录与需求 Issue 中补链接与结论。
2. **交互界面人工验收**：审批弹窗、widget 渲染、判卷确认框的视觉效果需在 TUI 中人工确认；自动化用例覆盖了逻辑分支，但不覆盖渲染。
3. **需求 Issue 尚未关闭**：待组内复验通过后，在 #1 留下结论与交付版本链接，再移入 Done 并关闭。

## 五、遇到的问题

- 一次交互 goal 运行中出现 `self-signed certificate in certificate chain`（Node 不信任代理的 TLS 拦截证书），Pi 重试 3 次后以“模型出错”收尾。该现象由网络代理环境导致，非扩展缺陷；扩展按设计未继续续跑，也未污染消息队列。处理方式：代理对 `api.deepseek.com` 直连，或设置 `NODE_EXTRA_CA_CERTS` 指向代理根证书。
- 基线 `npm run check` 的 tsc 阶段存在 91 个既有错误（旧测试引用已从模型目录移除的 `claude-sonnet-4-5`），与本次改动无关；模块 C 的文件单独通过 biome 与 tsc。提交时经确认跳过 pre-commit 钩子（`--no-verify`）。

## 六、给组内验收 Issue 的本模块段落（可直接引用）

```markdown
### 模块 C：自主执行闭环（负责人 zouyanyi）
- 交付版本：62bd96f8786a6861740850342e38c9b6bb7235af（PR #9）
- 实现：.pi/extensions/autonomy/（plan 审批执行、goal 自动续跑、status），14 个文件
- 验证：自动化 27/27 通过；deepseek 实测 -p --goal 与 -p --plan；无扩展启动回归通过
- 待复验：TUI 审批/widget 渲染；请评审人按 README 跑一条正常用例与一条边界用例
```
