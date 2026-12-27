[Home](../../README.md) / [Plugins](README.md) / Do and Don't

# Plugin Authoring Do and Don't

| Field | Value |
|---|---|
| Audience | Plugin authors, code reviewers, AI coding agents writing `.er` scripts |
| Source Crates | `crates/ensemble-plugin-engine`, `crates/ensemble-core` |
| Applies To | All `.er` plugins targeting Ensemble Desktop and `ensemble-plugin-scan-ci@v1` |

Quick-reference checklists organized by concern. Use these tables during authoring and code review before running `ensemble-plugin-scan-ci@v1`.

## Security

| Do | Don't |
|---|---|
| Request least-privilege permissions only (`allowEditorRead`, `allowEditorOverlays`, `allowUi`, etc.). | Set `allowEditorWrite`, `allowNetwork`, `allowBrowser`, or `allowExternalFiles` to `true` when unused. |
| Treat `clipboard.read()`, `clipboard.get_text()`, and `editor.get_clipboard()` as returning `None`. | Crash or hang if clipboard calls return `None`, or try to trick users into pasting secrets. |
| Check every URL with `http.encode_component(param)` and `http.inspect_link(url)` before passing it to `http.get` or `browser.open`. | Concatenate raw untrusted user text directly into outbound URLs without encoding and validating scheme and host. |
| Avoid `http.post` alongside `editor.get_*` or `/picked/` file reads unless genuinely core to the feature and transparently documented. | Silently exfiltrate chapter text or attached files over HTTP POST (raises static risk to `alert`). |
| Keep source files clean UTF-8 without invisible Unicode, BiDi overrides, or tag smuggling chars. | Embed hidden control characters or prompt-override directives in comments or strings. |

## UX and Author Trust

| Do | Don't |
|---|---|
| Give toolbar buttons and context menu items concise, honest labels (for example `"Chapter Stats Window"`). | Use misleading labels, raw Unicode emoji in chrome, or fake status indicators. |
| Keep windows compact (default `420x280` to `460x360`, clamped within `200..1200` x `150..900`). | Spawn oversized modal windows for a one-line status update; use `status.set_badge` or `status.notify`. |
| Show clear empty, error, and permission-denied messages inside your plugin window or toast. | Fail silently when a user has not yet enabled a permission or opened a chapter. |
| Provide a clear button or command to remove overlays/diagnostics your plugin adds. | Leave stale overlays or linter warnings behind after switching chapters. |
| Document every external domain and why your plugin connects to it in `# @description:` and README. | Surprise users with unannounced network or browser requests. |

## Performance and Resource Caps

| Do | Don't |
|---|---|
| Keep `@on_chapter_change` lightweight (word counts, quick scans, badge updates). | Run heavy nested loops or outbound HTTP calls on every chapter switch. |
| Stay well under **150,000 AST steps**, **250 ms** pure-CPU execution time (I/O wait excluded up to **30 s** / **10 HTTP calls**), **64** recursion depth, and **8 MB** RAM per invocation. | Write unbounded `while` loops, deep recursion, or giant `range()` calls (hard cap 10,000). |
| Replace recursion with iterative `for` or `while` loops. | Recurse over every character or word of a long chapter. |
| Store small strings/preferences in `storage.*` (5 MB total quota, `[A-Za-z0-9_-]{1,64}` keys). | Dump full multi-chapter HTML backups repeatedly into `storage.*` until `StorageQuotaError` fires. |

## Overlays and Linter Diagnostics

| Do | Don't |
|---|---|
| Call `editor.clear_overlays()` or `linter.clear_diagnostics()` before emitting a refreshed batch. | Accumulate duplicate overlays or diagnostics across repeated runs. |
| Keep total emitted items at or below **100 overlays** and **100 diagnostics** per batch. | Emit one overlay/diagnostic per word on a 10,000-word chapter (traps with `ResourceError`). |
| Send plain text only (no `<` or `>` angle brackets, max **512 chars** per text field, max **64 chars** for `overlay_id`). | Include HTML tags, `<script>`, or inline markup in overlay or diagnostic messages. |
| Pass exact valid enum strings: tone (`"info"`, `"warning"`, `"error"`, `"accent"`), kind (`"highlight"`, `"badge"`, `"callout"`), severity (`"error"`, `"warning"`), target (`"html"`, `"css"`, `"prose"`). | Pass `"info"` as a linter severity or call non-existent `linter.report_info` / `linter.clear`. |

## HTTP and Sandboxed Browser

| Do | Don't |
|---|---|
| Use `https://` for every external endpoint and `browser.open` URL. | Use `http://` for public hosts or `browser.open` (quarantines the plugin). |
| Target final canonical URLs that return `200`/`204`/`304` directly. | Call URL shorteners or endpoints returning `301`/`302`/`303`/`307`/`308` or `Location`/`Refresh` headers (quarantines the plugin). |
| Check `res["ok"]` and `res["status"]` before parsing `res["body"]`. | Assume `http.get`/`http.post` always succeed or return JSON. |
| Use exact literal `http://localhost:<port>` or `http://127.0.0.1:<port>` only for local services (like llama.cpp) and remind users to approve the exact host. | Use aliases like `127.1`, `2130706433`, `[::1]`, `user@localhost`, or expect `*` wildcards to allow loopback. |
| Keep POST request bodies and expected responses well under **512 KiB** and complete within **10 seconds**. | Stream large downloads or long-polling requests through `http.get`. |

## Pseudo-FS and File Picker

| Do | Don't |
|---|---|
| Use flat virtual paths only: `/picked/<file>`, `/storage/<file>`, `/project/<file>`. | Pass OS paths, `~/...`, `C:\...`, `..`, backslashes, or nested subdirectories (`SecurityError`). |
| Use `files.copy(src, dest)` to move picked files into `/storage/` or `/project/`. | Write directly to `/picked/` (read-only to plugins) or copy large binaries via Base64 in script RAM. |
| Check `files.stat(vpath) != None` and `info["size_bytes"]` before calling `files.read_text` (2 MiB cap) or `files.read_base64` (8 MiB cap). | Call `files.read_text` on PNG/PDF/binary files (raises `ValueError`). |
| Filter extensions via `accept_csv` in `ui.add_file_picker` (for example `"png,jpg,webp,txt"`). | Prompt users to pick arbitrary directories or symlinks (symlinks are always blocked). |
| Keep combined `/picked/` + `/storage/` usage under **64 files** and **64 MiB**, and delete temporary staged files once copied. | Leave old attachments piling up in `/picked/` until hitting `ResourceError`. |

## AI Agents Authoring `.er` Scripts

| Do | Don't |
|---|---|
| Generate strict `.er` subset syntax verified against [Language Syntax](language-syntax.md). | Emit Python-only features (`import`, `from`, f-strings, triple quotes, slices, `try`/`except`, `class`, `lambda`, default args, keyword args, `!`, `**`, `//`). |
| Always use exact live API names from [API Reference](api-reference.md) (`linter.report_warning`, `linter.clear_diagnostics`, `ui.add_file_picker`, `ui.register_context_menu`). | Invent helper functions or call `add_file_picker`/`register_context_menu` via `status.*` or `plugins.*`. |
| Include all 4 `# @name/@version/@author/@description` headers in the first 25 lines. | Omit headers or put blank executable statements before them. |
| Handle `None` returns defensively (`if x == None:`) and use `str(...)` before string concatenation with numbers. | Assume implicit Python formatting or exception catching (`try`/`except`). |
| Recommend least-privilege manifest permissions and remind the human author to run `ensemble-plugin-scan-ci@v1` locally before tagging a release. | Suggest disabling security checks, enabling experimental HTTP flags, or installing from mutable Git branches. |

## Do and Don't Summary (At a Glance)

| Area | Single Most Important Do | Single Most Important Don't |
|---|---|---|
| Security | Least-privilege permissions + offline `http.inspect_link` | Never use non-HTTPS, redirects, or homograph hosts |
| Syntax | Strict `.er` subset with `+ str(...)` concatenation | Never emit `import`, f-strings, `try`/`except`, or `__dunders` |
| Files | Flat `/picked/`, `/storage/`, `/project/` virtual paths + `files.copy` | Never pass host OS paths or write to `/picked/` |
| UI | Non-destructive overlays/diagnostics with clear buttons | Never exceed 100 items or emit raw HTML `<` `>` |

## Common Errors and Recovery

| Error During Review | Root Cause | Quick Fix |
|---|---|---|
| `SecurityError` in lexer | Used `import`, `eval`, `exec`, bare `open`, or `__name` | Remove blocked token; use built-in namespaces. |
| `ValueError: invalid JSON` | Parsed malformed or non-JSON HTTP error body (such as 404) with `json.parse` | Use `json.try_parse(body, default)` and branch on `resp["status"]`. |
| `SyntaxError: unterminated string literal` | Used triple-quoted or multiline string | Use single-line string with `\n` escapes. |
| `ResourceError: editor overlay emission limit (100)` | Emitted > 100 overlays in one run | Group or cap findings to the first 100 and notify user via `status.notify`. |
| Static audit `risk_level: "alert"` | Syntax error, URL violation, or `http.post` paired with read/`/picked/` | Fix syntax/URLs, or replace `http.post` with local analysis / document why POST is required. |

## Related Pages

- [Plugins Overview](README.md)
- [Language Syntax](language-syntax.md)
- [API Reference](api-reference.md)
- [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md)
- [Permissions and Security](permissions-and-security.md)
- [Examples](examples.md)
- [AI Agent Guide](../agent-guide/README.md)
