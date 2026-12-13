---
title: 2026-12-13 合并 upstream/main（23 提交）：Windows 安装器重写、ACP 会话分叉与汉化补齐
type: query
tags: [upstream, merge, fork, i18n, windows, acp]
created: 2026-12-13
updated: 2026-12-13
status: active
sources: []
---

# 2026-12-13 合并 upstream/main（23 提交）

## 问题

上次合并基线 `1ca4abb38f` 之后，上游 `upstream/main` 前进到 `42fb30949a`，共 23 个提交、125 个文件。需要把这批提交合并进 fork `main`，保留汉化与 fork 功能、解决冲突、补齐缺失汉化，版本号按用户要求保持 `1.32.0`。

本轮上游主要内容：

- Windows 安装器重写：`crates/zed/resources/windows/zed.iss` 从 1418 行精简到 485 行，`auto_update_helper` 改走新的 `updater.rs`/`appx.rs` 与 `TaskDialog` 流程，`explorer_command_injector` crate 被新的 `explorer_command` crate 取代，`AppxManifest.xml` 改为 `AppxManifest.xml.in` 模板在打包时替换占位符。
- ACP SDK 升到 5.8.0（`agent-client-protocol = "=5.8.0"`），新增 `session/fork` 与 `cursor_update`：`AcpThread` 增加 `SessionCursors`、`AcpThreadEvent`、`apply_cursor_update`、`fork_cursor_at_end`；`TokenUsage.max_tokens`/`used_tokens` 由 `u64` 改为 `Option<u64>`。
- dev container 打开前询问 worktree 信任（`recent_projects/remote_servers.rs`、`workspace.rs`），受限模式弹窗新增 "Dev containers from starting" 一条。
- 调试器面板窄屏/侧停靠布局修复（`debugger_panel.rs` 大幅重写）。
- git 拒绝以 `-` 开头的分支名与提交引用；编辑器多字节字符后取消注释修复；C++ 内建类型高亮；`gopls` 语义 token 修饰符；README 截图。
- GPUI 发布工作流 `publish_gpui.yml` 调整（本仓库不引入）。

## 冲突消解

`git merge --no-ff upstream/main` 报 7 处冲突，全部消解：

1. `.github/workflows/publish_gpui.yml`（modify/delete）：取 fork 删除，`.github/workflows/` 仅保留 `release.yml` + `run_tests.yml`。
2. `crates/agent_ui/src/conversation_view/thread_view.rs`（`render_token_usage` 两处）：取上游新逻辑。上游把 `usage` 改成 `Option` 并新增「已知用量但无窗口上限」的纯文本标签兜底，fork 旧的「`max_tokens == 0` 直接 `return None`」被上游更完整的处理取代；`progress_ratio` 取上游 `used_tokens / max_tokens`（上游已在前面过滤 `max_tokens > 0`）。
3. `crates/debugger_ui/src/debugger_panel.rs`（733–1088 行大块）：上游重写工具栏布局，冲突块内 8 处英文写死。做法是整块取上游，再按 fork 既有键重新套 `t!`：`confirm_terminate_message`/`confirm_yes`/`confirm_no`（还原 `cx.prompt` 的 `&message`/`&[&*yes, &*no]` 形态）、`start_debug_session`、`edit_debug_json`、`open_documentation`、`open_adapter_logs`、`close_panel`、`pause_program`、`continue_program`、`continue_thread`、`step_over`、`step_in`、`step_out`、`rerun_session`、`terminate_thread`、`terminate_all_threads`、`detach`、`step_back_history`、`current_state`、`history_entry`、`new_session`、`debugger_docs`、`debugger_extensions`、`breakpoints_title`、`no_breakpoints`。`terminate_thread` 的标签落在 `Fn` tooltip 闭包里，`Cow` 不能移动，改 `label.clone()`（否则 E0507）。
4. `crates/recent_projects/src/remote_servers.rs`：`use` 两侧合并，保 `use zed_actions::OpenDevContainer;` 与 `use zed_i18n::t;`（按字母序）。
5. `crates/workspace/src/security_modal.rs`：取 fork 的 `t!` 结构，补上游新增的 `Dev containers from starting` 条目与扩写的 `review_settings` 文案（`.zed/settings.json and .devcontainer`）。
6. `crates/zed/resources/windows/zed.iss`：取上游整份重写。fork 旧的唯一改动是给 `[UninstallRun]` 补 `RunOnceId`，上游新写法 `auto_update_helper.exe ... RunOnceId: "RemoveExplorerCommandAppx"` 已包含，语义等价。
7. `script/bundle-windows.ps1`：取上游新逻辑（`AppxManifest.xml.in` 模板替换、打包到 `appx\Zed.appx`），保留 fork 的「动态定位 `makeAppx.exe`」补丁——上游又把 SDK 路径硬编码回 `10.0.26100.0`，GitHub 公共 runner 上可能不存在。

## 编译失败链

1. `acp_thread`：fork 的 `auto_compact_threshold_reached` 直读 `usage.max_tokens == 0` / `usage.used_tokens >= tokens`，字段改 `Option<u64>` 后 E0308/E0599/E0605/E0277。按 Option 语义重写：`window = max_tokens.filter(|m| *m > 0)`，无窗口时只支持 `TokensUsed` 绝对阈值，其余分支先解出 `used`；三条日志改用 `unwrap_or_default()` 格式化。
2. `debugger_ui`：`terminate_thread` 标签 `Cow` 移入 `Fn` 闭包 E0507，改 `label.clone()`（见上）。
3. `agent_ui`：`thread_view.rs` 的 `use crate::completion_provider::{AvailableSkill, PromptLocalCommand}` 自动合并时丢了上游新增的 `pluralize`，报 E0425 `cannot find function pluralize`；补回导入。

## 汉化补齐

- 新增键：`agent_ui.agent_panel.fork_thread`（Fork Thread / 派生对话）、`workspace.security_modal.dev_containers_from_starting`（Dev containers from starting / 启动开发容器）。
- 改值：`workspace.security_modal.review_settings` 的 en/zh-CN 两侧同步扩为含 `.devcontainer` 的文案。
- `python3 scripts/i18n/check-missing-keys.py` → 静态引用 3990 键、en 4078、zh-CN 4078、问题 0。
- 未汉化项（非回归，保持既有口径）：`auto_update_helper` 的 Windows 更新对话框文案（`.rc` 资源与 `MessageBoxW` 标题）自 HEAD 起即未汉化，本轮上游新增的 `Error: Zed update failed.` 同属该二进制；`explorer_command` 的 `Open with Zed` 只是注册表 `Title` 读取失败时的兜底（真实标题由 `zed.iss` 的 `{cm:OpenWithContextMenu}` 经 `zh-cn.isl` 本地化）。

## 上游新增行核对

`python3 scripts/check-upstream-added.py 1ca4abb38f upstream/main` 报 3 个文件缺失行，全部属「`t!` 替换」：

- `agent_panel.rs`：`menu.entry("Fork Thread"...)` → `t!`。
- `debugger_panel.rs`：6 个工具提示英文 → `t!`。
- `security_modal.rs`：3 行（review 文案与两条 bullet）→ `t!`。

无真实丢失。

## 验证

- `cargo check --workspace --all-targets`：通过（`LK_CUSTOM_WEBRTC` + `CXXFLAGS=-fpermissive`）。
- `cargo clippy --workspace --all-targets -- --deny warnings`：0 error / 0 warning。
- `cargo fmt --all --check`：通过；`python3 scripts/normalize-crlf.py` 还原新增/改动文件 CRLF。
- 测试（`LC_ALL=C LANG=C`、`LIBRARY_PATH=tmp/libshim`）：
  - `acp_thread` 324、`agent_servers` 206（1 忽略）、`debugger_ui` 69、`dev_container` 140 全过。
  - `workspace` 94、`recent_projects` 46、`git` 317 全过。
- 版本：`crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目保持 `1.32.0`，未打标签、未改 `RELEASE_NOTES.md`。

## 复发预防

- 上游把 `TokenUsage` 用量字段包成 `Option` 后，fork 所有直读 `used_tokens`/`max_tokens` 的判定都要先解出 `Option`（合并后 `rg -n 'used_tokens|max_tokens' crates/acp_thread crates/agent_ui` 核对）。
- 把英文写死的工具提示替换成 `t!` 后，若落在 `Fn`/`FnMut` 闭包（tooltip、回调）必须 `.clone()`。
- 上游重写 Windows 安装/打包脚本时，fork 的「动态定位 `makeAppx.exe`/`Launch-VsDevShell`」「下载重试」补丁要在新结构上重新套，不能整份取上游。
- 自动合并保留一侧 `use` 列表时，上游同一行新增的名字会静默丢失（如 `pluralize`），`cargo check` 才暴露。

## 关联

- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [合并 upstream/main（2026-12-13，23 提交）](../specs/upstream-merge-2026-12-13.md)
