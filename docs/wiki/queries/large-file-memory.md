---
title: 大文件内存排查：为什么不能按滚动分批加载
type: query
tags: [性能, 内存, 大文件, rope, lsp, tree-sitter]
created: 2026-12-13
updated: 2026-12-13
sources: []
status: active
---

# 大文件内存排查：为什么不能按滚动分批加载

## 问题

打开很大的文本文件（日志、生成代码、压缩 JSON）时内存成倍增长、界面卡顿，严重时占满内存。用户询问能否改为「分批加载 / 滚动到哪加载哪」。

## 现状取证（代码位置）

1. **解码已是流式的，不是一次性读成字符串**：`crates/worktree/src/worktree.rs` 的 `decode_file_text_to_rope` → `stream_utf8_into_rope`，按 `STREAM_BLOCK_BYTES = 1 MiB` 读取、校验 UTF-8、规整行尾后 `Rope::push`，每块 `yield_now()` 让出执行权。所以「一次性读入内存」不是主因，主因是 rope 最终仍持有全文。
2. **只有硬上限，没有分级策略**：`crates/worktree/src/worktree.rs` 的 `load_file` 里 `const FILE_SIZE_MAX: u64 = 6 * 1024 * 1024 * 1024;`，超过直接 `anyhow::bail!("File is too large to load")`。注释原文记录 10 GB 文件用量超过 64 GB（#27283），5 GB 峰值约 16 GB。
3. **全文是缓冲区的结构不变量**：`crates/text/src/text.rs` 的 `Buffer` 用 `Rope`（`visible_text`/`deleted_text`）表示全文；`BufferSnapshot::text()`、`as_rope()`、`text_summary()` 都假设全文存在。保存、搜索、差异、LSP、智能体工具全部读取全文。
4. **两个整份放大的下游**：
   - 语言检测后 tree-sitter 对整个文件建语法树（`LspStore::detect_language_for_buffer` → `language_for_file` → `set_language_for_buffer` → 语法映射解析）。
   - 语言服务器注册时 `LanguageServer::register_buffer` 发送 `DidOpenTextDocument`，`initial_text` 是整份 `String`（`crates/lsp/src/lsp.rs`），再经 JSON 序列化翻倍。
5. **既有保护只针对「单行过长」**：`LocalLspStore::language_server_line_length_limit_exceeded`（默认 `max_buffer_line_length = 20000`）拦住压缩文件，但普通的多行大文件（日志）不受限，仍会被 LSP 打开。

## 结论

- 「滚动多少加载多少」需要新的只读分页文档类型（稀疏行索引 + 按窗口读文件），无法加在 `text::Buffer` 上：分页状态会破坏保存/搜索/差异/LSP 对全文的假设。方案对比见 [大文件模式决策](../decisions/large-file-mode.md)。
- 可先落地的收益点：让超过阈值的缓冲区不进入语言检测与 LSP，去掉两个最大的整份放大项。

## 解法（2026-12-13 已实现）

- 新增 `global_lsp_settings.max_buffer_size`：默认 `52428800` 字节（50 MiB），`0` 表示不限制。字段位于 `crates/settings_content/src/project.rs`，默认值同时写入 `assets/settings/default.json` 与 `docs/src/reference/all-settings.md`。
- `crates/project/src/lsp_store.rs` 新增 `LocalLspStore::language_server_buffer_size_limit_exceeded`，在三个位置生效：
  - `detect_language_for_buffer`：超过阈值不检测语言，发出 `LanguageDetected { new_language: None }` 后返回（因此不建语法树）；
  - `LocalLspStore::register_buffer_with_language_servers`：超过阈值不注册语言服务器；
  - 语言服务器重启后的 `didOpen` 循环：超过阈值跳过，避免重新发送全文。
- 集成测试 `test_max_buffer_size_disables_language_and_language_servers`（`crates/project/tests/integration/project_tests.rs`）：阈值 16 字节时，8 字节文件正常检测语言并收到 `DidOpenTextDocument`，64 字节文件 `language()` 为 `None` 且不启动服务器。
- 硬上限 `max_file_size`（`crates/worktree/src/worktree_settings.rs`，默认 536870912 字节，`0` 不限制）：`Worktree::load_file` 在 `metadata` 之后、解码之前比较大小，超限直接报错，避免进入 rope 分配。集成测试 `test_max_file_size_refuses_to_open_large_files`。

## 未解决 / 待确认

- **未实测 RSS 数值**：本环境无法在 GUI 中打开真实大文件并采样内存；上述倍数来自代码路径与上游注释，不是本地压测结果。
- **内存仍随文件线性增长**：rope 持全文，因此现在用 `max_file_size` 硬上限拦住大文件（默认 512 MiB）。要真正查看数 GB 文件，需要 [分页只读大文件查看器](../specs/large-file-viewer.md)（设计已给出，未实现）。
- **项目文件数很多时的卡顿**是另一类问题（工作树扫描、git 状态、面板），与本次改动无关，未处理。
- 已打开的大文件在调高阈值后不会自动重新检测语言，需要关闭后重新打开。

## 复发预防

- 新增「按文件大小降级」的功能时，必须同时拦语言检测与 LSP 注册，否则只省一半内存。
- 设置字段新增后同步三处：`settings_content`、`project_settings` 的默认与解析、`assets/settings/default.json`；漏掉默认值会让 `unwrap()` 在用户设置缺少该字段时 panic。
- 阈值判断用 `TextSummary::len`（字节）而不是行数或字符数，且 `0` 必须有「不限制」语义。

## 关联

- [大文件内存与卡顿：阈值以上以纯文本打开](../specs/large-file-memory.md)
- [大文件模式决策](../decisions/large-file-mode.md)
- [内存占用异常排查](zed-memory-usage-audit.md)
