---
title: 2026-11-29 合并 upstream/main（1.32 开发线，28 提交）：单冲突消解与测试环境边界
type: query
tags: [upstream, merge, fork, i18n, verification]
created: 2026-11-29
updated: 2026-11-29
status: active
---

# 2026-11-29 合并 upstream/main（1.32 开发线，28 提交）

## 背景

上游 `upstream/main` 领先 28 个提交（`f126950f9d..9fa23a0cf0`，上游 `crates/zed/Cargo.toml` 已预升到 `1.32.0`）。本次以 `chore: 合并 upstream/main（1.32 开发线，28 提交）` 合并进 fork `main`，合并提交 `cf54a21c09`。按硬规则未改版本号：`crates/zed/Cargo.toml` 与 `Cargo.lock` 保持 `1.31.0`，未打标签、未触发发布。

## 冲突与消解

唯一冲突文件 `crates/search/src/project_search.rs`，两处同类冲突：

- 上游把搜索/替换占位符改为模块常量（`REPLACE_PLACEHOLDER`、`INCLUDE_PLACEHOLDER`、`EXCLUDE_PLACEHOLDER`，定义在 `search.rs`），并为查询与替换输入加 `editor.set_offset_content(false, cx)` 让文字与单行过滤输入对齐；
- fork 早已删掉这三个常量，改为在调用点 `t!("search.placeholder.*")` 本地化，因此冲突两侧分别是 `t!` 调用与上游常量调用。

解法：取上游新增的 `set_offset_content(false, cx)` 与行内注释，占位符仍走 `t!`（`search.placeholder.search_all_files` / `search.placeholder.replace`）。`search.rs` 侧 fork 的「常量已删除」注释保留。include/exclude 两个编辑器上游未加 `set_offset_content`，合并结果与上游一致，只保留 fork 的 `t!`。

其余 64 个文件（含 `Cargo.lock`、`Cargo.toml`）自动合并。`crates/remote_server/src/tcp.rs` 为上游新增文件（TCP 方式调试 dev container），`crates/remote_server/tests/command.rs` 增加 TCP 相关用例。

## 汉化

- `scripts/i18n/check-missing-keys.py`：静态引用 4003、en 4065、zh-CN 4065，问题 0 项。
- 本轮 28 个提交无新增界面文案：`agent_ui` 只改子智能体重试状态逻辑并补测试，不新增字符串；`search` 的占位符改写已由既有 `search.placeholder.*` 键承接。因此两侧 locale 无改动。

## 验证

- `cargo check --workspace --all-targets` 通过（52s，增量）。
- `cargo clippy --workspace --all-targets --all-features -- --deny warnings` 通过（4m03s）。
- `cargo fmt --all --check` 通过；改动文件用 `scripts/normalize-crlf.py` 还原 CRLF。
- 测试（受影响 crate，`LC_ALL=C LANG=C`）：editor 1246、agent 820、agent_ui 612、vim 589、acp_thread 321、markdown 207、dev_container 136、git 114、search 100、language 85、remote 62、outline_panel 45、path 25、settings_json 10、proto 11、livekit_client 2、collab 199 通过。
- `scripts/check-upstream-added.py f126950f9d upstream/main` 报 8 个文件缺失行，逐条核对全部是预期差异：5 处英文字面量被 `t!` 替换（`ai_onboarding` 的 `$10/month in GPT Luna credits`、`git_ui` 的配置按钮/提示/查看文档）、3 处 `use` 行因两侧导入合并而文本不同（`fs_watcher` 多 `HashSet`、`git_ui`、`worktree_picker`）。无真实丢失。
- fork 特性核对：locale 70/70、`check_watch_health` + `watched_paths`、`tabular_data_preview` 面板、`auto_update` 自建通道（`GITHUB_RELEASE_REPO` / `fork_release_notes`）、`third_party/notify` path vendor、README 顶部两行、`.github/workflows` 仅 `release.yml` + `run_tests.yml`，全部在位。

## 测试环境边界（非本次合并引入）

- **Postgres 测试**：`collab` 14 个 `*_postgres` 用例失败（`db_tests.rs:82` 连接数据库失败），本地无 Postgres；其余 199 项通过。
- **`remote_server --test command`**：10 通过 / 5 失败。失败用例期望交互式 shell 只输出测试注入的 rc 内容，实际混入宿主 `/etc/bash.bashrc` 的「To run a command as administrator…」提示；用例在合并前就存在，属宿主 shell 配置差异。
- **`libX11-xcb` 链接**：`remote` 的测试二进制与 `livekit_client` 示例链接时缺 `libX11-xcb.so` 开发符号链接（只装了运行时包 `libx11-xcb1`）。不装系统包，改用既有 `tmp/libshim/libX11-xcb.so` + `LIBRARY_PATH` 完成 `remote --lib` 与 `livekit_client --lib` 测试；这是环境补丁，不影响代码。
- **`extension_host`**：`extension_store_test` 因工作区残留 `extensions/test-extension/grammars/gleam`（非 git clone 的旧目录）失败，属本地缓存状态。
- **本地构建前置**：`webrtc-sys` 需要 `CC=clang-22 CXX=clang++-22`（GCC 11 不认 `-Wno-changes-meaning`）；预编译包不重新下载，用 `LK_CUSTOM_WEBRTC=$PWD/target/webrtc-sdk/linux-x64-release`。

## 复发预防

- 上游把字面量提成 `&'static str` 常量而 fork 已改成 `t!` 时，冲突处取上游新增的调用参数与逻辑，只把占位符/文案换回 `t!`；不要恢复常量，否则 `check-missing-keys.py` 会报键缺失且界面回落英文。
- 合并后先跑 `check-upstream-added.py <上次上游基线> upstream/main`，把缺失行按「`t!` 替换 / `use` 合并 / 真实丢失」三类归档，再决定是否补回。
- 报告测试结果时区分代码失败与环境失败：Postgres、宿主 shell rc、缺 dev 符号链接、残留 grammar 目录都不应算作合并回归。
