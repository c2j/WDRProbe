---
title: CLI 参考
linkTitle: CLI 参考
description: wdrprobe-cli 子命令、参数与输出格式。
weight: 20
---

`wdrprobe` 是 `wdrprobe-cli` crate 的二进制(clap 实现)。所有子命令共用一个 SQLite 库——默认 `./wdrprobe.db`,用 `--db` 覆盖。

## 常驻子命令 {#always-on}

| 子命令 | 参数 | 作用 |
| ------ | ---- | ---- |
| `import` | `--file <路径>`(必填)、`--db`、`--instance <名称>`(默认 `unknown`) | 解析 WDR HTML 文件并写入数据库 |
| `list` | `--db`、`--format text\|json`(默认 `text`)、`--limit <n>` | 列出已导入的报告 |
| `analyze` | `--db`、`--report-id <id>`(必填)、`--format text\|json` | 查看单份报告的详细分析 |
| `audit` | `--db`、`--report-id <id>`(可选——省略则全部)、`--format text\|json` | 查询报告的 SQL 审计问题 |
| `export` | `--db`、`--report-id <id>`(必填)、`--format json\|csv`(默认 `json`)、`-o/--output <路径>`(默认 stdout) | 把报告导出为 JSON 或 CSV |

## Feature 门控子命令 {#feature-gated}

仅在 `cargo build -p wdrprobe-cli --features diagnostic-engines` 时构建:

| 子命令 | 参数 | 作用 |
| ------ | ---- | ---- |
| `diagnose` | `--plan-file <路径>` 或 `--plan-text <文本>`(二选一必填)、`--sql <文本>`(可选,用于重写建议)、`--format text\|json` | 用 `ogexplain-core` 诊断 EXPLAIN 计划——25 条诊断规则 |
| `rewrite` | `--sql <文本>` 或 `--sql-file <路径>`(二选一必填)、`--schema-json <json>`、`--format text\|json` | 用 metamorphosis 规则重写 SQL(如 `SELECT *` 展开、子查询转连接) |

## 示例 {#examples}

```bash
cargo build --release -p wdrprobe-cli --features diagnostic-engines

./target/release/wdrprobe import --file example/report.html --instance lab-01
./target/release/wdrprobe list --format json --limit 10
./target/release/wdrprobe analyze --report-id 1 --format json
./target/release/wdrprobe audit --report-id 1 --format json
./target/release/wdrprobe export --report-id 1 --format csv -o report-1.csv

./target/release/wdrprobe diagnose --plan-file plan.txt --sql "SELECT * FROM t"
./target/release/wdrprobe rewrite --sql "SELECT * FROM orders" --format json
```

## TUI {#tui}

`wdrprobe-tui` 是独立二进制(`crates/wdrprobe-tui`),只有一个参数:

```bash
cargo run -p wdrprobe-tui -- --db ./wdrprobe.db
```

基于 ratatui 的交互式终端浏览器,操作同一数据库,无子命令。
