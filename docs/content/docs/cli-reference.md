---
title: CLI reference
linkTitle: CLI reference
description: wdrprobe-cli subcommands, flags, and output formats.
weight: 20
---

`wdrprobe` is the `wdrprobe-cli` crate binary (`crates/wdrprobe-cli`, clap-based). All subcommands share a SQLite store — default `./wdrprobe.db`, override with `--db`.

## Always-on subcommands {#always-on}

| Subcommand | Flags | What it does |
| ---------- | ----- | ------------ |
| `import` | `--file <path>` (required), `--db`, `--instance <name>` (default `unknown`) | Parse a WDR HTML file and store it in the database |
| `list` | `--db`, `--format text\|json` (default `text`), `--limit <n>` | List imported reports |
| `analyze` | `--db`, `--report-id <id>` (required), `--format text\|json` | Show detailed analysis of one report |
| `audit` | `--db`, `--report-id <id>` (optional — omit for all), `--format text\|json` | Query SQL audit issues for a report |
| `export` | `--db`, `--report-id <id>` (required), `--format json\|csv` (default `json`), `-o/--output <path>` (default stdout) | Export a report to JSON or CSV |

## Feature-gated subcommands {#feature-gated}

Built only with `cargo build -p wdrprobe-cli --features diagnostic-engines`:

| Subcommand | Flags | What it does |
| ---------- | ----- | ------------ |
| `diagnose` | `--plan-file <path>` or `--plan-text <text>` (one required), `--sql <text>` (optional, for rewrite suggestions), `--format text\|json` | Diagnose an EXPLAIN plan via `ogexplain-core` — 25 diagnostic rules |
| `rewrite` | `--sql <text>` or `--sql-file <path>` (one required), `--schema-json <json>`, `--format text\|json` | Rewrite SQL with metamorphosis rules (e.g. `SELECT *` expansion, subquery-to-join) |

## Examples {#examples}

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

`wdrprobe-tui` is a separate binary (`crates/wdrprobe-tui`) with a single flag:

```bash
cargo run -p wdrprobe-tui -- --db ./wdrprobe.db
```

Interactive ratatui browser over the same database — no subcommands.
