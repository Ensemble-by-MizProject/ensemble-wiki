[Home](../../README.md) / [Plugins](README.md) / Overview

# Ensemble Plugins (`.er` Sandbox)

| Field | Value |
|---|---|
| Audience | Plugin authors, power users, security reviewers, AI coding agents |
| Source Crates | `crates/ensemble-plugin-engine`, `crates/ensemble-core`, `crates/ensemble-tauri` |
| Applies To | Ensemble Desktop (`ao3-typewriter` v1.3.x+), `.er` plugin runtime, `ensemble plugin` CLI |

Ensemble plugins are single-file, Python-like scripts with the `.er` extension that extend the writing studio without exposing your operating system, clipboard, project folders, or unapproved network hosts. Every plugin executes inside a `#![forbid(unsafe_code)]` Rust AST interpreter with strict permission gates, bounded CPU/memory limits, HTTPS-by-default networking, and an isolated virtual pseudo-filesystem (pseudo-FS).

## Mental Model

Think of an Ensemble plugin as a pure, event-driven script sitting behind five enforced boundaries:

1. **AST Sandbox (`#![forbid(unsafe_code)]`)**: No OS shell, no FFI, no dynamic imports, no `eval`/`exec`, and no native binaries.
2. **Resource Guard**: Every top-level run and hook invocation is capped at 8 MB RAM, 150,000 AST steps, 250 ms wall-clock time, and recursion depth 64.
3. **Capability Permissions**: Every namespace action (reading chapters, editing prose, storing data, showing overlays, opening the sandboxed browser, making HTTPS calls, reading `/picked/` files) is checked against `PluginPermissions` at runtime.
4. **Network & Link Defense**: Strict HTTPS by default (with narrow exact-literal `localhost` / `127.0.0.1` HTTP support for `http.*` only when explicitly approved), homograph and Punycode (`xn--`) detection, and zero-redirect enforcement.
5. **Isolated Virtual Pseudo-FS**: Plugins never receive host directory paths. User-attached files are copied into `/picked/`, plugin-private files live in `/storage/`, and project-bundled assets live in `/project/` (persisted inside `.ao3proj` / `.eff` under `plugin-assets/<plugin_id>/<filename>`).

## Quick Navigation

| Page | Use When You Need |
|---|---|
| [Language Syntax](language-syntax.md) | Complete `.er` grammar, keywords, blocked tokens, operators, precedence, decorators, built-in methods, and type coercion rules |
| [API Reference](api-reference.md) | Exact signatures, arguments, return types, permissions, side effects, and trap prefixes for all 10 global namespaces and built-ins |
| [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md) | Virtual mounts (`/picked/`, `/storage/`, `/project/`), `allow_external_files`, filename sanitization, quotas, `ui.add_file_picker`, and `.ao3proj` asset storage |
| [Permissions and Security](permissions-and-security.md) | Every `PluginPermissions` field, domain allowlist rules, `is_exact_loopback_url`, homograph detection, clipboard null guarantee, static risk levels, all 7 behavioral checks, and quarantine |
| [Packaging and CI](packaging-and-ci.md) | GitHub Releases layout, `vX.Y.Z` tags, 4 required release assets, `plugin-manifest.json` schema v1, `ensemble-plugin-scan-ci@v1`, and `ensemble plugin` CLI |
| [Do and Don't](dos-and-donts.md) | Security, UX, performance, resource cap, overlay, HTTP, pseudo-FS, and AI-agent authoring checklists |
| [Examples](examples.md) | Copy-pasteable, syntax-valid `.er` plugins covering windows, overlays/linter hints, HTTPS link inspection, and sandboxed file copying |

## 5-Minute Quickstart

1. Create a file named `chapter_pulse.er` in your Ensemble plugins directory (or anywhere local if installing via CLI).
2. Add the required metadata headers and an event hook:

```python
# @name: Chapter Pulse
# @version: 1.0.0
# @author: Your Name
# @description: Updates the status badge with estimated reading time when switching chapters.

@on_chapter_change
def update_badge(chapter_idx):
    words = editor.get_word_count()
    mins = int(words / 200)
    if mins < 1 and words > 0:
        mins = 1
    status.set_badge("~" + str(mins) + " min read")

@on_toolbar_click("Chapter Pulse")
def show_pulse():
    title = editor.get_chapter_title()
    words = editor.get_word_count()
    ui.create_window("Chapter Pulse", 380, 220)
    ui.add_label("lbl_title", "Chapter: " + title)
    ui.add_label("lbl_words", "Words: " + str(words))
    ui.show_window()
```

3. Validate and install it from Plugins > Install Local Plugin, or via CLI (requires the experimental CLI flag in Settings > Flags):

```bash
ensemble plugin install --local ./chapter_pulse.er
ensemble plugin list
```

4. Review the detected permissions in Plugins > Permissions. Network, browser, and external file picking (`allow_external_files`) always start disabled.

## Do and Don't

| Do | Don't |
|---|---|
| Include `# @name:`, `# @version:`, `# @author:`, and `# @description:` headers in the first 25 lines of every `.er` file. | Ship mutable branch installs (`main` / `master`); always pin releases to `vMAJOR.MINOR.PATCH` GitHub Release tags. |
| Request only the permissions your plugin actually invokes (least privilege). | Assume `allow_network`, `allow_browser`, or `allow_external_files` are enabled by default. |
| Use `editor.add_overlay` and `linter.*` for non-destructive feedback. | Call `editor.set_html` when read-only hints are enough. |
| Test every plugin against the static audit and 7 behavioral checks before release. | Ignore `SecurityError` or `PermissionError` traps during authoring. |

## Common Errors and Recovery

| Symptom or Error | Cause | Recovery |
|---|---|---|
| Plugin fails to load with `[Line N] SyntaxError:` or `IndentationError:` | Invalid `.er` syntax (for example f-strings, `import`, `!` negation, or mismatched indent) | Check [Language Syntax](language-syntax.md) and fix the reported line; re-load the plugin. |
| `PermissionError:` when calling an API | Required toggle in `PluginPermissions` is disabled | Enable only the needed permission in Plugins > Permissions, or degrade gracefully with a status notice. |
| Plugin shows status `quarantined` | A `SecurityError` fired (non-HTTPS request, redirect, homograph URL, or spoofed IDN) | Inspect the quarantine reason in Plugin Manager logs, fix or remove the offending endpoint, and manually re-enable only if you trust the script. |
| CLI prints `CLI plugin and skill installation is disabled.` | Experimental CLI installer flag is off | Open Ensemble -> Settings -> Flags, acknowledge the warning, and enable **CLI Plugin & Skill Installer**. |

## Related Pages

- [Wiki Home](../../README.md)
- [MCP Server](../mcp/README.md)
- [Skills](../skills/README.md)
- [Lore Graph](../lore-graph/README.md)
- [Archive Formats (`.ao3proj` and `.eff`)](../formats/ao3proj-and-eff-spec.md)
- [Security Threat Model and Boundaries](../security/threat-model-and-boundaries.md)
- [AI Agent Guide](../agent-guide/README.md)
