[Home](../../README.md) / Agents / Google Antigravity

# Google Antigravity Integration

| Field | Value |
| --- | --- |
| Audience | Writers using Google Antigravity, contributors, AI coding agents |
| Source Files | `crates/ensemble-third-party-agents-integration/src/antigravity/`, `crates/ensemble-tauri/src/commands/agents.rs`, `src/components/settings/AntigravityIntegrationCard.tsx`, `src/components/editor/AgentChatDrawer.tsx` |
| Applies To | Ensemble Desktop v1.3.0+ with local `agy` CLI |

Ensemble integrates natively with **Google Antigravity** by talking directly to your locally installed `agy` CLI. No API keys are stored inside Ensemble, and authentication stays inside the `agy` CLI session.

## Prerequisites

1. Install the **`agy` CLI** locally on your machine (for example `/usr/bin/agy`).
2. Authenticate once from your terminal:
   ```bash
   agy login
   ```
3. Open Ensemble **Settings > AI & MCP Server** and enable **Allow MCP access** (master switch).

> **Purist global hide**: When **Allow MCP access** (`allowMcpAccess`) is OFF (default), **all** AI surfaces stay hidden: the Antigravity card, local `llama.cpp` controls, and the editor titlebar **Agent** button and drawer.

## One-Click Native Setup (`Connect & Sync Plugin`)

Clicking **Connect & Sync Plugin** in Settings (or running `ensemble agent install --provider antigravity`) performs four deterministic steps:

1. Writes the up-to-date Ensemble plugin bundle into `~/.gemini/config/plugins/ensemble/` (including `plugin.json`, `README.md`, `rules/AGENTS.md`, and `mcp_config.json`).
2. Syncs all **14 bundled core skills** plus any **enabled community skills** into the plugin's `skills/` directory.
3. Registers Ensemble's stdio IPC bridge with Antigravity (`agy mcp add ensemble-ao3-typewriter <ensemble-bin> -- --mcp-bridge`).
4. Runs `agy plugin validate <dir> --json` and `agy plugin enable ensemble` so Antigravity picks up updates immediately.

## Execution Modes

| Mode | Flag Behavior | Use Case |
| --- | --- | --- |
| **Safe Studio (Default)** | Passes `--sandbox` alongside Ensemble MCP rules | Chapter drafting, continuity checks, pacing notes, safe read/review sessions |
| **Full Power (Browser Access)** | Enables browser verification and full tools | Live fandom research, AO3/web checks, interactive preview tasks |

**Chromium requirement for Full Power**: If no Chromium-based browser (`chromium`, `google-chrome`, `brave`, `microsoft-edge`, `vivaldi`) is detected and no override path is saved in `antigravityChromiumPath`, Ensemble displays a setup warning explaining how to configure the browser path before using browser automation.

## In-Editor Agent Chat Drawer

Once **Enable Antigravity Inside Ensemble** is toggled ON (requires `allowMcpAccess` + `agy` installed), an **Agent** button appears in the editor titlebar:

- **Per-project multi-turn chat**: Messages persist per project and resume via `--conversation=<id>`.
- **Attach chapter toggle**: Explicitly opts in to sending the active chapter HTML as context (OFF by default).
- **Copy and Insert**: Copy any assistant response or insert it directly into the active editor selection (or append formatted paragraphs when no selection is active).
- **Peer Cloud Quota pill**: Opens the live cloud-only quota popover (local `llama.cpp` stays standalone).
- **Ephemeral `/yeah-side-question`**: Prefix a message with `/yeah-side-question <prompt>` (or press **Side Q**) to open a concurrent side answer card without polluting the main chat thread.
- **Orchestrate tab**: Choose a **Planner** and **Worker** model for quota-aware two-stage runs with automatic fallback when a quota bucket hits 0%.
- **Cancel**: Cleanly aborts an in-flight `agy` subprocess.

## Verified `agy` CLI Invocation Notes

Contributors modifying `src/antigravity/cli.rs` or `parser.rs` should preserve these verified `agy v1.6.1+` details:

- **Prompt flag format**: Always pass `--output-format=stream-json` **before** `-p=<prompt>` using `=`. Passing `-p --output-format stream-json <prompt>` fails because `-p` consumes `--output-format` as the prompt string.
- **NDJSON stream events**: `event: "init"` (`conversation_id`, `init.model`), `event: "step_update"` (`step_type: "agent_response"`, `text_delta`, `usage`), and `event: "result"` (`conversation_id`, `status`, `response`, `duration_seconds`, `usage`).
- **Quota JSON**: `agy usage --json` returns `status: "SUCCESS"` and `command.data.groups[].buckets[]` containing `remaining_fraction`, `reset_time`, `window`, and `name`.

## CLI Commands

```bash
ensemble agent status
ensemble agent usage
ensemble agent models
ensemble agent install --provider antigravity
ensemble agent ask --model gemini-helium-low --side-question "Reply with exactly OK"
ensemble agent orchestrate "Audit chapter 3 timeline consistency"
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Enable toggle disabled in Settings | `agy` binary not found in `PATH` | Install the `agy` CLI and click **Refresh Status**. |
| Quota says unavailable | CLI session not signed in or token expired | Run `agy login` in a terminal, then click **Refresh Quota**. |
| Browser warning in Full Power mode | No Chromium binary found | Install Chromium/Chrome/Brave or set **Chromium Browser Path** in Settings > AI & MCP Server. |
| Agent button missing from titlebar | `allowMcpAccess` or `antigravityEnabled` is off | Enable both in **Settings > AI & MCP Server**. |

## Related Pages

- [Third-Party Agent Integrations](third-party-integrations.md)
- [CLI Reference](../cli/README.md)
- [MCP Server Overview](../mcp/README.md)
- [Skills System Overview](../skills/README.md)
