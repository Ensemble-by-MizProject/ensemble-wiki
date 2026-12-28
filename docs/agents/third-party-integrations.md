[Home](../../README.md) / Agents / Third-Party Integrations

# Third-Party Agent Integrations (`ensemble-third-party-agents-integration`)

| Field | Value |
| --- | --- |
| Audience | Rust contributors, AI harness maintainers (Antigravity, OpenAI Codex, future providers) |
| Source Crate | `crates/ensemble-third-party-agents-integration/` |
| Applies To | Ensemble Desktop v1.3.0+ (`#![forbid(unsafe_code)]`, pure Rust, zero `tauri` dep) |

`ensemble-third-party-agents-integration` is a pure Rust workspace crate that hosts native CLI-backed cloud agent integrations outside the Tauri shell. Each provider owns its own subdirectory under `src/` (currently `antigravity/` and `codex/`), making it straightforward to add future agents without touching the core orchestrator, UI drawer, or MCP server.

## Crate Layout

```text
crates/ensemble-third-party-agents-integration/
  Cargo.toml                 # Pure Rust, zero tauri dependency
  README.md                  # Provider addition checklist
  src/
    lib.rs                   # #![forbid(unsafe_code)] public re-exports
    error.rs                 # Typed AgentIntegrationError (thiserror)
    types.rs                 # Provider status, models, quota buckets, messages, stream events
    traits.rs                # CloudAgentProvider async trait
    browser_check.rs         # Chromium detection & Full Power guidance
    registry.rs              # CloudAgentRegistry & PeerQuotaBoard (cloud-only)
    orchestrator.rs          # 3-stage verified Planner -> Executor -> Review runner
    haa2a.rs                 # Human and Agent to Agent room runner (In Order / All at Once / Plan & Execute)
    prompt.rs                # Shared manuscript and MCP context builder
    codex/                   # OpenAI Codex native provider (codex app-server stdio JSON-RPC)
      mod.rs                 # CodexProvider impl, MCP bridge registration, context/usage helpers
      protocol.rs            # stdio app-server lifecycle, turn streaming, read-only sandbox
    antigravity/             # Google Antigravity native provider (agy CLI)
      mod.rs                 # AntigravityProvider impl
      cli.rs                 # Safe argv builder & subprocess streaming
      parser.rs              # NDJSON stream-json, models, and usage --json parsers
      installer.rs           # Native plugin, MCP registration, and skills sync
  tests/
    integration_tests.rs     # Offline parser, argv, browser, installer, and quota tests
    codex_smoke.py           # Offline Linux smoke test for Codex app-server + MCP bridge
```

## Core Abstractions

### `CloudAgentProvider` Trait (`src/traits.rs`)

Every third-party cloud agent implements one uniform async interface:

| Method | Responsibility |
| --- | --- |
| `provider_id(&self) -> &'static str` | Stable lowercase ID (for example `"antigravity"`, `"codex"`) |
| `display_name(&self) -> &'static str` | Human-readable label shown in Settings and the Agent drawer |
| `is_cloud_provider(&self) -> bool` | Always `true` for peer quota board participants |
| `probe_status(&self, chromium_override: Option<&str>)` | Checks CLI binary, version, auth state, installed integration, synced skills, and Chromium availability |
| `list_models(&self)` | Returns `Vec<AgentModelInfo>` including `is_orchestrator` flags |
| `get_usage(&self)` | Returns `AgentUsageReport` with grouped quota buckets and remaining percentages |
| `install_integration(&self, ...)` | Installs native harness config, registers Ensemble MCP, and syncs bundled + enabled community skills |
| `run_turn(&self, req, on_event)` | Streams `AgentStreamEvent` deltas (supports normal chat, `--conversation` resume, and ephemeral side questions) |
| `cancel_turn(&self, turn_id)` | Terminates an in-flight turn process cleanly |

### `CloudAgentRegistry` and `PeerQuotaBoard` (`src/registry.rs`)

- Holds registered `Arc<dyn CloudAgentProvider>` instances inside `AppState`.
- Builds a **Peer Cloud Quota Board** summarizing each cloud provider's lowest remaining percentage, bucket details, and status summary.
- **Cloud-only boundary**: Local `llama.cpp` inference stays completely standalone and never registers into `CloudAgentRegistry` or `PeerQuotaBoard`.

### `QuotaAwareOrchestrator` (`src/orchestrator.rs`)

Coordinates 3-stage verified **Planner (Agent A) -> Executor (Agent B) -> Review (Agent A)** runs across any combination of registered cloud providers:

1. Queries `PeerQuotaBoard` before launching work and emits a `phase` event reporting live remaining quota.
2. Calls **Agent A (Planner)** to produce a structured step plan with acceptance criteria.
3. Checks whether **Agent B (Executor)** has remaining quota (`> 0%`). If exhausted, automatically falls back to the highest-remaining available cloud peer and records the switch in `orchestrator_trace`.
4. Executes **Agent B** with the plan attached and emits a `StepMessage` event.
5. When `require_planner_review` is enabled (default), calls **Agent A** to audit Agent B's output and parse `VERDICT: APPROVED` vs `VERDICT: REVISE`. If revision is requested, loops up to `max_review_rounds` (clamped `1..=3`). If still not approved on the final round, emits `needs-human-review`.

### HAA2A Group Chat (`src/haa2a.rs`)

Supports **Human and Agent to Agent** rooms with multiple named participants:

- **`resolve_target_participants`**: Routes `@alias` mentions to targeted agents, or includes all enabled participants when no alias is mentioned.
- **`run_haa2a_discussion`**: Supports `Haa2aTurnOrder::InOrder` (sequential rolling transcript where each agent reads prior replies) and `Haa2aTurnOrder::AllAtOnce` (concurrent fan-out via `tokio::task::JoinSet`).
- **`run_haa2a_plan_and_execute`**: Feeds room discussion directly into `run_orchestrated_turn`, pairing a Lead reviewer with a lower-cost executor model (for example `gemini-helium-low`) for verified execution.

### Shared Multi-Conversation Store (`ensemble-core/src/agent_chats.rs`)

Persists per-project threads under `<AppConfig>/agent_chats/<project_hash_24>/index.json` and `<chat_id>.json` using private file permissions and strict `chat_id` validation (`[a-z0-9_-]{3,48}`):

- Migrates legacy single-file threads automatically to `chat-legacy01`.
- Records per-agent `AgentParticipantStats` (`turns_completed`, `total_tokens`, `total_duration_seconds`, `avg_duration_seconds`, `reviews_approved`, `revisions_requested`, `errors`, `last_status`).
- Exposed to other agents as read-only MCP tools `list_agent_chats` and `read_agent_chat`.

### `browser_check.rs`

Inspects whether a Chromium-based browser (`chromium`, `chromium-browser`, `google-chrome`, `brave`, `microsoft-edge`, `vivaldi`, or an explicit user override path) is available on the host. When missing in **Full Power** mode, providers emit structured setup guidance instead of failing silently.

## Registered Providers

| Provider ID | Directory | Transport | Default Isolation |
| --- | --- | --- | --- |
| `antigravity` | `src/antigravity/` | `agy --output-format=stream-json` | `--sandbox` in Safe Mode; optional Chromium Full Power |
| `codex` | `src/codex/` | `codex app-server --listen stdio://` | `sandbox: "read-only"`, `approvalPolicy: "never"`, all approval requests declined |

Both providers are registered inside `CloudAgentRegistry::with_defaults()`.

## How to Add a New Provider

1. Create `src/<provider>/` with `mod.rs` (and transport/parser/installer modules as needed).
2. Implement `CloudAgentProvider` for your provider struct.
3. Export `pub mod <provider>;` in `src/lib.rs` (keeping `#![forbid(unsafe_code)]` and zero `.unwrap()`/`.expect()` in production paths).
4. Register `Arc::new(YourProvider::default())` inside `CloudAgentRegistry::with_defaults()` in `src/registry.rs`.
5. Add offline fixture tests in `tests/` covering protocol/CLI parsing, sandbox boundaries, and quota handling.
6. Update Settings and `AgentChatDrawer` provider selectors to surface the new provider alongside Antigravity and Codex (all gated behind `allowMcpAccess`).

## Related Pages

- [Google Antigravity Integration](antigravity.md)
- [OpenAI Codex Integration](codex.md)
- [Architecture Overview](../getting-started/architecture-overview.md)
- [CLI Reference](../cli/README.md)
- [Local AI and llama.cpp](../mcp/local-ai-and-llama-cpp.md)
