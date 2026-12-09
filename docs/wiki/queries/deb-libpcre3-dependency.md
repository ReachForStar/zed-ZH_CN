---
title: DEB 运行时依赖带上 libpcre3：Ubuntu 26.04 安装失败
type: query
tags: [linux, deb, packaging, dpkg-shlibdeps, libpcre3]
created: 2026-12-09
updated: 2026-12-09
status: active
sources: []
---

# DEB 运行时依赖带上 libpcre3：Ubuntu 26.04 安装失败

## 问题

issue #6 报告：Ubuntu 26.04 上 `sudo apt install ./zed-zh-cn_1.31.0_amd64.deb` 在第一步失败，APT 报 `zed-zh-cn : 依赖: libpcre3 但无法安装它`。发布包同时声明 `libpcre3` 和 `libpcre2-8-0`，且除 `libasound2`/`libglib2.0-0` 的 t64 备选外没有最低版本约束。

## 根因

`script/bundle-linux-deb` 对 `zed-editor` 与 CLI 执行 `ldd`，把输出中所有库路径反查成 Debian 包名。`ldd` 递归展开依赖：发布构建机是 Ubuntu 22.04，系统 GLib 内部链接 `libpcre.so.3`，于是 PCRE1 被写进安装契约。移机到使用 PCRE2 的 26.04 后，GLib 自己的包依赖已解决运行库，Zed 的 DEB 却仍要求 PCRE1。

实测原包 `Depends`：

```text
libasound2 | libasound2t64, libblkid1 | libblkid1t64, libc6, libffi8, libgcc-s1,
libglib2.0-0 | libglib2.0-0t64, libmount1 | libmount1t64, libpcre2-8-0, libpcre3,
libselinux1 | libselinux1t64, zlib1g
```

`libffi8`、`zlib1g`、`libblkid1`、`libmount1`、`libselinux1`、`libpcre2-8-0` 同样来自间接依赖；`libc6`、`libgcc-s1` 等没有版本下限。

## 解法

`script/bundle-linux-deb` 改用 `dpkg-shlibdeps`：

- 对主程序、CLI 与包内共享库按实际符号生成 `Depends`，自动带最低版本。
- `dpkg-gensymbols` 为包内库生成临时 `DEBIAN/symbols`，`-x zed-zh-cn` 排除自依赖，避免宿主同名库的元数据被回填；临时文件打包结束删除。
- 保留 t64 改名备选，两侧使用同一版本约束。
- 打包前跑 `tests/test-bundle-linux-deb`；发布流程新增 `validate_linux_deb`，在 22.04/24.04/26.04 容器实际安装并执行 `zed --version`。

重打 v1.31.0 载荷后的 `Depends`：

```text
libasound2 (>= 1.1.0) | libasound2t64 (>= 1.1.0), libc6 (>= 2.35),
libgcc-s1 (>= 4.2), libglib2.0-0 (>= 2.30.0) | libglib2.0-0t64 (>= 2.30.0)
```

按 PR #1 的规则移除包内旧 `libstdc++.so.6` 后再打包，额外得到 `libstdc++6 (>= 12)`，符合下个版本的实际形态。

## 验证

- 原 v1.31.0 deb 在 `ubuntu:26.04` 安装：APT 报依赖冲突，退出码 100（复现 issue）。
- 重打包 deb（含包内 libstdc++）在 `ubuntu:22.04`、`24.04`、`26.04`：`apt-get install --no-install-recommends` 成功，`ZED_ALLOW_ROOT=true zed --version` 退出码 0，自报 `Zed 1.31.0 199b8cfa64`。
- 移除包内 libstdc++ 后的未来形态在同样三个容器中安装、`zed --version` 均退出码 0。
- `tests/test-bundle-linux-deb` 六项断言全部通过：间接依赖排除、最低版本保留、包内库优先、tar.gz 输入、缺库/缺元数据拒绝且旧包不被覆盖、空库目录。

Docker 容器共享宿主内核，不是完整虚拟机；本次覆盖 APT 依赖解析、安装与 CLI 启动，未验证图形界面。

## 遗留

- 修复尚未发布：已发布的 v1.31.0 deb 不变，需随下个版本重新打包；issue #6 可在新版本发布并验证后关闭。
- PR #7 的同一方向实现已被作者关闭（作者称 AI 表现不合格，改动可参考）；本次在 main 重新实现并补上其遗漏：容器内 `zed --version` 需 `ZED_ALLOW_ROOT=true`。
- t64 备选只覆盖常见改名；新增直接依赖若遇其它改名，由三版本安装门禁拦截。

## 关联

- [规格](../specs/deb-runtime-deps.md)
- [决策](../decisions/deb-runtime-deps-dpkg-shlibdeps.md)
- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [Linux 包内 libstdc++ 抢占宿主 GPU 驱动](bundle-linux-libstdcxx-shadowing.md)
