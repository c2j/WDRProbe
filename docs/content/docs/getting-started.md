---
title: Getting started
linkTitle: Getting started
description: Install and run WDRProbe — desktop app, CLI, and TUI — and parse your first WDR report.
weight: 10
---

WDRProbe analyzes GaussDB/OpenGauss **WDR (Workload Diagnosis Report)** HTML files. The workspace has three surfaces sharing the same `wdrprobe-core` parsing/analysis library and a SQLite store:

| Surface | Crate / path | What it is |
| ------- | ------------ | ---------- |
| Desktop app | `Desktop/` (Tauri v1, React + TypeScript) | Full GUI: dashboards, comparison, plan visualizer, audit |
| CLI | `crates/wdrprobe-cli` | `wdrprobe` binary — import/list/analyze/audit/export over SQLite |
| TUI | `crates/wdrprobe-tui` | `wdrprobe-tui` — interactive ratatui terminal browser |

There is **no MCP server by design** — WDRProbe is a desktop/IPC tool.

## Desktop app {#desktop-app}

Prerequisites: Node.js + npm, Rust toolchain (see `rust-toolchain`/edition 2021), and the Tauri v1 system dependencies for your OS.

```bash
git clone https://github.com/c2j/WDRProbe.git
cd WDRProbe/Desktop
npm install
npm run tauri:dev      # dev: Vite on :1420 + Tauri window
npm run tauri:build    # production installers/bundles
```

On first launch the app creates `wdrprobe.db` under the OS app-data dir and initializes the schema. The frontend talks to the Rust backend through Tauri IPC commands (`invoke(...)`) implemented in `Desktop/src-tauri/src/commands/` — see [Desktop app]({{< relref "desktop-app" >}}) for the feature tour.

## CLI {#cli}

Build the workspace member and run it against a SQLite file (default `./wdrprobe.db`):

```bash
cargo build --release -p wdrprobe-cli
./target/release/wdrprobe import --file report.html --instance prod-01
./target/release/wdrprobe list --format json
./target/release/wdrprobe analyze --report-id 1 --format json
./target/release/wdrprobe audit --report-id 1
./target/release/wdrprobe export --report-id 1 --format csv -o out.csv
```

The CLI has five always-on subcommands plus two gated behind the `diagnostic-engines` cargo feature (`diagnose`, `rewrite`) — see [CLI reference]({{< relref "cli-reference" >}}).

## TUI {#tui}

```bash
cargo run -p wdrprobe-tui -- --db ./wdrprobe.db
```

A ratatui/crossterm terminal browser over the same SQLite database — keyboard-driven navigation of imported reports.

## Parsing your first report {#first-report}

1. Obtain a WDR HTML export from GaussDB/openGauss (the parser handles both the **opengauss_v1** and **v2** HTML layouts; samples live in `example/`).
2. Desktop: drag the file onto the upload dialog. CLI: `wdrprobe import --file <path>`. TUI: browse the imported report.
3. The parser extracts instance metadata, efficiency metrics, load profile, Top SQL, wait events, object statistics, cache I/O stats, and database configuration into SQLite; the UI renders dashboards, comparisons, and execution-plan views on top.

## Repository map {#repo-map}

```
WDRProbe/
├── crates/
│   ├── wdrprobe-core/    # parsing + analysis library (shared)
│   ├── wdrprobe-cli/     # wdrprobe binary
│   └── wdrprobe-tui/     # wdrprobe-tui binary
├── Desktop/
│   ├── frontend/         # React 18 + TS + Vite + Tailwind
│   └── src-tauri/        # Tauri v1 backend: commands, models, SQLite, parsers
├── example/              # sample WDR HTML fixtures (v1 + v2)
├── docs/                 # design docs (desktop-IPC.md is the IPC spec)
└── specs/                # SpecKit artifacts
```

Note: root-level `wdr_parser_main.rs`, `test_*.rs`, and `cache_io_test/` are standalone experiments — not part of the app build.
