---
title: README（本仓库对外说明）
type: entity
tags: [readme, docs, i18n, release, fork]
created: 2026-11-29
updated: 2026-11-29
status: active
---

# README（本仓库对外说明）

## 定义

根目录 `README.md` 是汉化版对用户与贡献者的唯一对外说明，覆盖安装包、汉化体系、与上游关系、构建、常见问题、反馈入口、贡献者与许可证。2026-11-29 按现有实现与仓库配置重构一次，删除错误陈述并补齐缺失章节。

## 结构（2026-11-29 定稿）

1. 简介 + Release 徽章（不再挂上游 `run_tests` 徽章，该工作流在上游且本仓手动触发）
2. 目录（锚点覆盖下载、汉化、上游关系、构建、常见问题、反馈、贡献、贡献者、许可证）
3. 下载与安装：四行产物表、未签名提示、deb 依赖与包名互斥、与官方英文版的区别、卸载方式
4. 汉化：覆盖范围（70 模块）、默认语言与切换方式、翻译文件结构、参与翻译与键校验命令
5. 与上游的关系：周期性合并 `upstream/main`、只在自己仓库开 PR、fork 改动清单、维护口径、分支策略
6. 从源码构建：三平台开发文档 + `script/bundle-*` 打包脚本 + `v*` 标签触发发布
7. 常见问题：官方版仍英文、deb 自动更新不生效、更新说明空白、残留英文
8. 反馈与讨论：四类 issue 表单（缺陷报告 / 崩溃与卡死 / 翻译问题 / 功能建议）+ Discussions 三个分类
9. 贡献、贡献者、许可证、赞助、关键词

## 要点与易错点

- **顶部两行不要删**：`> [!IMPORTANT]` + `Remove this line to confirm you've reviewed this PR before submitting.` 是 fork 有意保留的审查确认标记（上游 PR 模板遗留，`RELEASE_NOTES.md` 的「保留的 fork 特性」列有 `README.md` 顶部两行提示）。历次合并核对都把它算作 fork 特性。
- **默认语言是中文，不是英文**：`crates/settings/src/ui_language_setting.rs` 的 `UiLanguage` 默认变体为 `Chinese`，`settings_content.rs` 的 `UiLanguageContent` 默认值同样 `zh-CN`；`zed_i18n::init()` 启动即 `set_locale("zh-CN")`。因此「不配置则英文」是错误说法，改为「默认简体中文，设 `"en"` 才切英文」。
- **语言切换位置**：设置界面「语言」下拉（`settings_ui` 的 `ui_language_title`），或 `settings.json` 的 `ui_language`；译文说明写明「大部分界面即时更新，应用菜单需重启后生效」。
- **键数量口径**：2026-11-29 实测 `crates/zed_i18n/locales/{en,zh-CN}` 各 70 个分片、各 4065 键；`python3 scripts/i18n/check-missing-keys.py` 报「静态引用 4003 / en 4065 / zh-CN 4065，问题 0 项」。写死数字前先跑该脚本，避免过期。
- **版本号与发布说明**：版本号由发布者指定并写入 `crates/zed/Cargo.toml` 与 `Cargo.lock`，当前 `1.31.0`（上游 `main` 已进入 `1.32` 开发线，不要求与上游相等）；发布前校验不落后于上游正式 release。版本号超前上游正式发布线时，应用内更新说明走上游正文 → 自建 Release 正文兜底，空白问题见 [应用内查看 Release Note 空白](../queries/release-notes-blank-fork-channel.md)。
- **deb 自动更新不生效**：自动更新只认 `zed.app/libexec/zed-editor` 布局，deb 装到 `/usr/lib/zed` 时写 `~/.local/zed.app`，系统副本不变。README 的常见问题据此给「重装对应版本 deb / `sudo apt remove zed-zh-cn` 清理」的指引，详见 [更新一直在下载](../queries/auto-update-loop-deb-install.md)。
- **反馈入口是四类表单**：`.github/ISSUE_TEMPLATE/` 实有 `bug_report.yml`（缺陷报告）、`crash_report.yml`（崩溃与卡死）、`translation.yml`（翻译问题）、`feature_request.yml`（功能建议）；此前 README 写「三类」漏掉功能建议。
- **维护口径三处同步**：README「缺陷修复与发布节奏」、GitHub Wiki 首页「与上游的关系」、Discussions 首帖 #5 的对应段落文字保持一致，改一处要同时改三处（见 [fork 发布 release 的流程与版本号策略](../concepts/fork-release-publishing.md)）。

## 校验方法

- **相对链接**：正则抽 `](target)`，跳过 `http(s)://`、`#`、`mailto:`，逐条查工作区路径存在。
- **锚点**：按 GitHub 规则生成 slug（小写、去标点、空格换 `-`、保留中文），与所有标题比对。
- 两者 2026-11-29 全数命中（`./CONTRIBUTING.md`、`./CONTRIBUTORS.md`、`./docs/src/development/{macos,linux,windows}.md`、`docs/wiki/concepts/*.md`）。
- 行尾：工作区约定 CRLF；用 `python3 scripts/normalize-crlf.py README.md` 还原，Git 存储 LF。

## 待确认

- 后续若给 README 增加截图或徽章，需确认资源文件入库位置与体积限制；当前无截图类资源。
