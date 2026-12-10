---
title: 2026-12-10 合并 upstream/main（7 提交）：移除内联助手与 CI 修正
type: query
tags: [upstream, merge, fork, i18n, inline-assistant, ci]
created: 2026-12-10
updated: 2026-12-10
status: active
---

# 2026-12-10 合并 upstream/main（7 提交）：移除内联助手与 CI 修正

## 背景

上游 `upstream/main` 从 `4541b987df` 前进到 `1ca4abb38f`，共 7 个提交、97 个文件（合并提交 `1419ecfb02`，101 文件、+1022/−11505）。主要内容：

- `d68056de83` 移除 Inline Assistant（约 1.1 万行），删除 `agent_ui/src/{inline_assistant,inline_prompt_editor,buffer_codegen,terminal_codegen,terminal_inline_assistant}.rs`、相关命令/设置/键位/资源。
- `0e7e2d57b3` 把 Zed 版本抬到 `1.34.0`；按用户要求保持 `1.31.0`，未打标签。
- 其余为 GPUI 发布工作流、chacha20 升级与发布流程调整。

## 冲突与消解（12 个路径）

- **Inline Assistant 删除/修改冲突**：fork 的 `inline_assistant.rs`、`inline_prompt_editor.rs` 有汉化改动，上游整体删除；取删除，不保留半套模块。`buffer_codegen.rs` 等其余文件自动删除。
- **工作流/议题模板**：`bump_zed_version.yml`、`extension_workflow_rollout.yml`、`publish_gpui.yml`、`10_bug_report.yml` 均为 fork 已删除、上游修改；按精简 CI 政策保持删除，仍只有 `release.yml` + `run_tests.yml`。
- **版本**：`crates/zed/Cargo.toml` 与 `Cargo.lock` 取 `1.31.0`。
- **诊断工具栏 / 终端面板 / 终端菜单 / 快速操作栏**：取上游删除内联助手入口；保留 fork 的 `t!` 文案（Add to Agent Thread、Buffer Search 等），移除 `InlineAssist` 导入与按钮。

## 汉化清理

- 删除内联助手相关 6 个死键：`agent_ui.inline_assistant.{configure,cancel}`、`terminal_view.context_menu.inline_assist`、`terminal_view.panel.inline_assist`、`zed.quick_action_bar.inline_assist`、`diagnostics.toolbar.inline_assist`。
- `check-missing-keys.py`：静态引用 3988、en 4076、zh-CN 4076，问题 0；locale 70/70。
- 代码中不再有 `InlineAssistant` / `inline_assistant` 模块引用；Copilot 与 `language_model_core` 的 `InlineAssist` 意图枚举保留（兼容旧序列化请求，不是界面入口）。

## CI 修正（typos）

首次 GitHub Actions `run_tests`（#48444393014）在 typos 步骤失败：`docs/wiki/` 的提交 hash（`4a55e434ba` 被拆出 `ba`）、贡献者账号 `red-blakTree`、`.gitignore` 的 `AGS_SDK` 被误报。修正 `.config/typos.toml`（提交 `1e84ad6827`）：

- `extend-exclude` 增加 `docs/wiki/` 与 `CONTRIBUTORS.md`（提交 hash、账号名、专有名词密集）。
- `extend-words` 增加 `AGS = "AGS"`（AMD GPU Services SDK，不是 `ages`）。

## 验证

- `cargo check --workspace --all-targets`、`cargo clippy --workspace --all-targets --all-features -- --deny warnings`、`cargo fmt --all --check` 通过。
- 受影响 crate 库测试 3503 通过 / 0 失败 / 12 忽略（agent 825、agent_ui 596、editor 1269、workspace 323、git_ui 245、terminal_view 104、settings 72、settings_ui 51、diagnostics 18）。
- `scripts/check-upstream-added.py 4541b987df upstream/main`：仅 1 行缺失（`Add to Agent Thread` 被 `t!` 替换），无真实丢失。
- **Postgres collab 集成测试**：Docker `postgres:16.6-bookworm`，`DATABASE_URL=postgres://postgres@localhost:5432/postgres`，`cargo test -p collab --test collab_tests postgres` → 17 通过、0 失败（203 filtered）。
- **remote_server 集成测试**：宿主 `/etc/bash.bashrc` 会污染交互 shell 输出；用 `bwrap --dev-bind / / --ro-bind tmp/empty-bashrc /etc/bash.bashrc` 提供干净 shell 环境，`cargo test -p remote_server --test command` → 15 通过、0 失败（宿主直跑仍为 10 过 / 5 失败，属环境差异）。
- **GUI 启动**：`cargo build -p zed --bin zed` 后以 `DISPLAY=:0 target/debug/zed` 启动，`xwininfo` 观察到新窗口 `"实验 — GraphCanvas.vue"`，`_NET_WM_PID=1190131` 与进程一致，`WM_CLASS=dev.zed.Zed`；启动日志仅有 EGL DRI2 警告，窗口正常创建，测试后正常终止。
- **GitHub Actions**：修正 typos 后重跑 `run_tests`（#48445671293，HEAD `1e84ad6827`）→ `代码风格检查` 与 `Clippy (Linux)` 均 success。

## 环境边界

- Postgres 用独立容器，测试数据库 `zed-test-{随机}` 自动创建，测完删除容器。
- remote_server 的 5 个宿主失败来自 `/etc/bash.bashrc` 的 Ubuntu 提权提示，不是代码回归；干净环境下全过。
- GUI 测试使用真实 X11 显示与软件/默认渲染路径；未覆盖 Wayland、macOS、Windows。
- Actions 的 clippy job 使用公共 runner，首次冷编译耗时较长；结果以最终 run 状态为准。

## 关联

- [规格](../specs/upstream-merge-2026-12-10.md)
- [2026-12-09 合并记录](upstream-merge-2026-12-09.md)
- [fork 同步保留清单](../concepts/fork-upstream-sync.md)
