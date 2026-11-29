---
title: fork 发布 release 的流程与版本号策略
type: concept
tags: [release, tag, workflow, fork, versioning]
created: 2026-09-26
updated: 2026-11-29
status: active
---

# fork 发布 release 的流程与版本号策略

## 定义

本 fork 通过推送 `v*` 标签发布汉化版安装包，由仓库内精简版 `.github/workflows/release.yml` 完成三平台构建并创建 GitHub Release。

## 要点

- **触发方式**：推送 `v*` 标签（或 workflow_dispatch 手动触发）。release job 依赖 `bundle_linux_x86_64` / `bundle_windows_x86_64` / `bundle_macos_aarch64` 三个构建 job（单 job 超时 360 分钟），产物由 `softprops/action-gh-release@v2` 上传，`make_latest: true`。
- **版本号来源**：`script/get-crate-version zed` 读 `crates/zed/Cargo.toml` 的 `version`，用于 Release 标题 `Zed {version} (汉化版)` 与发布说明头部"基于 Zed v{version}"；tag 触发时标签名即 `v{...}`。改版本需同步 `Cargo.lock` 中 `name = "zed"` 条目，否则 lock 不一致。
- **发布通道**：仓库内 `crates/zed/RELEASE_CHANNEL` 当前提交值为 `stable`（此前长期为 `dev` 以便本地开发共存）；各 bundle job 检出后仍统一覆盖为 `stable` 再构建，无需修改仓库文件。
- **版本号策略（2026-10-30 决策，取代 2026-09-26 的「取上游已发布 stable 版本」）**：版本号由发布者指定（`python3 scripts/sync-upstream-version.py --version X.Y.Z`，同时写入本仓库 `crates/zed/Cargo.toml` 与 `Cargo.lock` 的 `zed` 条目），`release.yml` 的 `verify_version` job 在构建前三重校验：
  1. `--check-not-behind stable`：仓库版本不得低于上游最新正式 release（不落后）；
  2. `--check-not-behind` 内部同时校验 `Cargo.lock` 与 `Cargo.toml` 的版本一致；
  3. 标签触发时要求 `v{版本号}` 与标签名完全一致。
  这样合并上游不再为版本行产生冲突，也允许 fork 发布自选版本号（例如基于上游 main 的 `1.27.0`，虽然上游正式发布线当时是 `1.26.2`、main 的 `Cargo.toml` 是 `1.28.0`）。需要与上游完全一致时用 `--check`（配 `--source main|stable`）；`--print` 输出仓库当前版本号供 CI 比对标签。
- **版本号由用户决定（2026-11-13 硬规则，同日补充）**：Agent 不自行选择或修改发布版本号，包括沿用当前值、按上游顺延、跟随上游 main 的开发号。未收到用户明确指定的 `X.Y.Z` 时，只做合并、修复、验证与文档，不执行 `scripts/sync-upstream-version.py --version ...`、不新建或移动 `v*` 标签、不触发发布构建。收到具体版本号后才写入 `Cargo.toml`/`Cargo.lock`、同步 `README`/`RELEASE_NOTES` 并打标签。**唯一例外**：用户明确说「版本号与上游一致」时，才可用 `python3 scripts/sync-upstream-version.py`（未另行说明来源时取 upstream/main）同步版本号并发布。
- **版本号策略（2026-09-26 决策，已被上一条取代）**：取**上游已发布的最新 stable release 版本号**，而不是上游 main 的开发版本号。例如 2026-10-24 发版取 v1.25.3（上游 main 当时已预升到 1.27.0）。这样 tag、Release 标题、二进制自报版本三者一致。代价：fork 的 `crates/zed/Cargo.toml` 与 upstream/main 长期存在一行版本差异，合并时该行必冲突，取 fork 侧数值即可。
- **版本号判定要先分清上游两条线**：stable/preview 的 tag 提交、`upstream/main` 是不同分支。`git merge-base --is-ancestor <tag> upstream/main` 对 stable tag 通常是**否**（v1.25.3 的父提交就不在 main 上），不能据此判断"上游没发布”。权威依据是 GitHub Releases API 的 `prerelease=false` 清单，而不是 main 的 Cargo.toml 版本号。
- **fetch 上游 tag 会污染本地标签**：`git fetch <url> refs/tags/v...` 会把上游 tag 直接写进本地 `refs/tags/`，与 fork 的发布标签同名冲突（本次误入 7 个）。fetch 上游 tag 时必须重命名（`refs/tags/vX:+refs/tags/upstream-vX`），用完即删；否则打 fork 标签前先核对 `git rev-parse refs/tags/vX` 指向提交是否在 fork 历史里。
- **推送**：SSH :22 被墙，标签与 main 一律走 HTTPS（经 git-proxy）：`git push https://github.com/ReachForStar/zed-ZH_CN.git main v1.21.0`；推后 `git update-ref refs/remotes/fork/main <sha>` 同步跟踪引用。
- **main 的保护与直推（2026-11-29 两轮调整）**：仓库 ruleset `protect-main`（id `28336230`，`bypass_actors` 为空、`current_user_can_bypass: never`）现在只保留两条限制——禁止删除分支、禁止非快进（强推）；`pull_request` 强制曾启用后按用户要求撤下，**main 允许直接推送**，PR 只是可选流程。改配置用 `gh api -X PUT repos/ReachForStar/zed-ZH_CN/rulesets/28336230 --input <json>`、`gh api repos/ReachForStar/zed-ZH_CN/rules/branches/main` 读回生效规则、`-X DELETE` 移除。
- **议题表单与 Discussions 配置（2026-11-29）**：`.github/ISSUE_TEMPLATE/` 换成四个中文 issue forms —— `bug_report.yml`（缺陷）、`crash_report.yml`（崩溃卡死）、`translation.yml`（翻译问题）、`feature_request.yml`（功能建议），标签只用仓库现有 `bug`/`enhancement`；`config.yml` 关闭空白议题，联系链接只留 Discussions 的 Q&A 与 Ideas（上游继承的 `10_bug_report.yml`/`11_crash_report.yml` 与其指向上游 issues/discussions/Discord、引用不存在的 `state:needs triage` 标签的内容一并删除）。表单用 schemastore 的 `github-issue-forms.json` / `github-issue-config.json` 做 JSON Schema 校验（含 `zed: open log`、`git: commit` 这类含冒号的文本必须加引号，否则 YAML 报 `mapping values are not allowed here`）。Discussions 六个分类（Announcements/General/Ideas/Polls/Q&A/Show and tell），首帖为 Announcements 的「欢迎使用汉化版：反馈与讨论入口」（#5），内容是分类指引、缺陷走 Issues 表单、发帖前自查。建帖走 GraphQL `createDiscussion(input: {repositoryId, categoryId, title, body})`，分类 id 用 `repository(discussionCategories)` 查。
- **仓库功能开关（2026-11-29 全部打开）**：`has_issues`、`has_wiki`、`hasDiscussionsEnabled` 均为 true（fork 默认关闭 Issues 与 Wiki）。开启方式：`gh api -X PATCH repos/ReachForStar/zed-ZH_CN -F has_issues=true -F has_wiki=true`（Discussions 不在 REST 里，只能 GraphQL `updateRepository(input: {repositoryId: "R_kgDOTgIF-A", hasDiscussionsEnabled: true})`），读取用 `gh api graphql -f query='{ repository(owner:"ReachForStar", name:"zed-ZH_CN") { hasIssuesEnabled hasWikiEnabled hasDiscussionsEnabled } }'`。Discussions 已带 6 个默认分类（Announcements/General/Ideas/Polls/Q&A/Show and tell）。Wiki 开启后 wiki 仓库仍未初始化（`https://github.com/.../wiki` 302 回仓库首页、`git ls-remote https://github.com/ReachForStar/zed-ZH_CN.wiki.git` 报 `Repository not found`），需先在网页上创建首页（`/<owner>/<repo>/wiki/_new`，GitHub 无对应 API，未登录访问 `/wiki` 与 `/wiki/_new` 都 302 回仓库首页），GitHub 才会生成 `.wiki.git`；向不存在的 `.wiki.git` 直接 `git push` 只会得到 `Repository not found`。`/issues`、`/discussions`、`/pulls` 均已 200。
- **仓库角色**：所有者 `ReachForStar`（admin，主要贡献者与维护者，决定版本号与发布）；协作者 `red-blakTree`（write，PR #1 作者，邀请 id `347155259`，pending 待本人接受后生效）。协作者拿到写权限与开 PR 权限，但禁强推/禁删除使 main 历史不可被改写。
- **「本仓库贡献者」按本仓库口径统计**：GitHub 的 Contributors 面板与 `GET /repos/{owner}/{repo}/contributors` 都按默认分支全部历史统计，fork 必然带上全部上游作者，且没有设置项可以排除，所以面板不能作为本仓贡献者列表。本仓口径是「`main` 减去 `upstream/main`」的自有提交（2026-11-29 实测 222 条），身份用根目录 `.mailmap` 归并（`摘星`、`xyx1926885268`、`58105458+ReachForStar` 实为同一人，归并后 `ReachForStar` 221 次、`red_blackTree` 1 次）；权威列表维护在根目录 [CONTRIBUTORS.md](../../../CONTRIBUTORS.md)。命令：`git shortlog -sne main --not upstream/main`、`git rev-list --count main --not upstream/main`。注意 GitHub 侧统计有异步缓存，同一账号刚合并的提交不会立刻出现在面板里。
- **发布通道仓库地址有两处字面量**：`crates/auto_update/src/auto_update.rs` 的 `GITHUB_RELEASE_REPO`（检查更新、取 Release 正文与更新说明链接）与 `crates/zed/src/zed.rs` 关于页的 `ZH_CN_REPO_URL`（GPL-3.0 §5 署名链接）。两处都必须是同一仓库，改名时一起改；旧名 `MindFlowLab/zed-ZH_CN` 目前只靠 GitHub 301 重定向可用。
- **标签**：直接在 main 提交上打标签，不单独建 release 分支。早期用轻量标签（`git tag vX.Y.Z`，v1.24.2 及更早），v1.27.0 起改用附注标签（`git tag -a vX.Y.Z -m "Zed 汉化版 vX.Y.Z" <sha>`）以便在 `git tag -n` 里看到版本说明；两种形式 workflow 都按标签名解析版本。
- **三平台安装包（2026-10-30 起）**：Linux 产出 `zed-zh-cn_<版本>_amd64.deb`（`script/bundle-linux-deb`，另附 `zed-linux-x86_64.tar.gz`）、Windows 产出 `Zed-x86_64.exe`（Inno Setup 安装器，`script/bundle-windows.ps1`）、macOS 产出 `Zed-aarch64.dmg`（`script/bundle-mac`）；三平台另附 `zed-remote-server-*` 包。
- **deb 打包要点**：包名 `zed-zh-cn` 并 `Conflicts`/`Replaces` `zed`，装到 `/usr/lib/zed`、软链 `/usr/bin/zed`、桌面项与 hicolor 图标放 `/usr/share`；`share/` 不重复装进 `/usr/lib/zed`。运行时 `Depends` 由 `ldd` 实测推导：跳过包内自带同名库，其余映射到 `dpkg -S` 的包名，并对 Ubuntu 24.04 的 t64 改名（`libasound2`、`libglib2.0-0`、`libblkid1`、`libmount1`、`libselinux1`）写「原名 | t64名」备选，使同一份 `.deb` 同时可装 22.04 与 24.04。
- **Linux 包内的 `libstdc++.so.6` 是有害的（PR #1 提议移除）**：上游 `7b6be29669`（PR #57132）为 Ubuntu 20.04 加进包，但上游构建同在 `ubuntu-2204`，二进制实际要求 glibc 2.35 + `GLIBCXX_3.4.30`，20.04 根本跑不起来；包内旧副本却经 `DT_RPATH $ORIGIN/../lib` 抢先，连宿主 `dlopen` 的 GPU 驱动依赖也被拦（实测复现）。fork PR #1 已合并（合并提交 `4a55e434ba`），`find_libs` 的 `grep -v` 从此不再包含 `libstdc++.so`。审查结论见 [Linux 包内 libstdc++ 抢占宿主 GPU 驱动](../queries/bundle-linux-libstdcxx-shadowing.md)。
- **验证流水线**：`release.yml` 的 `workflow_dispatch` 带 `dry_run` 布尔输入，为真时只构建三平台安装包、跳过创建 Release，用于不打标签验证打包链路。
- **许可证门禁会拦 AGPL**：三平台打包前都会跑 `cargo about generate --fail -c script/licenses/zed-licenses.toml`，`script/licenses/zed-licenses.toml` 的 `accepted` 列表明确不允许 AGPL。fork 的 `office_preview` 依赖 `pdf-render`，其预发布约束 `"1.0.0-beta.17"` 允许解析到 1.3.x，而 `pdf-render 1.3.1` 经 `pdf-interpret` 拉入 `pdf-render-types 1.0.0`（`AGPL-3.0-only OR 商业许可`），导致三个平台同时失败。改为 `pdf-render = "=1.3.0"` 锁定（`cargo update -p pdf-render --precise 1.3.0`，同时把 `pdf-interpret`/`pdf-syntax` 落回 0.6.2、移除 `pdf-render-types`）。改动依赖后本地先跑同一条 `cargo about generate --fail` 再打标签。
- **版本号超前会让应用内更新说明变空白**：`view_release_notes_locally` 请求 zed.dev 的 `/api/release_notes/v2/{channel}/{version}`，该接口只为上游自己正式发布过的版本给正文（汉化版 `1.31.0` 返回 200 + 空串）。现按「上游正文 → 自建 GitHub Release 正文 → 都空则报错」三级取舍兜底，正文来源是发布时写入 Release 的 `RELEASE_NOTES.md`；`release_notes_url` 的浏览器链接也已改指 `https://github.com/{GITHUB_RELEASE_REPO}/releases/tag/v{version}`，不再依赖 zed.dev 的 `/releases` 页面。细节见 [应用内查看 Release Note 空白](../queries/release-notes-blank-fork-channel.md)。
- **`verify_version` 需要 GitHub API token**：`--check-not-behind stable` 访问 `api.github.com`，未认证请求在 runner 共享 IP 上会 403 `rate limit exceeded`，14 秒内即失败。脚本按 `GITHUB_TOKEN` / `GH_TOKEN` 环境变量附带 `Authorization: Bearer`，`release.yml` 的校验步骤因此传入 `${{ github.token }}`。

## 验证与遗留

- 2026-09-26 发布 v1.21.0：标签推送触发 release（三平台构建）与 run_tests；run_tests 的**代码风格检查 job 通过**，确认 typos 配置路径修复生效（此前该 job 均在拼写检查一步 1 分钟内失败，见 [fork-upstream-sync](fork-upstream-sync.md)）。
- 标签指向的提交随后在 Clippy 阶段连续暴露三层失败（typos 已修 → extensions_ui dead_code → acp_thread redundant_clone），全绿后需删除旧标签、在修复提交上重打 v1.21.0 再触发正式构建；细节见 [run_tests Clippy 失败链](../queries/run-tests-clippy-failure-chain.md)。
- 2026-10-24 准备 v1.25.3（上游 main 开发号为 1.27.0，取上游 stable 最新版）：版本号、`README`、`RELEASE_NOTES.md` 与 `script/lib/workspace.ps1` 的 `cargo metadata --format-version=1` 遗留一并写好，**尚未打标签发布**（GitHub Releases 最新仍是 v1.24.2），准备提交为 `110f5c907a`，`v1.25.3` 需在合并上游后另行打标签触发。
- 2026-10-30 发布 v1.27.0（**已发布**）：提交 `077d25fa39` 上打附注标签并推送触发 run 41062882626，该轮 macOS job 因 `macos-14` 只带 SDK 15 失败（详见 [macOS 打包要求 SDK 26](../queries/macos-bundle-sdk-26-requirement.md)）；修复提交 `94b50ea89c` 把 macOS job 改成 `macos-26` 并显式校验 SDK 后，用 `workflow_dispatch`（`dry_run=false`）重跑 run 41066083715，四个 job 全绿，Release `Zed 1.27.0 (汉化版)` 已创建并标记 Latest，7 个产物：`Zed-aarch64.dmg`、`Zed-x86_64.exe`、`zed-linux-x86_64.tar.gz`、`zed-zh-cn_1.27.0_amd64.deb`、三个 `zed-remote-server-*`。Linux `.deb` 安装包本轮首次上线（见上文「三平台安装包」）。
- 该 Release 的 `target_commitish` 是重跑时的 main HEAD（`94b50ea89c`），标签仍指向 `077d25fa39`：两者差异只有 wiki 与 workflow 改动；若要三者对齐，需在修复提交上重打标签。
- 2026-11-08 发布 v1.29.0（**已发布**）：提交 `98085e9da2`（版本号由 1.27.0 提到 1.29.0，`crates/zed/Cargo.toml`、`Cargo.lock`、`README.md`、`RELEASE_NOTES.md` 四处一致）上打附注标签并推送，run 42444974852 全绿：`verify_version` 8s、Linux 1h3m56s、macOS 1h25m49s、Windows 1h34m39s、发布 job 35s。Release「Zed 1.29.0 (汉化版)」已创建并标记 Latest，7 个产物齐全（`Zed-aarch64.dmg`、`Zed-x86_64.exe`、`zed-linux-x86_64.tar.gz`、`zed-zh-cn_1.29.0_amd64.deb`、三个 `zed-remote-server-*`）。版本号取 1.29.0 的理由：与本次代码基线 upstream/main 一致，且高于上游正式发布线当时最新的 1.27.0。本次由标签直接触发、未重跑，`target_commitish` 与标签同指 `98085e9da2`，三者对齐（修正上一次的偏差）。
- 残留验证：`script/get-crate-version` 在 CRLF 工作区无法直接执行（`#!/usr/bin/env bash\r`），本地核验版本号用 `git show :script/get-crate-version > tmp/x.sh && bash tmp/x.sh zed`，或直接读 `cargo metadata --no-deps --format-version=1`。
- 2026-11-13 本地构建 v1.29.1 安装包（**不发布**，用于先验证打包链路）：以下步骤在 Ubuntu 22.04 实测通过，产物 `zed-zh-cn_1.29.1_amd64.deb`（73 MB）与 `zed-linux-x86_64.tar.gz`（92 MB），CLI 自报 `Zed 1.29.1 4d236e7`。
  1. **CRLF 工作区**：`core.autocrlf=true` 时工作区脚本为 CRLF，直接执行会失败。先对 `script/bundle-linux`、`script/bundle-linux-deb`、`script/get-crate-version`、`script/generate-licenses`、`script/lib/blob-store.sh`、`crates/zed/RELEASE_CHANNEL`、`crates/zed/resources/zed.desktop.in` 执行 `sed -i 's/\r$//'`。其中 `RELEASE_CHANNEL` 不转会出现 `stable\r` 后缀（产物名带回车）；索引仍是 LF，转后 `git diff` 为空，构建完 `git checkout --` 恢复即可。
  2. **工具链**：系统若只有版本化命令（`clang-22`、`ld.lld-22`、`llvm-objcopy-22`），设 `CC=clang-22`、`LLD=/usr/bin/ld.lld-22`，并在 `tmp/bin` 建 `llvm-objcopy` 软链后前置 `PATH`（脚本里该命令是硬编码的）。
  3. **C++ 编译器**：`webrtc-sys` 会退回 `c++`（GCC）并在 `-Wno-changes-meaning` 处硬失败。仅导出 `CXX=clang++-22` 不够，需在 `.cargo/config.toml` 的 `[env]` 里以 `force = true` 写 `CC`/`CXX`，构建后还原该文件（CI 用 job 级 `CC/CXX: clang-18` 不涉及）。
  4. **musl**：本机无 `musl-gcc` 时设 `REMOTE_SERVER_TARGET=x86_64-unknown-linux-gnu`，跳过 musl 版 remote_server（该文件是独立产物，不在 `.deb` 内）。
  5. **链接缺 `-l` 名**：只装运行库、缺 `libx11-xcb-dev`/`libxkbcommon-x11-dev` 时链接报 `unable to find library -lxkbcommon-x11` / `-lX11-xcb`。在 `tmp/syslibs` 里给 `libX11-xcb.so.1`、`libxkbcommon-x11.so.0` 建无版本号软链并设 `LIBRARY_PATH`，无需 apt。
  6. **许可证**：`script/generate-licenses` 需要 `cargo-about 0.8.2`，缺失时先 `cargo install cargo-about@0.8.2 --locked`。
  7. 完整命令：`PATH="$PWD/tmp/bin:$PATH" LIBRARY_PATH="$PWD/tmp/syslibs" CC=clang-22 CXX=clang++-22 LLD=/usr/bin/ld.lld-22 REMOTE_SERVER_TARGET=x86_64-unknown-linux-gnu bash script/bundle-linux --skip-sentry`，随后 `bash script/bundle-linux-deb`。
- 2026-11-23 发布 v1.31.0（**已发布**）：版本号按用户要求与上游 `main` 一致（1.31.0，上游正式发布线最新 1.29.3），`Cargo.toml`/`Cargo.lock`/`README`/`RELEASE_NOTES` 四处一致，在 `199b8cfa64` 打附注标签 `v1.31.0` 推送触发 run 45122919207。失败链三段：① 首轮 run 45120039495 三平台全部卡在许可证生成（`pdf-render-types` AGPL，见上文要点）→ 锁 `pdf-render = "=1.3.0"`（`edf253165e`）；② 重打标签后 run 45122720126 在 `verify_version` 14 秒失败（GitHub API 未认证限流）→ 脚本与 workflow 改用 runner token（`199b8cfa64`）；③ 第三轮 run 45122919207 里 Linux（1h14m19s）、Windows（2h04m40s）成功，macOS 在 dmg 阶段报 `hdiutil: udifrez failed - Resource temporarily unavailable`（macOS runner 瞬时资源问题，exit 70），`gh run rerun --failed` 重跑该 job（1h28m44s）后成功，发布 job 46s 创建 Release「Zed 1.31.0 (汉化版)」并标记 Latest，`target_commitish` 与标签同指 `199b8cfa64`，7 个产物齐全（`Zed-aarch64.dmg`、`Zed-x86_64.exe`、`zed-linux-x86_64.tar.gz`、`zed-zh-cn_1.31.0_amd64.deb` 74.8 MB、三个 `zed-remote-server-*`）。每次修好提交后都要「删除远端标签 → 在新提交上重打 → 推送」，标签历史见 `git tag -l v1.31.0`。
- 2026-11-13 发布 v1.29.1（**已发布**，2026-11-14 完成）：首轮在合并前的 `4d236e7002` 打标签触发 run 43358134925，构建中被取消（当时准备先合并上游）。合并 upstream/main（`27bbbc1cc4`，1.30.0，76 提交）并修复焦点句柄与两处未汉化文案后，删除旧标签、在 `a8c7029f60` 重打附注标签 `v1.29.1` 推送，run 43379538856 全绿：`verify_version` 8s、Linux 1m23m14s、macOS 1h41m35s、Windows 1h36m06s、发布 job 34s，总计 1h42m24s。Release「Zed 1.29.1 (汉化版)」标记 Latest，`target_commitish` 与标签同指 `a8c7029f60`，7 个产物齐全（`Zed-aarch64.dmg`、`Zed-x86_64.exe`、`zed-linux-x86_64.tar.gz`、`zed-zh-cn_1.29.1_amd64.deb` 74.5 MB、三个 `zed-remote-server-*`）。版本号沿用上一轮用户指定的 1.29.1，高于上游正式线 1.28.1；代码基线 1.30.0 高于版本号属预期。

## 关联页面

- [汉化 fork 同步 upstream 的合并模式与特性保留清单](fork-upstream-sync.md) — 合并时版本号行的处理。
- [应用内查看 Release Note 空白](../queries/release-notes-blank-fork-channel.md) — zed.dev 更新说明接口对超前版本号返回空正文、以自建 GitHub Release 正文兜底的三级取舍。
