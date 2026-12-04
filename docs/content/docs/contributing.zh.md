---
title: 贡献指南
linkTitle: 贡献指南
description: 如何构建、测试并为 WDRProbe 做贡献。
weight: 50
---

## 前置要求 {#prerequisites}

- Rust 工具链(edition 2021)+ 桌面前端需要 Node.js/npm
- 对应操作系统的 Tauri v1 系统依赖
- parser 相关工作需要 WDR HTML 样例:`example/`(opengauss_v1 与 v2 两种格式)

## 命令 {#commands}

所有 Rust 门禁在 **`Desktop/src-tauri/`** 下运行——在仓库根跑 `cargo test` 测的是独立实验脚本,不是应用:

```bash
cd Desktop/src-tauri
cargo test                          # 应用测试套件
cargo test --features test          # + mockall/rstest/criterion 依赖
cargo clippy --all-targets -- -D warnings
cargo fmt --all -- --check          # 仅本地门禁(CI 不跑 fmt)
```

前端(在 `Desktop/` 下):

```bash
npm install
npm run dev            # 仅 Vite dev server(:1420,无 Tauri)
npm run build          # tsc --noEmit + Vite build
npm run tauri:dev      # 完整开发应用
```

CLI/TUI crate 从 workspace 根构建:`cargo build -p wdrprobe-cli [--features diagnostic-engines]`、`cargo run -p wdrprobe-tui`。

## CI 覆盖 {#ci}

`pr-checks.yml`(ubuntu-22.04)只跑:`Desktop/src-tauri` 下的 Rust `cargo clippy --all-targets -- -D warnings` + `cargo test`,以及前端 `npx tsc --noEmit`。**`cargo fmt --all -- --check` 与 `cargo test --features test` 是仅本地门禁**——必须自己跑。

## TDD 工作流 {#tdd}

仓库遵循红 → 绿 → 重构(见 `AGENTS.md`):

- parser 改动的特征测试必须同时覆盖 WDR v1 与 v2 两种 HTML fixture。
- 测试名描述行为(`should_reject_invalid_wdr_html`)。
- 人类已有测试只读;不得删除、跳过或削弱断言。
- 前端没有测试框架——不要声称 TS 改动"已测试"。

## 新增 Tauri 命令 {#adding-command}

1. 在 `Desktop/src-tauri/src/commands/<domain>.rs` 写 `#[tauri::command]` 函数
2. 在 `main.rs` 的 `tauri::generate_handler![...]` 注册
3. 在 `frontend/services/apiService.ts` 加 TypeScript 封装
4. 需要时在 `frontend/types.ts` 加类型——IPC 契约改动必须同步更新 Rust 集成测试与 TS 封装

## 仓库说明 {#notes}

- 根 `docs/` 是中文设计文档——`desktop-IPC.md` 是权威 IPC 规范。
- `wdr_parser_main.rs`、`test_*.rs`、`cache_io_test/` 是实验代码,不参与构建。
- Linux 发布构建以 glibc 2.31(ubuntu-20.04)为目标,兼容麒麟 OS。
- 发布由 `v*` tag 触发(`release.yml`)。

## 延伸阅读 {#next}

- [架构]({{< relref "architecture.zh.md" >}})——crate 布局与数据流。
- [桌面应用]({{< relref "desktop-app.zh.md" >}})——功能导览与 IPC 面。
- [CLI 参考]({{< relref "cli-reference.zh.md" >}})——命令行用法。
