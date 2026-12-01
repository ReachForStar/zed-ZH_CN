---
title: 智能体面板内置命令（/compact、/reload）
type: entity
tags: [agent, acp, slash-command, agent_ui, context-server]
created: 2026-12-01
updated: 2026-12-01
sources: []
status: active
---

# 智能体面板内置命令（/compact、/reload）

智能体面板的斜杠命令由智能体侧公布，原生智能体（`crates/agent`）目前公布两个内置命令：`/compact` 压缩上下文，`/reload` 重新读取面板资源。`/reload` 为汉化 fork 新增，语义参考 pi 的 `/reload`（重读设置、技能、上下文文件），在 Zed 里落成「不发起模型回合、直接刷新发现结果并留一条可关闭提示」。

## 命令的诞生与流转

1. **登记**：`NativeAgent::build_available_commands_for_project` 把 `compact` 与 `reload` 组合成 `acp_v2::AvailableCommand`，挂 `acp_thread::CommandCategory::Native` 分类（面板据此归入「内置」组），再拼接 MCP prompt 与技能命令。命令名同时交给 `ambiguous_mcp_prompt_names` 当保留名：同名 MCP prompt 强制加服务器前缀（`/<server>.reload`），未加前缀的 `/reload` 永远走内置命令。
2. **路由**：`NativeRetryAction::for_prompt` 在解析出未限定的 `/reload` 时返回 `NativeRetryAction::Reload`。判定顺序是 compact → reload → 带作用域技能 → MCP prompt → 未限定技能 → 普通提示词，因此内置命令优先于同名技能。
3. **执行**：`NativeAgentConnection::execute_retry_action` 把 `Reload` 分派给 `NativeAgent::send_reload_command`，它同步刷新资源后直接返回 `StopReason::EndTurn`；`drive_execution` 收到这个结果照常收尾（`finish_local_turn` + 置 Idle），因此面板不会卡在「生成中」，也不会产生任何模型请求。
4. **记录**：提交路径对非 `Prompt` 分支写入空的用户消息内容，所以 `/reload` 只作为可见气泡出现，不进入模型历史；面板侧的 `send_command_queueing_remainder` 会把 `/reload` 之后的文字拆成后续消息，不会丢弃。

## `/reload` 的刷新范围

| 对象 | 入口 | 说明 |
| --- | --- | --- |
| 全局技能扫描 | `NativeAgent::ensure_skills_scan_started` | 仅在 `SkillsState::Idle` 时重扫 `~/.agents/skills`；已在 `Watching` 时由目录监听负责，不重复启动监听 |
| 项目上下文（规则文件、技能目录） | `ProjectState::project_context_needs_refresh` | 触发 `maintain_project_context` 重建，重建后把变化推给项目内所有会话的可用命令列表 |
| MCP 服务器 | `ContextServerStore::reload_settings` | 重新解析工作区 settings 中的 `context_servers`，按配置差异增量启停；配置未变的服务器保持运行 |
| 会话内提示 | `AcpThread::push_notice` | 写入 `Info` 级 notice（面板在消息区下方渲染、可关闭）；同名提示先移除再插入，重复执行只留一条 |

设置文件本身由 `SettingsStore` 的文件监听热加载，`/reload` 不负责重读 settings.json；它补的是监听可能漏掉的派生状态（技能目录扫描、项目上下文缓存、MCP 服务器协调）。

## 外部 ACP 智能体的同名能力

命令由智能体侧公布，Zed 不往外部智能体的命令表里注入任何条目（`AcpThreadEvent::AvailableCommandsUpdated` → `SessionCapabilities::set_available_commands` 是唯一来源），所以结论分三层：

1. **外部智能体可以自己实现 `/reload`**：在 ACP `available_commands_update` 里公布 `reload`，面板就会列出它；输入后因外部命令不带 `CommandCategory::Native` meta，`leading_native_command` 返回 `None`，原文（含 `/reload`）作为普通提示词下发，由 CLI 自己解析执行。反馈可用 ACP v1 `SessionUpdate::Notice` 推送，`notices::from_v1` 转成 v2 notice 后与原生 notice 共用 `render_session_notices` 渲染。
2. **它刷新不了 Zed 侧资源**：技能目录扫描与项目上下文缓存属于 `NativeAgent`；Zed 的 MCP 服务器列表只在 `NewSessionRequest.mcp_servers`（会话创建/加载）时下发，ACP 没有会话中途更新 MCP 的请求，因此外部智能体在会话内改不了 Zed 侧 MCP 配置，只能换新会话。
3. **要让 Zed 侧刷新也覆盖外部智能体，必须改客户端**：`thread_view::send` 已有客户端拦截斜杠命令的先例（`/login`、`/logout` 是纯文本判断，不经智能体），照此可在发送前拦截 `/reload`，做 `ContextServerStore::reload_settings` 与提示展示；MCP 部分仍受协议限制（新会话才生效）。

## 相关代码

- `crates/agent/src/agent.rs`：`COMPACT_COMMAND_NAME` / `RELOAD_COMMAND_NAME`、`build_available_commands_for_project`、`NativeRetryAction`、`send_compact_command` / `send_reload_command`
- `crates/project/src/context_server_store.rs`：`reload_settings`（公有入口，内部复用私有 `available_context_servers_changed`）
- `crates/zed_i18n/locales/{en,zh-CN}/agent.*.toml`：`agent.commands.reload_description`、`agent.commands.reload_notice_title`、`agent.commands.reload_notice_description`（命令描述与提示走 `t!`，口径见 [汉化口径与批量替换工作流](../concepts/i18n-localization-workflow.md)）
- 测试：`agent.rs` 的 `test_built_in_commands_are_available`、`test_native_reload_command_runs_no_model_turn`、`test_ambiguous_mcp_prompt_names`

## 待确认

- 面板侧对 notice 的渲染位置与关闭行为未单独写测试，靠 `thread_view` 既有的 `render_session_notices` 覆盖；后续如需强约束可补 agent_ui 侧用例。
- `/compact` 的命令描述仍是硬编码英文，未纳入 `zed_i18n`；与本页新增的 `reload` 键存在同类差异，等下一次统一处理命令文案时收敛。
