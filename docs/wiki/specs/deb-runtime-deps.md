---
title: 修复 DEB 运行时依赖生成（libpcre3 误依赖）
type: spec
tags: [linux, deb, packaging, release]
created: 2026-12-09
updated: 2026-12-09
status: active
---

# 修复 DEB 运行时依赖生成（libpcre3 误依赖）

## 问题陈述

v1.31.0 的 `zed-zh-cn_1.31.0_amd64.deb` 在 `Depends` 里声明了 `libpcre3`。Ubuntu 26.04 不提供该旧库，APT 在安装第一步就失败。`script/bundle-linux-deb` 用 `ldd` 收集依赖，而 `ldd` 同时列出间接依赖；构建机（Ubuntu 22.04）上 GLib 内部的 PCRE1 依赖因此被写进安装契约。生成的依赖同时缺少最低版本约束。发布流程只检查包是否生成，没有验证目标系统能否安装与运行。

来源：[issue #6](https://github.com/ReachForStar/zed-ZH_CN/issues/6)。

## 验收标准

- 成功：
  - 用 v1.31.0 发布载荷重新打包，`Depends` 不含 `libpcre3`、`libpcre2-8-0`、`libffi8`、`zlib1g` 等间接依赖。
  - 保留 `libglib2.0-0 (>= …) | libglib2.0-0t64 (>= …)`、`libasound2 (>= …) | libasound2t64 (>= …)`、`libc6 (>= …)`、`libgcc-s1 (>= …)` 等直接依赖与最低版本约束。
  - Docker 容器 `ubuntu:22.04`、`ubuntu:24.04`、`ubuntu:26.04` 中 `apt-get install` 成功，`ZED_ALLOW_ROOT=true zed --version` 退出码 0。
- 失败边界：
  - 原 v1.31.0 的 `.deb` 在 `ubuntu:26.04` 上安装失败（报 `libpcre3` 无法安装），作为对照。
  - app 目录缺少共享库，或系统库缺少 Debian 元数据时，打包退出非零，且输出目录中已有的 `.deb` 保持不变。
  - 包内共享库与宿主系统库同名时，不声明宿主包依赖，也不产生对本包的自依赖。
  - `lib/` 目录为空时仍能打包，依赖只剩 `libc6` 等直接系统库。

## 设计决策

见 [DEB 运行时依赖改用 dpkg-shlibdeps](../decisions/deb-runtime-deps-dpkg-shlibdeps.md)。

## 验证方式

- `bash -n script/bundle-linux-deb tests/test-bundle-linux-deb`
- `./tests/test-bundle-linux-deb`：真实 ELF 夹具覆盖间接依赖排除、包内库优先、缺库拒绝、tar.gz 输入与空库目录。
- 用 v1.31.0 载荷重打包，`dpkg-deb -f … Depends` 核对依赖。
- Docker 三版本实际安装并执行 `zed --version`；原包 26.04 安装失败作对照。
- CI 发布工作流新增打包前依赖测试与三版本安装门禁。

## 关联

- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [Linux 包内 libstdc++ 抢占宿主 GPU 驱动](../queries/bundle-linux-libstdcxx-shadowing.md)
