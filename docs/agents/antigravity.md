[Home](../../README.md) / Agents / Google Antigravity

# Google Antigravity Integration

| Field | Value |
| --- | --- |
| Audience | Writers using Google Antigravity, contributors, AI coding agents |
| Source Files | `crates/ensemble-third-party-agents-integration/src/antigravity/`, `crates/ensemble-third-party-agents-integration/src/haa2a.rs`, `crates/ensemble-core/src/agent_chats.rs`, `crates/ensemble-tauri/src/commands/agents.rs`, `src/components/settings/AntigravityIntegrationCard.tsx`, `src/components/editor/AgentModelPicker.tsx`, `src/components/editor/AgentChatDrawer.tsx` |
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
3. Writes plugin-scoped `mcp_config.json` inside `~/.gemini/config/plugins/ensemble/` and prunes stale global `"ensemble"` / `"ensemble-ao3-typewriter"` entries from `~/.gemini/antigravity/mcp_config.json` and `~/.gemini/config/mcp_config.json` (preserving all other MCP servers) so Antigravity never mounts duplicate servers.
4. Runs `agy plugin validate <dir> --json` and `agy plugin enable ensemble` so Antigravity picks up updates immediately.

## Settings Card (Collapsible Provider Accordion)

In **Settings > AI & MCP Server**, the **Google Antigravity Integration** card renders as a collapsible `<details>` accordion (collapsed by default) so future cloud providers such as Codex/Astra stack cleanly underneath. Its summary header displays compact status badges:

- **Enabled state**: `On` or `Off`
- **CLI version**: `agy <version>` when detected
- **Auth state**: `Signed in` or `Signed out`
- **Lowest quota bucket**: `<percent>%` when quota data is available

Inside the expanded card, **Default Model & Effort** uses the grouped `AgentModelPicker` menu (family rows with expandable `Extra High`, `High`, `Medium`, and `Low` tiers plus `View Usage >`), replacing the separate effort dropdown.

## Execution Modes

| Mode | Flag Behavior | Use Case |
| --- | --- | --- |
| **Safe Mode (Default)** | Passes `--sandbox` alongside Ensemble MCP rules (`safe-mode`; legacy `"safe-studio"` still accepted on read) | Chapter drafting, continuity checks, pacing notes, safe read/review sessions |
| **Full Power (Browser Access)** | Enables browser verification and full tools (`full-power`) | Live fandom research, AO3/web checks, interactive preview tasks |

**Chromium requirement for Full Power**: If no Chromium-based browser (`chromium`, `google-chrome`, `brave`, `microsoft-edge`, `vivaldi`) is detected and no override path is saved in `antigravityChromiumPath`, Ensemble displays a setup warning explaining how to configure the browser path before using browser automation.

## In-Editor Agent Chat Drawer

Once **Enable Antigravity Inside Ensemble** is toggled ON (requires `allowMcpAccess` + `agy` installed), an **Agent** button appears in the editor titlebar and opens the **Agent Chat** drawer:

- **Codex-style decluttered header & Chats History view**: Single-row slim header displays the human-readable chat title (double-click to rename), History toggle (`history` / `arrow_back`), New Chat (`edit_square`), and `...` actions menu (Rename, Fork, Agent Stats, Cloud Quota, **Copy chat ID** tucked away for agent referencing, Link chats, Clear messages). The History view lists threads with relative timestamps, mode/fork badges, inline rename, fork, link context, copy ID, and delete.
- **One-time agent auto-titling & user lock**: Agents can set a concise 3 to 6 word title once per chat via leading `TITLE: <title>` or MCP `set_agent_chat_title`. Author renames lock the title permanently against agent changes. Forking copies messages into a fresh `chat-xxxx` thread (`forkedFrom`) with clean stats and session state.
- **Safe Markdown rendering**: Assistant replies, live streaming output, and side answers render headings, bold/italic/strikethrough, lists, blockquotes, horizontal rules, fenced code blocks, and `http(s)` links as pure React elements (zero `dangerouslySetInnerHTML`). `file://` and other non-web schemes render as inert code references.
- **Bottom composer card**: Houses the compact mode tabs (`Chat | Orchestrate | HAA2A`), upward-opening borderless `AgentModelPicker`, single primary Send button, and `+` actions menu containing slash commands, Safe Mode toggle, MCP policy link, and Link chats. Orchestrate and HAA2A configuration panels stay collapsed into one summary pill above the feed until expanded.
- **MCP-governed chapter access**: The manual `Attach chapter` checkbox is replaced with a clickable **`MCP: <policy>`** pill (`Ask before write`, `Read-only`, or `Always allow`). Agents read chapters via `list_chapters` / `get_chapter` and propose changes through Ensemble MCP write tools so global approval rules govern edits.
- **Peer Cloud Quota pill**: Opens the live cloud-only quota popover (local `llama.cpp` stays standalone).
- **Slash commands (`/` menu)**: Type `/` (or click **`/ Commands`**) in the single-send composer to invoke:
  - `/plan <goal>`: Runs verified 3-stage planning, execution, and review (uses the selected Executor model in HAA2A).
  - `/follow-up <topic>` (alias `/grill-me`): Interviews the author with 2 to 4 concise numbered clarifying questions before drafting or editing.
  - `/yeah-side-question <prompt>` (alias `/side`): Opens a concurrent side answer card without polluting the main chat thread.
- **Orchestrate tab (3-stage verified flow)**: Agent A plans (with acceptance criteria) -> Agent B executes -> Agent A **must review Agent B's output** (`VERDICT: APPROVED` or `VERDICT: REVISE`, looping up to `max_review_rounds`, `1..=3`). If Agent A still requests revisions on the final round, the step is flagged `NEEDS REVIEW`.
- **HAA2A tab (Human and Agent to Agent)**: Group chat room where the author and multiple named agents converse together. Supports **`In Order`** (sequential rolling transcript) or **`All at Once`** (concurrent fan-out via `tokio::task::JoinSet`), `@alias` targeting, an editable participant roster, and `/plan` to delegate execution to a low-cost model (such as `gemini-helium-low`) with mandatory Lead verification.
- **Copy, Insert, and Cancel**: Copy or insert any assistant message into the editor, or cleanly abort an in-flight `agy` subprocess.

## Verified `agy` CLI Invocation Notes

Contributors modifying `src/antigravity/cli.rs` or `parser.rs` should preserve these verified `agy v1.6.1+` details:

- **Prompt flag format**: Always pass `--output-format=stream-json` **before** `-p=<prompt>` using `=`. Passing `-p --output-format stream-json <prompt>` fails because `-p` consumes `--output-format` as the prompt string.
- **Embedded effort suffix**: When `--model` already ends in `-low`, `-medium`, `-high`, or `-xhigh` (for example `gemini-helium-low`), omit `--effort=`. Passing both causes `agy` to return a conflict error.
- **NDJSON stream events**: `event: "init"` (`conversation_id`, `init.model`), `event: "step_update"` (`step_type: "agent_response"`, `text_delta`, `usage`), and `event: "result"` (`conversation_id`, `status`, `response`, `duration_seconds`, `usage`).
- **Quota JSON**: `agy usage --json` returns `status: "SUCCESS"` and `command.data.groups[].buckets[]` containing `remaining_fraction`, `reset_time`, `window`, and `name`.

## CLI Commands

```bash
ensemble agent status
ensemble agent usage
ensemble agent models
ensemble agent chats --project <PROJECT_KEY>
ensemble agent install --provider antigravity
ensemble agent ask --model gemini-helium-low --mode safe-mode --side-question "Reply with exactly OK"
ensemble agent orchestrate --max-review-rounds 2 "Audit chapter 3 timeline consistency"
ensemble agent haa2a --order in-order --execute-with gemini-helium-low "Outline chapter 4 stakes"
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
