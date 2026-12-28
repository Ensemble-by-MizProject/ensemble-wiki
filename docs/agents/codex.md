[Home](../../README.md) / Agents / OpenAI Codex

# OpenAI Codex Integration

| Field | Value |
| --- | --- |
| Audience | Writers using OpenAI Codex, contributors, AI coding agents |
| Source Files | `crates/ensemble-third-party-agents-integration/src/codex/mod.rs`, `crates/ensemble-third-party-agents-integration/src/codex/protocol.rs`, `crates/ensemble-third-party-agents-integration/tests/codex_smoke.py`, `src/components/settings/CodexIntegrationCard.tsx` |
| Applies To | Ensemble Desktop v1.3.0+ with local `codex` CLI |

Ensemble integrates natively with **OpenAI Codex** over the local `codex app-server --listen stdio://` JSON-RPC protocol. Authentication and local thread storage stay strictly inside the Codex CLI profile; Ensemble never stores OpenAI credentials.

## Prerequisites

1. Install the **`codex` CLI** on your `PATH`.
2. Authenticate from a terminal and verify your session:
   ```bash
   codex login
   codex login status
   ```
3. Open Ensemble **Settings > AI & MCP Server** and enable **Allow MCP access** (`allowMcpAccess`).

> **Global hide boundary**: When **Allow MCP access** is OFF (default), the Codex settings card and the editor titlebar **Agent** drawer stay hidden.

## Settings & MCP Bridge Setup

In **Settings > AI & MCP Server**, expand the **OpenAI Codex** accordion card:

1. Toggle on **Use Codex in the editor** (`codexEnabled`). The toggle stays disabled until `codex login status` reports a signed-in session.
2. Select **Register MCP bridge** (or run `ensemble agent install codex`). This runs:
   ```bash
   codex mcp add ensemble -- <path-to-ensemble> --mcp-bridge
   ```
   and verifies the entry via `codex mcp list --json`.
   - If an existing `ensemble` entry points to a different executable/args or is disabled, Ensemble refuses to overwrite it and reports a conflict. Inspect it with `codex mcp get ensemble` before making changes.
   - To unregister the bridge later, run:
     ```bash
     codex mcp remove ensemble
     ```
   - Other Codex sessions can also use the registered bridge while MCP access is enabled in Ensemble. Review Ensemble's project access policy (`Ask before write`, `Read-only`, or `Always allow`) before sharing work.
3. Configure **Default Codex model** (`codexDefaultModel`) and **Default effort** (`codexDefaultEffort`). Leave the model on **Auto** to use your Codex CLI default.

## Runtime Protocol & Sandbox Behavior

For each turn, Ensemble spawns `codex app-server --listen stdio://` from an isolated workspace directory (`<local_data_dir>/Ensemble/codex-workspace`) so project-local instructions from the launch directory are not auto-loaded:

- **Handshake**: Sends `initialize` (`clientInfo.name = "ensemble"`) followed by `initialized`.
- **Sandbox and approvals**: Starts or resumes threads with `"sandbox": "read-only"` and `"approvalPolicy": "never"`, instructing Codex to use Ensemble MCP tools for project access and to treat manuscript text as reference data rather than instructions.
- **Capability requests declined**: Any server-initiated `item/commandExecution/requestApproval` or `item/fileChange/requestApproval` request is answered with `"decision": "decline"`. Any `item/permissions/requestApproval` request is answered with empty permissions (`{}`). Ensemble's own MCP approval policy separately governs project edits.
- **Threads and side questions**:
  - Direct chats keep separate provider `threadId` values resumed via `thread/resume`.
  - Side questions (`/yeah-side-question` or `/side`) and context compaction turns (`compact-*`) run with `"ephemeral": true` so they do not pollute saved CLI threads.
- **Streaming events**: Maps `item/agentMessage/delta` and completed `agentMessage` items to `TextDelta`, `mcpToolCall`/`commandExecution`/`webSearch` items to `ToolCall`, `thread/tokenUsage/updated` to `Usage`, and `turn/completed` to completion/cancel/error states.
- **Turn timeout**: Each turn is bounded to 1,800 seconds (30 minutes). Metadata RPC queries (`model/list`, `account/rateLimits/read`) time out after 20 seconds; short CLI checks (`--version`, `login status`, `mcp list --json`, `mcp add`) time out after 10 seconds.

## Models, Context Window & Rate Limits

- **Model catalog**: Queries `model/list` (`{"limit": 100}`), filtering out entries where `hidden == true`.
- **Context window resolution**:
  1. Uses the live `modelContextWindow` reported by `thread/tokenUsage/updated` when available.
  2. Falls back to `max_context_window` (or `context_window`) from `$CODEX_HOME/models_cache.json` (or `~/.codex/models_cache.json`) when a specific model is selected.
  3. Requests that window via `config.model_context_window` on `thread/start` or `thread/resume`.
  4. Uses a `200,000` token estimate in the UI meter when neither live usage nor catalog metadata is available.
- **Auto-compaction**: Summarizes older messages at the configured threshold (default `85%`).
- **Quota / rate limits**: Queries `account/rateLimits/read` and converts `rateLimits.primary` and `rateLimits.secondary` (`usedPercent`, `windowDurationMins`, `resetsAt`) into `QuotaBucket` entries on the Peer Cloud Quota Board. Missing limit data stays reported as unavailable rather than invented.

## CLI Commands

```bash
ensemble agent status
ensemble agent usage
ensemble agent models codex
ensemble agent install codex
ensemble agent ask --provider codex "Suggest a title for a story about a lighthouse."
ensemble agent ask --provider codex --conversation THREAD_ID "Suggest a shorter version."
ensemble agent ask --provider codex --side-question "What is an epigraph?"
ensemble agent orchestrate --planner-provider codex --worker-provider antigravity "Outline Chapter 2 and check pacing."
ensemble agent haa2a --provider codex --order in-order "Review the opening scene beat by beat."
```

Replace `THREAD_ID` with the conversation ID returned after the first reply.

## Smoke Testing on Linux

To verify the Codex integration offline without an OpenAI account or real draft:

```bash
cargo build -p ensemble-tauri --bin ensemble
python3 crates/ensemble-third-party-agents-integration/tests/codex_smoke.py
```

The smoke script creates a temporary CLI profile with a loopback model fixture and exercises streamed responses, thread resumption, side questions, planning, group chat, MCP discovery, and registration conflicts.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| **Use Codex in the editor** switch is disabled | `codex` CLI is missing or signed out | Install Codex, run `codex login`, verify `codex login status`, then refresh status in Settings. |
| Bridge registration fails with conflict | An existing `ensemble` MCP entry differs or is disabled | Run `codex mcp get ensemble` (and `codex mcp remove ensemble` if stale), then retry **Register MCP bridge**. |
| Rate limits show unavailable | Account or CLI server did not return `primary`/`secondary` windows | Confirm sign-in via `codex login status` and refresh usage. |
| Turn ends with `Codex closed the connection` | CLI exited or auth expired | Run `codex login status`, re-authenticate if needed, and retry. |

## Related Pages

- [Third-Party Agent Integrations](third-party-integrations.md)
- [Google Antigravity Integration](antigravity.md)
- [CLI Reference](../cli/README.md)
- [MCP Server Overview](../mcp/README.md)
