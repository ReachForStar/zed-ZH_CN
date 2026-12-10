本版本发布为 **v1.32.0**，版本号与上游最新正式 release（`v1.32.0`）相同；上游 `main` 的开发号已到 `1.34.0`。代码基线为 upstream/main 的 `1ca4abb38f`，相比上次发布（`f126950f9d`）覆盖 307 个上游提交，自 `v1.31.0` 标签以来 1108 个文件变更。

### Zed 上游更新（1.31.0 之后）

- **工程结构：GPUI 外置**：`gpui`、`gpui_macros`、`gpui_platform`、`gpui_shared_string`、`gpui_util`、`refineable`、`sum_tree`、`http_client` 移出主仓库，改为依赖 `zed-industries/gpui` 的固定提交（`72729192`）；仓库内只保留 `gpui_tokio`。配套改动：GPUI 发布计划与 dry run、D3D11 渲染器拆成独立 crate、Windows 交叉编译。
- **智能体**：ACP SDK 升到 5.7.0 并启用稳定的授权状态；语言模型支持 provider 侧工具检索（工具定义按需下发）；会话标题与 ACP 智能体同步；终端工具输出上限可配置（`terminal_output_limit_bytes`）；智能体与终端线程改用系统原生通知；子智能体卡片重试成功后不再停留失败态；中断 thinking 后 Anthropic 系统消息顺序修复；ChatGPT 订阅模型发现失败后重试；Zed Free 计划不再获取 LLM token；文档补充外部智能体的移除方式。Inline Assistant 整体移除（模块、命令、设置与资源）。
- **编辑器与性能**：多光标编辑、大 multibuffer、TSX/JSX 多光标改动的帧时间优化；跨帧布局跳过无用计算；项目搜索按缓冲区限制收集的匹配数；tree-sitter 查询并行编译；rope 空 push 跳过；文本 fragment ID 随每次后退编辑增长的问题修复；支持预选 LSP 补全；on-type formatting 保留光标行缩进；粘贴块首行为空时的自动缩进；跳转定义使用选区起点；hunk 控件不再压住光标行；inlay hints 在语言服务器重启后重复、`call_hierarchy` 进度结束后仍反复请求、剪切末行、折叠检查空转、空白标记等修复。
- **git**：diff 标签页复用与多选、solo diff 视图、Git 面板标签栏常显、提交编辑器布局重构、空间允许时显示额外 Git 图引用、含正文提交的 GitLab MR 链接、非 UTF-8 编码文件的 blame、不再把每个 git 失败都报成所有权问题、语言服务器更新改用项目事务。
- **终端**：终端输出可打开到编辑器缓冲区、选择文本按需构建、面板缩放时文字抖动修复、音频输出空闲后关闭。
- **沙箱**：Linux 沙箱安全审查、支持否定模式与合成 IPv6 地址；Windows 跳过 PSEC 不支持的固定盘；macOS 允许 `/dev/ssh` 并支持最后规则优先排序；Windows 上智能体优先使用 Git Bash；dev container 修复 SELinux 挂载标签、`postStartCommand` 转义、空 image user 回退与 TCP 调试。
- **平台**：Windows 任务栏固定快捷方式分组、滚轮设置免重启生效、DirectWrite 双向文本与阿拉伯语组合符偏移、弹窗系统边框、MSIX PowerShell 别名发现；Linux Wayland 输入法当前段高亮与光标移动、layer-shell 尺寸、X11 拖放坐标缩放；macOS 项目面板 Quick Look、`CADisplayLink` 替换 `CAMetalDisplayLink`、鼠标按下结束输入法合成。
- **界面与设置**：Delta 套餐进入 `Plan` / `PlanInfo`；设置档案默认需要确认后才应用；主题选择器按住 alt 预览原主题；快速操作栏的代码操作菜单挂到按钮；大纲面板默认展开深度；透明主题下 sticky scroll 头部半滚动修复。
- **依赖与安全**：wgpu / Naga 31.0.1、taffy 0.16、oo7 0.7、async-task 4.8、CPAL 0.18.2、async-tar 0.7、nvim-rs 0.9.2、chacha20 0.10.2（修复 Linux 非法指令崩溃）、rsa 0.10（安全公告）；HEEx / YAML / GLSL 语法改用已发布 grammar，Python 环境工具走上游实现；数据库被更新版本的 Zed 迁移时给出检测。

### 修复 (本 fork)

- **DEB 运行时依赖**：`script/bundle-linux-deb` 不再用 `ldd` 递归依赖反推包名，改由 `dpkg-shlibdeps` 按 ELF 符号生成 `Depends`，并用临时 `dpkg-gensymbols` 排除包内自提供的库。修复 Ubuntu 26.04 上因误带 `libpcre3` 导致的安装失败（issue #6）。新增 `tests/test-bundle-linux-deb`（真实 ELF 夹具 6 项断言）；打包前运行该测试，打包后在 Ubuntu 22.04 / 24.04 / 26.04 容器内实际安装并执行 `zed --version`（`validate_linux_deb`，发布 job 依赖该门禁）。
- **不再打包 `libstdc++.so.6`**：包内旧副本会经 `DT_RPATH` 抢占宿主 `dlopen` 的 GPU 驱动依赖，导致 Mesa 加载失败（PR #1）。上游构建本身要求 glibc 2.35，Ubuntu 20.04 也跑不起来，包内副本没有收益。
- **智能体 `/reload` 内置命令**：重扫技能目录、重建项目上下文（规则与技能）、按设置重连 MCP 服务器并重新发布可用命令；不触发模型调用，结果以线程提示返回。
- **审查修正**：Vim 字符可视模式 yank 高亮测试补断言；dev_container 环境变量测试改用 `vars_os()` 过滤后比较；dev container 目录上传按文件类型分流（符号链接只接受普通文件目标，特殊文件与非 UTF-8 文件名明确报错）；remote_server TCP 启动输入加 10 MiB 上限。
- **CI**：typos 忽略 `docs/wiki/` 与 `CONTRIBUTORS.md`，并加入 `AGS` 词条。

### 保留的 fork 特性

- 上下文压缩后的条目回收（`drop_compacted_entries`）、外部智能体的自动压缩触发与三档日志。
- `fs_watcher` 健康检查（`check_watch_health` + `WatchBackend::watched_paths`，watch 丢失自动重扫）。
- 表格与 SQLite/CSV 预览的内联设置面板（挂载在上游 `TableView`）。
- Markdown 标题内 KaTeX 字号与 `pending_heading_scroll` 滚动。
- `third_party/notify` path vendor（含 Windows 溢出修复）、`README.md` 顶部两行提示。

### 汉化 (本 fork)

- en / zh-CN 各 4076 键，代码静态引用 3988 键，`scripts/i18n/check-missing-keys.py` 0 问题；覆盖 70 个模块。
- 本次新增 16 个键（Delta、管理订阅、Quick Look、终端输出上限、Open Output / Selection、Compare、Preview、仓库打开失败、差异基准、Permission required 等），清理 8 个死键（`agent_ui.agent_notification` 两键与 Inline Assistant 相关 6 键）。

### 安装包与发布链路

- **Ubuntu / Debian**：`zed-zh-cn_1.32.0_amd64.deb`，安装到 `/usr/lib/zed`，注册 `/usr/bin/zed`、桌面项与图标；`Depends` 由 `dpkg-shlibdeps` 生成并带最低版本约束，Ubuntu 24.04 的 t64 改名写「原名 | t64名」备选，同一份包可装 22.04 / 24.04 / 26.04。另附 `zed-linux-x86_64.tar.gz`。
- **Windows**：`Zed-x86_64.exe`（Inno Setup 安装器）；**macOS**：`Zed-aarch64.dmg`（`macos-26` runner，显式校验 SDK ≥ 26）。三平台另附 `zed-remote-server-*`。
- **版本号**：`1.32.0` 与上游最新正式 release 相同；`release.yml` 校验版本不低于上游正式版、与 `Cargo.lock` 一致，且标签名与 `crates/zed/Cargo.toml` 一致。
- `run_tests.yml` 仅手动触发，`check_style` 含汉化键完整性检查。

### 验证

- 上游合并阶段的 `cargo check --workspace --all-targets`、`clippy --all-targets -- -D warnings`、`cargo fmt --all --check` 通过；受影响 crate 库测试两批分别 5419 项与 3503 项通过、0 失败。
- DEB 依赖测试 6 项断言通过；重打载荷在 Ubuntu 22.04 / 24.04 / 26.04 容器内安装并执行 `zed --version` 均成功。
- `scripts/i18n/check-missing-keys.py` 0 问题；`scripts/sync-upstream-version.py --check-not-behind stable` 通过；标签与 `crates/zed/Cargo.toml` 版本一致。

### 已知说明

- 本构建未经代码签名：Windows 可能触发 SmartScreen；macOS 可能被 Gatekeeper 拦截（右键「打开」或执行 `xattr -dr com.apple.quarantine /Applications/Zed.app`）。
- deb 安装后应用内自动更新只支持 `zed.app` 布局的原地替换，会反复下载同一版本；升级请重新安装对应版本的 `.deb`。
- 应用内「查看更新说明」优先取上游正文，为空时回退到本仓库 Release 正文（即本文件）。
- 详细变更列表见下方自动生成的变更记录。
