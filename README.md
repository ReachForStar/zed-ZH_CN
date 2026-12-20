> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.
# Zed 汉化版 (ZH_CN)

[![Zed](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/zed-industries/zed/main/assets/badge/v0.json)](https://zed.dev)
[![Release](https://img.shields.io/github/v/release/ReachForStar/zed-ZH_CN?label=release)](https://github.com/ReachForStar/zed-ZH_CN/releases/latest)

本仓库是 [Zed](https://github.com/zed-industries/zed) 的**简体中文汉化分支**：默认显示简体中文界面，同时跟进上游 `main` 的新功能与缺陷修复。

Zed 是一款高性能、多人协作代码编辑器，由 [Atom](https://github.com/atom/atom) 和 [Tree-sitter](https://github.com/tree-sitter/tree-sitter) 的创建者开发。

## 目录

- [下载与安装](#下载与安装)
- [汉化](#汉化)
- [与上游的关系](#与上游的关系)
- [从源码构建](#从源码构建)
- [常见问题](#常见问题)
- [反馈与讨论](#反馈与讨论)
- [贡献](#贡献)
- [贡献者](#贡献者)
- [许可证](#许可证)

## 下载与安装

本仓库提供三平台未签名安装包：[Releases 页面](https://github.com/ReachForStar/zed-ZH_CN/releases/latest)。

| 系统 | 安装包 | 安装方式 |
| --- | --- | --- |
| Ubuntu / Debian（x86_64） | `zed-zh-cn_<版本>_amd64.deb` | `sudo apt install ./zed-zh-cn_<版本>_amd64.deb` |
| Windows（x86_64） | `Zed-x86_64.exe` | 运行安装器 |
| macOS（Apple Silicon） | `Zed-aarch64.dmg` | 打开镜像并拖入 `Applications` |
| 其他 Linux（x86_64） | `zed-linux-x86_64.tar.gz` | 解压后运行 `bin/zed` |

安装包要点：

- **未签名**：Windows 可能出现 SmartScreen 提示，选择「更多信息 → 仍要运行」；macOS 首次打开可能被 Gatekeeper 拦截，右键选择「打开」，或执行 `xattr -dr com.apple.quarantine /Applications/Zed.app`。
- **deb 依赖自动补齐**：`sudo apt install` 会解析并安装依赖，也可 `sudo dpkg -i` 后执行 `sudo apt -f install`。包名 `zed-zh-cn` 与官方 `zed` 包互斥（`Conflicts` / `Replaces`），同一系统只保留一份。
- **与官方版区别**：仓库自带安装包同样是 Zed，但界面为简体中文；从 [zed.dev](https://zed.dev/download) 下载的是上游英文版。
- **其他平台**：Web 版暂不可用（[跟踪讨论](https://github.com/zed-industries/zed/discussions/26195)）。

卸载：

| 系统 | 卸载方式 |
| --- | --- |
| Ubuntu / Debian | `sudo apt remove zed-zh-cn` |
| Windows | 设置 → 应用 → 已安装的应用 → 找到 Zed 卸载 |
| macOS | 从 `Applications` 删除 `Zed.app` |
| 其他 Linux | 删除解压目录 |

## 汉化

汉化通过 `crates/zed_i18n` 实现，当前已翻译 **70 个模块**的界面文本，涵盖：

- 编辑器核心 UI（命令面板、文件查找、诊断、项目面板、搜索、大纲、终端等）
- AI / Agent 面板（agent_ui、ai_onboarding 等）
- 调试器界面（debugger_ui、debugger_tools）
- Git 相关（git_ui、collab_ui）
- 文档与媒体预览（markdown_preview、image_viewer、office_preview、csv_preview、svg_preview）
- 设置与选择器面板（settings_ui、keymap_editor、主题/语言/编码选择器等）
- 扩展管理、反馈、自动更新等

### 切换语言

默认语言为简体中文（`ui_language` 的默认值是 `zh-CN`），无需额外配置。改用英文界面，在设置界面「语言」下拉中选择 English，或在 `settings.json` 中写：

```json
{
  "ui_language": "en"
}
```

大部分界面即时切换，应用菜单需重启后生效。

### 翻译文件结构

```
crates/zed_i18n/locales/
├── en/            # 英文（上游原始文本）
├── zh-CN/         # 简体中文翻译（70 个 .toml 文件）
├── en.toml
└── zh-CN.toml
```

每个 crate 对应一个 `<crate_name>.<locale>.toml` 文件；通过 `t!` 宏在运行时按 key 查找译文，`zh-CN` 缺失的键回退到 `en`（再缺失则显示键名）。

### 参与翻译

1. 在 `crates/zed_i18n/locales/zh-CN/` 下找到对应模块的 `.toml` 文件
2. 补全或修正翻译 key，`en/` 与 `zh-CN/` 两侧键集合必须一致
3. 本地校验键完整性：`python3 scripts/i18n/check-missing-keys.py`（当前 4054 键，0 问题）
4. 提交 PR 到本仓库

批量替换流程与类型适配规则见 [汉化口径与批量替换工作流](docs/wiki/concepts/i18n-localization-workflow.md)。

## 与上游的关系

本仓库与上游 `zed-industries/zed` 保持合并关系：周期性把 `upstream/main` 合并进本仓库 `main`，既得到上游的新功能与修复，也把上游新增的界面文案补成中文。合并时保留 fork 自有特性。上游仓库只用于 fetch 与合并，不向上游推送分支或开 PR。

### 本 fork 相比上游 Zed 的主要改动

- **i18n 体系**：通过 `crates/zed_i18n` 为 70 个模块实现运行时语言切换（`ui_language`：`zh-CN` / `en`）。
- **tabular_data_preview**：表格与 SQLite/CSV 预览的内联设置面板，挂载在上游 `TableView` 上。
- **fs_watcher 健康检查**：`check_watch_health` + `watched_paths`，watch 丢失时自动重扫。
- **Agent / Agent UI**：保留并强化 fork 特性，包括可恢复消息、混淆字符扫描（请求与解析后的路径同时检查）、Markdown 内联图表缓存等。
- **CI / 发布**：精简 `run_tests.yml` + `release.yml`（三平台未签名包自动发布）；`run_tests` 改为手动触发；`check_style` 增加汉化键完整性检查（`scripts/i18n/check-missing-keys.py`）。三个平台各自输出原生安装包：Linux 为 `.deb`（另附 tar.gz），Windows 为 `.exe` 安装器，macOS 为 `.dmg`。
- **版本号**：由发布者指定，同时写入 `crates/zed/Cargo.toml` 与 `Cargo.lock`（工具：`scripts/sync-upstream-version.py`；当前 `1.33.0`）。`release.yml` 校验版本不落后于上游最新正式 release、`Cargo.toml`/`Cargo.lock` 一致，标签与 `Cargo.toml` 不一致则拒绝发布。
- **缺陷修复与发布节奏**：本仓库除汉化与打包等问题外，尽量修复提出的 bug（官方已修复的会通过合并进入本仓库）；有新想法也欢迎提出，可行的会尝试接入。所有改动随下一个版本的安装包一同发布。
- **分支策略**：`main` 为稳定发布分支（当前 `v1.33.0`），功能开发在 `develop` 分支进行并 PR 合并至 `main`。

## 从源码构建

开发文档：

- [macOS 构建指南](./docs/src/development/macos.md)
- [Linux 构建指南](./docs/src/development/linux.md)
- [Windows 构建指南](./docs/src/development/windows.md)

打包脚本与发布流程：

- Linux：`script/bundle-linux`（`zed.app` 布局 + tar.gz）、`script/bundle-linux-deb`（`.deb`）
- Windows：`script/bundle-windows.ps1`（Inno Setup 安装器）
- macOS：`script/bundle-mac`（`.dmg`）

发布由推送 `v*` 标签触发 `.github/workflows/release.yml`，版本号校验与产物说明见 [fork 发布流程](docs/wiki/concepts/fork-release-publishing.md)。

## 常见问题

**官方的 Zed 下载后界面仍是英文？**
[zed.dev](https://zed.dev/download) 提供的是上游英文版；中文界面请用本仓库 [Releases](https://github.com/ReachForStar/zed-ZH_CN/releases/latest) 的安装包。

**用 `.deb` 安装后，自动更新反复下载同一版本？**
应用内自动更新只支持 `zed.app` 布局的原地替换，不通过 `dpkg` 写入系统目录：从 deb 包启动时，更新内容会写到 `~/.local/zed.app`，下次从桌面项启动仍是系统里的旧版本，于是每轮检查又下载一次。升级请重新安装对应版本的 `.deb`；不再需要系统副本时执行 `sudo apt remove zed-zh-cn` 清理。

**应用内「查看更新说明」是空白页？**
汉化版版本号可能与上游正式发布线不同（本仓库当前 `1.33.0`），上游说明接口对这些版本可能返回空正文。更新说明改为优先取上游正文，为空时取本仓库 GitHub Release 的正文（即 `RELEASE_NOTES.md`），两边都取不到时给出错误提示与浏览器链接。仍空白时可直接打开 [Releases 页面](https://github.com/ReachForStar/zed-ZH_CN/releases/latest) 查看。

**界面里仍有英文？**
未翻译的 key 会回退为英文原文，这是增量汉化的预期行为。请用 [翻译问题表单](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose) 反馈，注明界面位置与原文。

## 反馈与讨论

- **缺陷、崩溃与卡死、翻译问题、功能建议**：用 [Issues](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose) 的四类表单（缺陷报告 / 崩溃与卡死 / 翻译问题 / 功能建议）提交，表单会问版本、平台与复现步骤。
- **安装与使用提问**：[Discussions · Q&A](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/q-a)。
- **想法与建议**：[Discussions · Ideas](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/ideas)。
- **版本公告**：[Discussions · Announcements](https://github.com/ReachForStar/zed-ZH_CN/discussions/categories/announcements)。

## 贡献

参见 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解贡献方式。汉化相关改动请直接提交 PR 至本仓库（[ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN)），不向上游仓库提交。

## 贡献者

本仓库的提交贡献者按**本仓库自有提交**统计（`main` 减去 `upstream/main`，身份经 `.mailmap` 归并），另列问题报告与修复建议贡献者，完整列表见 [CONTRIBUTORS.md](./CONTRIBUTORS.md)。GitHub 仓库页的 Contributors 面板按默认分支全部历史统计，fork 会带上全部上游作者，不作为本仓口径。

- **ReachForStar**（主要维护者）：简体中文汉化、发布流程与三平台安装包、上游同步。历史身份 `摘星`、`xyx1926885268` 已归并。
- **red_blackTree**（贡献者）：`script/bundle-linux` 不再打包 `libstdc++`，修复宿主 Mesa 驱动被包内旧副本拦下导致 `No GPU adapters found`、窗口打不开的问题（[#1](https://github.com/ReachForStar/zed-ZH_CN/pull/1)）。
- **Azusa-mikan（林梓橙）**（问题报告与修复建议）：issue #6 定位 `libpcre3` 来自构建机 GLib 的间接依赖，提出用 `dpkg-shlibdeps` 生成运行时依赖并提交参考实现（[#6](https://github.com/ReachForStar/zed-ZH_CN/issues/6)、[#7](https://github.com/ReachForStar/zed-ZH_CN/pull/7)）。

统计命令：`git shortlog -sne main --not upstream/main`。

## 许可证

Zed 源代码主要采用 GPL-3.0-or-later 许可，标注部分采用 Apache-2.0。

第三方依赖的许可信息必须正确提供以通过 CI。

我们使用 [`cargo-about`](https://github.com/EmbarkStudios/cargo-about) 自动合规开源许可。如果 CI 失败，检查以下情况：

- 你创建的 crate 报 `no license specified`？在 Cargo.toml 的 `[package]` 下添加 `publish = false`。
- 依赖报 `failed to satisfy license requirements`？确认该项目的许可证及合规方式，然后将 SPDX 标识符添加到 `script/licenses/zed-licenses.toml` 的 `accepted` 数组。
- `cargo-about` 找不到依赖的许可证？在 `script/licenses/zed-licenses.toml` 末尾添加 clarification 字段，参见 [cargo-about 文档](https://embarkstudios.github.io/cargo-about/cli/generate/config.html#crate-configuration)。

## 赞助

Zed 由 **Zed Industries, Inc.** 开发。如希望支持上游项目，可通过其 GitHub Sponsors 赞助，资金直接进入 Zed Industries，不附带任何特权。

![Zed screenshot](./assets/readme/screenshot.png)

---

## 关键词 / Keywords

**中文**
Zed 汉化、Zed 汉化版、Zed 中文、Zed 中文版、Zed 简体中文、Zed 中文设置、Zed 中文教程、Zed 改中文、Zed 语言设置、Zed 界面汉化、代码编辑器汉化、中文代码编辑器、中文 AI 编辑器、编辑器国际化、i18n 中文翻译、Zed 翻译补丁、高性能编辑器中文、协作编辑器汉化

**English**
Zed Chinese localization, Zed zh-CN, Zed Simplified Chinese, Zed Chinese translation, Zed language pack, Zed i18n, Zed localization patch, Zed editor Chinese, Chinese code editor, Chinese AI code editor, Rust editor internationalization, GPUI i18n, Zed UI translation, how to change Zed to Chinese

**相关技术 / Related**
Zed, Zed editor, Rust, GPUI, rust-i18n, i18n, internationalization, localization, 国际化, 本地化, 多语言, multi-language, code editor, 代码编辑器, AI editor, collaborative editing, 协作编辑
