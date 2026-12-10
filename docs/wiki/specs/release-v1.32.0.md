---
title: 发布 v1.32.0（版本号与上游最新正式 release 一致）
type: spec
tags: [release, tag, versioning, fork]
created: 2026-12-10
updated: 2026-12-10
status: active
---

# 发布 v1.32.0（版本号与上游最新正式 release 一致）

## 问题陈述

当前 `main` 基线为 upstream/main 的 `1ca4abb38f`（上游开发号 `1.34.0`），上次发布的 `v1.31.0` 已落后：期间合并了 GPUI 外置（193 提交）与移除 Inline Assistant（7 提交）两批上游改动，另有 DEB 依赖修正、移除包内 libstdc++、`/reload` 内置命令等 fork 改动尚未随安装包发布。需要发布一个新版本，版本号取上游最新正式 release（用户明确「与上游 release 最新的相同」），且发布前先把版本号交用户确认。

## 验收标准

- 成功：
  - `crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目同为 `1.32.0`（上游最新正式 release 为 `v1.32.0`，`v1.33.0-pre` 是预发布，不取）。
  - `python3 scripts/sync-upstream-version.py --check-not-behind stable` 通过（`1.32.0` 不低于上游正式线 `1.32.0`），`--print` 输出 `1.32.0`。
  - `README.md` 三处版本号（版本号条目、分支策略、更新说明常见问题）与 `RELEASE_NOTES.md` 全文一致指向 `1.32.0`。
  - `RELEASE_NOTES.md` 每条事实都能在 `git log`/工作区里找到出处（上游提交、fork 提交、脚本输出），不改写未验证的结论。
  - 标签 `v1.32.0`、`crates/zed/Cargo.toml`、Release 标题三者一致；`verify_version` job 通过。
  - 三平台构建成功，Release「Zed 1.32.0 (汉化版)」标记 Latest，7 个产物齐全（dmg、exe、tar.gz、deb、三个 remote-server）。
- 失败边界：
  - 版本号写成上游 `main` 的开发号 `1.34.0` 或 `v1.33.0-pre` 的 `1.33.0`：与用户要求不符，必须先改回 `1.32.0` 再发布。
  - `Cargo.lock` 与 `Cargo.toml` 不一致，或标签名与版本号不一致：`verify_version` 直接失败，不得跳过。
  - 未拿到用户对版本号的确认就推送标签：违反本次要求，视为失败。
  - 发布说明里出现未发生的修复（例如把已发布 `v1.31.0` 的改动再算一次）：需要按 `v1.31.0..HEAD` 实际提交重写。

## 设计决策

- 版本号来源：`--source stable` 的最新正式 release（`v1.32.0`），不跟随上游开发号；版本号仍由用户拍板，`sync-upstream-version.py --version 1.32.0` 只做写入（决策背景见 [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)）。
- 代码基线：直接用当前 `main`，不再新增上游合并（`upstream/main` 已无新提交，`1ca4abb38f..upstream/main` 为空）。
- 发布说明以 `v1.31.0..HEAD` 的 307 个上游提交与 fork 自有提交为素材，按主题归类，不逐条罗列。
- 交付节奏：版本号、`README`、`RELEASE_NOTES.md` 与提交先完成，标签与推送等用户确认版本号后再执行。

## 验证方式

- `python3 scripts/sync-upstream-version.py --print`、`--check-not-behind stable`。
- `git diff` 核对只改动版本号行、README 三处、`RELEASE_NOTES.md`；`git status` 无残留。
- `python3 scripts/i18n/check-missing-keys.py`（0 问题、en/zh-CN 键数一致）。
- 发布后：`gh run view <run-id>` 核对 `verify_version` 与四个构建/发布 job，`gh release view v1.32.0` 核对标题、Latest 标记与产物列表。

## 执行结果（2026-12-10）

- 首轮 run 48465901718 的 Linux job 在「验证 .deb 依赖生成」exit 127：`tests/test-bundle-linux-deb` 跟随 job 级 `CC=clang-18` 选编译器，而 clang-18 在打包前才开始安装。夹具改用宿主 `cc`（`DEB_TEST_CC` 可覆盖，`3fa9bb726c`）后本地复跑 6 项断言全过。
- 取消旧 run、删除远端标签、在新提交重打 `v1.32.0` 后 run 48471949713 全绿：`verify_version`、Linux、Windows、macOS 构建与 `validate_linux_deb` 三版本容器安装全部 success，发布 job 创建 Release「Zed 1.32.0 (汉化版)」，`target_commitish` 与标签同指 `3fa9bb726c`，7 个产物齐全，`releases/latest` = `v1.32.0`。
- deb 载荷核对：`Depends` 无 `libpcre3`、带 `libstdc++6 (>= 12)`，包内无 `libstdc++`/`libpcre` 副本。

## 关联

- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [合并 upstream/main（2026-12-09，193 提交）](upstream-merge-2026-12-09.md)
- [合并 upstream/main（2026-12-10，7 提交）](upstream-merge-2026-12-10.md)
- [DEB 运行时依赖改用 dpkg-shlibdeps](../decisions/deb-runtime-deps-dpkg-shlibdeps.md)
