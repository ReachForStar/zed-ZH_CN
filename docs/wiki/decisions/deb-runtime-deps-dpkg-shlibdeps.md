---
title: DEB 运行时依赖改用 dpkg-shlibdeps
type: decision
tags: [linux, deb, packaging, dpkg-shlibdeps]
created: 2026-12-09
updated: 2026-12-09
status: active
---

# DEB 运行时依赖改用 dpkg-shlibdeps

## 背景

`script/bundle-linux-deb` 目前对主程序和 CLI 执行 `ldd`，把输出的全部库路径反查成 Debian 包名写入 `Depends`。`ldd` 递归展开依赖，构建机 Ubuntu 22.04 的 GLib 依赖 `libpcre3`，于是 PCRE1 被固定进安装包；Ubuntu 26.04 已不提供该库，安装失败。反查包名也不产生最低版本约束。

约束：

- 同一份 `.deb` 要能装在 Ubuntu 22.04、24.04 与 26.04；24.04 把部分库改名为 `*t64`。
- 包内自带 X11、xkbcommon、libstdc++ 等共享库（各版本可能变化），这些库不应再声明宿主包依赖。
- 构建机是 Ubuntu 22.04，`dpkg` 工具链可用。

## 备选方案

1. **保留 `ldd`，过滤间接依赖**：改用 `objdump -p` 只取 `NEEDED`。能去掉 `libpcre3`，但仍需手工把 SONAME 映射到库文件与包名，得不到最低版本约束，包内库归属也要另行处理。
2. **删除或放宽个别包名**：硬编码去掉 `libpcre3`，或写成 `libpcre3 | libpcre2-8-0`。前者只处理本次暴露的包名，换一个发行版或 GLib 版本仍会复发；后者把 ABI 不兼容的库当作替代品，语义错误。
3. **`dpkg-shlibdeps` + 临时本地符号元数据**：按 ELF 实际符号与系统 symbols/shlibs 生成依赖，自动带最低版本；为包内库生成临时 symbols 并归到本包，阻止回退到宿主同名库的元数据；打包完成后删除临时文件。

## 决策

采用方案 3。`script/bundle-linux-deb` 对主程序、CLI 与包内共享库调用 `dpkg-shlibdeps` 生成 `Depends`；`dpkg-gensymbols` 生成临时 symbols 并以 `-x` 排除本包自依赖。对 Ubuntu 24.04 的 t64 改名保留「原名 | t64 名」备选，两侧使用同一版本约束。

发布流程增加两道门禁：打包前运行依赖生成回归测试；打包后在 Ubuntu 22.04、24.04、26.04 的 Docker 容器中实际安装 `.deb` 并执行 `zed --version`（容器内为 root，需 `ZED_ALLOW_ROOT=true`）。

## 理由

- 依赖来自实际 ELF 符号，间接依赖不会被误抄，最低版本约束由包元数据给出。
- 包内库由本地 symbols 标记为本包提供，不会额外要求宿主安装同名库。
- 用真实容器安装代替字段检查，直接覆盖用户会遇到的失败模式；26.04 与 24.04 的 t64/PCRE 差异在发布前暴露。

## 后果

- 打包机需要 `dpkg-dev`（`dpkg-shlibdeps`、`dpkg-gensymbols`）；缺少时脚本明确报错。
- 临时 `DEBIAN/symbols` 不随包发布，打包结束即删除。
- t64 备选只覆盖常见改名；新增直接依赖若遇其它改名，由三版本安装门禁拦截。
- 已发布的 v1.31.0 不会自动变化，修复随下一个版本发布；本次用其载荷重打包验证机制。
