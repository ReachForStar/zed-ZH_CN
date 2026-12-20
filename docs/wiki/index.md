---
type: index
updated: 2026-12-20
---

# Wiki 索引

> 人工/Agent 显式查阅用的完整目录；会话中的导航由 wiki-memory hook 注入的目录树提供。
> 格式：`[页面标题](相对路径) — 一行摘要`。

## 实体 entities

- [智能体面板内置命令（/compact、/reload）](entities/agent-builtin-commands.md) — 内置命令由原生智能体公布并挂 Native 分类、`NativeRetryAction` 路由（内置名优先于同名技能/MCP）、`/reload` 不发起模型回合而刷新技能扫描/项目上下文/MCP 设置并写可关闭 notice、i18n 键与测试位置
- [GitHub Wiki（对外文档页）](entities/github-wiki.md) — 首页 + 安装与更新 / 常见问题 / 汉化与贡献 / 发布流程四页 + `_Sidebar` 导航；中文页名相对链接、仓库文件绝对链接、事实来源与三处维护口径同步、`/wiki` 可达性校验
- [README（本仓库对外说明）](entities/readme.md) — README 的章节顺序、事实口径（默认语言 zh-CN、70 分片 4054 键、四类议题表单、7 个发布产物）、顶部两行审查标记不可删、维护口径三处同步、链接与锚点校验方法

## 概念 concepts

- [汉化 fork 同步 upstream 的合并模式与特性保留清单](concepts/fork-upstream-sync.md) — fetch 走 HTTPS、diff 判读陷阱、i18n×上游重构冲突解法、内部状态模型重构×fork 特性读旧字段、文案随模块迁移、上游新增测试×fork 特性语义分歧、PR 只开在 fork（上游 remote 无 push）、main 禁强推/禁删除且允许直推、特性保留清单
- [汉化口径与批量替换工作流](concepts/i18n-localization-workflow.md) — 汉化/不汉化口径、mkplan+apply 批量流程、t! 返回类型适配、全量 clippy 门禁、未覆盖项
- [fork 发布 release 的流程与版本号策略](concepts/fork-release-publishing.md) — v* 标签触发 release.yml、版本号由发布者指定且不落后上游正式版（`scripts/sync-upstream-version.py` + CI 三重校验）、三平台安装包（deb/exe/dmg）与 deb 打包要点、许可证门禁拦 AGPL（`pdf-render` 锁 1.3.0）、`verify_version` 需 runner token 避免 GitHub API 限流、deb 依赖测试夹具编译器不跟随 job 级 CC（clang-18 安装时机）、本地 Ubuntu 构建 Linux 安装包的可复现步骤（CRLF 脚本、版本化 clang/lld、CXX 强制传递、缺 dev 库软链），含 v1.27.0/v1.29.0/v1.29.1/v1.31.0/v1.32.0/v1.33.0 发版记录、版本号超前时应用内更新说明以自建 GitHub Release 正文兜底、维护口径（汉化与打包之外尽量修 bug、官方已修复随合并同步、安装包随下个版本发布）、仓库功能开关（Issues/Wiki/Discussions）与开启方式、中文议题表单与 Discussions 分类配置、Wiki 首页创建限制、仓库角色与本仓贡献者口径（`.mailmap` + `CONTRIBUTORS.md`、`main --not upstream/main` 统计）

## 源总结 sources

## 决策 decisions

- [DEB 运行时依赖改用 dpkg-shlibdeps](decisions/deb-runtime-deps-dpkg-shlibdeps.md) — ldd 递归依赖把构建机 GLib 的 libpcre3 写进安装契约；改用 dpkg-shlibdeps + 临时本地 symbols，保留最低版本与 t64 备选，发布前在 22.04/24.04/26.04 容器安装验证
- [大文件模式：超过阈值不检测语言与不启动语言服务器](decisions/large-file-mode.md) — 对比分页只读文档与大文件模式，选择阈值 50 MiB 的纯文本降级，说明内存、验证与后续分页方案

## 规格 specs

- [修复 DEB 运行时依赖生成（libpcre3 误依赖）](specs/deb-runtime-deps.md) — 问题陈述、成功与失败边界、决策链接、Docker 三版本验证方式
- [合并 upstream/main（2026-12-09，193 提交）](specs/upstream-merge-2026-12-09.md) — GPUI 外置、版本号保持 1.31.0、冲突消解与汉化补齐的验收标准与验证方式
- [合并 upstream/main（2026-12-10，7 提交）](specs/upstream-merge-2026-12-10.md) — 移除 Inline Assistant、清理死键、版本保持 1.31.0 与补充验证（Postgres/remote_server/Actions/GUI）
- [合并 upstream/main（2026-12-13，23 提交）](specs/upstream-merge-2026-12-13.md) — Windows 安装器重写、ACP 5.8.0 会话分叉、TokenUsage 改 Option、版本保持 1.32.0 的验收标准与验证方式
- [合并 upstream/main（2026-12-20，53 提交）](specs/upstream-merge-2026-12-20.md) — GPUI 屏幕捕获外置、ACP v2 回溯、沙箱加固、registry UI 抽取、版本保持 1.32.0 的验收标准与验证方式
- [大文件内存与卡顿：阈值以上以纯文本打开](specs/large-file-memory.md) — 问题陈述、成功与失败边界、三个检查点与集成测试验证方式，明确分页加载不属于本次验收
- [分页只读大文件查看器（设计）](specs/large-file-viewer.md) — 数 GB 文件的分页查看方案：行索引、页缓存、虚拟列表与打开分发；标 draft，实现待立项
- [发布 v1.32.0（版本号与上游最新正式 release 一致）](specs/release-v1.32.0.md) — 版本号取上游 stable 最新 release、发布前需用户确认、标签/清单/Release 三者一致与三平台产物验收
- [发布 v1.33.0（版本号取上游最新正式 release）](specs/release-v1.33.0.md) — 版本号取上游 stable 最新 release、不取预发布、基线 ea378e1a69、76 个上游提交与 fork 修复/特性的验收标准与验证方式

## 查询沉淀 queries

- [msvc_spectre_libs 构建失败：缺 Spectre 缓解库](queries/msvc-spectre-libs-build-failure.md) — pet 硬编码 error feature + cc 选最新工具集缺 spectre 库，装 14.51 Spectre 组件解决
- [ACP 面板自动压缩上下文不生效](queries/acp-auto-compact-external-agents.md) — 外部 ACP 智能体无 client→agent 压缩请求，auto_compact 被静默忽略；AcpThread 客户端触发智能体 /compact 命令修复；压缩完成后丢弃被压缩条目修复内存驻留，并记录与上游新增测试的语义分歧与 InProgress 屏障修正；2026-11-13 复核四个 registry 智能体上报/公布命令均正常、圆环读数准确（pi 322307/1048576≈30%，用户 80% 阈值未达属预期），补强：PromptResponse.usage 去除 beta 门禁（每轮 token 统计）、空闲判定改用 foreground_activity 并补 Idle 触发点、max=0 不渲染圆环、新增决策日志
- [run_tests Clippy 失败链](queries/run-tests-clippy-failure-chain.md) — typos 路径→dead_code→redundant_clone→useless_format 四层串行根因；本地全量 clippy 复现、webrtc 下载代理坑与无缓存行为
- [git bash 调用 pwsh 脚本的两类失败](queries/git-bash-pwsh-invocation-pitfalls.md) — `chcp` 包装与裸反斜杠路径分别报退出码 1/64；改用正斜杠引号路径直调 pwsh，脚本内设 OutputEncoding 解决 Write-Host 的 GBK 输出
- [内存占用异常排查](queries/zed-memory-usage-audit.md) — 长时间使用单进程占 50G 的驻留结构审计：ACP 消息驻留（已修复）、undo 历史无界、buffer 无卸载、PTY 通道无界；ETW 堆追踪待实测
- [macOS 打包要求 SDK 26：macos-14 runner 上 bundle-mac 失败](queries/macos-bundle-sdk-26-requirement.md) — 上游要求 SDK 26，macos-14 自带 Xcode 16 只有 SDK 15；改用 macos-26 并显式校验 SDK，附标签触发失败后用 workflow_dispatch 重跑的提交对齐说明
- [2026-10 合并上游 main：冲突消解决策与编译失败链](queries/upstream-merge-2026-10.md) — 297 提交合并的取舍清单、六轮编译失败链（image_resolver 两参数、SharedString 补 `.into()`、`t!` 分支类型、redundant_clone）、历史丢失检测与本地校验清单；附二次合并（`28d0a3547f`，零冲突）、三次合并（`91d3b962ae3`，17 处冲突）、四次合并（`604a0ff023`，零冲突）、五次合并（`422b53cff8`，98 提交 / 11 处冲突，含上游删模块与 ACP 字段改访问器的跟进）记录
- [2026-11-13 合并 upstream/main（1.30.0，76 提交）：冲突消解与 fork 特性核对](queries/upstream-merge-2026-11-13.md) — 9 处冲突（workflow 取删除、版本行保 1.29.1、lock 重裁、`PromptButton`/`t!` 保留、设置分节与安全弹窗取上游新结构、表内设置面板与上游动作并存）、7 个新增汉化键与 1 个失效键、clippy/测试验证与 webrtc 本地编译要点，并把「已知本地失败 test_history_tab_focus_border_only_for_keyboard_focus」定位为构造函数重复创建焦点句柄并修复（`a111afd787`）
- [2026-11-23 合并 upstream/main（1.31.0，135 提交）：冲突消解、既有 fork 回归修复与验证](queries/upstream-merge-2026-11-23.md) — 27 处冲突（workflow 取删除、`.rules`/`AGENTS.md` 保留 fork、`agent_model_selector` 随上游并入新 crate 取删除、ACP 配置渲染重排、sidebar 工作树子菜单重构）、6 个新增汉化键、`language_model_selector` 缺 `zed_i18n` 编译失败链，以及两项既有 fork 回归（窗口失活守卫、删除确认框收敛到 `build_removal_prompt`）与 `location()` 语义变化的测试适配
- [更新一直在下载：deb 安装布局与 zed.app 更新布局不匹配](queries/auto-update-loop-deb-install.md) — `install_release_linux` 只认 `zed.app/libexec/zed-editor`，deb 装到 `/usr/lib/zed` 时回退写 `~/.local/zed.app`，系统副本不变 → 每 60 分钟重复下载 90 MB；已切到 zed.app 布局（`~/.local/bin/zed` 软链 + 用户级桌面项 + 用户图标），附验证方法、deb 卸载遗留与代码收口选项
- [应用内查看 Release Note 空白](queries/release-notes-blank-fork-channel.md) — zed.dev `/api/release_notes/v2` 只为上游发布过的版本给正文，汉化版版本号超前时返回 200 + 空串导致空白页；正文改为「上游正文 → 自建 GitHub Release 正文 → 都空报错」，浏览器链接改指 `github.com/{GITHUB_RELEASE_REPO}/releases/tag/v{version}`，并补 `GithubRelease.body`、`fork_release_notes`、`release_tag`，顺带修 `auto_update` 缺 `db/test-support` 导致 fork 自己的更新测试从未运行
- [2026-11-26 合并 upstream/main（1.32 开发线，11 提交）](queries/upstream-merge-2026-11-26.md) — 唯一冲突为 `fs_watcher.rs` 的 `std::collections` 导入（fork `HashSet` + 上游 `BTreeMap`/`btree_map::Entry` 两侧保留）；`WatchPaths` 由元组结构体改为带字段结构体导致 fork `check_watch_health` 的 `.0` 失效（E0609）改走 `entries`；上游把 `crates/zed/Cargo.toml` 静默抬到 1.32.0 需手工改回 1.31.0 并重裁 lock；11 提交/26 文件、2 批 6161 项测试通过
- [2026-11-25 合并 upstream/main（1.31.0 线，68 提交）](queries/upstream-merge-2026-11-25.md) — 13 处冲突（workflow 取删除/取 fork、lock 重裁、`bundle-windows.ps1` 随上游删 AGS、`SubagentStatus::Idle` 补分支、两处导入两侧合并）、把 fork 长期保留的 `render_sandbox_authorization_path_row` 旧实现整函数回填为上游 `GrantedWritePath` 版、随上游删 WSL DrvFs 警告并清 4 个死键、9 个新增汉化键、ACP SDK `MaybeUndefined` 与 `Cow` 借用失败链、webrtc 预编译包续传 + `LK_CUSTOM_WEBRTC`、`LC_ALL=C` 测试环境坑、「上游新增行 ⊆ 合并结果」集合核对法，38 套件 7030 项测试数值
- [2026-11 合并上游 main：冲突消解、编译失败链与 fork 特性核对](queries/upstream-merge-2026-11.md) — 1.29.0（77 提交）合并：13 处冲突（git 面板分支模式、plan 渲染、日期格式设置）、六轮编译失败链（PromptButton 缺失、SharedString/`Cow`、`Fn` 闭包 clone）、汉化补齐 68 个键（settings_ui 49 / git_ui 15 / agent_ui 3 / git_ui_core 1）与「计数对比」审计法、fork 修复与上游实现逐项核对表
- [Linux 包内 libstdc++ 抢占宿主 GPU 驱动：审查 fork PR #1（已合并 `4a55e434ba`）](queries/bundle-linux-libstdcxx-shadowing.md) — 上游 7b6be29669（PR #57132）为 Ubuntu 20.04 打包 libstdc++，但上游构建同为 ubuntu-2204，二进制实际要 glibc 2.35 + `GLIBCXX_3.4.30`，20.04 本就跑不起来；包内旧副本经 `DT_RPATH $ORIGIN/../lib` 抢先（`dlopen` 的宿主驱动同样被拦，最小实验已复现），标志为宿主 Mesa 需 `GLIBCXX_3.4.32` 时报 `No GPU adapters found`；PR #1 改为不打包，deb 由 `ldd`→`dpkg -S` 自动补 `libstdc++6`；已并入 main 并登记 fork 保留清单，24.04 实机验证留待发版后补跑
- [新建智能体会话慢](queries/slow-new-agent-session.md) — ACP registry 智能体二进制首次下发（opencode-v2 2.2.6，258 MB，约 97 秒）是主因；目录路径被当文件读取的 2979 条错误已修（`resolve_location` 先查路径类型，附 `FakeFs::read_call_count` 回归测试）
- [2026-11-29 合并 upstream/main（1.32 开发线，28 提交）](queries/upstream-merge-2026-11-29.md) — 唯一冲突在 `search/project_search.rs`：取上游 `set_offset_content` 与常量调用语义，占位符保留 `t!` 不恢复常量；版本保持 1.31.0；`check-upstream-added` 的 8 个缺失文件全为 `t!` 替换与 `use` 合并；check/clippy/fmt 与受影响 crate 测试通过，并记录 Postgres、宿主 bashrc、`libX11-xcb`、残留 grammar 四类环境失败
- [审查近十次提交（HEAD~10..HEAD，2026-12-03）](queries/review-last-10-commits-2026-12-03.md) — ocr 审查 56 受审文件得 13 发现（1 high、6 medium、6 low），全部出自上游合并带入提交，fork 自有 `/reload` 代码零发现；核实 docker `build_command` 的 `ensure!(port_forward.is_none())` high 为误报（docker `tcp_proxy_commands` 恒返回 `Some`，`dap_store` 代理分支提前返回）、`tcp.rs` stdio 重定向为有意设计；已修 4 项（vim 测试断言、dev_container 测试 `vars_os`、docker 上传遍历、tcp 启动输入上限），其余经核实为误报/有意设计/理论边界
- [DEB 运行时依赖带上 libpcre3：Ubuntu 26.04 安装失败](queries/deb-libpcre3-dependency.md) — `ldd` 递归依赖把构建机 GLib 的 libpcre3 写进 `Depends`；改用 `dpkg-shlibdeps` + 临时本地 symbols，重打 v1.31.0 载荷后无 libpcre3、保留最低版本与 t64 备选；22.04/24.04/26.04 容器安装与 `zed --version` 均通过，原包在 26.04 复现失败
- [2026-12-09 合并 upstream/main（193 提交）：GPUI 外置与汉化补齐](queries/upstream-merge-2026-12-09.md) — 上游 `9fa23a0cf0..4541b987df` 193 提交、843 文件；接受 GPUI 外置（`crates/gpui*` 删除，git rev 72729192）、33 个冲突路径的保留/取舍、新增 16 键与删除 2 个死键、5419 项测试通过；记录 markdown source anchor 过滤导致 KaTeX 复制断言去掉 ZWSP
- [2026-12-10 合并 upstream/main（7 提交）：移除内联助手与 CI 修正](queries/upstream-merge-2026-12-10.md) — 上游 `4541b987df..1ca4abb38f` 7 提交、97 文件；Inline Assistant 整体删除并清 6 个死键、版本保持 1.31.0；typos 误报修正；Postgres collab 17 项、remote_server 干净环境 15 项、GUI 窗口启动均通过
- [2026-12-13 合并 upstream/main（23 提交）：Windows 安装器重写、ACP 会话分叉与汉化补齐](queries/upstream-merge-2026-12-13.md) — 上游 `1ca4abb38f..42fb30949a` 23 提交、125 文件；7 处冲突（workflow 取删除、debugger 面板整块取上游重套 `t!`、`.iss` 取上游、`bundle-windows.ps1` 保留动态 SDK 定位）、TokenUsage 改 Option 的编译失败链、2 个新增键与 review 文案改值、版本保持 1.32.0
- [2026-12-20 合并 upstream/main（53 提交）：GPUI 屏幕捕获外置、ACP v2 回溯与沙箱加固](queries/upstream-merge-2026-12-20.md) — 上游 `42fb30949a..ea378e1a69` 53 提交、329 文件；15 处冲突（workflow 取删除、registry UI 抽取后重套 `t!`、Plan 枚举改名、match_strings 新签名、AcpBetaFeatureFlag 导入）、31 个新死键清理、1394 项测试通过
- [大文件内存排查：为什么不能按滚动分批加载](queries/large-file-memory.md) — 流式解码已存在但 rope 持全文；6 GiB 硬上限与 10 GB→64 GB 注释；语法树与 LSP 全文同步是倍数来源；新增 `global_lsp_settings.max_buffer_size`（默认 50 MiB）在三处拦截语言检测与 LSP，附未实测 RSS 与分页方案边界
