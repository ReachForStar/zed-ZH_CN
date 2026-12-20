本版本发布为 **v1.33.0**，版本号与上游最新正式 release（`v1.33.0`）相同；上游 `main` 的开发号已到 `1.35.0`。代码基线为 upstream/main 的 `ea378e1a69`，相比上次发布（`v1.32.0`，基线 `1ca4abb38f`）覆盖 76 个上游提交、414 个文件变更。

### Zed 上游更新（1.32.0 之后）

- **安装与更新**：重写并精简 Windows 安装器（`zed.iss` 从 1363 行降到 485 行），`auto_update_helper` 改用 `updater.rs` / `appx.rs`，`explorer_command_injector` 换成 `explorer_command`，`AppxManifest.xml.in` 改为模板；修复 snap 的宿主库搜索。
- **智能体与 ACP**：ACP SDK 从 5.8.0 升到 5.9.0，支持 ACP v2 会话回溯（session rewind），外部智能体线程可用 `session/fork` 分叉；改进 `zed://agent` 导入提示词的防护（折叠连续空行、长提示词需滚动到底）；新增 `agents sidebar: import threads` 命令；终端工具输出上限可配置；OpenAI Responses 上报缓存写入 token。
- **GPUI 与渲染**：屏幕捕获从 GPUI 移入 Zed 的 `crates/screen_capture`；scoped background execution 改为 owned GPUI tasks；修复线性渐变 stop 顺序回归；GPUI 发布遵循设置并使用按次版本的分支；字体缺少小写 `m` 字形时正常回退。
- **编辑器与搜索**：项目搜索运行后保持输入焦点；修复折叠 excerpt 的相对行号、增量 JSON 解析崩溃、多字节字符后取消注释、软换行折叠占位符 panic、剪切整行残留末行、多光标与 multibuffer 性能、LSP 补全预选、on-type formatting 缩进、粘贴空首行缩进、hunk 控件遮挡光标行等问题。
- **终端与平台**：终端上下文菜单新增「在编辑器中打开输出 / 选区」；macOS 项目面板支持 Quick Look；Markdown 预览支持 C4 等更多 Mermaid 图表；Windows 沙箱终端优先使用 Git Bash；Linux Wayland 输入法当前段高亮与光标移动、layer-shell 尺寸、X11 拖放坐标缩放修复。
- **沙箱与安全**：SSH 上传前校验路径；沙箱保护项目 `.zed` 与 `.agents/skills` 目录；macOS seatbelt 配置调试；Linux 沙箱代理 `futimens` 与旧 `utime` 系统调用；改进 `http_proxy` 地址处理；项目级 grep 跳过符号链接；collab 禁止 guest 运行项目自定义 MCP，拒绝 guest 恢复已回收条目；RPC 移除 PKCS#1 v1.5 回退并限制消息解压上限。
- **开发容器与 REPL**：功能选项值在 `devcontainer-features.env` 中加引号；`initializeCommand` 非零退出时启动失败；修复 Windows 主机上的字符串形式 `initializeCommand`；打开 dev container 前请求 worktree 信任；REPL 读取 kernelspec 环境变量以支持本地 Python 环境。
- **依赖与工具**：Wasmtime 升到 48.0.11；GPUI 更新到 `ae352876`；启用 chrono 的 clock feature；更新 OpenAI 模型列表；C/C++ 补全名称在前、类型在后；修复 copilot 编辑后无效 anchor panic。

### 修复与保留特性 (本 fork)

- **大文件保护**：新增 `max_file_size` 硬上限（默认 512 MiB，`0` 不限制），超过上限的文件直接拒绝打开并提示调整设置；大文件超过阈值时按纯文本打开，避免语法树与 LSP 全文副本耗尽内存。
- **DEB 运行时依赖**：`script/bundle-linux-deb` 继续用 `dpkg-shlibdeps` 按 ELF 符号生成 `Depends`，并用临时 `dpkg-gensymbols` 排除包内自提供的库；Ubuntu 22.04 / 24.04 / 26.04 容器安装验证通过。
- **不再打包 `libstdc++.so.6`**：避免包内旧副本经 `DT_RPATH` 抢占宿主 GPU 驱动依赖。
- **智能体 `/reload` 内置命令**：重扫技能目录、重建项目上下文、按设置重连 MCP 服务器并重新发布可用命令，不触发模型调用。
- **审查修正**：Vim 字符可视模式 yank 高亮测试补断言；dev_container 环境变量测试改用 `vars_os()` 过滤后比较；dev container 目录上传按文件类型分流；remote_server TCP 启动输入加 10 MiB 上限。
- **保留的 fork 特性**：上下文压缩后的条目回收（`drop_compacted_entries`）、外部智能体自动压缩与三档日志、`fs_watcher` 健康检查（`check_watch_health` + `WatchBackend::watched_paths`）、表格与 SQLite/CSV 预览的内联设置面板、Markdown 标题内 KaTeX 字号与 `pending_heading_scroll` 滚动、`third_party/notify` path vendor、`README.md` 顶部两行提示。

### 汉化 (本 fork)

- en / zh-CN 各 4054 键，代码静态引用 3966 键，`scripts/i18n/check-missing-keys.py` 0 问题；覆盖 70 个模块。
- 本轮合并新增 10 个键、更新 3 个键、清理 31 个死键；上游新增界面文案均已补 en 与 zh-CN 两侧。

### 安装包与发布链路

- **Ubuntu / Debian**：`zed-zh-cn_1.33.0_amd64.deb`，安装到 `/usr/lib/zed`，注册 `/usr/bin/zed`、桌面项与图标；`Depends` 由 `dpkg-shlibdeps` 生成并带最低版本约束，同一份包可装 22.04 / 24.04 / 26.04。另附 `zed-linux-x86_64.tar.gz`。
- **Windows**：`Zed-x86_64.exe`（Inno Setup 安装器）；**macOS**：`Zed-aarch64.dmg`（`macos-26` runner，显式校验 SDK ≥ 26）。三平台另附 `zed-remote-server-*`。
- **版本号**：`1.33.0` 与上游最新正式 release 相同；`release.yml` 校验版本不低于上游正式版、与 `Cargo.lock` 一致，且标签名与 `crates/zed/Cargo.toml` 一致。
- `run_tests.yml` 仅手动触发，`check_style` 含汉化键完整性检查。

### 验证

- 上游合并阶段的 `cargo check --workspace --all-targets`、`clippy --all-targets -- -D warnings`、`cargo fmt --all --check` 通过；受影响 crate 的 3453 项测试通过、3 项忽略。
- DEB 依赖测试 6 项断言通过；重打载荷在 Ubuntu 22.04 / 24.04 / 26.04 容器内安装并执行 `zed --version` 均成功。
- `scripts/i18n/check-missing-keys.py` 0 问题；`scripts/sync-upstream-version.py --check-not-behind stable` 通过；标签与 `crates/zed/Cargo.toml` 版本一致。

### 已知说明

- 本构建未经代码签名：Windows 可能触发 SmartScreen；macOS 可能被 Gatekeeper 拦截（右键「打开」或执行 `xattr -dr com.apple.quarantine /Applications/Zed.app`）。
- deb 安装后应用内自动更新只支持 `zed.app` 布局的原地替换，会反复下载同一版本；升级请重新安装对应版本的 `.deb`。
- 应用内「查看更新说明」优先取上游正文，为空时回退到本仓库 Release 正文（即本文件）。
- 详细变更列表见下方自动生成的变更记录。
