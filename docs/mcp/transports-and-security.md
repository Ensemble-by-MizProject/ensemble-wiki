[Home](../../README.md) / [MCP](README.md) / Transports and Security

# MCP Transports and Security

| Audience | Source Crates | Applies To |
| --- | --- | --- |
| Security reviewers, MCP integrators, desktop authors, AI agents | `ensemble-mcp` (`src/security.rs`, `src/bridge.rs`, `src/transport/ipc.rs`, `src/transport/http.rs`, `src/server.rs`) | Ensemble v1.3.0 |

Ensemble enforces defense-in-depth across every MCP transport, write request, approval grant, and audit record. By default on first launch, MCP access is disabled until the author acknowledges the warning modal in **Settings > AI & MCP Server**.

## Transport Comparison

| Property | Primary: Local OS IPC (`--mcp-bridge`) | Opt-In: Streamable HTTP (`/mcp`) |
| --- | --- | --- |
| Default state | Enabled when MCP is turned on | Disabled (`http_enabled: false`) |
| Exposed TCP ports | **Zero** | 1 loopback port (`127.0.0.1`, starts at `26303`) |
| Endpoint (Unix / Linux / macOS) | `$XDG_RUNTIME_DIR/ensemble/mcp.sock` (fallback `<config>/mcp.sock`) | `http://127.0.0.1:<port>/mcp` |
| Endpoint (Windows) | `\\.\pipe\ensemble-mcp-<username>` | `http://127.0.0.1:<port>/mcp` |
| Auth / peer verification | Unix: `0600` socket + `SO_PEERCRED` / `getpeereid` same-UID check. Windows: owner-only DACL + `reject_remote_clients(true)`. | 256-bit (64 hex chars) `OsRng` Bearer token compared via `subtle::ConstantTimeEq` |
| Origin / Host validation | Not applicable (OS IPC) | `enforce_origin_validation()`, `allowed_hosts`: `127.0.0.1:<port>`, `localhost:<port>`, `127.0.0.1`, `localhost` |
| Session label | `"local-ipc"` | `"streamable-http"` |

### Local OS IPC Details (`transport/ipc.rs`)

- **Override precedence** for `default_ipc_path()`:
  1. `ENSEMBLE_MCP_IPC_PATH` (exact path override).
  2. `ENSEMBLE_MCP_CONFIG_DIR`:
     - Unix: `<dir>/mcp.sock`.
     - Windows: `\\.\pipe\ensemble-mcp-<first-16-hex-of-sha256(dir)>`.
  3. OS default:
     - Unix: `$XDG_RUNTIME_DIR/ensemble/mcp.sock` if `XDG_RUNTIME_DIR` exists, otherwise `AppPaths::app_config_dir()/mcp.sock`.
     - Windows: `\\.\pipe\ensemble-mcp-<sanitized-username>` (`USERNAME` or `USER`, fallback `"default"`).
- **Unix hardening**: Parent directory prepared with `ensure_secure_dir`, stale socket removed before bind, permissions set to `0o600`, and every accepted connection checked with `verify_peer_same_uid()` (`SO_PEERCRED` on Linux, `getpeereid` on other Unix platforms). Mismatched UIDs are dropped immediately.
- **Windows hardening**: Named pipe created with `OwnerOnlySecurityDescriptor`, `reject_remote_clients(true)`, and `first_pipe_instance(true)` on the initial instance. Client connections retry `ERROR_PIPE_BUSY` (`231`) up to 40 times at 25 ms intervals.

### Opt-In Streamable HTTP Details (`transport/http.rs`)

- **Port binding**: `bind_loopback_http` always binds strictly to `127.0.0.1`. It tries `base..=base+20` (where `base` is `preferred_port` or `DEFAULT_MCP_PORT = 26303`), then falls back to OS ephemeral port `0`.
- **Bearer authentication**: Axum middleware strips `"Bearer "` from the `Authorization` header and verifies against the active 256-bit token in constant time (`verify_bearer_token`). Missing or invalid tokens return HTTP `401 Unauthorized` and log an `auth_rejected` audit event.
- **Token rotation**: `McpServer::rotate_http_token()` cancels the active HTTP listener, waits 25 ms, generates a fresh 256-bit token, rebinds, updates `mcp.json` (`0600`), and records `http_token_rotated`.

## Security Config and Access Modes

> **App default vs struct default**: `AppSettings::default()` (used on first launch) sets `mcp_enabled: false`, `allow_mcp_access: false`, and `mcp_warning_acknowledged: false`. Inside `ensemble-mcp`, `McpSecurityConfig::default()` initializes `allow_mcp_access: true`, `access_mode: AskBeforeWrite`, `allow_disk_reload: false`, `require_chapter_revision: false`, `http_enabled: false`, and `auto_snapshot_on_write: true`.

| Access Mode (`McpAccessMode`) | Wire Value | Read Tools & Resources | Mutating Tools |
| --- | --- | --- | --- |
| `AskBeforeWrite` (default) | `"ask-before-write"` | Allowed immediately | Pauses for human approval unless matched by an active grant |
| `AlwaysAllow` | `"always-allow"` | Allowed immediately | Executes immediately and logs `tool_authorized` |
| `ReadOnly` | `"read-only"` | Allowed immediately | Blocked immediately and logs `policy_blocked` |

Changing `allow_mcp_access` to `false` or switching to `ReadOnly` automatically revokes all active grants and denies all pending approval requests. Switching/opening/closing a project in `McpHandler` (`open_new_project`, `set_project`, `open_project_file`) also calls `revoke_all()`. Disconnecting an MCP session triggers `SessionDropGuard`, which removes the session and calls `revoke_session()`.

### Conditional Security Flags

| Flag (`McpSecurityConfig`) | Default | Effect When `true` |
| --- | --- | --- |
| `allowDiskReload` | `false` | Permits `reload_project` with `fromDisk: true` (still gated by Destructive approval in `AskBeforeWrite` mode). |
| `requireChapterRevision` | `false` | Rejects `update_chapter_html`, `delete_chapter`, and `insert_image_embed` unless `expectedRevision` matches the current 16-hex-char SHA-256 prefix. Even when `false`, a supplied `expectedRevision` is always verified. |
| `httpEnabled` | `false` | Exposes the loopback Bearer-authenticated Streamable HTTP endpoint alongside Local IPC. |
| `autoSnapshotOnWrite` | `true` | Captures pre-automation baseline and post-change `[Auto · MCP]` snapshot commits around writes. |

## Approval Broker, Decisions, and Timeouts

When `AskBeforeWrite` blocks a write without a matching grant, `ApprovalBroker` emits a `PendingApprovalRequest` to the Ensemble UI containing the agent name/model, transport, plain action summary, target label, impact summary, `hasUnsavedEdits`, `riskLevel` (`normal` or `destructive`), unified `diffPreview`, and `rawParamsJson`.

| Constant | Value | Purpose |
| --- | --- | --- |
| `TEN_MINUTE_GRANT_DURATION` | `600s` (10 min) | Hardcoded, non-negotiable lifetime of a per-tool temporary grant (`(session_id, tool_name)`). |
| `MAX_PENDING_APPROVALS` | `16` | Maximum simultaneous unanswered approval prompts; excess calls fail immediately. |
| `APPROVAL_TIMEOUT` | `120s` | Approval wait limit when the client supplies `_meta.progressToken`. |
| `CLIENT_SAFE_APPROVAL_TIMEOUT` | `55s` | Approval wait limit when the client does **not** supply `_meta.progressToken` (avoids 60 s client-side timeouts). |
| `APPROVAL_PROGRESS_INTERVAL` | `15s` | Interval between `notifications/progress` heartbeats (`"Waiting for author approval in Ensemble..."`). Override via `ENSEMBLE_MCP_PROGRESS_INTERVAL_MS` (min `10` ms). |

### Approval Decisions (`ApprovalDecision`)

| Enum Variant | Wire Value | Behavior |
| --- | --- | --- |
| `Deny` | `"deny"` | Rejects this call with `"Denied by author in Ensemble."` and logs `approval_denied`. |
| `AllowOnce` | `"allow-once"` | Permits only this single call. |
| `AllowToolFor10Minutes` | `"allow-tool-10m"` | Grants `(session_id, tool_name)` for exactly `600s`. Revocable by grant ID `tool:<session_id>:<tool_name>`. |
| `AllowSession` | `"allow-session"` | Grants all writes for `session_id` until disconnect, project switch, mode downgrade, or manual revocation (`session:<session_id>`). |

## Progress Tokens Flow

```mermaid
sequenceDiagram
    participant C as MCP Client
    participant S as Ensemble MCP Server
    participant U as Author (Desktop UI)

    C->>S: tools/call (with _meta.progressToken)
    S->>U: PendingApprovalRequest (120s timeout)
    loop Every 15s while pending
        S-->>C: notifications/progress (elapsed / 120s)
    end
    U->>S: ApprovalDecision (AllowOnce / allow-tool-10m / allow-session / Deny)
    S-->>C: CallToolResult (success or error)
```

Clients that do not pass `_meta.progressToken` still work, but Ensemble caps the wait at `55s` and stops sending progress notifications so the server returns a clean error before typical 60 s client timeouts fire.

## Audit Log Format and Sanitization

`McpAuditLog` appends private (`open_private_append`) lines to `mcp_activity.log` inside `AppPaths::app_data_dir()` (or `$ENSEMBLE_MCP_CONFIG_DIR/mcp_activity.log` when overridden).

Format:

```text
<RFC3339-UTC> | <event_kind> | actor=<actor> | tool=<tool> | <sanitized_detail>
```

Example:

```text
2026-12-25T05:54:07.123456Z | approval_allowed | actor=Claude Desktop | tool=update_chapter_html | Decision AllowOnce for Chapter 1 (Opening)
```

Sanitization rules in `sanitize_audit_detail()`:

- Replaces `\r` and `\n` with spaces to prevent log injection.
- Redacts values of `HOME` and `USERPROFILE` (length >= 2) with `~`.
- Truncates detail strings longer than `256` characters and appends `...`.

Recorded `event_kind` values include: `auth_rejected`, `http_token_rotated`, `deprecated_tool_blocked`, `policy_blocked`, `grants_cleared`, `grant_used`, `grant_revoked`, `tool_authorized`, `approval_prompted`, `approval_allowed`, `approval_denied`, and `approval_failed`.

## Stdio Bridge Lifecycle (`bridge.rs`)

`ensemble --mcp-bridge` keeps MCP clients connected even if Ensemble starts later or restarts mid-session.

1. **Eager attach**: On startup, immediately resolves `ipcPath` from `mcp.json` (falling back to `default_ipc_path()`) and attempts to connect.
2. **Offline stub mode**: When Ensemble is closed or MCP is disabled, the bridge handles basic JSON-RPC methods locally:
   - `initialize`: negotiates a supported `ProtocolVersion` (falling back to `LATEST_WITH_INITIALIZE`), advertises `tools.listChanged: true` and `resources.listChanged: true`, and instructs the client to launch Ensemble.
   - `notifications/initialized`: recorded silently in `OfflineHandshakeCache` (no response).
   - `ping`: returns `{}`.
   - `tools/list`: returns all 36 tool definitions from `get_mcp_all_tool_definitions()`.
   - `resources/list`: returns `{"resources": []}`.
   - `tools/call`: returns `CallToolResult` with `isError: true` explaining that Ensemble is not running.
   - Any other request with an `id`: returns JSON-RPC error code `-32001`.
3. **Background reconnect**: Polls every `1s` (`OFFLINE_RECONNECT_INTERVAL`, overridable via `ENSEMBLE_MCP_RECONNECT_INTERVAL_MS`, min `10` ms).
4. **Handshake replay on attach/reconnect**:
   - Replays the cached `initialize` request to the live IPC server and consumes/drops the duplicate `initialize` response (5 s timeout) so the client never receives two responses for the same ID.
   - Replays the cached `notifications/initialized` notification.
   - Emits `notifications/tools/list_changed` and `notifications/resources/list_changed` so the client refreshes live tools and resources.
5. **Mid-flight disconnect handling**: Tracks all in-flight `(id, method)` pairs. If IPC drops while requests are pending, emits `isError: true` (for `tools/call`) or JSON-RPC `-32001` (for other methods) and transitions cleanly back to offline stub + reconnect polling.

## Common Errors and Recovery

| Symptom | Cause | Fix |
| --- | --- | --- |
| HTTP `401 Unauthorized` on `/mcp` | Missing, expired, or rotated Bearer token | Re-read `authToken` from `mcp.json` after enabling HTTP or rotating the token. |
| `Too many pending agent approval requests (max 16).` | Agent queued > 16 concurrent writes without author action | Stop issuing parallel writes; resolve or deny pending prompts in Ensemble first. |
| `Timed out after 55s waiting for author approval...` | Client omitted `_meta.progressToken` | Send `_meta.progressToken` in `tools/call` params or reduce prompt latency. |
| Reconnect takes longer than expected in tests | Default `1s` poll interval | Set `ENSEMBLE_MCP_RECONNECT_INTERVAL_MS` (min `10`) for automated test harnesses only. |
| Grant vanished after opening another `.ao3proj` | Intentional security isolation (`revoke_all()`) | Approve writes again for the newly opened project. |

## Related Pages

- [Wiki Home](../../README.md)
- [MCP Overview](README.md)
- [Tools Reference](tools-reference.md)
- [Resources Reference](resources-reference.md)
- [Do's and Don'ts](dos-and-donts.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
- [Architecture Overview](../getting-started/architecture-overview.md)
