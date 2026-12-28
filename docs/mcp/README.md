[Home](../../README.md) / [MCP](../mcp/README.md) / Overview

# Ensemble MCP Server Overview

| Audience | Source Crates | Applies To |
| --- | --- | --- |
| Writers using AI assistants, MCP client developers, AI agents | `ensemble-mcp`, `ensemble-core`, `ensemble-tauri` | Ensemble v1.3.0 (`rmcp` v3.13) |

Ensemble embeds a Model Context Protocol (MCP) server directly inside the running desktop studio (`serverInfo.name`: `ensemble-ao3-typewriter`). AI harnesses connect over a user-private Local OS IPC channel through the `--mcp-bridge` stdio relay, exposing **39 tools**, **9 static resources**, **14 bundled skills**, and **1 dynamic community skill resource template**.

## Quick Setup with `--mcp-bridge`

By default on first launch, MCP access is **disabled** (`mcp_enabled: false`, `allow_mcp_access: false`).

1. Open Ensemble and go to **Settings > AI & MCP Server**.
2. Read and acknowledge the first-enable warning modal, then enable **MCP Access**.
3. Leave **Access Mode** on **Ask Before Write** (default) so every mutation prompts for your approval.
4. Click **Install MCP Client Config** to register `ensemble-ao3-typewriter` in detected harnesses and extract all 13 bundled offline skills.
5. Verify the live IPC channel from a terminal:

```bash
ensemble --mcp-status
```

To configure any MCP client manually, point it at the Ensemble binary with `--mcp-bridge`:

```json
{
  "mcpServers": {
    "ensemble-ao3-typewriter": {
      "command": "/path/to/ensemble",
      "args": ["--mcp-bridge"]
    }
  }
}
```

When using `--mcp-bridge`, Ensemble binds **zero TCP ports**. The bridge relays newline-delimited JSON-RPC 2.0 over the OS-private Unix domain socket or Windows named pipe.

## Automatic Client Installer Targets

`McpAgentInstaller::install_all()` always writes Ensemble's own local config and manual, then updates external harnesses **only if they already exist** on disk (it does not create missing harness config trees).

| Target | Config / Output Path | Detection Rule |
| --- | --- | --- |
| Ensemble local config | `~/.config/Ensemble/mcp_servers.json` (or `$ENSEMBLE_MCP_CONFIG_DIR/mcp_servers.json`) | Always written |
| Ensemble local manual | `~/.config/Ensemble/mcp_manual.md` | Always written (`0600`) |
| Antigravity | `~/.gemini/antigravity/mcp_config.json` | Parent directory exists (or file exists) |
| Claude Desktop (Linux) | `~/.config/Claude/claude_desktop_config.json` | Parent directory exists (or file exists) |
| Claude Desktop (macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` | Parent directory exists (or file exists) |
| Claude Desktop (Windows) | `%APPDATA%\Claude\claude_desktop_config.json` | Parent directory exists (or file exists) |
| Claude Code | `~/.claude.json` | Exact file exists |
| Bundled skills (local) | `~/.config/Ensemble/skills/<slug>/SKILL.md` | Always extracted (after security check) |
| Bundled skills (harnesses) | `~/.agents/skills/`, `~/.gemini/antigravity/skills/`, `~/.claude/skills/` | Extracted if parent or skills dir exists |

When updating a client config, the installer removes any legacy `"ensemble"` server key so only `"ensemble-ao3-typewriter"` remains.

## Discovery File Schema (`mcp.json`)

While the MCP server is running, Ensemble writes a private (`0600`) discovery file at `AppPaths::app_config_dir()/mcp.json` (overridable via `ENSEMBLE_MCP_CONFIG_DIR`). It is removed on clean shutdown when its `port` and `ipcPath` still match the stopping instance.

| Field | Type | Present When | Description |
| --- | --- | --- | --- |
| `name` | `string` | Always | `"ensemble-ao3-typewriter"` |
| `version` | `string` | Always | Build version (`APP_VERSION`) |
| `protocol` | `string` | Always | `"mcp"` |
| `transport` | `string` | Always | `"ipc"` or `"ipc+streamable-http"` |
| `ipcPath` | `string` | Always | Unix socket path or Windows named pipe path |
| `httpEnabled` | `boolean` | Always | Whether opt-in Streamable HTTP is active |
| `pid` | `number` | Always | Ensemble process ID |
| `executablePath` | `string` | Always | Path to the running Ensemble binary |
| `bridgeArgs` | `string[]` | Always | `["--mcp-bridge"]` |
| `startedAt` | `string` | Always | RFC 3339 UTC timestamp |
| `host` | `string` | HTTP enabled | `"127.0.0.1"` |
| `port` | `number` | HTTP enabled | Bound loopback port (default probe starts at `26303`) |
| `url` | `string` | HTTP enabled | `"http://127.0.0.1:<port>/mcp"` |
| `authToken` | `string` | HTTP enabled | 64-character hex (256-bit) Bearer token |

Example `mcp.json` (default IPC-only mode):

```json
{
  "name": "ensemble-ao3-typewriter",
  "version": "1.3.0",
  "protocol": "mcp",
  "transport": "ipc",
  "ipcPath": "/run/user/1000/ensemble/mcp.sock",
  "httpEnabled": false,
  "pid": 14820,
  "executablePath": "/usr/bin/ensemble",
  "bridgeArgs": ["--mcp-bridge"],
  "startedAt": "2026-12-25T05:54:07Z"
}
```

## Diagnostic Probe (`--mcp-status`)

Running `ensemble --mcp-status` reads `mcp.json`, prints the recorded PID, timestamp, IPC path, and HTTP state, connects to the IPC channel with a 2 s timeout, performs a real MCP `initialize` + `notifications/initialized` + `ping` sequence (3 s timeout each), and exits with code `0` on success or `1` on failure.

## Navigation

| Page | Summary |
| --- | --- |
| [Tools Reference](tools-reference.md) | All 39 MCP tools with exact `camelCase` parameters, types, annotations, conditional rules, and blocked legacy tools |
| [Resources Reference](resources-reference.md) | All 9 static `ensemble://` resources, all 13 bundled skills, and the community skill URI template |
| [Transports and Security](transports-and-security.md) | Local IPC vs opt-in HTTP, access modes, approval timeouts (`120s` vs `55s`), progress tokens, audit logs, and stdio bridge replay |
| [Local AI and llama.cpp](local-ai-and-llama-cpp.md) | Loopback `llama.cpp` connector spec, CLI usage, UI disclaimer gate, and the 100-point Hardware Readiness Estimator |
| [Do's and Don'ts](dos-and-donts.md) | Concise operational rules for MCP clients, tool callers, approval UX, bridge lifecycle, and local AI operators |

## Common Errors and Recovery

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `IPC Connection : FAILED (IPC unavailable...)` | Ensemble is closed or MCP is disabled | Launch Ensemble, open Settings > AI & MCP Server, enable MCP Access, and re-run `ensemble --mcp-status`. |
| Tool calls return offline stub error while `tools/list` still succeeds | `--mcp-bridge` is running in offline mode waiting for Ensemble | Launch Ensemble; the bridge polls every 1 s, replays `initialize`, and emits `list_changed` notifications automatically. |
| Client still references `"ensemble"` instead of `"ensemble-ao3-typewriter"` | Manual old config file | Re-run **Install MCP Client Config** or rename the key to `ensemble-ao3-typewriter`. |
| `No project is currently open in Ensemble.` | Server is running on the main menu | Open or create a project in the Ensemble desktop window before calling project/chapter/lore tools. |

## Related Pages

- [Wiki Home](../../README.md)
- [Architecture Overview](../getting-started/architecture-overview.md)
- [AI Agent Operating Protocol](../agent-guide/README.md)
- [Skills System Overview](../skills/README.md)
- [Lore Graph Overview](../lore-graph/README.md)
- [Google Antigravity Integration](../agents/antigravity.md)
- [Third-Party Agent Integrations](../agents/third-party-integrations.md)
- [CLI Reference](../cli/README.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
