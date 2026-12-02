---
title: 审查近十次提交（HEAD~10..HEAD，2026-12-03）
type: query
tags: [code-review, ocr, upstream-merge, dap, remote, dev-container]
created: 2026-12-03
updated: 2026-12-03
status: active
---

# 审查近十次提交（HEAD~10..HEAD，2026-12-03）

## 问题

用 `ocr review` 审查 fork 最近 10 个提交，确认上游合并（1.32 开发线）与 fork 自有改动是否引入缺陷。

## 方法

- 命令：`ocr review --from HEAD~10 --to HEAD --format json`，模型 `longcat/LongCat-2.5`（连接正常，未启用备用 `strata/qwen3.8-flash-next-iq3_s`）。
- 范围：10 提交、78 文件变更；56 个受审文件（测试与文档按 OCR 默认排除），分 17 组。
- 结果：13 条发现（1 high、6 medium、6 low）。首轮 38 分钟被外层超时取消 7 项，`--resume` 后 27 分钟补齐。
- 原始结果：`tmp/ocr-review-10-resume.json`（会话结束自动清理）。

## 已核实结论

- **high 误报**：`crates/remote/src/transport/docker.rs` 的 `build_command` 新增 `ensure!(port_forward.is_none(), ...)`，被指破坏 docker 端口转发回退。核实不成立：docker 实现了 `tcp_proxy_commands` 且恒返回 `Some`，`dap_store` 走代理分支时以 `None` 端口转发提前返回，不到达该 `ensure!`；docker 未重写 `shares_network_interface()`（默认 false）也不影响该路径。
- **`tcp.rs` stdio 顺序为有意设计**：`Child::spawn(command, stdin, stdout, stderr)` 把 `Stdio::from(io::stderr())` 传给 stdout；注释与测试 `tcp_command_keeps_adapter_logs_out_of_dap` 明确要求适配器日志不进 DAP stdout。
- **fork 自有代码零发现**：`crates/agent/src/agent.rs`、`crates/project/src/context_server_store.rs`、`crates/agent_ui/src/conversation_view.rs`（`/reload`，提交 `00a448587c`）无发现。
- **发现来源**：13 条全部出自上游提交（`ed8dc1b6ca`、`be8084623b`、`03a874000c` 等），随合并提交 `cf54a21c09` 带入；fork 自有提交未被报告问题。

## 模型报告（未逐条核实）

### medium

- `crates/dap/src/transport.rs:793`：启动状态前缀从代理 stderr 解析，而适配器 stdout 被重定向到同一 stderr；适配器输出以 `\0zed-dap-proxy-startup:` 开头的行会被当成启动状态。属协议耦合，受信适配器下风险低。
- `crates/remote/src/transport/docker.rs:470-476`：`upload_directory_as_remote_user` 只用 `file_type().is_dir()` 分流；symlink→目录会被当文件，`File::open` 跟随后以 EISDIR 失败；FIFO/socket 可能阻塞。与文档「不支持」的承诺不符。
- `crates/remote_server/src/tcp.rs:140-152`：`input_closed` 用 `libc::poll` 轮询；普通文件 fd 恒返回 `POLLIN`，检测不到断开。
- `crates/dev_container/src/features.rs:63-67`：数组选项改为逗号拼接，与 devcontainer CLI 的 `JSON.stringify` 可能不一致（库内无 CLI 参考，待核对）。
- `crates/dev_container/src/lib.rs:1732`：测试用 `std::env::vars()`，非 Unicode 环境变量会 panic，且与生产 `vars_os()` 不一致。

### low

- `crates/remote/src/transport/docker.rs:514-518`：文件大小判定与读取之间存在 TOCTOU。
- `crates/remote/src/transport/docker.rs:484-486`：`try_for_each_concurrent` 失败即停，可能留下半写入远端目录。
- `crates/remote/src/transport/docker.rs:470-471`：`to_string_lossy()` 使非 UTF-8 文件名静默改名。
- `crates/remote_server/src/tcp.rs:29`：`startup_input` 无界累积。
- `crates/vim/src/visual.rs:1353-1356`：测试第二、三场景未断言高亮清除。
- `crates/dev_container/src/lib.rs:141-144`：`environment()` 全量并入主机环境变量，`${localEnv:…}` 可读取敏感变量（上游提交 `03a874000c` 的意图如此）。

## 关联页面

- [2026-11-29 合并 upstream/main（1.32 开发线，28 提交）](upstream-merge-2026-11-29.md)
- [智能体面板内置命令（/compact、/reload）](../entities/agent-builtin-commands.md)
