---
title: Desktop app
linkTitle: Desktop app
description: Feature tour of the WDRProbe Tauri desktop application and its IPC command surface.
weight: 30
---

The desktop app lives in `Desktop/`: a **Tauri v1** shell (Rust backend in `src-tauri/`, React 18 + TypeScript 5 + Vite 4 + TailwindCSS 3 frontend). The frontend calls `invoke("<command>", args)` wrappers in `services/apiService.ts`, which map to `#[tauri::command]` handlers registered in `main.rs`. The authoritative IPC spec is `docs/desktop-IPC.md` (Chinese).

## Feature tour {#features}

- **WDR import & analysis** — drag-and-drop WDR HTML (opengauss_v1 and v2 formats). Parsed data lands in SQLite; dashboards show instance metadata, efficiency gauges, load profile, Top SQL, wait events, object statistics, cache I/O stats, and DB configuration. Risk detection and a built-in WDR knowledge base are included.
- **Instant analysis** — analyze a dropped WDR file without storing it in the database.
- **WDR comparison** — baseline vs. target reports: SQL performance deltas, wait-event changes, object-stat shifts, system-metric variations, with improved/degraded verdicts (`create_comparison`, `get_comparison_*`).
- **Execution plan visualizer** — paste SQL + plan text (`EXPLAIN`, `EXPLAIN ANALYZE`, tabular `EXPLAIN PERFORMANCE`) for an interactive tree; 13 built-in analysis rules plus an operator knowledge base. Also plan-vs-plan diff and saved plans.
- **SQL audit** — anti-pattern detection: full table scans, missing indexes, inefficient joins, stale statistics, expensive functions, Cartesian products; issue status workflow and `rewrite_sql` fixes.
- **Threshold configuration** — alert thresholds across SQL / Wait / System / AI categories, preset templates (High Concurrency, Low Resource, Development, Production, GaussDB Optimized), batch editing, history.
- **Export & audit log** — export reports/comparisons (`export_wdr_report`, `export_comparison`), full audit trail of user operations.
- **Bilingual UI** — English and 中文 with one-click switching.

## IPC command surface {#ipc}

`Desktop/src-tauri/src/commands/` groups handlers by domain (45 `#[tauri::command]` functions total):

| Module | Commands (selection) |
| ------ | --------------------- |
| `reports.rs` | `import_wdr_report`, `get_wdr_reports`, `get_wdr_report_detail`, `delete_wdr_report`, `get_hot_sqls`, `import_data`, `validate_data_integrity` |
| `dashboard.rs` | `get_instance_summaries`, `get_dashboard_metrics`, `get_wdr_hot_sqls`, `calculate_performance_score` |
| `comparison.rs` | `create_comparison`, `get_comparisons`, `get_comparison_summary`, `get_comparison_details`, `delete_comparison`, `get_comparison_chart_data` |
| `execution_plan.rs` | `parse_execution_plan`, `analyze_execution_plan_command`, `get_execution_plan`, `save_execution_plan`, `get_saved_plans`, `delete_execution_plan`, `generate_optimization_sql`, `analyze_sql_without_plan`, `parse_explain_with_ogexplain`, `diagnose_explain_plan`, `get_explain_heatmap`, `get_explain_waterfall`, `list_diagnostic_rules` |
| `audit.rs` | `run_sql_audit`, `get_sql_audit_issues`, `update_audit_issue_status`, `bulk_update_audit_issues`, `rewrite_sql`, `list_rewrite_rules` |
| `threshold.rs` | `get_threshold_configs`, `update_threshold`, `batch_update_thresholds`, `reset_threshold_to_default`, `get_threshold_templates`, `apply_threshold_template`, `get_threshold_history`, `validate_threshold_*` |
| `export.rs` | `export_wdr_report`, `export_comparison` |

Commands return `Result<T, String>` (Tauri requires string errors); the shared `WdrProbeError` enum lives in `utils/`.

## Data layer {#data}

SQLite via `rusqlite` (bundled — no external SQLite dependency) + `r2d2` pool. The DB file is created at `{app_data_dir}/wdrprobe.db` on first launch; schema DDL and default-data seeding live in `database/schema.rs`, CRUD in `database/operations.rs`.

## Gotchas {#gotchas}

- **CSP is disabled** (`"csp": null` in `tauri.conf.json`) — intentional for development; review before production.
- **`apiService.ts` still contains mock fallbacks** — the real backend is implemented, but some mock data paths may remain.
- Two independent Cargo workspaces exist: repo-root `wdr_parser_test` (experiment scripts) and `Desktop/src-tauri` (the app). Run Rust gates from `Desktop/src-tauri/`.
- WDR files come in two HTML layouts — always test parser changes against both `example/` formats.
