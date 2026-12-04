---
title: Architecture
linkTitle: Architecture
description: How WDRProbe's crates fit together — shared core, CLI/TUI binaries, and the Tauri desktop app.
weight: 40
---

## Workspace layout {#workspace}

Root `Cargo.toml` is a Cargo workspace (`resolver = "2"`) with four members:

```
crates/wdrprobe-core    # library: WDR HTML parsing (scraper), SQL parsing (nom),
                        #   analysis models, SQLite schema/operations, audit utils
crates/wdrprobe-cli     # wdrprobe binary — clap CLI over the same SQLite store
crates/wdrprobe-tui     # wdrprobe-tui binary — ratatui/crossterm browser
Desktop/src-tauri       # wdrprobe-desktop lib — Tauri v1 backend for the React app
```

Versions: `wdrprobe-core`/`cli`/`tui` 0.1.0, `wdrprobe-desktop` 0.1.2. Rust edition 2021.

A **separate** root-level crate `wdr_parser_test` (`wdr_parser_main.rs`, `test_*.rs`, `cache_io_test/`) holds standalone parser experiments — it is not a workspace member and not part of the app build.

## Data flow {#data-flow}

1. **Parse** — `wdrprobe-core` parses WDR HTML (both `opengauss_v1` and `v2` layouts) with `scraper`; large files use `memmap2`. SQL text inside reports is parsed with `nom`.
2. **Store** — structured results go into SQLite (`rusqlite` bundled + `r2d2` pool). Desktop DB: `{app_data_dir}/wdrprobe.db`; CLI/TUI default `./wdrprobe.db`. Schema + seed data: `Desktop/src-tauri/src/database/schema.rs`; CRUD: `operations.rs`.
3. **Serve** — three consumers:
   - Desktop: React frontend → `invoke()` → `#[tauri::command]` handlers (`commands/*.rs`) → models (`Result<T, String>`, `WdrProbeError` via thiserror).
   - CLI: clap subcommands in `crates/wdrprobe-cli/src/{main,commands/}` → core library → SQLite.
   - TUI: ratatui app (`crates/wdrprobe-tui/src/{app,ui,components}/`) → core library → SQLite.

## Feature flags {#features}

| Crate | Feature | Effect |
| ----- | ------- | ------ |
| `wdrprobe-cli` | `diagnostic-engines` (off by default) | Enables `diagnose` (ogexplain-core, 25 rules) and `rewrite` (metamorphosis) subcommands |
| `wdrprobe-desktop` (`src-tauri`) | `test` | Pulls in `mockall`, `rstest`, `criterion` for tests |

## Parsing details {#parsing}

- WDR formats: two distinct HTML layouts — characterization tests must cover both (`example/` fixtures).
- SQL: `nom`-based parser in `src-tauri/src/parsers/` plus `wdrprobe-core`; `parse_explain_with_ogexplain` in the desktop backend delegates plan diagnosis to `ogexplain-core`.
- Frontend state: no global store — components call `apiService.ts` wrappers; mock fallbacks may still exist.

## Testing {#testing}

- Rust integration tests: `Desktop/src-tauri/tests/` organized by domain (`reports_test.rs`, `comparison_test.rs`, …) plus `integration/`.
- `cargo test --features test` adds mockall/rstest/criterion coverage.
- Frontend: **no test framework** — only `npx tsc --noEmit` in CI (`pr-checks.yml`).
- CI gates: `cargo clippy --all-targets -- -D warnings` + `cargo test` (in `Desktop/src-tauri`), frontend type check. `cargo fmt --check` and `--features test` are local-only gates.
