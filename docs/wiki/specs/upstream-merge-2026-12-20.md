---
title: 合并 upstream/main（2026-12-20，53 提交）
type: spec
tags: [upstream, merge, fork, i18n]
created: 2026-12-20
updated: 2026-12-20
status: active
---

# 合并 upstream/main（2026-12-20，53 提交）

## 问题陈述

上次合并 `42fb30949a` 后，上游 `upstream/main` 前进到 `ea378e1a69`，共 53 个提交、329 个文件、约 2.1 万行新增。主要内容：Zed 版本升到 `1.35.0`、ACP SDK 升到 5.9.0 并支持 ACP v2 会话回溯（session rewind）、GPUI 大更新（线性渐变 stop 顺序、屏幕捕获移入 Zed crate、scoped background execution 改为 owned GPUI tasks）、沙箱加固（SSH 上传路径校验、项目 `.zed` 与 `.agents/skills` 保护、macOS seatbelt 调试）、collab 安全（guest 禁跑项目自定义 MCP、拒绝恢复已回收条目）、RPC 移除 PKCS#1 v1.5 回退并限制解压上限、debugger 控制台刷新与 DAP 下载完成上报、dev container 功能选项引号与非零退出、repl 读取 kernelspec 环境变量、Wasmtime 升到 48.0.11、搜索运行后保持输入焦点、折叠 excerpt 相对行号修复、增量 JSON 解析崩溃修复。

需要把这批上游提交合并进 fork `main`，保留汉化与 fork 自有功能，解决冲突，补齐缺失汉化；版本号按用户要求保持 `1.32.0` 不变。

## 验收标准

成功例子：

- 合并提交进入本地 `main`，`git grep -n '^<<<<<<<'` 无输出，`git status` 无未合并路径。
- `grep -m1 '^version' crates/zed/Cargo.toml` 为 `1.32.0`，`Cargo.lock` 的 `zed` 条目同为 `1.32.0`；不打标签、不改 `RELEASE_NOTES.md`。
- `.github/workflows/` 仍只有 `release.yml`、`run_tests.yml`；上游 GPUI 发布工作流不进入本仓库。
- fork 特性保留：locale 成对、`max_file_size` 大文件保护、`fs_watcher` 健康检查与 `watched_paths`、`auto_update` 自建通道、`script/bundle-linux` 不打包 `libstdc++.so`、`resolve_location` 跳过目录、`render_sandbox_authorization_path_row` 上游签名、README 顶部两行、workflow 精简。
- `python3 scripts/i18n/check-missing-keys.py` 退出码 0，en 与 zh-CN 键集合一致；上游新增界面文案已包 `t!` 并补 zh-CN。
- `cargo check --workspace --all-targets`、`cargo clippy --workspace --all-targets -- -D warnings`、`cargo fmt --all --check` 通过。
- 推送后 `fork/main` 指向本次合并提交。

失败边界：

- 版本行被上游抬到 `1.35.0`：必须改回 `1.32.0` 并让 `Cargo.lock` 跟上。
- 冲突处整文件取 ours 导致上游新增调用点丢失：`scripts/check-upstream-added.py 42fb30949a upstream/main` 只应报 `t!` 替换与导入合并两类缺失。
- 汉化 key 只补一侧（en 缺 zh-CN 或反之）：检查脚本必须报不一致。
- 上游删除或改名的 UI 位置仍留下 fork 的 `t!` 键：属死键，需清理。
- 上游新增界面文案未包 `t!`：合并后逐 crate 核对新增未本地化字面量计数，比 `HEAD:` 上升即为遗漏。
- `cargo check` 通过但 `cargo test --no-run` 因 fork 给共享 trait 加的方法未在测试后端实现而失败：必须补实现。

## 设计决策

- 合并方式：`git merge --no-ff upstream/main`，冲突按 [fork 同步保留清单](../concepts/fork-upstream-sync.md) 逐项消解。
- 版本号：保持 `1.32.0`，不运行 `scripts/sync-upstream-version.py`。
- CI workflow：继续只保留 fork 两个文件，上游 GPUI 发布工作流不引入。
- 汉化：新增界面文案按 [汉化口径](../concepts/i18n-localization-workflow.md) 补 en 与 zh-CN 两侧键；沿用既有键名风格。
- 依赖：跟随上游 `Cargo.lock`，冲突取并集后由 `cargo metadata` 裁剪。
- 上游新增的 `tooling/xtask` 工作流生成改动只跟随源码，不重新生成 workflow 文件。

## 验证方式

- `git status` 无冲突；冲突文件逐个复核上游新增行。
- `python3 scripts/check-upstream-added.py 42fb30949a upstream/main`。
- `cargo check/clippy/fmt` 三条命令。
- `python3 scripts/i18n/check-missing-keys.py`；locale 分片计数。
- 受影响 crate 库测试（`acp_thread`、`agent_servers`、`agent_ui`、`debugger_ui`、`editor`、`git`、`dev_container`、`workspace`、`recent_projects`、`repl`、`collab`、`remote` 等）。
- 推送后 `git ls-remote fork main` 核对。

## 关联

- [2026-12-13 合并记录](../queries/upstream-merge-2026-12-13.md)
- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
