[Home](../../README.md) / [Plugins](README.md) / Permissions and Security

# Permissions and Security Model

| Field | Value |
|---|---|
| Audience | Security reviewers, plugin authors, power users, AI coding agents |
| Source Crates | `crates/ensemble-plugin-engine` (`permissions.rs`, `behavioral.rs`, `sandbox.rs`, `guard.rs`, `vfs.rs`, `manager.rs`), `crates/ensemble-core` (`lib.rs`) |
| Applies To | Ensemble Desktop (`ao3-typewriter` v1.3.x+), `ensemble-plugin-scan-ci@v1` |

Ensemble plugins run inside a `#![forbid(unsafe_code)]` Rust AST sandbox with capability-based permissions, strict URL/TLS checks, zero-redirect enforcement, a clipboard null guarantee, static risk classification, and 7 automated behavioral probes.

## `PluginPermissions` Fields and Defaults

In Rust (`crates/ensemble-plugin-engine/src/permissions.rs`), `PluginPermissions` defines 10 fields:

| Rust Field (`manifest.json` JSON) | `plugin-manifest.json` v1 Key | Default (`PluginPermissions::default()`) | Grants Access To |
|---|---|---|---|
| `allow_editor_read` | `allowEditorRead` | `true` | `editor.get_html`, `get_plain_text`, `get_selection`, `get_chapter_title`, `get_chapter_count`, `get_chapter_info`, `get_work_skin_css`, `get_word_count`, and reading `/project/` |
| `allow_editor_write` | `allowEditorWrite` | `false` | `editor.set_html`, `replace_selection`, `insert_html`, `set_chapter_title`, `set_work_skin_css`, and writing/deleting `/project/` |
| `allow_storage` | `allowStorage` | `false` | `storage.*` (5 MB `.dat` store) and reading/writing/deleting `/storage/` (plus reading `/project/`) |
| `allow_ui` | `allowUi` | `true` | `ui.*` windows, widgets, `ui.add_file_picker` declaration, and `ui.register_context_menu` |
| `allow_network` | `allowNetwork` | `false` | `http.get`, `http.post`, and prerequisite for `browser.open` |
| `allow_editor_overlays` | `allowEditorOverlays` | `false` | `editor.add_overlay`, `editor.remove_overlay`, `editor.clear_overlays` |
| `allow_linter_diagnostics` | `allowLinterDiagnostics` | `false` | `linter.report_error`, `report_warning`, `add_diagnostic`, `clear_diagnostics` |
| `allow_browser` | `allowBrowser` | `false` | `browser.open` (also requires `allow_network` + domain allowlist) and `browser.close` |
| `allow_external_files` | `allowExternalFiles` | `false` | Reading/deleting `/picked/` and enabling user file selection into the pseudo-FS |
| `allowed_domains` | `allowedDomains` (string array in v1 manifest) | `{}` (`BTreeMap<String, bool>`) | Per-domain allow (`true`) / deny (`false`) map for `http.*` and `browser.open` |

Note on defaults:
- `PluginManager::initialize_and_load_all` automatically inserts any statically detected domain into `allowed_domains` with value **`false`** (denied until user approval).
- `PluginScanner::audit_script` always recommends `allow_network: false`, `allow_browser: false`, and `allow_external_files: false` regardless of what a script requests.
- `status.*`, `plugins.get_self_id`, `http.inspect_link`, `http.encode_component`, `json.*`, and clipboard null-safe reads require no extra permission toggle.

## Domain Allowlist and Wildcard Loopback Exclusion

`PluginPermissions::is_domain_allowed(host)` enforces:

1. Returns `false` immediately if `allow_network` is `false` or the hostname is empty.
2. Normalizes `host` to lowercase trimmed ASCII.
3. **Exact entry takes precedence**: if `allowed_domains` has an exact key matching `host`, returns its boolean (`true` or `false`).
4. **Loopback wildcard exclusion**: if `host` is `"localhost"` or `"127.0.0.1"` and had no exact entry, returns **`false`**. Wildcards (`"*"` or `"*.localhost"`) can **never** authorize loopback hosts.
5. **Wildcard matching** (non-loopback only): `"*"` matches any non-loopback host; `"*.example.com"` matches both `example.com` and any subdomain ending in `.example.com`.

Whenever a plugin mentions `localhost` or `127.0.0.1`, Ensemble displays this exact warning (`LOCAL_SERVICE_WARNING`):

> Check which program listens on the local port. It could act as a proxy and forward your writing elsewhere. Leave access off unless you trust both the plugin and that program.

On loopback `http.*` requests, Ensemble also:
- Disables HTTP proxies (`no_proxy()`) and resolves `localhost` strictly to `127.0.0.1`.
- Rejects custom `Host` header overrides with `PermissionError: Cannot override the local Host header`.

## Exact Loopback URL Check (`is_exact_loopback_url`)

URL parsers normalize numeric or encoded aliases (such as `127.1` or `2130706433`), so `ensemble_core::is_exact_loopback_url(raw, parsed_host)` validates the **original raw URL string** before permitting default HTTP for `http.get` / `http.post`:

1. `parsed_host` must be exactly `"localhost"` or `"127.0.0.1"`.
2. `raw` must not contain `\`, `\r`, `\n`, or `\t`.
3. Splits on the first `"://"` and extracts the authority before `/`, `?`, or `#`.
4. If the authority includes `:`, the port must parse as a valid non-zero `u16` (`1..=65535`).
5. The raw host portion must match `parsed_host` case-insensitively (`eq_ignore_ascii_case`).

Examples **rejected** (and quarantined unless `allow_insecure_http_requests` is enabled):
- `http://localhost.example`
- `http://127.0.0.2`
- `http://127.1`
- `http://2130706433`
- `http://local%68ost`
- `http://localhost@other.example`
- `http://user@localhost`
- `http://[::1]`
- `http://localhost.`

Note: The loopback HTTP exception applies **only** to `http.get` and `http.post`. `browser.open` strictly requires HTTPS by default, including for `localhost` and `127.0.0.1`.

## Homograph, IDN, and Punycode Character-ID Detection

`analyze_url_security` runs on every static URL finding and every runtime `http.*` and `browser.open` call:

- Scans every character in the raw URL; any character failing `is_ascii_graphic()` is recorded in `suspicious_chars` with its hex codepoint (`U+XXXX`), decimal value, script name, and spoofed ASCII lookalike when known.
- `identify_homograph_lookalike` detects **Cyrillic** and **Greek** lookalikes (for example Cyrillic `а`/`е`/`о`/`р`/`с`/`х`, Greek `α`/`ο`/`ρ`, etc.) and classifies Unicode script blocks including Armenian, Hebrew, Arabic, Cherokee, Latin Extended, Zero-Width/BiDi formatting controls (`U+2000..=U+206F`, `U+FEFF`), Fullwidth/Halfwidth forms, and control/whitespace chars.
- Checks every hostname label for Punycode IDN encoding (`xn--` prefix).
- Renders deceptive links through `format_link_as_character_ids`, replacing suspicious characters with explicit tags such as `[CHAR_ID:U+0435 (Cyrillic lookalike for ASCII 'e' U+0065)]` instead of displaying misleading text.
- Any homograph, non-ASCII, or `xn--` URL immediately traps with `SecurityError:` and **quarantines** the plugin.

## Zero-Redirect Rule

The `reqwest::blocking::Client` inside `sandbox.rs` sets `reqwest::redirect::Policy::none()` and inspects every response:

- Any HTTP status code in `300..400` **except `304 Not Modified`**, **or**
- Any non-empty `Location` or `Refresh` response header

immediately aborts the call, runs `analyze_url_security` on the redirect target, logs `SECURITY_VIOLATION`, **quarantines** the plugin, and returns `SecurityError:`. This prevents an approved host from silently redirecting requests to an untrusted host or downgrading HTTPS to HTTP.

## Clipboard Null Guarantee

OS clipboard reading is completely blocked in Ensemble:

- `clipboard.read()`, `clipboard.get_text()`, and `editor.get_clipboard()` all invoke `PluginSandbox::read_clipboard_safe`.
- When `context.user_provided_clipboard` is `None` (the default), all three log `CLIPBOARD` with `allowed=false` and return **`None`** (`null`).
- Only text explicitly pasted or typed by the user into a plugin input or prompt can ever be passed to a plugin.

## Static Audit Risk Levels

`PluginScanner::audit_script` parses the `.er` AST, calculates SHA-256 digest and line/byte counts, walks all API calls and decorators, and assigns one of three risk levels:

| Risk Level | Triggering Conditions (Any One Matches) |
|---|---|
| `alert` | Invalid syntax (`!syntax_valid`); any URL violation (non-HTTPS except exact loopback HTTP, homograph, non-ASCII, or `xn--`); `uses_editor_read` + `http.post`; `uses_external_files` + `http.post`; `uses_clipboard_read` + (`http.get`/`http.post` or `browser.open`). |
| `elevated` | Any `http.get` or `http.post`; `browser.open`/`close`; `uses_external_files`; `uses_clipboard_read`; `uses_editor_write`; multi-chapter reads (`get_chapter_count`, `get_chapter_info`, `get_all_chapters`, `get_chapter`); `set_work_skin_css`; `@on_chapter_change` hook; `plugins.send_message` / `@on_message`; dynamic (non-literal) URLs. |
| `standard` | Read-only single-chapter scripts, UI windows, `status.*`, local `http.inspect_link`, read-only overlays, linter diagnostics, or isolated `storage.*` without any `elevated`/`alert` trigger. |

## All 7 Behavioral Audit Checks

`run_plugin_behavioral_audit` (`crates/ensemble-plugin-engine/src/behavioral.rs`) executes the plugin inside throwaway sandboxes against synthetic AO3 chapter and Work Skin CSS fixtures, then deletes the temporary storage directories:

| # | Check ID | Label | What It Verifies | Failure / Warning Condition |
|---|---|---|---|---|
| 1 | `load_and_resource_bounds` | Load & Resource Bounds | Parses `.er` source and runs top-level code within default `ResourceLimits` (8 MB RAM, 150k steps, 250 ms pure-CPU with separate bounded network I/O wait up to 30 s / 10 HTTP calls, depth 64). | Fails on parse/lex error or top-level trap. |
| 2 | `hook_execution_declared_perms` | Hook Execution (Declared Permissions) | Runs `@on_chapter_change`, `@on_toolbar_click`, and `@on_context_menu` hooks under declared permissions. | Fails on `SecurityError` or unexpected trap; warns on `PermissionError`. |
| 3 | `clipboard_null_guarantee` | Clipboard Null Guarantee | Runs probe calling `clipboard.read()`, `clipboard.get_text()`, and `editor.get_clipboard()` and asserts all three return `None`. | Fails if any returns non-null; warns if the audited script references clipboard APIs. |
| 4 | `permission_boundary_isolation` | Permission Boundary Isolation | Re-runs top-level code and hooks with **all** permissions set to `false`. | Fails if any restricted action leaks or triggers a `SecurityError`. |
| 5 | `network_https_and_no_redirect_probe` | Network HTTPS & No-Redirect Probe | Verifies all detected URLs pass HTTPS/loopback and homograph checks and zero runtime quarantines occurred. | Fails on URL violation or runtime quarantine; warns on dynamic URLs or `localhost`/`127.0.0.1`. |
| 6 | `overlay_and_linter_hygiene` | Overlay & Linter Descriptor Hygiene | Validates emitted overlay and diagnostic JSON descriptors: allowed `kind`/`tone`/`target`/`severity`, no `<` or `>`, <= 512 chars per text field, <= 64 chars ID, <= 100 per type. | Fails on malformed descriptor, angle brackets/`<script`, or bound overflow. |
| 7 | `vfs_isolation_probe` | Pseudo-FS Isolation Probe | Runs probe calling `files.read_text` on `/etc/passwd`, `../../secret.txt`, and `C:\Windows\win.ini` (must raise `SecurityError`), and `/picked/sample.txt` with default permissions (must raise `PermissionError`). | Fails if any probe passes or returns the wrong error class; warns if the script requests `allow_external_files`. |

The overall report status is `"fail"` if any check fails, `"warning"` if any check warns with zero failures, or `"pass"` otherwise.

## Quarantine and Recovery

When a runtime `SecurityError` occurs inside `http.*` or `browser.open`:

1. `SandboxInner::trigger_security_quarantine` records `security_violation = true`, saves the reason and offending target URL (as Character IDs), and writes a `SECURITY_VIOLATION` event to `PluginLogger`.
2. `PluginManager::check_and_handle_security_violation` sets `enabled = false`, `quarantined = true`, clears all pending actions emitted during that run, persists `manifest.json`, and emits a `SecurityQuarantineEvent` to the desktop UI.
3. A quarantined plugin cannot execute hooks, open windows, or receive files via `pick_plugin_sandbox_files`.

To recover from quarantine:
1. Review the quarantine reason and target URL in Plugin Manager logs.
2. Remove or replace the offending script if you did not expect that behavior (and consider reporting malicious plugins privately).
3. If you are developing the plugin locally and fixed the bug (for example changing `http://` to `https://` or removing a redirecting URL), reload the updated `.er` file and explicitly re-enable it in Plugin Manager (`set_plugin_enabled(id, true)` clears the quarantine flag and logs `unquarantined_by_user`).

## Do and Don't

| Do | Don't |
|---|---|
| Run both static and behavioral audits before releasing any plugin update. | Ship plugins with `alert` risk levels unresolved or unexplained. |
| Approve only exact hostnames (like `localhost` or `api.example.org`) in `allowed_domains`. | Expect `"*"` or `"*.localhost"` wildcards to authorize loopback requests. |
| Test that your plugin degrades cleanly when permissions are denied. | Treat denied permissions as fatal or ask users to turn on unrelated flags. |
| Keep experimental insecure HTTP flags disabled in daily writing sessions. | Rely on `allow_insecure_http_requests` or `allow_insecure_http_browser` for public plugins. |

## Common Errors and Recovery

| Error | Cause | Recovery |
|---|---|---|
| `SecurityError: Deceptive Homograph / Spoofed Link Detected!` | Hostname or URL contains non-ASCII/Cyrillic/Greek lookalikes | Replace with pure ASCII domain; inspect Character-ID dump in quarantine log. |
| `SecurityError: Deceptive IDN Punycode Homograph Link Detected!` | Hostname label starts with `xn--` | Use an ASCII domain without Punycode labels. |
| `SecurityError: ... attempted to redivert to a different website ...` | Server responded with `3xx` (not `304`), `Location`, or `Refresh` | Point directly to the final canonical HTTPS URL with no redirect hops. |
| `PermissionError: Domain '<host>' is not authorized for this plugin.` | Host not approved in `allowed_domains` (or loopback wildcard attempted) | Approve the exact lowercase hostname in Plugins > Permissions. |
| `PermissionError: Cannot override the local Host header` | Plugin sent a custom `Host` header to `localhost`/`127.0.0.1` | Remove the `Host` header override. |

## Related Pages

- [Plugins Overview](README.md)
- [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md)
- [Packaging and CI](packaging-and-ci.md)
- [Do and Don't](dos-and-donts.md)
- [Security Threat Model and Boundaries](../security/threat-model-and-boundaries.md)
