---
title: 合并 upstream/main（2026-12-13，23 提交）
type: spec
tags: [upstream, merge, fork, i18n]
created: 2026-12-13
updated: 2026-12-13
status: active
---

# 合并 upstream/main（2026-12-13，23 提交）

## 问题陈述

上次合并 `1ca4abb38f` 后，上游 `upstream/main` 前进到 `42fb30949a`，共 23 个提交、125 个文件。主要内容：Windows 安装器改造（`zed.iss` 重写、`auto_update_helper` 走 Appx/updater 新实现）、ACP SDK 升到 5.8.0 与外部智能体会话 `session/fork`、dev container 打开前的 worktree trust 询问、调试器面板布局修复、git 分支名与提交引用拒绝以 `-` 开头、GPUI 发布流程与 `publish_gpui.yml`、C++ 内建类型高亮、LSP `gopls` 语义 token 修饰符、编辑器多字节字符后取消注释修复、README 截图。上层把 Zed 版本写到 `1.34.0`。

需要把这批上游提交合并进 fork `main`，保留汉化与 fork 自有功能，解决冲突，补齐缺失汉化；版本号按用户要求保持不变（`1.32.0`）。

## 验收标准

成功例子：

- 合并提交进入本地 `main`，`git grep -n '^<<<<<<<'` 无输出。
- `grep -m1 '^version' crates/zed/Cargo.toml` 为 `1.32.0`，`Cargo.lock` 的 `zed` 条目同为 `1.32.0`；不打标签、不改 `RELEASE_NOTES.md`。
- `.github/workflows/` 仍只有 `release.yml`、`run_tests.yml`；上游新增的 `publish_gpui.yml` 不进入本仓库。
- 取上游新的 Windows 安装器实现（`inno/`、`auto_update_helper`、`explorer_command`），fork 的 `script/bundle-windows.ps1` 汉化相关改动保留。
- `python3 scripts/i18n/check-missing-keys.py` 退出码 0，en 与 zh-CN 键集合一致。
- `cargo check --workspace --all-targets`、`cargo clippy --workspace --all-targets -- --deny warnings`、`cargo fmt --all --check` 通过。
- 推送后 `fork/main` 指向本次合并提交。

失败边界：

- 版本行被上游抬到 `1.34.0`：必须改回 `1.32.0` 并让 `Cargo.lock` 跟上。
- 冲突处整文件取 ours 导致上游新增调用点丢失（如 `debugger_panel.rs`、`git/repository.rs`、`recent_servers.rs`）：`scripts/check-upstream-added.py 1ca4abb38f upstream/main` 只应报 `t!` 替换与导入合并两类缺失。
- 汉化 key 只补一侧（en 缺 zh-CN 或反之）：检查脚本必须报不一致。
- 上游删除或改名的 UI 位置仍留下 fork 的 `t!` 键：属死键，需清理。
- 上游新增界面文案未包 `t!`：合并后逐 crate 核对新增未本地化字面量计数，比 `HEAD:` 上升即为遗漏。

## 设计决策

- 合并方式：`git merge --no-ff upstream/main`，冲突按 [fork 同步保留清单](../concepts/fork-upstream-sync.md) 逐项消解。
- 版本号：保持 `1.32.0`，不运行 `scripts/sync-upstream-version.py`。
- CI workflow：继续只保留 fork 两个文件，上游 GPUI 发布工作流不引入。
- 汉化：新增界面文案按 [汉化口径](../concepts/i18n-localization-workflow.md) 补 en 与 zh-CN 两侧键；沿用既有键名风格。
- 依赖：跟随上游 `Cargo.lock`，冲突取并集后由 `cargo metadata` 裁剪。

## 验证方式

- `git status` 无冲突；冲突文件逐个复核上游新增行。
- `python3 scripts/check-upstream-added.py 1ca4abb38f upstream/main`。
- `cargo check/clippy/fmt` 三条命令。
- `python3 scripts/i18n/check-missing-keys.py`；locale 分片计数。
- 受影响 crate 库测试（`acp_thread`、`agent_servers`、`agent_ui`、`debugger_ui`、`editor`、`git`、`dev_container`、`workspace`、`recent_projects` 等）。
- 推送后 `git ls-remote fork main` 核对。

## 关联

- [2026-12-10 合并记录](../queries/upstream-merge-2026-12-10.md)
- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
