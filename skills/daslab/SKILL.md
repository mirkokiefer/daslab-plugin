---
name: daslab
description: Work with Daslab worlds, scenes, live tables, custom UI views, durable schedules, and signed human-in-the-loop approvals over MCP.
---

# Daslab

Use the `daslab` MCP server (`https://daslab.run/mcp`) whenever the user wants a shared workspace that outlives one local agent turn: live tables, team dashboards, recurring schedules, enterprise integrations (SAP, M365, Xero, Stripe, LINE, GitHub, Postgres), or actions that require a signed human approval before sending money or messaging external people.

## Quick start

1. Confirm the `daslab` MCP server is connected. If not, tell the user to run:
   - `daslab install claude` (Claude Code)
   - `daslab install codex` (OpenAI Codex CLI)
   - `daslab install hermes` (Hermes Agent)
   - `daslab install cursor` (Cursor)
   - `daslab install openclaw` (OpenClaw)
2. Orient yourself:
   - List workspaces/scenes with `daslab_list_scenes`.
   - Switch active scope with `daslab_use_scene` when the user names a scene (the toolset rebinds automatically to that scene's assets and permissions).
   - Inspect cells and tables with `daslab_get_scene_assets` and `daslab_read_cell`.

## Working with scenes

- **Data lives in typed tables (`daslab/table`)**, not flat markdown blobs. Use `daslab_table_query`, `daslab_table_upsert`, and `daslab_table_rows`.
- **Views (`daslab/webview`)** render live over scene tables and formulas so teammates can inspect and interact on desktop, web, and iOS.
- **Jobs and delegation:** Start or continue a scene job with `daslab_run_job` (`action: "start" | "post" | "status" | "listen"`), and inspect per-turn traces and token/cache metrics with `daslab_get_job_calls`.
- **Human-in-the-loop approvals:** Outbound messages and payments hold until a signed-in scene member approves them. When `daslab_run_job` returns `awaiting_approval` with an `approve_url`, share that link directly with the user and check back via `action: "status"`.
- **Scene-scoped URLs:** Connect directly to one scene at `https://daslab.run/<world>/<scene>/mcp`, read its contract at `/<world>/<scene>/interface`, check health at `/<world>/<scene>/health`, or stream events at `/<world>/<scene>/events`.
