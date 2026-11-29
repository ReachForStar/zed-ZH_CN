---
title: Linux 包内 libstdc++ 抢占宿主 GPU 驱动：审查 fork PR #1
type: query
tags: [linux, packaging, bundle-linux, deb, libstdc++]
created: 2026-11-29
updated: 2026-11-29
status: active
---

# Linux 包内 libstdc++ 抢占宿主 GPU 驱动：审查 fork PR #1

## 问题

fork PR #1（`fix/bundle-linux-drop-bundled-libstdcxx`，作者 red-blakTree）主张 `script/bundle-linux`
不再把构建机的 `libstdc++.so.6` 打进包，理由是包内副本经 `DT_RPATH` 抢先于宿主系统库，
宿主较新内核环境下的 Mesa 驱动（`libSPIRV-Tools` 需要 `GLIBCXX_3.4.32`）被旧的包内副本拦下，
Vulkan 驱动加载失败、wgpu 报 `No GPU adapters found`、窗口打不开。

本页记录审查结论与实测证据。**结论：机制成立、方向正确，已并入 main（PR #1，合并提交
`4a55e434ba`）；「不打包 libstdc++」已登记进 fork 保留清单，防上游把这段改回去。**

## 根因

三层事实共同成立（本机 Ubuntu 22.04 + fork 1.31.0 产物实测）：

1. 包内确有旧副本。`~/.local/zed.app/lib/libstdc++.so.6` 的最高符号版本是 `GLIBCXX_3.4.30`，
   与 22.04 系统副本相同（`/usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.30`），对 22.04 宿主收益为零。
2. 副本优先。`readelf -d …/libexec/zed-editor` 显示 `RPATH [$ORIGIN/../lib:/usr/lib/x86_64-linux-gnu]`，
   是 `DT_RPATH` 而非 `DT_RUNPATH`；`ldd` 与 `LD_DEBUG=libs` 实测都解析到包内副本。
3. `DT_RPATH` 对 `dlopen()` 进来的库同样生效，因此宿主驱动的依赖也被拦。用最小实验复现：
   `host`（C，`-Wl,--disable-new-dtags -Wl,-rpath,'$ORIGIN/lib'`）+ `plugin.so`（C++，需要 libstdc++），
   `LD_DEBUG=libs ./host ./plugin.so` 输出 `search path=…/lib (RPATH from file ./host)`，命中包内副本；
   删掉该副本后回落 `/lib/x86_64-linux-gnu/libstdc++.so.6`。

版本约束也核实：`zed-editor` 引用的最高符号为 `GLIBCXX_3.4.30`，最高 glibc 版本标记为 `GLIBC_2.35`
（`hypot` / `hypotf`）。因此「凡能跑起来的系统，自带 libstdc++ 都够新」成立：
glibc 2.35 门槛已排除 Ubuntu 20.04（glibc 2.31）、RHEL 9（2.34），而 Ubuntu 22.04 / Debian 12 /
Fedora 36+ 自带副本均 ≥ `GLIBCXX_3.4.30`。

## 上游来源与文档偏差

包内打包来自上游提交 `7b6be29669`「linux: Bundle libstdc++.so for release」（上游 PR #57132，
2026-05-19，关掉 #57073「Ubuntu 20.04 装完起不来」）。但上游自己的 Linux 发布构建同样跑
`ubuntu-2204`，产出的二进制实际要求 glibc 2.35、`GLIBCXX_3.4.30`，20.04 本来就跑不起来；
`docs/src/linux.md` 仍写「x86_64 需 glibc >= 2.31（Ubuntu 20 及更新）」属过时文档。
所以打包 libstdc++ 的兼容性收益在上游自身支持口径下接近零，PR 的判断站得住。

## 解法与副作用核对

- `.deb` 依赖会自动补上：`script/bundle-linux-deb` 用 `ldd` 取两个 ELF 的直接依赖，
  跳过 `app_dir/lib` 里已自带的同名库，再以 `dpkg -S` 反查包名。去掉副本后
  `ldd` 解析到 `/usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.30`，`dpkg -S` 得 `libstdc++6`
  （实测输出 `libstdc++6:amd64: /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.30`）。
  t64 改名表不含 `libstdc++6`，无需新增别名。
- 影响面只有 Linux x86_64：fork 的 `release.yml` 只构建 Linux x86_64（`ubuntu-22.04`）、
  Windows、macOS aarch64，无 Linux aarch64 产物。
- `script/bundle-freebsd` 里的 `libstdc++.so` 过滤行整段被注释，不参与生效路径，无需同步。

## 遗留与待办

- 未验证项：合并没有 24.04 实机证据（`dpkg -I` 的 `Depends`、`vulkaninfo`、启动日志），
  原始症状 `No GPU adapters found` 未复现；下次发版后在 24.04 装 `.deb` 补跑这三步。
- 边界回归：`tar.gz` / 自动更新路径没有依赖声明，缺 `libstdc++6` 的极简系统与未配 `nix-ld`
  的 NixOS 会从「能跑」变成加载器缺库。deb 路径由 `Depends` 兜住。
- 冲突风险：上游 `script/bundle-linux` 仍保留打包与注释，本 PR 改的是同一 hunk，
  每次上游动这段都会冲突；已登记在 [fork 同步保留清单](../concepts/fork-upstream-sync.md)，
  冲突取 fork 的「不打包」。
- 提交规范：PR 标题缺 `fix(...)` 前缀、提交主题 80 字符（fork 约定 ≤50 字符）；本次用
  merge commit 保留贡献者原提交与署名，未改写信息。

## 关联页面

- [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)
- [汉化 fork 同步 upstream 的合并模式与特性保留清单](../concepts/fork-upstream-sync.md)
