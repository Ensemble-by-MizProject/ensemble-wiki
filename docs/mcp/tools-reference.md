[Home](../../README.md) / [MCP](README.md) / Tools Reference

# MCP Tools Reference (39 Active Tools)

| Audience | Source Crates | Applies To |
| --- | --- | --- |
| MCP client developers, AI agents, tool integrators | `ensemble-mcp` (`src/tools/*.rs`, `src/server.rs`) | Ensemble v1.3.0 |

All tool argument structs use `#[serde(rename_all = "camelCase")]` unless a field specifies an explicit rename (such as `type` in `add_lore_node`). The 6 active tool routers register **39 tools** total:

| Module | Source File | Tool Count |
| --- | --- | --- |
| Project | `crates/ensemble-mcp/src/tools/project.rs` | 11 |
| Chapters | `crates/ensemble-mcp/src/tools/chapters.rs` | 6 |
| Lore | `crates/ensemble-mcp/src/tools/lore.rs` | 7 |
| Agentic | `crates/ensemble-mcp/src/tools/agentic.rs` | 11 |
| Media | `crates/ensemble-mcp/src/tools/media.rs` | 2 |
| Skills | `crates/ensemble-mcp/src/tools/skills.rs` | 2 |

> **Security Gate Summary**: Read-only tools pass `check_read` (allowed whenever `allowMcpAccess` is enabled, including `ReadOnly` mode). Write tools call `authorize_write`: in `ReadOnly` mode they fail immediately, in `AlwaysAllow` mode they execute immediately, and in `AskBeforeWrite` (default) they pause for human approval unless matched by an active 10-minute tool grant or session grant.

---

## Deprecated and Blocked Tools

These legacy names are intercepted in `EnsembleMcpService::call_tool()` before reaching any router and always return `isError: true` while logging `deprecated_tool_blocked` to the audit log.

| Tool Name | Status | Reason | Replacement |
| --- | --- | --- | --- |
| `load_project` | Blocked | Arbitrary filesystem path access removed for security | Open `.ao3proj` archives inside the Ensemble desktop UI |
| `save_project` | Blocked | Arbitrary filesystem path write removed for security | Save `.ao3proj` archives inside the Ensemble desktop UI |

---

## 1. Project Tools (11)

### `get_project_summary`

Retrieves high-level metadata, chapter count, total word count, dirty state, and work skin presence for the open project.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `get_workskin_css`

Retrieves the project's AO3 Work Skin CSS stylesheet. Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `set_workskin_css`

Replaces the project's AO3 Work Skin CSS stylesheet. Saves an auto-snapshot when `autoSnapshotOnWrite` is enabled and logs to agentic history.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `css` | `string` | Yes | New AO3 Work Skin CSS content. |
| `model` | `string` | No | Optional AI model identifier recorded in history. |

### `get_problems`

Runs `HtmlLinter` on chapters and `CssLinter` on Work Skin CSS, returning errors and warnings.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | No | 0-based chapter index. If omitted, checks all chapters and Work Skin CSS (`chapterIndex: -1` for CSS issues). |

### `get_project_history`

Retrieves revision snapshot commits recorded inside the `.ao3proj` archive.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | `integer` | No | Maximum commits to return (default: `50`). |

### `add_history_commit`

Appends a new revision snapshot commit to the project's internal history log.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | `string` | Yes | Non-empty commit message describing the changes. |
| `author` | `string` | No | Commit author label (defaults to calling session name). |

### `get_snapshot_diff`

Computes unified diffs across chapters, Work Skin CSS, and metadata between two snapshot commits or against live working state.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `commitId` | `string` | Yes | Target commit ID to inspect. |
| `baseCommitId` | `string` | No | Optional base commit ID, or `"live"` / `"working"` to diff against current workspace state. |

### `test_firewall_connection`

Probes active Local IPC, optional Streamable HTTP auth enforcement, and `mcp.json` discovery metadata. Returns `McpTestResult`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `reload_project`

Refreshes the UI editors (`fromDisk: false`, default) or reloads the open `.ao3proj` archive from disk (`fromDisk: true`).

- **Annotations**: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: true`, `openWorldHint: false`
- **Security**:
  - `fromDisk: false` (or omitted): `check_read` only, no approval dialog.
  - `fromDisk: true`: requires `allowDiskReload: true` in Settings AND `authorize_write` (`ApprovalRiskLevel::Destructive`, `hasUnsavedEdits: true`).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDisk` | `boolean` | No | If `true`, replaces in-memory state with the `.ao3proj` file on disk (default: `false`). |

### `get_preview_screenshot`

Currently returns an explicit error stating that live preview screenshot capture is migrating to the Tauri v2 WebView.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | No | Optional 0-based chapter index to capture. |

### `update_project_metadata`

Updates standard AO3 work metadata fields. Only provided fields are updated; omitted fields stay unchanged.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | No | Work title. |
| `author` | `string` | No | Author pseudonym. |
| `rating` | `string` | No | AO3 rating label. |
| `archiveWarnings` | `string[]` | No | Replaces archive warnings list. |
| `categories` | `string[]` | No | Replaces relationship categories list. |
| `fandoms` | `string[]` | No | Replaces fandoms list via `add_fandom`. |
| `relationships` | `string[]` | No | Replaces relationships list via `add_relationship`. |
| `characters` | `string[]` | No | Replaces characters list via `add_character`. |
| `tags` | `string[]` | No | Replaces freeform tags list via `add_tag`. |

---

## 2. Chapters Tools (6)

### `list_chapters`

Lists all chapters with 0-based `chapterIndex` / `index`, `id`, `title`, `wordCount`, `order`, `dirty`, `unloaded`, and 16-hex-char `revision`. Returns `contentTrust: "untrusted_manuscript_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `get_chapter`

Reads full HTML, title, word count, `revision` hash, dirty/unloaded flags, `contentTrust: "untrusted_manuscript_data"`, and `prompt_guard` warnings (`suspiciousDirectivesDetected`, `suspiciousDirectiveWarnings`).

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | Yes | 0-based index of the chapter to read. |

### `update_chapter_html`

Updates a chapter's HTML body and optional title. Sanitizes via `Ao3HtmlSanitizer::sanitize` unless `sanitize: false`. Re-offloads inactive chapters cleanly.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)
- **Conditional rule**: If `requireChapterRevision` is ON in Settings, `expectedRevision` is required. Even when OFF, any supplied `expectedRevision` is strictly validated.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | Yes | 0-based chapter index. |
| `html` | `string` | Yes | New AO3-compliant HTML content. |
| `title` | `string` | No | Optional replacement title (ignored if blank). |
| `sanitize` | `boolean` | No | Run `Ao3HtmlSanitizer` before save (default: `true`). |
| `expectedRevision` | `string` | Conditional | 16-hex-char revision from `get_chapter`. Required when `requireChapterRevision` is ON. |
| `model` | `string` | No | Optional AI model identifier. |

### `add_chapter`

Creates a new chapter with optional initial sanitized HTML (defaults to `<p></p>`) and inserts at `insertIndex` (or appends).

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | Yes | Chapter title (if blank, defaults to `"Chapter N"`). |
| `html` | `string` | No | Initial HTML body (always sanitized). |
| `insertIndex` | `integer` | No | 0-based insertion position (clamped to chapter count). |
| `model` | `string` | No | Optional AI model identifier. |

### `delete_chapter`

Deletes a chapter at `chapterIndex`. At least 1 chapter must remain in the project. Fires the desktop Undo notification listener after deletion.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Destructive`)
- **Conditional rule**: `expectedRevision` is required when `requireChapterRevision` is ON, and validated whenever supplied.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | Yes | 0-based index of the chapter to remove. |
| `expectedRevision` | `string` | Conditional | Revision hash from `get_chapter`. |
| `model` | `string` | No | Optional AI model identifier. |

### `reorder_chapters`

Reorders chapters using either a full permutation array or a single move pair.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)
- **Conditional rule**: Supply either `order` OR both `fromIndex` and `toIndex`.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | `integer[]` | Conditional | Complete permutation of `0..chapterCount`. |
| `fromIndex` | `integer` | Conditional | Current 0-based index to move (pair with `toIndex`). |
| `toIndex` | `integer` | Conditional | Target 0-based index (pair with `fromIndex`). |

---

## 3. Lore Tools (7)

### `get_lore_graph`

Returns a named `.grph` lore graph in raw DSL syntax, structured JSON, header metadata (`89 47 52 50 48 01 0D 0A`), and optional grammar spec. Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | No | Graph name (default: `"data"`). |
| `includeGrammar` | `boolean` | No | Include full `.grph` grammar specification (default: `true`). |

### `update_lore_graph`

Parses and validates `.grph` DSL, optionally runs automatic layout, and replaces the named graph.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `dsl` | `string` | Yes | Complete `.grph` DSL source code. |
| `name` | `string` | No | Graph name (default: `"data"`). |
| `autoLayout` | `boolean` | No | Trigger automatic node layout (default: `false`). |
| `model` | `string` | No | Optional AI model identifier. |

### `add_lore_node`

Adds or updates a node on a lore graph.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | Yes | Unique node identifier. |
| `label` | `string` | Yes | Display label. |
| `type` | `string` | No | Valid values: `character`, `location`, `event`, `item`, `faction`, `concept`, `plot_point`. |
| `x`, `y` | `number` | No | Canvas coordinates. |
| `width`, `height` | `number` | No | Node dimensions. |
| `shape` | `string` | No | Valid values: `box`, `rounded`, `diamond`, `ellipse`, `cylinder`, `hexagon`. |
| `color` | `string` | No | Valid hex or named CSS color. |
| `loreId` | `string` | No | Optional entity ID link in `lore_data.json`. |
| `notes` | `string` | No | Freeform node notes. |
| `graphName` | `string` | No | Target graph name (default: `"data"`). |
| `model` | `string` | No | Optional AI model identifier. |

### `connect_lore_nodes`

Creates or updates a relationship connector between two existing nodes in a lore graph.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `fromNodeId` | `string` | Yes | Source node ID (must already exist in graph). |
| `toNodeId` | `string` | Yes | Target node ID (must already exist in graph). |
| `arrow` | `string` | No | Valid values: `->`, `<->`, `--`, `-x` (default: `"->"`). |
| `label` | `string` | No | Connector label text. |
| `style` | `string` | No | Valid values: `solid`, `dashed`, `dotted`, `thick` (default: `"solid"`). |
| `color` | `string` | No | Valid hex or named CSS color (default: `"#94a3b8"`). |
| `graphName` | `string` | No | Target graph name (default: `"data"`). |
| `model` | `string` | No | Optional AI model identifier. |

### `move_lore_node`

Moves an existing node to new `(x, y)` coordinates.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `nodeId` | `string` | Yes | Existing node identifier. |
| `x` | `number` | Yes | New X coordinate. |
| `y` | `number` | Yes | New Y coordinate. |
| `graphName` | `string` | No | Target graph name (default: `"data"`). |
| `model` | `string` | No | Optional AI model identifier. |

### `get_lore_data`

Queries structured story lore (entities, history, conflicts, resolved conflicts, plans, references). Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `section` | `string` | No | One of `all` (default), `entities`, `history`, `conflicts`, `resolved`, `plans`, `references`. |
| `query` | `string` | No | Case-insensitive substring filter. |

### `manage_lore_data`

Unified CRUD tool for lore records and named graphs. Validation runs before any human approval prompt is shown.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write`. Risk level is `Destructive` for `remove_entity`, `remove_history`, `remove_plan`, `remove_reference`, and `remove_graph`; `Normal` for all other actions.

#### Conditional Requirements by `action`

| Action | Required Parameters | Notes |
| --- | --- | --- |
| `add_entity`, `update_entity` | `id` | Slug recommended (e.g. `main_protagonist`). Optional: `name`, `category`, `description`, `tags`. |
| `remove_entity` | `id` | Destructive. |
| `add_history`, `update_history` | `summary` (or `description`) | `id` optional (UUID generated). Also accepts `title`, `eraOrDate`, `storyChapter` (aliases: `chapterIndex`, `chapter`), `impact`. |
| `remove_history` | `id` | Destructive. |
| `add_conflict`, `update_conflict` | None (`action` only) | `id` optional (UUID generated). Accepts `title`, `severity` (default `"medium"`), `status` (default `"open"`), `chapterA`, `chapterB`, `description`. |
| `resolve_conflict` | `conflictId` (or `id`), `resolution` | Optional `canonRuling`. |
| `add_plan`, `update_plan` | None (`action` only) | `id` optional (UUID generated). Accepts `title`, `targetChapter` (aliases: `chapterIndex`, `chapter`), `status` (default `"planned"`), `description`, `loreThread` (aliases: `thread`, `category`), `notes`, `neededFollowUps`. |
| `remove_plan` | `id` | Destructive. |
| `add_reference`, `update_reference` | None (`action` only) | `id` optional (UUID generated). Accepts `title`, `source`, `citation`, `applicability`, `notes` (fallback `description`). |
| `remove_reference` | `id` | Destructive. |
| `remove_graph` | `name`, `graphName`, or `id` | Destructive. Using `"data"` clears/resets the default graph rather than removing it. |

All `manage_lore_data` actions also accept optional `model` (`string`).

#### Full Parameter List (`manage_lore_data`)

| Parameter | Type | Description |
| --- | --- | --- |
| `action` | `string` | Required. One of the 16 actions listed above. |
| `id` | `string` | Record ID (required for entity/remove actions; fallback for `conflictId` and `remove_graph`). |
| `name` | `string` | Entity display name or target graph name (`remove_graph`). |
| `graphName` | `string` | Named graph identifier for `remove_graph`. |
| `category` | `string` | Entity category or fallback `loreThread` for plans. |
| `description` | `string` | Description for entities/conflicts/plans, or fallback `summary`/`notes`. |
| `summary` | `string` | Event summary for history actions. |
| `impact` | `string` | Narrative impact notes for history actions. |
| `source` | `string` | Source name or URL for references. |
| `citation` | `string` | Citation text or chapter/episode reference. |
| `applicability` | `string` | How the reference applies to the story. |
| `notes` | `string` | Notes for plans or references. |
| `loreThread` | `string` | Story arc or lore thread name for plans. |
| `thread` | `string` | Alias for `loreThread`. |
| `tags` | `string[]` | Tag list for entities. |
| `title` | `string` | Title for history, conflicts, plans, or references. |
| `eraOrDate` | `string` | In-universe era or date label for history. |
| `storyChapter` | `integer` | 0-based chapter index for history (default: `-1`). |
| `chapterIndex` | `integer` | Alias for `storyChapter` or `targetChapter`. |
| `chapter` | `integer` | Alias for `storyChapter` or `targetChapter`. |
| `severity` | `string` | Conflict severity (default: `"medium"`). |
| `status` | `string` | Conflict or plan status. |
| `chapterA`, `chapterB` | `integer` | Conflicting 0-based chapter indices. |
| `conflictId` | `string` | Target conflict ID for `resolve_conflict`. |
| `resolution` | `string` | Resolution explanation for `resolve_conflict`. |
| `canonRuling` | `string` | Authoritative canon ruling note. |
| `targetChapter` | `integer` | Target 0-based chapter index for plans. |
| `neededFollowUps` | `string[]` | Follow-up checklist items for plans. |
| `model` | `string` | Optional AI model identifier. |

---

## 4. Agentic Workspace Tools (11)

### `get_agent_presence`

Lists all AI agents currently connected to the MCP server with session ID, name, model, role, status, transport, timestamps, and tool call count.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `register_agent_presence`

Registers or updates the calling session's display identity in Ensemble. Control characters are stripped and each field is truncated to 64 characters.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read` (does not trigger write approval dialog; updates session metadata only).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `string` | Yes | Display name of the agent (max 64 chars). |
| `model` | `string` | No | Model identifier (default `"unknown"`). |
| `role` | `string` | No | Agent role (default `"co-author"`). |
| `status` | `string` | No | Status message (default `"Active"`). |

### `get_agentic_summary`

Returns byte lengths for standard agentic workspace files (`instructions.md`, `style_guide.md`, `outline.md`, `character_notes.md`, `research.md`), total history entry count, and list of shared files.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Parameters**: None.

### `read_agentic_file`

Reads a file from the project's encrypted agentic workspace. Path is normalized via `normalize_agentic_filename`. Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | `string` | Yes | Alias (`instructions`, `style_guide`, `outline`, `character_notes`, `research`) or safe relative filename. |

### `write_agentic_file`

Writes or appends to a file in the project's encrypted agentic workspace.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | `string` | Yes | Target alias or safe relative filename. |
| `content` | `string` | Yes | Text content to write or append. |
| `append` | `boolean` | No | Append with newline separator instead of overwriting (default: `false`). |
| `model` | `string` | No | Optional AI model identifier. |

### `append_agent_history`

Appends an audit entry to `agent_history.json` inside the project's agentic workspace. Details are truncated to `512` chars.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes | Action category or tool name. |
| `summary` | `string` | Yes | Human-readable summary. |
| `chapterIndex` | `integer` | No | 0-based chapter index (`-1` for project-wide). |
| `wordCountDelta` | `integer` | No | Net word count change (default: `0`). |
| `details` | `string` | No | Optional notes or diff (truncated at 512 chars). |
| `agentName` | `string` | No | Optional override for agent name. |
| `agentModel` | `string` | No | Optional override for model identifier. |
| `agentRole` | `string` | No | Optional override for role. |

### `post_agent_thought`

Records a critique, continuity note, or reasoning thought in both the project audit history and Ensemble's live AI activity monitor.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `thought` | `string` | Yes | Non-empty thought or critique text. |
| `category` | `string` | No | Category label, max 48 chars (default `"critique"`). |
| `model` | `string` | No | Optional AI model identifier. |

### `get_agent_history`

Returns the reverse-chronological audit log of agent actions and thoughts from the encrypted agentic workspace.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | `integer` | No | Maximum entries to return (default: `50`). |

### `list_agent_chats`

Lists saved Agent Chat, Orchestrate, and HAA2A conversations for the open project, including each `chatId` and per-agent stats so peer agents can reference earlier threads. Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectKey` | `string` | No | Optional project key override. Defaults to the currently open project. |

### `read_agent_chat`

Reads another Agent Chat, Orchestrate, or HAA2A conversation by `chatId` along with participant roles, per-agent stats (tokens, turns, duration, review approvals), and `prompt_guard` warnings. Returns `contentTrust: "untrusted_project_data"`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | `string` | Yes | Conversation ID to read (for example `"chat-a1b2c3d4"`). Validated against `[a-z0-9_-]{3,48}`. |
| `projectKey` | `string` | No | Optional project key override. Defaults to the currently open project. |
| `maxMessages` | `integer` | No | Maximum number of most recent messages to return (`1` to `100`, default: `30`). |

### `set_agent_chat_title`

Sets a concise title for an Agent Chat conversation once. Fails if the author renamed it (`titleLockedByUser: true`) or if an agent already titled it (`agentTitled: true`).

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chatId` | `string` | Yes | Conversation ID to title (for example `"chat-a1b2c3d4"`). Validated against `[a-z0-9_-]{3,48}`. |
| `title` | `string` | Yes | Concise 3 to 6 word title (`1` to `80` characters). |
| `projectKey` | `string` | No | Optional project key override. Defaults to the currently open project. |

---

## 5. Media Tools (2)

### `list_image_embeds`

Scans chapters for `<img>` tags and extracts `url`, `alt`, `title`, `width`, `height`, and `rawTag`.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | No | Filter to one 0-based chapter index. |

### `insert_image_embed`

Builds an attribute-escaped, AO3-compliant `<img>` embed (rejecting non-`http`/`https` schemes) and appends or prepends it to a chapter.

- **Annotations**: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: false`
- **Security**: `authorize_write` (`ApprovalRiskLevel::Normal`)
- **Conditional rule**: `expectedRevision` is required when `requireChapterRevision` is ON, and validated whenever supplied.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `chapterIndex` | `integer` | Yes | 0-based chapter index. |
| `url` | `string` | Yes | Public `http://` or `https://` image URL. |
| `alt` | `string` | No | Escaped `alt` text. |
| `title` | `string` | No | Escaped `title` attribute. |
| `width` | `integer` | No | Positive pixel width attribute. |
| `height` | `integer` | No | Positive pixel height attribute. |
| `alignment` | `string` | No | `center` (default), `left`, `right`, or `inline`. |
| `wrapInLink` | `boolean` | No | Wrap `<img>` in `<a href="...">` (default: `true`). |
| `position` | `string` | No | `append` (default) or `prepend`. |
| `expectedRevision` | `string` | Conditional | Revision hash from `get_chapter`. |
| `model` | `string` | No | Optional AI model identifier. |

---

## 6. Skills Tools (2)

### `list_skills`

Lists bundled offline skills (`ensemble://guide/*`) and installed custom/community skills (`ensemble://skills/community/{author}/{skillName}`), omitting disabled skills unless requested.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `source` | `string` | No | Filter origin: `all` (default), `bundled`, or `community` (includes `local`). |
| `includeDisabled` | `boolean` | No | Include disabled skills with `enabled: false` (default: `false`). |

### `fetch_skill`

Fetches the full Markdown body, metadata, and SHA-256 hash of an enabled, security-verified skill.

- **Annotations**: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`
- **Security**: `check_read`
- **Conditional rule**: Supply either `uri` OR `skillName` (optionally paired with `author`).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `uri` | `string` | Conditional | Full canonical URI (e.g. `ensemble://guide/studio` or `ensemble://skills/community/<author>/<skill-name>`). |
| `author` | `string` | No | Author namespace slug when not passing `uri`. |
| `skillName` | `string` | Conditional | Skill folder/slug name when not passing `uri`. |

## Common Errors and Recovery

| Error Message | Cause | Fix |
| --- | --- | --- |
| `Tool 'load_project' is deprecated and disabled for security.` | Called blocked legacy tool | Instruct the author to open/save `.ao3proj` directly in Ensemble. |
| `Chapter revision conflict: expected '...', current is '...'` | Chapter changed since `get_chapter` | Re-read the chapter with `get_chapter`, reconcile changes, and retry with the new `revision`. |
| `Missing required 'id' parameter for 'add_entity'` | Omitted slug ID on entity CRUD | Provide a unique `id` slug (for example `"main_protagonist"`). |
| `Disk reload via MCP is disabled by default.` | Called `reload_project` with `fromDisk: true` while setting is off | Call with `fromDisk: false` to refresh the UI, or ask the author to enable **Allow disk reload** in Settings. |
| `Cannot delete the only remaining chapter in the project.` | Attempted to delete the last chapter | Keep at least one chapter; use `update_chapter_html` to clear or rewrite it instead. |
| `Timed out after 55s waiting for author approval...` | Client omitted `_meta.progressToken` | Send `_meta.progressToken` on write requests to receive 15 s heartbeats and the full `120s` approval window. |

## Related Pages

- [Wiki Home](../../README.md)
- [MCP Overview](README.md)
- [Resources Reference](resources-reference.md)
- [Transports and Security](transports-and-security.md)
- [Do's and Don'ts](dos-and-donts.md)
- [AI Agent Operating Protocol](../agent-guide/README.md)
- [Skills System Overview](../skills/README.md)
- [Lore Graph Overview](../lore-graph/README.md)
