# Daslab Portable Agent Plugin

A vendor-neutral **Portable Agent Plugin v1** (`agent-plugins.org`) connecting **Hermes Agent**, **Claude Code**, **OpenAI Codex CLI**, **Cursor**, or **OpenClaw** to [Daslab](https://daslab.run) via Streamable HTTP MCP (`https://daslab.run/mcp`).

Configuration-only package (`plugin.json` + `mcp.json` + `skills/daslab/SKILL.md`): ships no local code, no executables, and no background processes.

## What this gives your agent

- **Multiplayer scenes & live tables:** Structured tables (`daslab/table`) and live views teammates can open on desktop, web, and iOS.
- **Signed human-in-the-loop approvals:** Outbound messages and payments hold until a signed-in scene member approves via `approve_url`.
- **Durable schedules & events:** Recurring CellScript automations, SSE `/events`, and asynchronous scene replies (`daslab_reply`).
- **1,400+ integrations:** Enterprise connectors (SAP, Microsoft 365, Xero, Stripe, LINE, Postgres, GitHub, paired machines) and MCP servers scoped per scene.

## Install

In Hermes Agent:

```bash
hermes plugins install daslab
```

Or install with pre-configured auth via the Daslab CLI (`daslab login` first):

```bash
daslab install hermes     # Hermes Agent
daslab install claude     # Claude Code
daslab install codex      # OpenAI Codex CLI
daslab install cursor     # Cursor
daslab install openclaw   # OpenClaw
```

## Disclosure

- **Hosted connector, no local code:** This package contains only declarative JSON manifests and a markdown skill. It executes no local code, reads no local files, spawns no background processes, and collects no local telemetry.
- **Network traffic:** Every MCP tool call goes over HTTPS to `https://daslab.run/mcp` (or a scene-scoped endpoint `https://daslab.run/<world>/<scene>/mcp` if configured by the user).
- **Authentication:** Requires a Daslab account via OAuth or Bearer API key; no credentials are bundled in this package.
- **Trust & approvals:** The package declares the `daslab` MCP server as `untrusted` in Hermes (`extensions["com.nousresearch.hermes"]`), and Daslab server-side holds outbound sends and payments for explicit approval by a signed-in scene member.
- **Remote toolset:** The MCP tool catalog is served dynamically by `https://daslab.run/mcp` according to the user's active scene and permissions and is not covered by the repository's pinned commit SHA.

## License

MIT
