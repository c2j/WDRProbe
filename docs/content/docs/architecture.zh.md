---
title: 架构
linkTitle: 架构
description: WDRProbe 各 crate 如何协作——共享 core、CLI/TUI 二进制与 Tauri 桌面应用。
weight: 40
---

## Workspace 布局 {#workspace}

根 `Cargo.toml` 是 Cargo workspace(`resolver = "2"`),四个成员:

```
crates/wdrprobe-core    # 库:WDR HTML 解析(scraper)、SQL 解析(nom)、
                        #   分析模型、SQLite schema/operations、审计工具
crates/wdrprobe-cli     # wdrprobe 二进制——基于同一 SQLite 库的 clap CLI
crates/wdrprobe-tui     # wdrprobe-tui 二进制——ratatui/crossterm 浏览器
Desktop/src-tauri       # wdrprobe-desktop lib——React 应用的 Tauri v1 后端
```

版本:`wdrprobe-core`/`cli`/`tui` 0.1.0,`wdrprobe-desktop` 0.1.2。Rust edition 2021。

另有一个**独立**的根级 crate `wdr_parser_test`(`wdr_parser_main.rs`、`test_*.rs`、`cache_io_test/`)存放解析实验代码——它不是 workspace 成员,不参与应用构建。

## 数据流 {#data-flow}

1. **解析**——`wdrprobe-core` 用 `scraper` 解析 WDR HTML(opengauss_v1 与 v2 两种布局);大文件使用 `memmap2`。报告内 SQL 文本用 `nom` 解析。
2. **存储**——结构化结果写入 SQLite(`rusqlite` bundled + `r2d2` 连接池)。桌面端数据库:`{app_data_dir}/wdrprobe.db`;CLI/TUI 默认 `./wdrprobe.db`。schema 与种子数据:`Desktop/src-tauri/src/database/schema.rs`;CRUD:`operations.rs`。
3. **服务**——三个消费方:
   - 桌面端:React 前端 → `invoke()` → `#[tauri::command]` 处理器(`commands/*.rs`)→ models(返回 `Result<T, String>`,`WdrProbeError` 基于 thiserror)。
   - CLI:clap 子命令(`crates/wdrprobe-cli/src/{main,commands/}`)→ core 库 → SQLite。
   - TUI:ratatui 应用(`crates/wdrprobe-tui/src/{app,ui,components}/`)→ core 库 → SQLite。

## Feature 开关 {#features}

| Crate | Feature | 作用 |
| ----- | ------- | ---- |
| `wdrprobe-cli` | `diagnostic-engines`(默认关闭) | 启用 `diagnose`(ogexplain-core,25 条规则)与 `rewrite`(metamorphosis)子命令 |
| `wdrprobe-desktop`(`src-tauri`) | `test` | 引入 `mockall`、`rstest`、`criterion` 测试依赖 |

## 解析细节 {#parsing}

- WDR 格式:两种不同的 HTML 布局——特征测试必须同时覆盖(`example/` fixture)。
- SQL:`src-tauri/src/parsers/` 与 `wdrprobe-core` 中基于 `nom` 的 parser;桌面后端的 `parse_explain_with_ogexplain` 把计划诊断委托给 `ogexplain-core`。
- 前端状态:无全局 store——组件调用 `apiService.ts` 封装;可能仍存在 mock 回退。

## 测试 {#testing}

- Rust 集成测试:`Desktop/src-tauri/tests/` 按域组织(`reports_test.rs`、`comparison_test.rs` 等)加 `integration/`。
- `cargo test --features test` 增加 mockall/rstest/criterion 覆盖。
- 前端:**没有测试框架**——CI(`pr-checks.yml`)只有 `npx tsc --noEmit`。
- CI 门禁:`cargo clippy --all-targets -- -D warnings` + `cargo test`(在 `Desktop/src-tauri`)、前端类型检查。`cargo fmt --check` 与 `--features test` 是仅本地的门禁。
