---
title: 2026-12-20 合并 upstream/main（53 提交）：GPUI 屏幕捕获外置、ACP v2 回溯与沙箱加固
type: query
tags: [upstream, merge, fork, i18n, gpui, acp, sandbox]
created: 2026-12-20
updated: 2026-12-20
status: active
sources: []
---

# 2026-12-20 合并 upstream/main（53 提交）

## 问题

上次合并基线 `42fb30949a` 之后，上游 `upstream/main` 前进到 `ea378e1a69`，共 53 个提交、329 个文件、约 2.1 万行新增。需要把这批提交合并进 fork `main`，保留汉化与 fork 功能、解决冲突、补齐缺失汉化，版本号按用户要求保持 `1.32.0`。

本轮上游主要内容：

- Zed 版本升到 `1.35.0`（`2a8cadb181`），fork 按规则保持 `1.32.0`。
- ACP SDK 升到 5.9.0，支持 ACP v2 会话回溯（`edit_target`/`RewindTarget`/`rewind_to_cursor`）与无历史分叉修复（`56fe3b83ad`、`7de85334f1`）。
- GPUI 大更新：线性渐变 stop 顺序修复、屏幕捕获从 GPUI 移入 Zed crate（新增 `crates/screen_capture`）、scoped background execution 改为 owned GPUI tasks、GPUI 发布改为按 minor 分支。
- 沙箱加固：SSH 上传路径校验、项目 `.zed` 与 `.agents/skills` 保护、macOS seatbelt 调试与 `futimens`/`utime` 代理。
- collab 安全：guest 禁跑项目自定义 MCP、拒绝恢复已回收条目；RPC 移除 PKCS#1 v1.5 回退并限制解压上限。
- debugger 控制台新输出刷新、DAP 下载完成上报；dev container 功能选项引号与非零退出；repl 读取 kernelspec 环境变量；Wasmtime 升到 48.0.11。
- 搜索运行后保持输入焦点；折叠 excerpt 相对行号修复；增量 JSON 解析崩溃修复。
- `agent_ui` 的 ACP registry UI 抽取为共享模块 `crates/agent_ui/src/ui/registry.rs`（`b1984ab992`）。
- `cloud_api_types::Plan` 的 `Delta*` 变体改名 `Zed*`（`153e5d3599`）；`AiSettingItemSource::Registry` 改名 `AcpRegistry`。

## 冲突消解

`git merge --no-ff upstream/main` 报 15 处冲突，全部消解：

1. `.github/workflows/after_release.yml`、`publish_gpui.yml`、`release_nightly.yml`（modify/delete）：取 fork 删除，`.github/workflows/` 仅保留 `release.yml` + `run_tests.yml`。
2. `Cargo.lock`（2 块）：`fearless_simd` 取上游 `1.3.0`，`zed` 条目取 fork `1.32.0`。
3. `crates/zed/Cargo.toml`：版本行取 fork `1.32.0`；另删除上游已移除的 `gpui_platform/screen-capture`（test-support、visual-tests 两处）、`gpui_platform` 的 `screen-capture` feature 与 Windows 平台的 `gpui` `windows-manifest` feature。
4. `crates/agent_ui/src/agent_registry_ui.rs`：上游把 registry UI 抽到 `crate::ui::registry`，整文件取上游新结构，再把 `TITLE`、搜索占位符、空状态消息、链接 tooltip、平台不支持提示改为 `t!`；`RegistryPage.title` 等类型由 `&'static str` 改为 `SharedString`。
5. `crates/agent_ui/src/ui/registry.rs`（上游新增）：filter 按钮、Learn More、Retry、Install/Remove/Installed/Unavailable、`ID: {id}` 全部改 `t!`；`title`/`message`/`warning`/`tooltip` 类型改 `SharedString`；`link_button` 的 `Fn` 闭包内 `tooltip.clone()` 避免 E0507。
6. `crates/agent_ui/src/conversation_view.rs`：取上游新 `task` 逻辑（删除 fork 旧的 `resume_session_id` 分支）；`invalidate_mermaid_caches` 调用改为 fork 的 `invalidate_embedded_diagrams_caches`。
7. `crates/agent_ui/src/conversation_view/thread_view.rs`（8 块）：`needs_review` tooltip、`SandboxRow::unrestricted_writes()`、`rewind_target` 编辑提示、`source_is_representable` 文案、payment 错误文案、`render_resume_notice` 删除、review-before-sending 分支，全部取上游结构并套 `t!`；删除 fork 侧已无调用的 `render_resume_notice`。
8. `crates/settings_ui/src/page_data.rs`：保留上游新增 `Focus Results on Confirm` 设置项（`search.focus_results_on_confirm`）并汉化，保留 fork 的 `seed_search_query_from_cursor` 汉化；数组长度 10→11。
9. `crates/settings_ui/src/pages/sandbox_settings.rs`：保留 fork 的 `t!` 调用，删除上游 `DOMAINS_DESCRIPTION` 常量；`render_list_section` 签名改 `impl Into<SharedString>`；两处描述补 `exceptions = agent::SANDBOX_WRITE_EXCEPTIONS` 参数。
10. `crates/title_bar/src/plan_chip.rs`：采用上游 `Plan::ZedTrial`/`ZedPayAsYouGo` 新名，保留 fork 的 `t!` 标签。
11. `crates/ui/src/components/ai/ai_setting_item.rs`：采用上游 `Self::AcpRegistry`，保留 fork 的 `t!`。
12. `crates/auto_update/src/auto_update.rs`：取 fork 自建 GitHub Releases 通道（`select_github_asset`），上游改回 zed.dev `/releases/.../asset` 的改动不适用。
13. `crates/call_hierarchy/src/call_hierarchy.rs`、`crates/lsp_command_selector/src/lsp_command_selector.rs`：导入取 fork 侧（多行 `use` + `t!`），同时采用上游 `fuzzy::match_strings` 新签名（`Arc<Vec<T>>` + `Default::default()` 取消标志）。

## 编译失败链

1. `crates/zed/Cargo.toml`：`gpui_platform` 报 `screen-capture` feature 不存在、`gpui` 报 `windows-manifest` feature 不存在。上游已把屏幕捕获移入 `crates/screen_capture` 并移除 Windows 平台单独依赖；删除这三处 feature 后通过。
2. `acp_thread`：E0425 `AcpBetaFeatureFlag` 未找到、E0599 `has_flag` 未找到。上游新增 `use feature_flags::{AcpBetaFeatureFlag, FeatureFlagAppExt as _};`，fork 侧缺失；补导入。
3. `agent_ui`：`t!` 返回 `Cow<'_, str>`/`String`，赋给 `SharedString` 位置需 `.into()`；`Label::new` 的 `if/else` 两分支类型不一致，改用 `.into_owned()` 统一为 `String`；`invalidate_mermaid_caches` 上游名与 fork `invalidate_embedded_diagrams_caches` 不一致，改调用 fork 方法。
4. `lsp_command_selector`/`call_hierarchy`：`match_strings` 签名改为 `Arc<Vec<T>>` + `Arc<AtomicBool>`，fork 旧的 `as_slice()`/`&AtomicBool::new(false)` 失效；采用上游调用并清理未使用的 `AtomicBool` 导入。
5. 链接期 `-lX11-xcb` 找不到：本机只有 `libX11-xcb.so.1`，缺 dev 软链；用 `LIBRARY_PATH` 指向 `tmp/libs/libX11-xcb.so` 软链解决（不改系统）。
6. `webrtc-sys` 构建脚本重新下载 WebRTC 超时：用 `LK_CUSTOM_WEBRTC` 指向 `target/debug/build/webrtc-sys-*/out/webrtc-0001d84-4/linux-x64-release` 复用已下载产物。

## 汉化补齐

- 新增键：`agent_ui.agent_registry_ui.visit_agent_license`；`agent_ui.thread_view.scroll_to_end_to_send`、`review_prompts_from_external_links`、`editing_removes_later_messages`、`review_before_sending_scroll_description`、`all_paths_except`、`soft_wrap_required_until_reviewed`、`previous_messages_unavailable`、`previous_messages_unavailable_description`；`settings_ui.page_data.search_focus_results_on_confirm_title`/`_description`。
- 更新键：`agent_ui.thread_view.delta_plan_message` 改为上游新文案；`settings_ui.sandbox_settings.allow_all_fs_writes_description`、`write_paths_description` 改为带 `%{exceptions}` 的动态文案。
- 删除死键：上游重写 `conversation_view.rs`/`thread_view.rs`/`agent_registry_ui.rs` 后失效的 31 个键（`agent_ui.conversation_view.*` 26 个、`agent_ui.thread_view.all_done`/`cancelled`/`finished`/`task_count`、`agent_ui.agent_registry_ui.missing_registry_entry`），en 与 zh-CN 同步删除。
- `scripts/i18n/check-missing-keys.py` 0 问题（en 4054 / zh-CN 4054）。

## 验证

- `cargo check --workspace --all-targets` 通过。
- `cargo clippy --workspace --all-targets -- -D warnings` 通过。
- `cargo fmt --all --check` 通过。
- `script/check-todos`、`script/check-keymaps` 通过（脚本为 CRLF，用 `bash <(sed 's/\r$//' ...)` 执行）。
- 测试：agent_ui 325、acp_thread 208（1 ignored）、agent_servers 611、settings_ui 20、title_bar 25、ui 9、call_hierarchy 72、lsp_command_selector 8、auto_update 116，共 1394 项全过。
- `scripts/check-upstream-added.py 42fb30949a upstream/main` 的缺失行逐条确认为汉化替换、fork 特性保留或类型调整，无上游逻辑丢失。

## 复发预防

- 合并后先跑 `cargo check`，重点看依赖 feature 名：上游移除 feature 时（如 `screen-capture`、`windows-manifest`）fork 的 `Cargo.toml` 会报「feature 不存在」。
- 上游重构共享 UI 时（如 registry 抽取），新模块的硬编码文案要一并本地化，否则出现「新文件无 `t!`」的漏译。
- 上游重写大文件后，用「HEAD 引用的键 − 当前引用的键」找出新死键，避免 locale 膨胀。
- `t!` 返回 `Cow`/`String`，赋给 `SharedString` 需 `.into()`；`Fn` 闭包捕获 `SharedString` 需 `.clone()`。
- 测试链接缺 dev 软链时用 `LIBRARY_PATH` 指向本地软链，不改系统。

## 关联

- [2026-12-13 合并记录](upstream-merge-2026-12-13.md)
- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
