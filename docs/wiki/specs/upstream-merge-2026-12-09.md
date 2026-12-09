---
title: 合并 upstream/main（2026-12-09，193 提交）
type: spec
tags: [upstream, merge, fork, i18n, gpui]
created: 2026-12-09
updated: 2026-12-09
status: active
---

# 合并 upstream/main（2026-12-09，193 提交）

## 问题陈述

上游 `upstream/main` 从 `9fa23a0cf0` 前进到 `4541b987df`，共 193 个提交、843 个文件变更。主要变化包括 GPUI 整体迁到 `zed-industries/gpui` 仓库（本仓库删除 `crates/gpui*` 等 415 个文件）、大量依赖升级与 UI/编辑器修复。需要把上游合并进 fork `main`，保留汉化与 fork 自有功能，解决冲突，补齐上游新增界面文案的汉化，版本号保持 `1.31.0`。

## 验收标准

- 成功：
  - `git merge upstream/main` 完成，无冲突标记，合并提交进入 `fork/main`。
  - 特性保留清单逐项在位：locale 70 个模块、`tabular_data_preview`、`settings_ui` 的 `SharedString`、`check_watch_health`、`auto_update` 自建通道、`third_party/notify` path vendor、README 顶部两行、`.github/workflows` 仅 `release.yml` + `run_tests.yml`、`script/bundle-linux` 不打包 `libstdc++`、审查修复补丁。
  - 版本号保持 `1.31.0`：`crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目一致；不打标签、不触发发布。
  - `cargo check --workspace --all-targets` 通过；`cargo clippy --workspace --all-targets --all-features -- --deny warnings` 通过；`cargo fmt --all --check` 通过。
  - 汉化：`scripts/i18n/check-missing-keys.py` 报 0 问题；en/zh-CN 键集合一致；上游本轮新增/改动的界面文案在源码中走 `t!` 并有 zh-CN 译文。
  - `scripts/check-upstream-added.py 9fa23a0cf0 upstream/main` 报出的缺失行全部归入「`t!` 替换」「两侧 `use` 合并」两类，无真实丢失。
- 失败边界：
  - 版本行被上游自动抬到 `1.33.0`：必须改回 `1.31.0`，并让 lock 与 metadata 一致。
  - 上游新增 `publish_gpui.yml` 等 workflow：不纳入本仓库（保留精简 CI 政策）。
  - 冲突处取 ours 导致上游新调用点被吞：编译或 clippy `dead_code` 必须暴露并修复。
  - 新增 `t!` 键只加 en 未加 zh-CN（或反之）：键校验与 en/zh 计数必须报错并补齐。
  - 删除 `crates/gpui*` 后 fork 若有依赖 gpui 源码的本地改动：必须核对 `git diff 9fa23a0cf0 HEAD -- crates/gpui*` 为空，再接受上游迁移。

## 设计决策

- 合并方式：`git merge --no-commit --no-ff upstream/main`，逐文件消解；冲突判定沿用 [fork 同步保留清单](../concepts/fork-upstream-sync.md)。
- 版本号：按用户要求不变，合并后显式改回 `1.31.0`，用 `cargo metadata` 重裁 lock 中的 `zed` 条目；不运行 `sync-upstream-version.py --version`。
- CI：保留 fork 的 `release.yml` + `run_tests.yml`，不引入上游新增 workflow；上游对 `run_tests.yml` 的改动若影响 fork 流程，按 fork 版本手工适配。
- 汉化：键缺失用 `check-missing-keys.py` 静态扫描；新增文案按「上游新增行集合核对」定位，批量补 en/zh-CN 同值键与中文译文；死键清理。
- GPUI 外置：接受上游删除仓库内 `crates/gpui*`，改用上游的 `zed-industries/gpui` 依赖；本仓库无 gpui 源码改动（合并前核对）。

## 验证方式

- 合并前：`git diff 9fa23a0cf0 HEAD -- crates/gpui*` 为空核对。
- 合并后：`git status` 无冲突；`git grep -n '^<<<<<<<'` 为空。
- 编译与静态检查：`cargo check --workspace --all-targets`、`cargo clippy --workspace --all-targets --all-features -- --deny warnings`、`cargo fmt --all --check`。
- 测试：受影响 crate 的单元测试（至少 agent、agent_ui、editor、project、git、search、vim、acp_thread、settings_ui）+ fork 特性相关测试；失败区分代码失败与环境失败。
- 汉化与上游新增行：`scripts/i18n/check-missing-keys.py`、en/zh-CN 键计数、`scripts/check-upstream-added.py`。
- 推送后核对 `fork/main` 指向合并提交。

## 关联

- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [汉化口径与批量替换工作流](../concepts/i18n-localization-workflow.md)
