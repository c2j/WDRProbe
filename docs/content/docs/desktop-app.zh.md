---
title: 桌面应用
linkTitle: 桌面应用
description: WDRProbe Tauri 桌面应用的功能导览与 IPC 命令面。
weight: 30
---

桌面应用位于 `Desktop/`:**Tauri v1** 外壳(Rust 后端在 `src-tauri/`,React 18 + TypeScript 5 + Vite 4 + TailwindCSS 3 前端)。前端通过 `services/apiService.ts` 中的 `invoke("<command>", args)` 调用 `main.rs` 注册的 `#[tauri::command]` 处理器。权威 IPC 规范是 `docs/desktop-IPC.md`(中文)。

## 功能导览 {#features}

- **WDR 导入与分析**——拖拽 WDR HTML(opengauss_v1 与 v2 两种格式)。解析数据写入 SQLite;仪表盘展示实例元数据、效率仪表、负载画像、Top SQL、等待事件、对象统计、缓存 I/O 统计与数据库配置。含风险检测与内置 WDR 知识库。
- **即时分析**——拖入 WDR 文件即可分析,无需写入数据库。
- **WDR 对比**——基线报告对比一个或多个目标报告:SQL 性能差异、等待事件变化、对象统计偏移、系统指标变化,给出 improved/degraded 判定(`create_comparison`、`get_comparison_*`)。
- **执行计划可视化**——粘贴 SQL + 计划文本(`EXPLAIN`、`EXPLAIN ANALYZE`、表格形式 `EXPLAIN PERFORMANCE`)生成交互式树;13 条内置分析规则加算子知识库。另有计划对比(diff)与计划保存。
- **SQL 审计**——反模式检测:全表扫描、缺索引、低效连接、统计信息过期、昂贵函数、笛卡尔积等;问题状态流转与 `rewrite_sql` 修复。
- **阈值配置**——SQL / Wait / System / AI 四类告警阈值,预设模板(High Concurrency、Low Resource、Development、Production、GaussDB Optimized)、批量编辑、历史记录。
- **导出与审计日志**——导出报告/对比结果(`export_wdr_report`、`export_comparison`),完整记录用户操作审计轨迹。
- **双语 UI**——英文与中文界面一键切换。

## IPC 命令面 {#ipc}

`Desktop/src-tauri/src/commands/` 按域分组(共 45 个 `#[tauri::command]` 函数):

| 模块 | 命令(选录) |
| ---- | ---------- |
| `reports.rs` | `import_wdr_report`、`get_wdr_reports`、`get_wdr_report_detail`、`delete_wdr_report`、`get_hot_sqls`、`import_data`、`validate_data_integrity` |
| `dashboard.rs` | `get_instance_summaries`、`get_dashboard_metrics`、`get_wdr_hot_sqls`、`calculate_performance_score` |
| `comparison.rs` | `create_comparison`、`get_comparisons`、`get_comparison_summary`、`get_comparison_details`、`delete_comparison`、`get_comparison_chart_data` |
| `execution_plan.rs` | `parse_execution_plan`、`analyze_execution_plan_command`、`get_execution_plan`、`save_execution_plan`、`get_saved_plans`、`delete_execution_plan`、`generate_optimization_sql`、`analyze_sql_without_plan`、`parse_explain_with_ogexplain`、`diagnose_explain_plan`、`get_explain_heatmap`、`get_explain_waterfall`、`list_diagnostic_rules` |
| `audit.rs` | `run_sql_audit`、`get_sql_audit_issues`、`update_audit_issue_status`、`bulk_update_audit_issues`、`rewrite_sql`、`list_rewrite_rules` |
| `threshold.rs` | `get_threshold_configs`、`update_threshold`、`batch_update_thresholds`、`reset_threshold_to_default`、`get_threshold_templates`、`apply_threshold_template`、`get_threshold_history`、`validate_threshold_*` |
| `export.rs` | `export_wdr_report`、`export_comparison` |

命令返回 `Result<T, String>`(Tauri 要求字符串错误);共享的 `WdrProbeError` 枚举在 `utils/`。

## 数据层 {#data}

SQLite 使用 `rusqlite`(bundled——无外部 SQLite 依赖)+ `r2d2` 连接池。首次启动在 `{app_data_dir}/wdrprobe.db` 创建数据库;schema DDL 与默认数据播种在 `database/schema.rs`,CRUD 在 `database/operations.rs`。

## 注意事项 {#gotchas}

- **CSP 被禁用**(`tauri.conf.json` 中 `"csp": null`)——开发期有意为之,生产前需复审。
- **`apiService.ts` 仍含 mock 回退**——真实后端已实现,但部分 mock 数据路径可能残留。
- 存在两个独立的 Cargo workspace:仓库根的 `wdr_parser_test`(实验脚本)与 `Desktop/src-tauri`(应用本体)。Rust 门禁在 `Desktop/src-tauri/` 下运行。
- WDR 文件有两种 HTML 结构——parser 改动必须同时用 `example/` 下的两种格式验证。
