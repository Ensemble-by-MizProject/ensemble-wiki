[Home](../../README.md) / [Plugins](README.md) / API Reference

# `.er` API Reference

| Field | Value |
|---|---|
| Audience | Plugin authors, reviewers, AI coding agents |
| Source Crates | `crates/ensemble-plugin-engine/src/sandbox.rs`, `crates/ensemble-plugin-engine/src/vfs.rs` |
| Applies To | All `.er` scripts running in Ensemble Desktop (`ao3-typewriter` v1.3.x+) |

This page documents every global built-in function and every function across all **11 runtime namespaces** exposed by `PluginSandbox::build_root_environment()`: `editor`, `storage`, `status`, `plugins`, `ui`, `http`, `linter`, `browser`, `clipboard`, `files`, and `json`.

Optional parameters are shown in `[brackets]`. Functions that do not state a return value return `None`.

## Global Built-In Functions

| Signature | Args | Return | Permission | Side Effects / Notes | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `len(x)` | `x`: `str`, `list`, or `dict` | `Number` | None | For `str`, returns Unicode char count (`chars().count()`). | `TypeError:` |
| `str([x])` | `x`: any (optional; `""` if omitted) | `str` | None | Formats value via `to_display_string()`; counts toward memory cap. | `Memory Allocation Failure:` |
| `int([x])` | `x`: any (optional; `0` if omitted) | `Number` | None | Truncates `x.as_number()` to `i64`, returned as `Number`. | None |
| `float([x])` | `x`: any (optional; `0` if omitted) | `Number` | None | Returns `x.as_number()`. | None |
| `bool([x])` | `x`: any (optional; `False` if omitted) | `bool` | None | Returns `x.is_truthy()`. | None |
| `type([x])` | `x`: any | `str` | None | Returns `"NoneType"`, `"bool"`, `"number"`, `"str"`, `"list"`, `"dict"`, or `"function"`. | None |
| `round(x, [digits])` | `x`: number, `digits`: int (default `0`) | `Number` | None | If `digits <= 0`, rounds to nearest integer. | `TypeError:` |
| `min(a, b, ...)` | 2+ numbers | `Number` | None | Returns smallest numeric value across arguments. | `TypeError:` |
| `max(a, b, ...)` | 2+ numbers | `Number` | None | Returns largest numeric value across arguments. | `TypeError:` |
| `abs(x)` | `x`: number (exact 1 arg) | `Number` | None | Returns absolute value. | `TypeError:` |
| `range([start], stop, [step])` | 1 to 3 numbers (`step` defaults to `1`) | `list` of `Number` | None | Hard sandbox cap of **10,000 items**; allocates `count * 32` bytes. | `TypeError:`, `ValueError:`, `ResourceError:`, `Memory Allocation Failure:` |
| `print(...)` | 0+ values | `None` | None | Logs joined display strings under `CONSOLE` / `print` in `PluginLogger`. | None |

## 1. `editor.*`

Reads/writes active manuscript state, manages read-only editor overlays, and exposes the clipboard null-safe wrapper.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `editor.get_html()` | none | `str` | `allow_editor_read` | Allocates HTML length in `ResourceGuard`. | `PermissionError:`, `Memory Allocation Failure:` |
| `editor.set_html(html)` | `html`: string | `None` | `allow_editor_write` | Updates context HTML and queues `SetChapterHtml`. | `PermissionError:`, `TypeError:` |
| `editor.get_plain_text()` | none | `str` | `allow_editor_read` | Allocates plain-text length in `ResourceGuard`. | `PermissionError:`, `Memory Allocation Failure:` |
| `editor.get_selection()` | none | `str` | `allow_editor_read` | Returns current live editor selection (from toolbar click, context menu, or floating plugin window callback); allocates length. | `PermissionError:`, `Memory Allocation Failure:` |
| `editor.replace_selection(text)` | `text`: string | `None` | `allow_editor_write` | Replaces the active selection in Rich Text, Raw HTML, or Work Skin CSS with undo support (`pendingSelectionReplacement`). Falls back to chapter append only when no active selection context exists. | `PermissionError:`, `TypeError:` |
| `editor.insert_html(html)` | `html`: string | `None` | `allow_editor_write` | Queues `InsertHtmlAtCursor`. | `PermissionError:`, `TypeError:` |
| `editor.get_chapter_title()` | none | `str` | `allow_editor_read` | None. | `PermissionError:` |
| `editor.set_chapter_title(title)` | `title`: string | `None` | `allow_editor_write` | Updates context title and queues `SetChapterTitle`. | `PermissionError:`, `TypeError:` |
| `editor.get_chapter_count()` | none | `Number` | `allow_editor_read` | Multi-chapter read flagged as `elevated` by static audit. | `PermissionError:` |
| `editor.get_chapter_info(index)` | `index`: 0-based integer | `dict` (`title`, `word_count`, `html`) | `allow_editor_read` | Multi-chapter read flagged as `elevated` by static audit. | `PermissionError:`, `TypeError:`, `IndexError:` |
| `editor.get_work_skin_css()` | none | `str` | `allow_editor_read` | Allocates CSS length in `ResourceGuard`. | `PermissionError:`, `Memory Allocation Failure:` |
| `editor.set_work_skin_css(css)` | `css`: string | `None` | `allow_editor_write` | Updates context CSS and queues `SetWorkSkinCss`. Flagged as `elevated`. | `PermissionError:`, `TypeError:` |
| `editor.get_word_count()` | none | `Number` | `allow_editor_read` | Returns active chapter word count. | `PermissionError:` |
| `editor.add_overlay(overlay_id, match_text, label, [detail], [tone], [kind], [paragraph_index])` | `overlay_id` (1..64 chars), `match_text` (<=512), `label` (<=512), `detail` (<=512), `tone` (`"info"`, `"warning"`, `"error"`, `"accent"`; default `"info"`), `kind` (`"highlight"`, `"badge"`, `"callout"`; default `"highlight"`), `paragraph_index` (int or `None`) | `None` | `allow_editor_overlays` | Strips `<` and `>` via `sanitize_plain_text`. Max **100 overlays per batch**. Queues `EditorAddOverlay`. | `PermissionError:`, `TypeError:`, `ResourceError:`, `ValueError:`, `SerializationError:` |
| `editor.remove_overlay(overlay_id)` | `overlay_id` (1..64 chars) | `None` | `allow_editor_overlays` | Strips `<` and `>`. Queues `EditorRemoveOverlay`. | `PermissionError:`, `TypeError:`, `ValueError:` |
| `editor.clear_overlays()` | none | `None` | `allow_editor_overlays` | Queues `EditorClearOverlays`. | `PermissionError:` |
| `editor.get_clipboard()` | none | `str` or `None` | None | Always returns `None` unless the user explicitly supplied text; logs `CLIPBOARD`. | `Memory Allocation Failure:` |

## 2. `storage.*`

Isolated per-plugin key-value store stored as `<key>.dat` under `<plugin_store_dir>/<secret_uidp>/`. Keys must be 1 to 64 ASCII characters matching `[A-Za-z0-9_-]`. Total quota is **5 MB** (`max_disk_storage_bytes`).

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `storage.get(key, [default])` | `key`: valid storage key, `default`: optional fallback | `str` or `default` or `None` | `allow_storage` | Reads `<key>.dat`; allocates bytes read. | `PermissionError:`, `TypeError:`, `StorageError:`, `SecurityError:`, `Memory Allocation Failure:` |
| `storage.set(key, value)` | `key`: valid storage key, `value`: coerced to string | `bool` (`True` on write success, `False` on IO error) | `allow_storage` | Writes `<key>.dat` if within 5 MB quota. | `PermissionError:`, `TypeError:`, `StorageError:`, `SecurityError:`, `StorageQuotaError:` |
| `storage.remove(key)` | `key`: valid storage key | `bool` (`True` if deleted) | `allow_storage` | Removes `<key>.dat`. | `PermissionError:`, `TypeError:`, `StorageError:`, `SecurityError:` |
| `storage.list_keys()` | none | `list` of `str` | `allow_storage` | Lists stems of all `.dat` files in plugin store. | `PermissionError:` |

## 3. `status.*`

Non-blocking status badge and toast notifications.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `status.set_badge(text)` | `text`: string | `None` | None | Queues `ShowStatusBadge`. | `TypeError:` |
| `status.clear_badge()` | none | `None` | None | Queues `ClearStatusBadge`. | None |
| `status.notify(message)` | `message`: string | `None` | None | Queues `ShowToastNotification`. | `TypeError:` |

## 4. `plugins.*`

Plugin identity and cross-plugin message passing.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `plugins.get_self_id()` | none | `str` | None | Returns this plugin's ID. | None |
| `plugins.send_message(target_plugin_id, topic, [payload])` | `target_plugin_id`: string, `topic`: string, `payload`: optional string | `None` | None | Queues `SendPluginMessage`. Self-messages are ignored; target `@on_message` cannot recursively chain another `SendPluginMessage`. Flagged as `elevated` by static audit. | `TypeError:` |

Note: `status` and `plugins` also currently carry duplicate runtime bindings for `register_context_menu` and `add_file_picker` in `sandbox.rs`. Always call them via the canonical **`ui.*`** namespace so `PluginScanner` and future runtime versions recognize them accurately.

## 5. `ui.*`

Builds a modal window inside Ensemble Desktop with labels, inputs, text areas, buttons, sandboxed file pickers, message boxes, and editor context menu hooks.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `ui.create_window([title], [width], [height])` | `title`: optional (defaults to plugin ID), `width`: clamped `200..1200` (default `440`), `height`: clamped `150..900` (default `360`) | `None` | `allow_ui` | Queues `UiCreateWindow`. | `PermissionError:` |
| `ui.add_label(widget_id, text)` | `widget_id`: string, `text`: string | `None` | `allow_ui` | Queues `UiAddLabel`. | `PermissionError:`, `TypeError:` |
| `ui.add_button(widget_id, label, [callback_func_name], [variant])` | `widget_id`, `label`, optional `callback_func_name`, optional `variant` (`"primary"` default, `"tonal"`, `"outlined"`, `"text"`, `"chip"`) | `None` | `allow_ui` | Queues `UiAddButton`. Consecutive buttons group into horizontal rows (`"chip"` renders compact wrap pill chips). Callback receives `(widget_id)` if 1 param, else `()`. | `PermissionError:`, `TypeError:` |
| `ui.add_input(widget_id, [placeholder], [default_value], [submit_callback])` | `widget_id`, optional `placeholder`, optional `default_value`, optional `submit_callback` | `None` | `allow_ui` | Seeds `ui_widget_values[widget_id]` and queues `UiAddInput`. Pressing Enter in the input triggers `submit_callback` (or the first primary button callback if omitted). | `PermissionError:`, `TypeError:` |
| `ui.add_text_area(widget_id, [default_value], [read_only], [label])` | `widget_id`, optional `default_value`, optional `read_only` (`bool`, default `False`), optional `label` (`str`) | `None` | `allow_ui` | Seeds `ui_widget_values[widget_id]` and queues `UiAddTextArea`. When `read_only` is `True`, renders a taller selectable read-only output area. | `PermissionError:`, `TypeError:` |
| `ui.add_file_picker(widget_id, [label], [accept_csv], [callback_func_name])` | `widget_id` (1..64 sanitized chars), `label` (default `"Attach file into sandbox"`, max 512 chars), `accept_csv` (e.g. `"png,jpg,txt"`, max 128 chars), `callback_func_name` (max 128 chars) | `None` | `allow_ui` (and user must enable `allow_external_files` to attach files) | Strips `<` and `>` from all fields. Queues `UiAddFilePicker`. Static audit marks `uses_external_files = true` and `uses_vfs = true`. When user picks a file, `ui.get_text(widget_id)` receives `/picked/<safe_name>` (never the host path) and invokes the callback. | `PermissionError:`, `TypeError:`, `ValueError:` |
| `ui.set_text(widget_id, text)` | `widget_id`, `text` | `None` | `allow_ui` | Updates `ui_widget_values` and queues `UiSetWidgetText`. | `PermissionError:`, `TypeError:` |
| `ui.get_text(widget_id)` | `widget_id` | `str` (empty string if unset) | `allow_ui` | Reads current widget value (including `/picked/<safe_name>` for file pickers). | `PermissionError:`, `TypeError:` |
| `ui.show_window()` | none | `None` | `allow_ui` | Queues `UiShowWindow`. | `PermissionError:` |
| `ui.close_window()` | none | `None` | `allow_ui` | Queues `UiCloseWindow`. | `PermissionError:` |
| `ui.clear_window()` | none | `None` | `allow_ui` | Queues `UiClearWindow`. | `PermissionError:` |
| `ui.message_box(title, [message])` | `title`, optional `message` (defaults to `title`) | `None` | `allow_ui` | Queues `UiShowMessageBox`. | `PermissionError:`, `TypeError:` |
| `ui.register_context_menu(label, callback_func_name)` | non-empty `label`, non-empty `callback_func_name` | `None` | `allow_ui` | Registers editor context menu action (deduplicated by `callback_func_name`). | `PermissionError:`, `TypeError:`, `ValueError:` |

## 6. `http.*`

Outbound HTTP/HTTPS client with homograph/IDN blocking, strict HTTPS (plus exact literal `localhost`/`127.0.0.1` HTTP exception only when explicitly allowlisted), **10 second timeout**, **512 KiB** request and response body caps, **10 HTTP calls per invocation**, **30 second cumulative I/O wait cap** (excluded from the 250ms pure-CPU execution timer), async `spawn_blocking` host execution so the UI never freezes, and **zero redirects** (any `3xx` except `304`, or any `Location` / `Refresh` header, immediately quarantines the plugin).

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `http.get(url, [headers_dict])` | `url`: string, optional `headers_dict`: `dict` | `dict`: `status` (`Number`), `ok` (`bool`, 200..299), `body` (`str`), `error` (`str`) | `allow_network` + host in `allowed_domains` | Sends `GET` with `User-Agent: EnsemblePluginEngine/1.0 (Plugin: <id>)`. Transport errors return `status=0, ok=False, error=...` instead of trapping. Overriding `Host` header on loopback raises `PermissionError`. | `TypeError:`, `SecurityError:` (quarantines), `NetworkError:`, `PermissionError:`, `ResourceError:`, `Memory Allocation Failure:` |
| `http.post(url, [body], [content_type_or_headers])` | `url`: string, optional `body`: string (<= 512 KiB), optional `content_type_or_headers`: `str` (default `"application/x-www-form-urlencoded"`) or `dict` of headers | `dict`: `status`, `ok`, `body`, `error` | `allow_network` + host in `allowed_domains` | Sends `POST`. Combined with `editor` read or `allow_external_files`, static audit raises risk to `alert`. | `TypeError:`, `SecurityError:` (quarantines), `NetworkError:`, `PermissionError:`, `ResourceError:`, `Memory Allocation Failure:` |
| `http.inspect_link(url)` | `url`: string | `dict`: `safe` (`bool`), `https` (`bool`), `host` (`str`), `homograph_detected` (`bool`), `character_id_link` (`str`), `host_character_ids` (`str`), `warning` (`str`) | None | Pure local analysis; opens zero sockets. Safe to call offline. | `TypeError:` |
| `http.encode_component(text)` | `text`: string | `str` | None | Pure local RFC 3986 percent-encoder (`A-Za-z0-9-_.~` preserved; all other UTF-8 bytes encoded as `%XX`). Opens zero sockets. | `TypeError:`, `Memory Allocation Failure:` |

## 7. `linter.*`

Reports read-only diagnostics into the Ensemble linter panel. Every batch is capped at **100 diagnostics**; `<` and `>` are stripped from `message` and `fix_hint` (max 512 chars each).

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `linter.report_error(message, [line], [col], [fix_hint], [target])` | `message`, `line` (default `1`), `col` (default `1`), `fix_hint` (default `""`), `target` (`"html"`, `"css"`, or `"prose"`; default `"html"`) | `None` | `allow_linter_diagnostics` | Queues `LinterAddDiagnostic` with `severity="error"`. | `PermissionError:`, `TypeError:`, `ResourceError:`, `ValueError:`, `SerializationError:` |
| `linter.report_warning(message, [line], [col], [fix_hint], [target])` | Same as `report_error` | `None` | `allow_linter_diagnostics` | Queues `LinterAddDiagnostic` with `severity="warning"`. | `PermissionError:`, `TypeError:`, `ResourceError:`, `ValueError:`, `SerializationError:` |
| `linter.add_diagnostic(severity, message, [line], [col], [fix_hint], [target])` | `severity`: `"error"` or `"warning"`; remaining args match `report_error` | `None` | `allow_linter_diagnostics` | Queues `LinterAddDiagnostic`. | `PermissionError:`, `TypeError:`, `ResourceError:`, `ValueError:`, `SerializationError:` |
| `linter.clear_diagnostics()` | none | `None` | `allow_linter_diagnostics` | Queues `LinterClearDiagnostics`. | `PermissionError:` |

Note on documentation discrepancy: An older table in `PLUGIN-DISTRIBUTION.md` referenced `linter.report_info` and `linter.clear`. The live Rust runtime (`sandbox.rs`) implements the 4 functions above (`report_error`, `report_warning`, `add_diagnostic`, `clear_diagnostics`). Always use those exact names.

## 8. `browser.*`

Opens a sandboxed browser pane. Strictly **HTTPS-only** (no default loopback HTTP exception), homograph-free, and gated by **all three**: `allow_browser`, `allow_network`, and `allowed_domains`.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `browser.open(url, [title_or_options])` | `url`: string; optional `title_or_options`: string title (max 128 chars) or `dict` (`title`, `javascriptEnabled` / `javascript_enabled` default `False`, `sendDoNotTrack` / `send_do_not_track` default `True`) | `None` | `allow_browser` AND `allow_network` AND host in `allowed_domains` | Queues `BrowserOpenUrl`. Non-HTTPS or homograph/Punycode URL immediately quarantines the plugin. | `TypeError:`, `SecurityError:` (quarantines), `NetworkError:`, `PermissionError:` |
| `browser.close()` | none | `None` | `allow_browser` | Queues `BrowserClose`. | `PermissionError:` |

## 9. `clipboard.*`

Ensemble blocks OS clipboard reads. Both functions call `read_clipboard_safe`.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `clipboard.read()` | none | `str` or `None` | None | Returns `None` unless the user explicitly supplied text; logs `CLIPBOARD`. | `Memory Allocation Failure:` |
| `clipboard.get_text()` | none | `str` or `None` | None | Identical to `clipboard.read()`. | `Memory Allocation Failure:` |

## 10. `files.*`

Isolated virtual pseudo-FS scoped strictly to two-segment virtual paths: `/picked/<file>`, `/storage/<file>`, and `/project/<file>`. Host paths, drive prefixes, backslashes, `..`, nested folders, and symlinks always raise `SecurityError:`. See [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md) for the full security model and quotas.

Entry dicts returned by `files.list`, `files.stat`, `files.write_text`, `files.write_base64`, and `files.copy` contain **zero host paths**:

```json
{
  "virtual_path": "/storage/notes.txt",
  "mount": "storage",
  "name": "notes.txt",
  "size_bytes": 42,
  "mime_type": "text/plain; charset=utf-8",
  "sha256": "<64-char lowercase hex>",
  "modified_at": "2026-12-25T05:54:00+00:00"
}
```

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `files.list([mount])` | optional `mount`: `"picked"`, `"storage"`, or `"project"` (leading/trailing `/` trimmed) | `list` of entry `dict` | If `mount` given: matching mount read permission. If omitted: returns only mounts the plugin currently has read permission for. | Sorted by `virtual_path`; allocates `count * 256` bytes. | `SecurityError:`, `PermissionError:`, `Memory Allocation Failure:` |
| `files.stat(virtual_path)` | exact `/mount/file` | entry `dict` or `None` | Mount read permission (`/picked`: `allow_external_files`; `/storage`: `allow_storage`; `/project`: `allow_storage` OR `allow_editor_read`) | None. | `TypeError:`, `SecurityError:`, `PermissionError:` |
| `files.exists(virtual_path)` | exact `/mount/file` | `bool` | Mount read permission | None. | `TypeError:`, `SecurityError:`, `PermissionError:` |
| `files.read_text(virtual_path)` | exact `/mount/file` | `str` (UTF-8) | Mount read permission | Max **2 MiB** (`MAX_VFS_TEXT_READ_BYTES`); allocates text length. | `TypeError:`, `SecurityError:`, `PermissionError:`, `FileNotFoundError:`, `ResourceError:`, `ValueError:`, `Memory Allocation Failure:` |
| `files.read_base64(virtual_path)` | exact `/mount/file` | `str` (standard Base64) | Mount read permission | Max **8 MiB** raw input (`MAX_VFS_BASE64_READ_BYTES`); allocates encoded length. | `TypeError:`, `SecurityError:`, `PermissionError:`, `FileNotFoundError:`, `ResourceError:`, `Memory Allocation Failure:` |
| `files.write_text(virtual_path, text)` | exact `/storage/file` or `/project/file`, `text`: string | entry `dict` | `/picked`: always denied (read-only). `/storage`: `allow_storage`. `/project`: `allow_editor_write`. | Writes UTF-8 bytes (<= 16 MiB). For `/project/`, queues `VfsSaveToProject` (saved in `.ao3proj`/`.eff` under `plugin-assets/<plugin_id>/<file>`). | `TypeError:`, `SecurityError:`, `PermissionError:`, `ResourceError:` |
| `files.write_base64(virtual_path, base64_data)` | exact `/storage/file` or `/project/file`, valid standard Base64 string | entry `dict` | Same write rules as `write_text` | Decodes Base64 and writes raw bytes (<= 16 MiB). | `TypeError:`, `SecurityError:`, `PermissionError:`, `ValueError:`, `ResourceError:` |
| `files.copy(src_virtual_path, dest_virtual_path)` | exact source and destination `/mount/file` | entry `dict` of destination | Source read permission AND destination write permission | Copies raw bytes without Base64 overhead in script memory. Preferred way to promote `/picked/` files to `/storage/` or `/project/`. | `TypeError:`, `SecurityError:`, `PermissionError:`, `FileNotFoundError:`, `ResourceError:` |
| `files.delete(virtual_path)` | exact `/mount/file` | `bool` (`True` if deleted) | `/picked`: `allow_external_files`. `/storage`: `allow_storage`. `/project`: `allow_editor_write`. | Refuses symlinks; for `/project/`, queues `VfsDeleteProjectAsset`. | `TypeError:`, `SecurityError:`, `PermissionError:` |

## 11. `json.*`

Pure local JSON parsing and serialization with hard **512 KiB** input/output caps, **32-level** nesting depth cap, and full `ResourceGuard` memory accounting. Requires no permissions and opens zero sockets.

| Signature | Args | Return | Permission | Side Effects | Exact Trap Prefixes |
|---|---|---|---|---|---|
| `json.parse(text)` | `text`: JSON string (<= 512 KiB) | `None`, `bool`, `Number`, `str`, `list`, or `dict` | None | Parses strict JSON into `.er` values; charges parsed size to `ResourceGuard`. | `TypeError:`, `ResourceError:`, `ValueError:`, `Memory Allocation Failure:` |
| `json.try_parse(text, [default])` | `text`: JSON string (<= 512 KiB), optional `default` (defaults to `None`) | parsed value or `default` | None | Same size, depth, and memory caps as `json.parse`, but returns `default` on malformed JSON instead of trapping (recommended because `.er` has no `try`/`except`). | `TypeError:`, `ResourceError:`, `Memory Allocation Failure:` |
| `json.stringify(value, [pretty])` | `value`: serializable `.er` value, optional `pretty`: `bool` (default `False`) | `str` (<= 512 KiB) | None | Rejects functions with `TypeError:`; encodes non-finite floats as `null`. | `TypeError:`, `ValueError:`, `ResourceError:`, `Memory Allocation Failure:` |

## Do and Don't

| Do | Don't |
|---|---|
| Use `files.copy("/picked/a.png", "/project/a.png")` for binary files. | Round-trip large binaries through `files.read_base64` and `files.write_base64` (hits the 8 MB script RAM cap quickly). |
| Use `http.inspect_link(url)` to validate URLs offline before calling `http.get` or `browser.open`. | Pass unvalidated user input directly to `http.get` or `browser.open` where a `3xx` or homograph triggers quarantine. |
| Check `res["ok"]` and `res["status"]` on `http.get`/`http.post` responses. | Assume HTTP calls always return status 200 or trap on DNS/timeout failure. |
| Handle `None` returned from `clipboard.read()` and `files.stat()`. | Crash when clipboard returns `None` or a file has not been attached yet. |

## Common Errors and Recovery

| Error Prefix | Common Cause | Recovery |
|---|---|---|
| `PermissionError:` | Missing capability flag or unapproved domain | Request/enable the exact permission in Plugins > Permissions; for HTTP/browser, approve the exact domain (no wildcards for `localhost`/`127.0.0.1`). |
| `SecurityError:` | Host path in `files.*`, non-HTTPS URL, redirect, or homograph host | Switch to `/picked/`, `/storage/`, or `/project/` virtual paths; use HTTPS; remove redirecting URLs. |
| `FileNotFoundError:` | File not yet picked or saved in that mount | Check `files.exists(path)` or prompt the user via `ui.add_file_picker`. |
| `ResourceError:` | Exceeded `range()` (10,000), overlays (100), diagnostics (100), or VFS read/write size caps | Paginate or shrink output; use `files.copy` for files up to 16 MiB. |
| `StorageQuotaError:` | `storage.*` `.dat` store exceeded 5 MB | Remove unused keys with `storage.remove(key)`. |
| `ValueError:` | Bad overlay tone/kind, invalid diagnostic severity/target, or invalid Base64/UTF-8 | Match the enum strings listed above; use `files.read_base64` for non-UTF-8 files. |

## Related Pages

- [Plugins Overview](README.md)
- [Language Syntax](language-syntax.md)
- [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md)
- [Permissions and Security](permissions-and-security.md)
- [Examples](examples.md)
- [Archive Formats (`.ao3proj` and `.eff`)](../formats/ao3proj-and-eff-spec.md)
