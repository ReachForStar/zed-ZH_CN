# 贡献者

本文件列出**本仓库自己**的提交贡献者，以及通过问题报告与修复建议推动修复的贡献者。仓库页的 Contributors 面板由 GitHub 按默认分支的全部历史自动统计，fork 必然包含上游 `zed-industries/zed` 的作者，且没有设置项能在这个面板里排除他们；因此以本文件为「本仓库贡献者」的权威列表。

- **ReachForStar** —— 主要贡献者与维护者：简体中文本地化、发布流程与安装包、上游同步。历史身份 `摘星`、`xyx1926885268` 已在 `.mailmap` 里归并到同一账号（提交数会随提交增长，以文末命令的输出为准）。
- **red_blackTree**（GitHub 账号 `red-blakTree`）—— 1 次提交：`script/bundle-linux` 不再打包 `libstdc++`，修复宿主 Mesa 驱动被包内旧副本拦下的问题（PR #1）。
- **Azusa-mikan**（林梓橙）—— 问题报告与修复建议：issue #6 定位 `libpcre3` 来自构建机 GLib 的间接依赖，提出用 `dpkg-shlibdeps` 生成运行时依赖并提交参考实现（PR #7）；修复按该方向在 main 重新实现，并在 Ubuntu 22.04/24.04/26.04 容器验证。

## 统计口径

只统计本仓库自有提交（`main` 减去 `upstream/main`），身份按 `.mailmap` 归并：

```bash
git shortlog -sne main --not upstream/main
git rev-list --count main --not upstream/main
```

GitHub 的 Contributors 接口是另一套口径，会把 fork 继承的上游历史全部算进来：

```bash
gh api "repos/ReachForStar/zed-ZH_CN/contributors?per_page=100&page=1&anon=1"
```
