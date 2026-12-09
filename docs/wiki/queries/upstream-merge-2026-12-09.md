---
title: 2026-12-09 合并 upstream/main（193 提交）：GPUI 外置与汉化补齐
type: query
tags: [upstream, merge, fork, i18n, gpui]
created: 2026-12-09
updated: 2026-12-09
status: active
---

# 2026-12-09 合并 upstream/main（193 提交）：GPUI 外置与汉化补齐

## 背景

上游 `upstream/main` 从 `9fa23a0cf0` 前进到 `4541b987df`，共 193 个提交、843 个文件变更（+36578 / −219743）。最大变化是提交 `2b464f8cac` 把 GPUI 整体迁到 `zed-industries/gpui` 仓库：本仓库删除 `crates/gpui`、`gpui_linux`、`gpui_windows` 等 168+ 个 GPUI 文件，`Cargo.toml` 改为 git 依赖 `rev = 72729192efec27c9f1072f5fba3c272dc38ee2fa`。上游 `crates/zed/Cargo.toml` 版本已预升到 `1.33.0`，按用户要求保持 fork 的 `1.31.0`，未打标签。

合并提交 `c18f57a849`。工作区核对：`git diff 9fa23a0cf0 HEAD -- crates/gpui*` 为空，fork 没有 GPUI 源码改动；唯一的 fork 侧 GPUI 修补是 `crates/gpui_windows/build.rs` 对 `where.exe` 多路径的处理，外置后的 `gpui_d3d11/build.rs` 已重写、不再使用该逻辑，删除不造成回归。

## 冲突与消解（33 个冲突路径）

- **版本行**：`crates/zed/Cargo.toml` / `Cargo.lock` 取 `1.31.0`；`Cargo.lock` 先取上游版本，再由 `cargo metadata` 重裁，补回 `zed_i18n`、`ratex-*` 等 fork 依赖。
- **工作区依赖**：`Cargo.toml` 的上游删除与 fork 新增行冲突，保留 `ratex-layout/parser/svg/types`（`crates/markdown` 仍使用），删除无人引用的 `raw-window-handle`。
- **AGENTS.md**：上游把 `.rules` 内容改成普通 `AGENTS.md` 文件，fork 的 `AGENTS.md` 是指向 `.rules` 的符号链接。按 fork 约定保留两者，删除 git 生成的 `AGENTS.md~upstream_main` 残留。
- **workflow**：保留 fork 的 `release.yml` + `run_tests.yml` 精简 CI；删除上游新增的 `publish_gpui.yml` 与 fork 已删除的 `pr_issue_labeler.yml`。
- **Windows ConPTY**：`script/bundle-windows.ps1` 取上游新版本号 `1.25.3131.0`，保留 fork 的下载重试、已完成跳过与中文提示；`crates/zed/build.rs` 取上游重构后的 `install_conpty` 调用。
- **通知**：上游改用原生通知，`notify_with_sound` 去掉 `IconName`，新增 `notify_for_action` 与 `ToolAuthorizationReceived` / `ElicitationResponded` 分支；冲突处保留 `t!` 文案并改用上游方法，`agent_notification.rs` 随上游删除，清掉对应死键。
- **搜索占位符**：上游把 `set_placeholder_text` 从 render 移到编辑器构造；取上游结构，占位符仍走 `t!("search.buffer.*")`。
- **git 面板**：`GitWorktreeListChanged` 保留并改用上游 `reset_git_access()`；历史列表取上游新容器与 `key_context`，占位文案走 `t!`；Flat 视图取上游 `visible_flat_entry_indices` 逻辑。
- **git 工具提示 / 右键菜单**：取上游 `Tooltip::with_meta_in`、`parent_key_context`、`compare_button` 等新结构，文案保留 `t!`。
- **设置页**：上游新增 `agent.terminal_output_limit_bytes` 项并重排 Thinking Display；补回新项（新键），Thinking Display 继续使用既有汉化键。
- **Delta 套餐**：`thread_view` 取上游 Delta 判断与按钮，新增 `delta_plan_message`、`manage_subscription` 两个键；`plan_chip` 把 `DeltaTrial/DeltaPayAsYouGo` 归入 Free 并保留 `t!`。
- **烧录通知 / Quick Look / 终端菜单 / 设置档案**：取上游新增动作（Quick Look、Open Output/Selection in Editor、Preview 按钮）并补新键；通知标签（Permission required / Previous / Next / Deny all）补键。
- **git 面板渲染按钮、行内复制按钮、恢复按钮**：保留上游新增的 `.size(ButtonSize::Compact)` 与 `Theme` 导入，文案走 `t!`。

## 汉化

- `scripts/i18n/check-missing-keys.py`：静态引用 4020、en 4082、zh-CN 4082，问题 0。
- 新增 16 个键：`agent_ui.thread_view.delta_plan_message/manage_subscription`、`ai_onboarding.onboarding.manage_subscription`、`git_ui.git_panel.failed_to_open_repository`、`git_ui.solo_diff_view.select_diff_base`、`project_panel.context_menu.quick_look`、`settings_profile_selector.preview`、`settings_ui.page_data.agent_terminal_output_limit_bytes_{title,description}`、`terminal_view.context_menu.open_{output,selection}_in_editor`、`theme_selector.compare`、`workspace.notifications.{permission_required,previous_request,next_request,deny_all_pending_requests}`。
- 删除上游移除的 `agent_notification.rs` 对应死键 `agent_ui.agent_notification.{view,dismiss}`；两侧 locale 各 70 个模块。
- 未汉化项核对：上游新增用户可见文案已全部走 `t!`；模型侧工具提示（agent tools/prompts）、测试夹具、内部 CLI 示例保持英文，不属界面文案。

## 验证

- `cargo check --workspace --all-targets` 通过（GPUI git 依赖已拉取）。
- `cargo clippy --workspace --all-targets --all-features -- --deny warnings` 通过。
- `cargo fmt --all --check` 通过；改动 `.rs` 用 `scripts/normalize-crlf.py` 还原 CRLF。
- 测试（`LC_ALL=C LANG=C`，`--lib`）：受影响 crate 共 5419 项通过、0 失败、13 忽略，覆盖 agent 825、agent_ui 626、editor 1269、workspace 316、project 323、git 37、fs 88、vim 8、acp_thread 211、settings 121、language_model_selector 51、ui 119、copilot_ui 116、markdown 211，以及 git_ui/settings_ui/terminal_view/theme_selector/title_bar/project_panel/notifications/auto_update/ai_onboarding/search 等 717 项。
- `scripts/check-upstream-added.py 9fa23a0cf0 upstream/main`：17 个文件缺失行，全部是 `t!` 替换、`use`/结构合并或上游重排，无真实丢失。
- 一处行为适配：上游 `76de8c1660` 给 markdown source anchor 加 `is_source_anchor` 并在 `visible_lines()` 过滤，复制文本不再带占位 U+200B；fork 的三个 KaTeX 文本断言改为无 ZWSP，测试通过。这是按上游「diagram placeholders out of copied text」语义调整，不是丢失。
- fork 特性核对：locale 70/70、`tabular_data_preview`、`settings_ui` `SharedString`、`check_watch_health`、`auto_update` 自建通道、`third_party/notify` path vendor、README 顶部两行、workflows 仅两文件、`script/bundle-linux` 不打包 `libstdc++`、四项审查修复补丁全部在位。

## 环境边界

- 本机 Ubuntu 22.04；webrtc 用 `LK_CUSTOM_WEBRTC=$PWD/target/webrtc-sdk/linux-x64-release`、`CC=clang-22 CXX=clang++-22`、`CXXFLAGS=-fpermissive`；测试链接用 `tmp/libshim/libX11-xcb.so` + `LIBRARY_PATH`。
- 未跑 Postgres 相关 `collab` 集成测试（本地无数据库）与需要宿主 bashrc 的 `remote_server` 集成测试；本次结论只覆盖实际运行的库测试与静态检查。

## 关联

- [规格](../specs/upstream-merge-2026-12-09.md)
- [fork 同步保留清单](../concepts/fork-upstream-sync.md)
- [2026-11-29 合并记录](upstream-merge-2026-11-29.md)
