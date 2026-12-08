# 实践 08：集成验收与演示（模块 C）

## 1 固定版本

| 项目 | 值 |
|---|---|
| 课程版基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e`（Pi 1.5.2） |
| 模块 C 实现提交 | `9343fedfdcf459aed3d19b859c917e3191b399e2`（分支 `course/prev-zyy`） |
| 交付版本（合并后 main） | `62bd96f8786a6861740850342e38c9b6bb7235af`（PR #9，2026-12-05 合入） |
| 需求 Issue | https://github.com/fishplasma/pi-hunnu-2026/issues/1 |
| 功能 PR | https://github.com/fishplasma/pi-hunnu-2026/pull/9 |

## 2 环境与运行方式

- 操作系统：Windows 10；Node.js v24.22.3；Pi 1.5.2（源码运行）。
- 模型：`~/.pi/agent/settings.json` 配置 deepseek / deepseek-v4-pro，凭据位于 `auth.json`。
- 扩展加载：扩展位于 `.pi/extensions/autonomy/`，项目本地自动发现，无需 `-e`；`/reload` 可重新加载。
- 启动方式：

```powershell
.\pi-test.bat                         # 交互模式
.\pi-test.bat -p "<目标文本>" --goal   # 非交互 goal，旗标置于提示词之后
.\pi-test.bat -p "<任务描述>" --plan   # 非交互 plan，无界面时生成草稿
```

- 示例与预期结果：
  - `/plan` 后输入分析类任务：只读探索，审批后按步骤执行，状态栏显示完成度，`.pi/plans/` 生成对应文件。
  - `/goal <目标>`：自动推进，模型调用 `goal_complete` 后停止并总结。
  - `/status`：显示计划与 goal 状态；`/status off` 关闭状态栏，二者继续运行。

## 3 用例与结果

证据类型：自动化指 `packages/coding-agent/test/autonomy-extension.test.ts`（faux provider，不调用真实 API）；真实模型指 deepseek-v4-pro 实测；代码审查指人工检查改动范围。

| 类型 | 用例 | 结果 | 证据 |
|---|---|---|---|
| 正常使用 | `/plan` 全流程：只读规划、批准、按步执行 | 规划阶段禁用 edit、write、powershell；批准后工具恢复；状态栏由 1/2 更新至 2/2；计划文件状态依次为 draft、executing、complete | 自动化 |
| 正常使用 | `/goal <目标>` 直至 `goal_complete` | 在一次 prompt 内完成 4 次模型请求，创建文件并调用 `goal_complete` 后停止；跨 run 的续跑分支由自动化用例覆盖 | 真实模型、自动化 |
| 正常使用 | 非交互模式生成计划 | `-p <任务> --plan` 只读探索后在 `.pi/plans/` 生成草稿 | 真实模型 |
| 边界情况 | plan 模式执行 `git push` 等越界命令 | 命令被拦截并提示；计划文件记录该命令；`echo hi` 正常执行 | 自动化 |
| 边界情况 | 模型回复缺少 `Plan:` 段 | 提示重试一次；仍缺失时仅通知用户，不进入审批 | 自动化 |
| 边界情况 | 执行中按 Escape 中断 | 进度保留；后续输入从剩余步骤继续，不保留上一次续跑消息 | 自动化 |
| 边界情况 | 达到轮次上限（`--max-turns 2`） | 两轮后停止，报告最近进展 | 自动化 |
| 边界情况 | 达到费用限制（`--max-cost 0`） | 停止并报告花费 | 自动化 |
| 边界情况 | `/goal off` 或 Escape 停止 goal | 立即停止，不再发送续跑消息 | 自动化 |
| 边界情况 | `--verify` 判卷不通过 | 询问用户继续推进或接受完成，两种选择均按预期结束 | 自动化 |
| 边界情况 | `-p` 无界面模式 | `ask_question` 提示模型自行假设；审批跳过、草稿保留；`/goal` 命令拒绝启动并提示改用 `--goal` | 自动化 |
| 回归验证 | 不加载扩展启动 | `pi --no-extensions -p "Reply with the single word: ok"` 返回 `ok`，扩展命令未注册 | 真实运行 |
| 回归验证 | plan、goal 结束后提示移除 | 结束后系统提示词不再包含 `Plan mode is active` 与 `A goal is active` | 自动化 |
| 回归验证 | 官方 plan 示例 | 步骤解析与 bash 白名单为原样复用，官方示例及其测试未修改 | 代码审查 |

自动化测试 27/27 通过；扩展独立类型检查通过；14 个文件通过 biome。

## 4 未完成项

1. 组内复验：实践 08 要求由非主要实现者重新运行并记录结果。目前 PR #9 与需求 Issue #1 下没有复验评论，需由组员执行一条正常用例与一条边界用例并记录结论。
2. 交互界面确认：审批弹窗、状态栏渲染、判卷确认框需在交互模式下人工确认；自动化用例覆盖逻辑分支，不覆盖渲染。
3. 需求 Issue 关闭：待组内复验完成后，在 #1 记录结论与交付版本，再关闭。

## 5 问题记录

- 一次交互 goal 运行中出现 `self-signed certificate in certificate chain`，原因是 Node 不信任代理的 TLS 拦截证书。Pi 重试 3 次后以模型错误结束；扩展按设计停止续跑，未向队列追加消息。处理方式为代理对 `api.deepseek.com` 直连，或设置 `NODE_EXTRA_CA_CERTS` 指向代理根证书。
- 基线 `npm run check` 的 tsc 阶段存在 91 个既有错误，原因是旧测试引用已从模型目录移除的 `claude-sonnet-4-5`，与本次改动无关。模块 C 的文件单独通过 biome 与 tsc；提交时经确认跳过 pre-commit 钩子（`--no-verify`）。
