[Home](../../README.md) / Getting Started / Architecture Overview

# Architecture Overview

| Audience | Source Crates | Applies To |
| --- | --- | --- |
| Contributors, plugin authors, MCP integrators, AI agents | `ensemble-core`, `ensemble-html`, `ensemble-theme`, `ensemble-plugin-engine`, `ensemble-net`, `ensemble-account`, `ensemble-mcp`, `ensemble-to-ao3`, `ensemble-third-party-agents-integration`, `ensemble-tauri` | Ensemble v1.3.0 (Rust 2021, Tauri v2) |

Ensemble (`ao3-typewriter`) is a local-first desktop creative writing studio for Archive of Our Own (AO3) authors. The workspace splits pure, UI-agnostic Rust domain crates from the Tauri v2 desktop shell so file handling, AO3 sanitization, plugin sandboxing, networking, and the embedded MCP server never depend on frontend or WebView APIs.

## Workspace Crate Map (8 Crates)

```mermaid
flowchart TD
    UI["Web Frontend (React + TypeScript + ProseMirror + CodeMirror 6)"]
    Tauri["crates/ensemble-tauri (Tauri v2 Shell & CLI)"]
    Core["crates/ensemble-core (Projects, .ao3proj/.eff, Lore .grph, AppPaths, Local AI Readiness)"]
    Html["crates/ensemble-html (AO3 Whitelist, Sanitizer, HTML/CSS Linters, SpellChecker)"]
    Theme["crates/ensemble-theme (ThemeManager, AppSettings, Material You)"]
    Plugin["crates/ensemble-plugin-engine (#![forbid(unsafe_code)] .er Sandbox & VFS)"]
    Net["crates/ensemble-net (AO3 Client/Parser, ALTCHA, Skill Fetcher, Updater)"]
    Account["crates/ensemble-account (OAuth 2.0 + PKCE, Skill Sync Session)"]
    Mcp["crates/ensemble-mcp (rmcp Server, Local IPC, Opt-In HTTP, Bridge, llama.cpp)"]

    UI <-->|"Typed Tauri IPC"| Tauri
    Tauri --> Core
    Tauri --> Html
    Tauri --> Theme
    Tauri --> Plugin
    Tauri --> Net
    Tauri --> Account
    Tauri --> Mcp
    Mcp --> Core
    Mcp --> Html
    Theme --> Core
    Html --> Core
    Net --> Core
```

### ASCII Workspace Dependency View

```text
+-------------------------------------------------------------------+
|  Web Frontend (src/: React, TipTap/ProseMirror, CodeMirror 6)     |
+------------------------------+------------------------------------+
                               | Tauri v2 IPC (invoke / events)
+------------------------------v------------------------------------+
|  crates/ensemble-tauri (desktop shell, windowing, CLI commands)   |
+----+---------+---------+---------+----------+----------+----------+
     |         |         |         |          |          |
     v         v         v         v          v          v
+--------+ +-------+ +-------+ +--------+ +--------+ +------------+
|  html  | | theme | |plugin | |  net   | |account | |    mcp     |
|        | |       | |engine | |        | |        | |  (rmcp)    |
+---+----+ +---+---+ +---+---+ +---+----+ +---+----+ +-----+------+
    |          |         |         |          |            |
    +----------+---------+---------+----------+------------+
                                   |
                                   v
                +----------------------------------+
                |       crates/ensemble-core       |
                | (UI-agnostic models & storage)   |
                +----------------------------------+
```

### Responsibility by Crate

| Crate | Path | Core Responsibilities | Key Security / Isolation Property |
| --- | --- | --- | --- |
| `ensemble-core` | `crates/ensemble-core` | `Ao3Project`, `Chapter`, `ZstdArchive` (`.ao3proj` / `.eff`), `AesCipher`, `DiffUtil`, `LoreManager`, `LoreGraph` (`.grph` DSL), `AppPaths`, `fs_secure`, `prompt_guard`, `local_ai_readiness` | Pure Rust, zero UI dependency; enforces `is_exact_loopback_url` and private file/dir helpers |
| `ensemble-html` | `crates/ensemble-html` | `Ao3TagWhitelist`, `Ao3HtmlSanitizer`, `HtmlLinter`, `CssLinter`, `HtmlFormatter`, `Ao3HtmlExporter`, `SpellChecker` | Strips disallowed tags/attributes before save or export |
| `ensemble-theme` | `crates/ensemble-theme` | `ThemeManager`, `AppTheme`, `SkinFlavor`, `AppSettings`, wallpaper dominant-color extraction, built-in color/tint/texture/density customization | Saves `settings.json` via `write_private_file`; built-in customization only (`.etd` retired); MCP disabled by default (`mcp_enabled: false`) |
| `ensemble-plugin-engine` | `crates/ensemble-plugin-engine` | Lexer, parser, AST `ScriptEvaluator`, `ResourceGuard`, `PluginPermissions`, `PluginScanner`, `PluginVfsStore`, behavioral audit | `#![forbid(unsafe_code)]`; caps at 8 MB RAM, 150,000 AST steps, 250 ms/call, recursion depth 64, 5 MB disk |
| `ensemble-net` | `crates/ensemble-net` | `Ao3Client`, `Ao3Parser`, `Ao3Session`, `altcha`, `wrangling`, `skill_fetcher`, `marketplace_comments`, `updater` | Enforces HTTPS and sealed-release verification on remote skill bundles |
| `ensemble-account` | `crates/ensemble-account` | `MizProjectAccountClient`, OAuth 2.0 + PKCE (`LoopbackOAuthListener`), RFC 7009 revocation, device session checks, `StoredAccountSession`, skill sync | Rejects plain HTTP except explicitly allowed loopback dev URLs; unconditional local wipe on sign-out; private session storage |
| `ensemble-mcp` | `crates/ensemble-mcp` | Embedded `rmcp` v3.13 server (36 tools, 9 static resources, 13 bundled skills, 1 template), `McpSecurityManager`, `ApprovalBroker`, `McpAuditLog`, `McpBridge`, `McpAgentInstaller`, `skill_security`, `llama` connector | Zero TCP ports by default (Local OS IPC only); `AskBeforeWrite` human approval gate |
| `ensemble-third-party-agents-integration` | `crates/ensemble-third-party-agents-integration` | `CloudAgentProvider`, `CloudAgentRegistry`, `PeerQuotaBoard`, `QuotaAwareOrchestrator`, `antigravity/` (`agy` CLI + plugin/MCP/skills installer), `codex/` (`codex app-server` stdio JSON-RPC + MCP bridge registration) | `#![forbid(unsafe_code)]`; pure Rust with zero `tauri` dependency; cloud-only quota board (local `llama.cpp` stays standalone); gated behind `allowMcpAccess` |
| `ensemble-tauri` | `crates/ensemble-tauri` | Desktop window shell (`decorations: false`), typed `#[tauri::command]` handlers, CLI subcommands (`llama`, `plugin`, `skill`, `agent`, `--mcp-bridge`, `--mcp-status`) | Keeps `tauri` isolated from all pure-Rust library crates |

## Tauri v2 Shell and Decoupled Core

The desktop binary enters through a thin `crates/ensemble-tauri/src/main.rs` wrapper that calls `ensemble_tauri_lib::run()` (and attaches the parent console on Windows when CLI arguments are present). All business logic stays inside the 7 library crates:

- **Main desktop app**: Hosts the React + TypeScript UI over typed Tauri IPC commands, keeping `Rich Text` (ProseMirror/TipTap), `Raw HTML` (CodeMirror 6), and `Work Skin CSS` (CodeMirror 6) synchronized with `Ao3Project`.
- **CLI entrypoints**: The same executable serves `--mcp-bridge` (stdio-to-IPC relay), `--mcp-status` (diagnostic probe), `ensemble llama` (one-shot loopback `llama.cpp` client), `ensemble agent` (status, usage, models, install, ask, orchestrate), and separated `ensemble plugin` / `ensemble skill` installers (behind `flag_cli_plugin_installer`).
- **Decoupled reuse**: Tests and headless tools can depend directly on `ensemble-core`, `ensemble-html`, `ensemble-plugin-engine`, or `ensemble-mcp` without booting WebKit/WebView2.

## Cross-Platform Directories (`AppPaths`)

`ensemble_core::AppPaths` resolves OS-native directories and creates private directories via `ensure_private_dir`. Override variables let isolated tests or portable setups redirect storage cleanly.

| Item | Linux | Windows | macOS | Environment Override |
| --- | --- | --- | --- | --- |
| App data dir | `~/.local/share/Ensemble` | `%LOCALAPPDATA%\Ensemble` | `~/Library/Application Support/Ensemble` | `ENSEMBLE_DATA_DIR` |
| App config dir | `~/.config/Ensemble` | `%APPDATA%\Ensemble` | `~/Library/Application Support/Ensemble` | `ENSEMBLE_CONFIG_DIR` |
| `settings.json` | `<config>/settings.json` | `<config>\settings.json` | `<config>/settings.json` | `ENSEMBLE_CONFIG_DIR` |
| `mcp.json` discovery | `<config>/mcp.json` | `<config>\mcp.json` | `<config>/mcp.json` | `ENSEMBLE_MCP_CONFIG_DIR` |
| `mcp_activity.log` | `<data>/mcp_activity.log` | `<data>\mcp_activity.log` | `<data>/mcp_activity.log` | `ENSEMBLE_MCP_CONFIG_DIR` |
| Local skills root | `~/.config/Ensemble/skills` | `<config>\skills` | `<config>/skills` | `ENSEMBLE_MCP_CONFIG_DIR` |
| Session file | `<data>/session.json` | `<data>\session.json` | `<data>/session.json` | `ENSEMBLE_DATA_DIR` |
| Autosave dir | `<data>/autosave` | `<data>\autosave` | `<data>/autosave` | `ENSEMBLE_DATA_DIR` |
| Plugins dir | `<data>/plugins` | `<data>\plugins` | `<data>/plugins` | `ENSEMBLE_DATA_DIR` |
| Plugin store dir | `<data>/plugin_store` | `<data>\plugin_store` | `<data>/plugin_store` | `ENSEMBLE_DATA_DIR` |
| Debug log | `~/.local/share/ensemble-debug.log` | `%LOCALAPPDATA%\ensemble-debug.log` | `~/Library/Application Support/ensemble-debug.log` | None |
| Default IPC socket/pipe | `$XDG_RUNTIME_DIR/ensemble/mcp.sock` (fallback `<config>/mcp.sock`) | `\\.\pipe\ensemble-mcp-<username>` | `$XDG_RUNTIME_DIR/ensemble/mcp.sock` (fallback `<config>/mcp.sock`) | `ENSEMBLE_MCP_IPC_PATH`, `ENSEMBLE_MCP_CONFIG_DIR` |

> **Note on `McpAgentInstaller::local_skills_root()`**: If `ENSEMBLE_MCP_CONFIG_DIR` is unset, `McpAgentInstaller` prefers `$HOME/.config/Ensemble/skills` before falling back to `AppPaths::app_config_dir()/skills`.

## Security Boundaries at a Glance

| Boundary | Default State | Enforcement Mechanism |
| --- | --- | --- |
| MCP server exposure | Disabled on first launch (`mcp_enabled: false`) | User must acknowledge warning modal and enable MCP; primary transport is user-private Local OS IPC (`0600` Unix socket + peer UID check, or Windows named pipe with owner-only DACL and `reject_remote_clients(true)`). |
| Opt-in Streamable HTTP | Disabled (`http_enabled: false`) | Loopback `127.0.0.1` only, 256-bit random Bearer token verified in constant time (`subtle::ConstantTimeEq`), strict Origin and Host header allowlist. |
| MCP writes | `AskBeforeWrite` | Read tools run directly; every mutating tool pauses for explicit human approval (`Deny`, `AllowOnce`, `AllowToolFor10Minutes`, `AllowSession`) and takes auto-snapshots when enabled. |
| Untrusted content | Tagged in tool JSON | Chapter HTML/titles, Work Skin CSS, lore data, and agentic notes return `contentTrust` labels (`untrusted_manuscript_data` or `untrusted_project_data`). `prompt_guard` flags injection phrases and hidden Unicode bidirectional controls. |
| `.er` plugins | Sandboxed AST | `#![forbid(unsafe_code)]`, `ResourceGuard` CPU/RAM/recursion caps, HTTPS domain quarantine, static + behavioral audits. |
| Bundled and community skills | Static scan + revocation cache | Markdown-only guidance (`SKILL.md`, max 256 KB), symlink rejection, static security validation, revocation list matching by SHA-256 / commit / repo / owner. |
| Local `llama.cpp` connector | Opt-in, read-only | Strictly validated loopback URL (`localhost` or `127.0.0.1`), redirects disabled, `--include-project` limited to `{ title, chapterCount, totalWordCount }`, cannot edit projects. |

## Common Errors and Recovery

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `mcp.json` or `mcp.sock` not found in expected directory | `ENSEMBLE_CONFIG_DIR` or `ENSEMBLE_MCP_CONFIG_DIR` is set in one shell but not another | Unset conflicting overrides or pass the same `ENSEMBLE_MCP_CONFIG_DIR` to both Ensemble and your MCP client. |
| `ensemble plugin install` exits with code `2` | `flag_cli_plugin_installer` is off | Open Ensemble Settings, navigate to Flags, acknowledge the experimental warning, and enable CLI Plugin & Skill Installer. |
| `ask_llama` rejects URL with loopback error | URL uses `0.0.0.0`, `127.0.0.2`, `127.1`, or a remote hostname | Use exact `http://127.0.0.1:<port>/v1` or `http://localhost:<port>/v1` without query strings or fragments. |
| IPC connection fails on Linux after crash | Stale socket or different `XDG_RUNTIME_DIR` | Run `ensemble --mcp-status` to inspect the active `ipcPath`, or restart Ensemble to rebind and rewrite `mcp.json`. |

## Related Pages

- [Wiki Home](../../README.md)
- [MCP Server Overview](../mcp/README.md)
- [MCP Transports and Security](../mcp/transports-and-security.md)
- [AI Agent Operating Protocol](../agent-guide/README.md)
- [Plugin System Overview](../plugins/README.md)
- [Skills System Overview](../skills/README.md)
- [Lore Graph Overview](../lore-graph/README.md)
- [`.ao3proj` and `.eff` Format Specification](../formats/ao3proj-and-eff-spec.md)
- [Appearance, Textures & Live Preview](../customization/appearance-and-textures.md)
- [CLI Reference](../cli/README.md)
- [Third-Party Agent Integrations](../agents/third-party-integrations.md)
- [Google Antigravity Integration](../agents/antigravity.md)
- [OpenAI Codex Integration](../agents/codex.md)
- [Auth, RFC 7009 & Device Sessions](../security/auth-and-sessions.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
