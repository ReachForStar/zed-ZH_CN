---
title: GitHub Wiki（对外文档页）
type: entity
tags: [wiki, docs, github, fork]
created: 2026-11-29
updated: 2026-11-29
status: active
---

# GitHub Wiki（对外文档页）

## 定义

`ReachForStar/zed-ZH_CN` 的 GitHub Wiki 是对外说明的第二入口（第一入口是根目录 `README.md`）。2026-11-29 从单页 `Home.md` 扩为首页 + 四个主题页 + 侧边导航，内容均取自本仓 README 与 `docs/wiki` 已验证事实，不引入内部实现细节。

## 页面结构

| 文件 | 内容 |
| --- | --- |
| `Home.md` | 简介、页面目录、下载与安装速览、反馈入口、与上游的关系与维护口径 |
| `安装与更新.md` | 三平台安装包与安装方式、未签名提示、deb / tar.gz 依赖、更新方式、卸载 |
| `常见问题.md` | 官方版仍英文、语言切换、deb 自动更新、更新说明空白、残留英文、提问入口 |
| `汉化与贡献.md` | 汉化范围、语言切换、locale 结构与键命名、`t!` 回退、键校验命令、汉化口径、PR 流程 |
| `发布流程.md` | 版本号规则、`v*` 标签与 `dry_run`、三平台产物、发布说明与更新说明兜底、与上游同步、维护口径 |
| `_Sidebar.md` | 五个页面导航 + README / Releases / Issues / Discussions 入口 |

## 维护要点

- **链接写法**：页面之间用相对链接 `[安装与更新](安装与更新)`，GitHub 会把中文页名转成百分号编码 URL；指向仓库文件一律用绝对地址（`https://github.com/ReachForStar/zed-ZH_CN/blob/main/...`），因为 Wiki 不在仓库工作树里。
- **文件名即页名**：使用中文文件名（`安装与更新.md` 等），与 Home 和 Sidebar 的链接文字一致；新增页面要同时补 Home 目录与 `_Sidebar.md`。
- **事实来源**：安装包名与未签名提示取自 `release.yml` 与 `RELEASE_NOTES.md`；deb 布局与更新器行为见 [更新一直在下载](../queries/auto-update-loop-deb-install.md)；更新说明兜底见 [Release Note 空白](../queries/release-notes-blank-fork-channel.md)；版本与发布校验见 [fork 发布流程](../concepts/fork-release-publishing.md)；汉化口径与键数量见 [汉化口径](../concepts/i18n-localization-workflow.md)。
- **维护口径三处同步**：`Home.md` 的「与上游的关系」段、`README.md` 的「缺陷修复与发布节奏」、Discussions 首帖 #5 的文字必须一致，改一处要同时改三处。
- **不要写死上游正式版本号**：本仓版本号可超前于上游正式线，页面只写「可能超前于上游正式发布线」，避免每次发版都要改 Wiki。
- **推送方式**：Wiki 仓库独立于本仓 `main`，需单独 clone：`git clone https://github.com/ReachForStar/zed-ZH_CN.wiki.git`，改后推送到 `master`。HTTPS 需要代理与令牌：`https_proxy=http://127.0.0.1:7890 git push "https://x-access-token:$(gh auth token)@github.com/ReachForStar/zed-ZH_CN.wiki.git" HEAD:master`。GitHub 没有 Wiki 页面 API，新页面只能通过这个 git 仓库提交。

## 验证方法

- **本地链接**：正则抽 `](target)`，跳过 `http(s)://`、`#`、`mailto:`，逐条查 `<target>.md` 是否存在；本次 5 个页面与 Sidebar 间链接全部命中。
- **线上可达**：`curl -s -o /dev/null -w '%{http_code}'` 逐页请求 `/wiki/<百分号编码页名>`，四个主题页均 200；`/wiki/Home` 301，`/wiki/` 跟随重定向后 200。
- **导航生效**：抓取 `/wiki/Home` HTML，确认出现四个主题页的 `/wiki/<编码>` 链接。
- **渲染**：代码围栏成对；页面内容与 README 对应段落一致。

## 待确认

- 后续若增加截图或目录页，需要确认图片托管位置（Wiki 仓库相对路径或仓库 `assets/`）与体积限制。
