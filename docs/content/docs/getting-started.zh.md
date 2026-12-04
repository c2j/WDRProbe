---
title: 快速上手
linkTitle: 快速上手
description: 安装并运行 WDRProbe——桌面应用、CLI 与 TUI——解析你的第一份 WDR 报告。
weight: 10
---

WDRProbe 用于分析 GaussDB/OpenGauss 的 **WDR(Workload Diagnosis Report)** HTML 文件。workspace 包含三个使用界面,共用同一个 `wdrprobe-core` 解析/分析库与 SQLite 存储:

| 界面 | Crate / 路径 | 说明 |
| ---- | ------------ | ---- |
| 桌面应用 | `Desktop/`(Tauri v1,React + TypeScript) | 完整 GUI:仪表盘、对比、执行计划可视化、审计 |
| CLI | `crates/wdrprobe-cli` | `wdrprobe` 二进制——基于 SQLite 的 import/list/analyze/audit/export |
| TUI | `crates/wdrprobe-tui` | `wdrprobe-tui`——ratatui 交互式终端浏览器 |

**刻意没有 MCP server**——WDRProbe 是桌面/IPC 工具。

## 桌面应用 {#desktop-app}

前置要求:Node.js + npm、Rust 工具链(edition 2021)、对应操作系统的 Tauri v1 系统依赖。

```bash
git clone https://github.com/c2j/WDRProbe.git
cd WDRProbe/Desktop
npm install
npm run tauri:dev      # 开发模式:Vite :1420 + Tauri 窗口
npm run tauri:build    # 生产安装包
```

首次启动时应用在 OS 应用数据目录下创建 `wdrprobe.db` 并初始化 schema。前端通过 Tauri IPC(`invoke(...)`)调用 `Desktop/src-tauri/src/commands/` 中的 Rust 后端命令——功能导览见[桌面应用]({{< relref "desktop-app" >}})。

## CLI {#cli}

构建 workspace 成员,对 SQLite 文件运行(默认 `./wdrprobe.db`):

```bash
cargo build --release -p wdrprobe-cli
./target/release/wdrprobe import --file report.html --instance prod-01
./target/release/wdrprobe list --format json
./target/release/wdrprobe analyze --report-id 1 --format json
./target/release/wdrprobe audit --report-id 1
./target/release/wdrprobe export --report-id 1 --format csv -o out.csv
```

CLI 有五个常驻子命令,另有两个由 cargo feature `diagnostic-engines` 门控(`diagnose`、`rewrite`)——详见[CLI 参考]({{< relref "cli-reference" >}})。

## TUI {#tui}

```bash
cargo run -p wdrprobe-tui -- --db ./wdrprobe.db
```

基于 ratatui/crossterm 的终端浏览器,操作同一份 SQLite 数据库,键盘驱动浏览已导入的报告。

## 解析第一份报告 {#first-report}

1. 从 GaussDB/openGauss 导出 WDR HTML(parser 同时支持 **opengauss_v1** 与 **v2** 两种 HTML 结构;样例在 `example/`)。
2. 桌面端:把文件拖入上传对话框。CLI:`wdrprobe import --file <路径>`。TUI:浏览已导入报告。
3. parser 把实例元数据、效率指标、负载画像、Top SQL、等待事件、对象统计、缓存 I/O 统计与数据库配置提取进 SQLite;UI 在其上渲染仪表盘、对比与执行计划视图。

## 仓库地图 {#repo-map}

```
WDRProbe/
├── crates/
│   ├── wdrprobe-core/    # 解析 + 分析库(共享)
│   ├── wdrprobe-cli/     # wdrprobe 二进制
│   └── wdrprobe-tui/     # wdrprobe-tui 二进制
├── Desktop/
│   ├── frontend/         # React 18 + TS + Vite + Tailwind
│   └── src-tauri/        # Tauri v1 后端:commands、models、SQLite、parsers
├── example/              # WDR HTML 样例(v1 + v2)
├── docs/                 # 设计文档(desktop-IPC.md 为 IPC 规范)
└── specs/                # SpecKit 产物
```

注意:根目录的 `wdr_parser_main.rs`、`test_*.rs` 与 `cache_io_test/` 是独立实验代码,不属于应用构建。
