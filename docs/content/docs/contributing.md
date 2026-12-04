---
title: Contributing
linkTitle: Contributing
description: How to build, test, and contribute to WDRProbe.
weight: 50
---

## Prerequisites {#prerequisites}

- Rust toolchain (edition 2021) + Node.js/npm for the desktop frontend
- Tauri v1 system dependencies for your OS
- WDR HTML samples for parser work: `example/` (both `opengauss_v1` and `v2` formats)

## Commands {#commands}

All Rust gates run from **`Desktop/src-tauri/`** — running `cargo test` at the repo root tests the standalone experiment scripts, not the app:

```bash
cd Desktop/src-tauri
cargo test                          # app test suite
cargo test --features test          # + mockall/rstest/criterion deps
cargo clippy --all-targets -- -D warnings
cargo fmt --all -- --check          # local-only gate (CI does not run fmt)
```

Frontend (from `Desktop/`):

```bash
npm install
npm run dev            # Vite dev server only (:1420, no Tauri)
npm run build          # tsc --noEmit + Vite build
npm run tauri:dev      # full dev app
```

CLI/TUI crates build from the workspace root: `cargo build -p wdrprobe-cli [--features diagnostic-engines]`, `cargo run -p wdrprobe-tui`.

## CI coverage {#ci}

`pr-checks.yml` (ubuntu-22.04) runs only: Rust `cargo clippy --all-targets -- -D warnings` + `cargo test` in `Desktop/src-tauri`, and frontend `npx tsc --noEmit`. **`cargo fmt --all -- --check` and `cargo test --features test` are local-only gates** — run them yourself.

## TDD workflow {#tdd}

The repo follows red → green → refactor (see `AGENTS.md`):

- Characterization tests for parser changes must cover **both** WDR v1 and v2 HTML fixtures.
- Test names describe behaviour (`should_reject_invalid_wdr_html`).
- Human-written tests are read-only; never delete, skip, or weaken assertions.
- No frontend test framework exists — don't claim TS changes are "tested".

## Adding a Tauri command {#adding-command}

1. `#[tauri::command]` fn in `Desktop/src-tauri/src/commands/<domain>.rs`
2. Register in `main.rs` → `tauri::generate_handler![...]`
3. TypeScript wrapper in `frontend/services/apiService.ts`
4. Types in `frontend/types.ts` if needed — IPC contract changes must update Rust integration tests and the TS wrapper synchronously.

## Repository notes {#notes}

- Root `docs/` holds Chinese design docs — `desktop-IPC.md` is the authoritative IPC spec.
- `wdr_parser_main.rs`, `test_*.rs`, `cache_io_test/` are experiments, not part of the build.
- Linux release builds target glibc 2.31 (ubuntu-20.04) for Kylin OS compatibility.
- Releases trigger on `v*` tags via `release.yml`.

## Where to go next {#next}

- [Architecture]({{< relref "architecture" >}}) — crate layout and data flow.
- [Desktop app]({{< relref "desktop-app" >}}) — feature tour and IPC surface.
- [CLI reference]({{< relref "cli-reference" >}}) — command-line usage.
