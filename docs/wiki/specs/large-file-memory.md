---
title: 大文件内存与卡顿：阈值以上以纯文本打开
type: spec
tags: [性能, 内存, 大文件, lsp, 编辑器]
created: 2026-12-13
updated: 2026-12-13
sources: []
status: active
---

# 大文件内存与卡顿：阈值以上以纯文本打开

## 问题陈述

打开很大的文本文件（日志、生成代码、压缩后的 JSON）时，Zed 内存占用成倍增长并出现卡顿，严重时占满内存。用户提出的方向是「分批加载，滚动到哪加载哪」。需要先判断该方向在当前文本模型下是否可实现，再决定方案。

现状（代码证据见 [大文件内存排查](../queries/large-file-memory.md)）：

- 文件解码已经流式进行（`crates/worktree/src/worktree.rs` 的 `stream_utf8_into_rope`，1 MiB 块），但解码结果必须完整放进 `text::Buffer` 的 rope。
- 上游已有的保护只是硬上限：`load_file` 中 `FILE_SIZE_MAX = 6 GiB` 直接报错，注释说明 10 GB 文件会吃掉 64 GB 内存。
- 内存倍数来自 rope 之外的系统：语言检测后整棵 tree-sitter 语法树、语言服务器 `didOpen` 发送的整份文本副本。

## 验收标准

成功例子：

- 打开超过 `global_lsp_settings.max_buffer_size`（默认 52428800 字节 = 50 MiB）的文件时，缓冲区不进行语言检测，`buffer.language()` 为 `None`，不启动语言服务器，也不发送 `DidOpenTextDocument`。
- 打开小于阈值的文件行为不变：语言照常检测，语言服务器照常打开。
- 阈值可通过用户设置覆盖，设为 `0` 时关闭该限制；`assets/settings/default.json`、`docs/src/reference/all-settings.md` 与实际字段一致。
- 新增集成测试覆盖「小于阈值 → 有语言且收到 DidOpen」与「大于阈值 → 无语言、无服务器」两侧。
- 打开超过 `max_file_size`（默认 536870912 字节 = 512 MiB）的文件时，在解码前直接报错且不分配大内存；`0` 表示不限制。小于上限的文件照常打开。

失败例子（出现即不通过）：

- 大文件仍被语言服务器打开并整份发送。
- 阈值只在注册 LSP 时检查，但语言检测仍执行，语法树仍整份解析。
- 用户设置只写一个字段就触发 `unwrap` panic，或缺少 `max_buffer_size` 的默认值。
- 小文件被误判为大文件（例如按行数或字符数而不是字节数判断）。

不可作为验收内容：真正按滚动分页读取文件。当前 `text::Buffer` 以完整 rope 为不变量，保存、搜索、差异、LSP 与 AI 工具都读取全文；按页加载需要新的只读分页文档类型（见设计决策）。

## 设计决策

- 采用「大文件模式」：超过阈值的缓冲区按纯文本打开，跳过语言检测（因此不建语法树）与语言服务器注册。链路见 [大文件模式决策](../decisions/large-file-mode.md)。
- 阈值放在 `global_lsp_settings.max_buffer_size`，与既有 `max_buffer_line_length` 同构：全局设置、默认值写在 `assets/settings/default.json`、`0` 表示关闭限制。
- 检查点三个：`detect_language_for_buffer`（阻止语法解析）、`LocalLspStore::register_buffer_with_language_servers`（阻止注册）、语言服务器重启后的 `didOpen` 循环（阻止重新发送）。
- 硬上限 `max_file_size`（`crates/worktree/src/worktree_settings.rs`，默认 512 MiB）在 `Worktree::load_file` 读取元数据后、解码前拦截，防止数 GB 文件占满内存；只解决「不卡死」，数 GB 查看由 [分页只读大文件查看器](large-file-viewer.md) 承接。
- 不在本次实现分页只读查看器；如需真正按滚动加载，按决策页的备选方案单独立项。

## 验证方式

- `cargo test -p project --test integration test_max_buffer_size`：新增用例通过；`test_max_buffer_line_length_can_be_overridden` 仍通过。
- `cargo test -p project --test integration test_max_file_size`、`cargo test -p worktree --test integration worktree_settings`：通过。
- `cargo check -p project -p settings_content -p editor --all-targets`。
- `cargo clippy -p project -p settings_content -p editor --all-targets -- --deny warnings`。
- 手工：把 `global_lsp_settings.max_buffer_size` 设为 `1024`，打开大于 1 KiB 的 `.rs` 文件，状态栏不显示语言服务器，编辑器无语法高亮；改回默认后重新打开恢复。

## 关联

- [大文件内存排查](../queries/large-file-memory.md)
- [分页只读大文件查看器（设计）](large-file-viewer.md)
- [大文件模式决策](../decisions/large-file-mode.md)
- [内存占用异常排查](../queries/zed-memory-usage-audit.md)
