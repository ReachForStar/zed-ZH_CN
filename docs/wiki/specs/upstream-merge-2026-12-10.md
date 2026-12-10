---
title: 合并 upstream/main（2026-12-10，7 提交）
type: spec
tags: [upstream, merge, fork, i18n, inline-assistant]
created: 2026-12-10
updated: 2026-12-10
status: active
---

# 合并 upstream/main（2026-12-10，7 提交）

## 问题陈述

上次合并 `4541b987df` 后，上游 `upstream/main` 又前进到 `1ca4abb38f`，共 7 个提交、97 个文件变更。主要内容：移除 Inline Assistant（约 1.1 万行删除，含 `inline_assistant.rs`、`inline_prompt_editor.rs`、`buffer_codegen.rs` 等）、Zed 版本升到 `1.34.0`、GPUI 发布工作流调整、chacha20 升级。需要合并进 fork `main`，保留汉化与 fork 功能，解决冲突，清理 Inline Assistant 相关死键，版本按用户要求保持 `1.31.0`。

## 验收标准

- 成功：
  - `git merge upstream/main` 完成，无冲突标记，合并提交进入 `fork/main`。
  - 版本号保持 `1.31.0`（`crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目一致）；不打标签。
  - Inline Assistant 按上游删除：相关模块、命令、设置项、资源文件不残留；对应 locale 死键清理，`check-missing-keys.py` 0 问题，en/zh-CN 键集合一致。
  - fork 特性保留清单仍在位；`.github/workflows` 保持 `release.yml` + `run_tests.yml` 两个文件，不引入上游 `publish_gpui.yml` 等。
  - `cargo check --workspace --all-targets`、`cargo clippy --workspace --all-targets --all-features -- --deny warnings`、`cargo fmt --all --check` 通过。
  - 受影响 crate 库测试通过；环境失败单独记录。
- 失败边界：
  - 版本行被上游抬到 `1.34.0`：必须改回 `1.31.0` 并重裁 lock。
  - 上游删除 Inline Assistant 而 fork 同文件有汉化：取删除，不留半套模块；locale 中 `inline_assistant` 死键必须清掉。
  - 冲突处取 ours 导致上游新逻辑丢失：编译与 `check-upstream-added.py 4541b987df upstream/main` 应只报 `t!`/结构合并差异。

## 设计决策

- 合并方式：`git merge --no-commit --no-ff upstream/main`，冲突按 [fork 同步保留清单](../concepts/fork-upstream-sync.md) 处理。
- Inline Assistant：上游功能整体移除，接受删除；fork 侧汉化随之删除，清理死键。
- 版本号：保持 `1.31.0`，不运行 `sync-upstream-version.py`。
- CI：继续保留 fork 的两个 workflow，不引入上游新增/修改的 GPUI 发布工作流。

## 补充验证（用户要求）

- Postgres collab 集成测试：Docker `postgres:16.6-bookworm` + `DATABASE_URL`，`cargo test -p collab --test collab_tests postgres` → 17 通过、0 失败。
- remote_server 集成测试：用 `bwrap` 将 `/etc/bash.bashrc` 覆盖为空文件，`cargo test -p remote_server --test command` → 15 通过、0 失败（宿主直跑 5 个失败属环境差异）。
- GUI 启动：`cargo build -p zed --bin zed` 后 `DISPLAY=:0` 启动，`xwininfo` 见 `dev.zed.Zed` 窗口、`_NET_WM_PID` 与进程一致。
- GitHub Actions：修正 typos 配置后重跑 `run_tests`（#48445671293），check_style 与 clippy 均 success。

## 验证方式

- `git status` 无冲突；`git grep '^<<<<<<<'` 为空。
- `cargo check --workspace --all-targets`、clippy、fmt。
- `scripts/i18n/check-missing-keys.py`、locale 70/70 与键计数。
- `scripts/check-upstream-added.py 4541b987df upstream/main`。
- 受影响 crate 测试（agent、agent_ui、editor、git_ui、terminal_view、diagnostics、settings 等）。
- 推送后核对 `fork/main` 与版本号。

## 关联

- [2026-12-09 合并记录](../queries/upstream-merge-2026-12-09.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
