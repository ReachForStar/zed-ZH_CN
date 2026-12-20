---
title: 发布 v1.33.0（版本号取上游最新正式 release）
type: spec
tags: [release, tag, versioning, fork]
created: 2026-12-20
updated: 2026-12-20
status: active
---

# 发布 v1.33.0（版本号取上游最新正式 release）

## 问题陈述

当前 `main` 已合并 `upstream/main` 的 `ea378e1a69`，版本号仍是 `1.32.0`。需要发布新版本，版本号取上游最新正式 release `v1.33.0`（2026-12-16），不取预发布版 `v1.34.0-pre`。本版包含 2026-12-13 与 2026-12-20 两轮上游合并（23 + 53 提交）、fork 修复与保留特性，需要同步版本号、README、发布说明，打标签并推送以触发 release workflow。

## 验收标准

成功例子：

- `crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目同为 `1.33.0`。
- `python3 scripts/sync-upstream-version.py --check-not-behind stable` 通过，`--print` 输出 `1.33.0`。
- `README.md` 的版本号条目、分支策略、更新说明常见问题三处指向 `1.33.0`；汉化键数改为实测的 4054。
- `RELEASE_NOTES.md` 头部写明 `v1.33.0`、基线 `ea378e1a69`，覆盖 `1ca4abb38f..ea378e1a69` 的 76 个上游提交，并保留 fork 修复、特性、汉化与安装包说明。
- `python3 scripts/i18n/check-missing-keys.py` 退出码 0，en 与 zh-CN 各 4054 键、静态引用 3966 键、0 问题。
- `cargo check -p zed` 通过；合并阶段已完成的 workspace check、clippy、fmt 结果继续作为本版依据。
- 标签 `v1.33.0`、`crates/zed/Cargo.toml`、Release 标题三者一致，`verify_version` job 通过。
- 三平台构建成功，Release「Zed 1.33.0 (汉化版)」标记 Latest，7 个产物齐全。

失败边界：

- 版本号写成上游 `main` 的开发号 `1.35.0`，或写成预发布版 `1.34.0-pre`：与用户要求不符，必须改回 `1.33.0`。
- `Cargo.lock` 与 `Cargo.toml` 不一致，或标签名与版本号不一致：`verify_version` 直接失败，不得跳过。
- 只推标签不推 `main`，或标签指向未包含版本提交的旧提交：Release 的 `target_commitish` 会错位。
- 发布说明出现未发生的修复，或把 `v1.34.0-pre` 的内容算进本版：按 `v1.32.0..HEAD` 的实际提交重写。
- 汉化键只补一侧，或发布说明写 4054 而脚本实测不是 4054：先修正 locale 或说明，再发布。

## 设计决策

- 版本号来源：上游最新正式 release `v1.33.0`，用 `scripts/sync-upstream-version.py --version 1.33.0` 写入 `crates/zed/Cargo.toml` 与 `Cargo.lock`。
- 代码基线：当前 `main` 的 `fdbf5b6ab8`，不再新增上游合并；`upstream/main` 的开发号已是 `1.35.0`，不跟随。
- 发布说明：以 `v1.32.0..HEAD` 的 83 个非合并提交为素材，其中 76 个来自 `1ca4abb38f..ea378e1a69` 的上游提交，其余为 fork 修复与文档提交；按主题归类，不逐条罗列。
- 交付顺序：版本号、README、`RELEASE_NOTES.md`、校验、提交、标签、推送 `main` 与标签，最后观察 release workflow 并沉淀 wiki。

## 验证方式

- `python3 scripts/sync-upstream-version.py --print`、`--check-not-behind stable`。
- `python3 scripts/i18n/check-missing-keys.py`。
- `cargo check -p zed`（使用仓库既有 webrtc 构建环境变量）。
- `git diff --stat` 与 `git status` 核对只改发布相关文件，排除未跟踪的 `docs/wiki/specs/zed-implementation-survey.md`。
- 推送后 `gh run list` / `gh run watch` 核对 `verify_version`、三平台构建、`validate_linux_deb` 与发布 job；`gh release view v1.33.0` 核对标题、Latest 标记与产物。

## 执行结果

- 已提交 `7048897c43`（`feat: 发布 v1.33.0`），附注标签 `v1.33.0` 已推送；run `50596647579` 的 `verify_version` 通过，三平台构建与 `validate_linux_deb` 由用户自行关注（约 1.5 小时）。
- 本地验证：`--print` 输出 `1.33.0`，`--check-not-behind stable` 通过，i18n 0 问题，`cargo check -p zed` 通过，`tests/test-bundle-linux-deb` 6 项断言通过。

## 关联

- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [合并 upstream/main（2026-12-20，53 提交）](upstream-merge-2026-12-20.md)
- [合并 upstream/main（2026-12-13，23 提交）](upstream-merge-2026-12-13.md)
- [DEB 运行时依赖改用 dpkg-shlibdeps](../decisions/deb-runtime-deps-dpkg-shlibdeps.md)
