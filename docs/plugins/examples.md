[Home](../../README.md) / [Plugins](README.md) / Examples

# Working `.er` Plugin Examples

| Field | Value |
|---|---|
| Audience | Plugin authors, new contributors, AI coding agents |
| Source Crates | `crates/ensemble-plugin-engine` (`lexer.rs`, `parser.rs`, `evaluator.rs`, `sandbox.rs`, `vfs.rs`) |
| Applies To | Ensemble Desktop (`ao3-typewriter` v1.3.x+) |

All four examples below use strictly valid `.er` syntax, supported built-ins/methods only, exact live API names, and least-privilege permission designs. You can save any snippet as `<plugin_id>.er` and install it via **Plugins > Install Local Plugin** or `ensemble plugin install --local`.

## 1. Chapter Stats Window

Demonstrates metadata headers, `@on_chapter_change`, stacked `@on_toolbar_click` and `@on_context_menu` decorators, `storage.set`, `status.set_badge`, and `ui.*` modal windows.

- **Permissions needed**: `allow_editor_read`, `allow_storage`, `allow_ui`
- **Risk level**: `elevated` (due to `@on_chapter_change`)

```python
# @name: Reading Time and Stats
# @version: 1.0.0
# @author: Ensemble Docs
# @description: Updates the reading-time badge and opens a chapter statistics window.

@on_chapter_change
def update_reading_badge(chapter_idx):
    words = editor.get_word_count()
    mins = int(words / 200)
    if mins < 1 and words > 0:
        mins = 1
    status.set_badge("~" + str(mins) + " min read")
    storage.set("last_word_count", str(words))

@on_toolbar_click("Chapter Stats Window")
@on_context_menu("Chapter Reading Stats")
def show_stats_popup():
    text = editor.get_plain_text()
    words = editor.get_word_count()
    title = editor.get_chapter_title()
    prev = storage.get("last_word_count", "0")
    ui.create_window("Chapter Statistics: " + title, 420, 260)
    ui.add_label("lbl_title", "Chapter: " + title)
    ui.add_label("lbl_words", "Word Count: " + str(words))
    ui.add_label("lbl_chars", "Character Count: " + str(len(text)))
    ui.add_label("lbl_prev", "Previous Saved Word Count: " + prev)
    ui.show_window()
```

## 2. Read-Only Overlays and Linter Helper

Flags long paragraphs (> 140 words) using **non-destructive** editor overlays and linter panel warnings, without touching manuscript prose. Respects the 100-item batch cap and provides a clear button.

- **Permissions needed**: `allow_editor_read`, `allow_editor_overlays`, `allow_linter_diagnostics`, `allow_ui`
- **Risk level**: `standard`

```python
# @name: Pacing Overlay Coach
# @version: 1.0.0
# @author: Ensemble Docs
# @description: Highlights long paragraphs with read-only overlays and prose linter warnings.

def run_pacing_check():
    editor.clear_overlays()
    linter.clear_diagnostics()

    plain = editor.get_plain_text()
    paragraphs = plain.split("\n")
    flagged = 0
    line_num = 0

    for para in paragraphs:
        line_num += 1
        trimmed = para.strip()
        if not trimmed:
            continue
        words = trimmed.split()
        count = len(words)
        if count > 140 and flagged < 100:
            flagged += 1
            snippet = words[0] + " " + words[1] + " " + words[2]
            editor.add_overlay(
                "long_p_" + str(line_num),
                snippet,
                "Long paragraph (" + str(count) + " words)",
                "Consider splitting for easier reading on AO3 mobile.",
                "warning",
                "callout",
                line_num - 1
            )
            linter.report_warning(
                "Paragraph has " + str(count) + " words (target <= 140).",
                line_num,
                1,
                "Split into two shorter paragraphs at a beat shift.",
                "prose"
            )

    if flagged == 0:
        status.notify("Pacing check passed: no paragraphs over 140 words.")
    else:
        status.notify("Flagged " + str(flagged) + " long paragraph(s).")

def clear_pacing_hints():
    editor.clear_overlays()
    linter.clear_diagnostics()
    status.notify("Cleared pacing overlays and warnings.")

@on_toolbar_click("Pacing Coach")
def open_pacing_window():
    ui.create_window("Pacing Overlay Coach", 420, 220)
    ui.add_label("lbl_help", "Scans the active chapter for paragraphs longer than 140 words.")
    ui.add_button("btn_scan", "Run Pacing Check", "run_pacing_check")
    ui.add_button("btn_clear", "Clear Hints", "clear_pacing_hints")
    ui.show_window()
```

## 3. Safe HTTPS Link Inspector

Checks any pasted URL locally using `http.inspect_link(url)` (zero sockets opened, no `allow_network` required) to catch non-HTTPS schemes, Cyrillic/Greek homograph lookalikes, and `xn--` Punycode labels. Shows the exact Character-ID breakdown when suspicious characters appear.

- **Permissions needed**: `allow_ui`
- **Risk level**: `standard`

```python
# @name: Safe HTTPS Link Inspector
# @version: 1.0.0
# @author: Ensemble Docs
# @description: Inspects links offline for HTTPS, Punycode, and homograph lookalike characters.

def inspect_input_url():
    raw_url = ui.get_text("inp_url").strip()
    if not raw_url:
        ui.set_text("out_report", "Paste a URL above to inspect it offline.")
        return

    res = http.inspect_link(raw_url)
    lines = []
    if res["safe"]:
        lines.append("Status: SAFE (valid HTTPS, ASCII host, no Punycode)")
    else:
        lines.append("Status: WARNING")

    lines.append("Host: " + res["host"])
    lines.append("HTTPS: " + str(res["https"]))
    lines.append("Homograph / Non-ASCII / IDN: " + str(res["homograph_detected"]))
    lines.append("Character-ID View: " + res["character_id_link"])

    if res["warning"]:
        lines.append("Details: " + res["warning"])

    report = ""
    first = True
    for line in lines:
        if not first:
            report += "\n"
        report += line
        first = False

    ui.set_text("out_report", report)

@on_toolbar_click("Inspect Link")
def open_link_inspector():
    ui.create_window("Safe HTTPS Link Inspector", 520, 360)
    ui.add_label("lbl_url", "URL to inspect (no network request is sent):")
    ui.add_input("inp_url", "https://archiveofourown.org", "")
    ui.add_button("btn_check", "Inspect URL", "inspect_input_url")
    ui.add_text_area("out_report", "Paste a URL and click Inspect URL.")
    ui.show_window()
```

## 4. Sandboxed File Picker to `/storage/` and `/project/` Uploader

Uses `ui.add_file_picker` to stage a user-selected file into `/picked/<safe_name>` (with host directory paths completely hidden), inspects its metadata with `files.stat`, copies it cleanly to `/storage/` with `files.copy`, and optionally bundles it into `/project/` (saved inside `.ao3proj` / `.eff` under `plugin-assets/<plugin_id>/<filename>`).

- **Permissions needed**: `allow_ui`, `allow_external_files` (user opt-in, off by default), `allow_storage`, and `allow_editor_write` (only for the **Copy to `/project/`** button)
- **Risk level**: `elevated` (because of `allow_external_files` and `allow_editor_write`; note it does **not** use `http.post`)

```python
# @name: Sandbox File Uploader
# @version: 1.0.0
# @author: Ensemble Docs
# @description: Attaches a user-picked file into /picked/ and copies it into /storage/ or /project/.

def on_asset_picked(widget_id):
    vpath = ui.get_text(widget_id)
    if not vpath:
        ui.set_text("lbl_info", "No file attached yet.")
        return

    entry = files.stat(vpath)
    if entry == None:
        ui.set_text("lbl_info", "File not found in /picked/.")
        return

    msg = "Picked: " + entry["virtual_path"] + " (" + str(entry["size_bytes"]) + " B, " + entry["mime_type"] + ")"
    ui.set_text("lbl_info", msg)
    ui.set_text("lbl_sha", "SHA-256: " + entry["sha256"])

def copy_to_storage():
    vpath = ui.get_text("pick_file")
    if not vpath or not files.exists(vpath):
        status.notify("Pick a file first.")
        return
    info = files.stat(vpath)
    if info == None:
        return
    saved = files.copy(vpath, "/storage/" + info["name"])
    ui.set_text("lbl_result", "Saved local: " + saved["virtual_path"])
    status.notify("Copied to " + saved["virtual_path"])

def copy_to_project():
    vpath = ui.get_text("pick_file")
    if not vpath or not files.exists(vpath):
        status.notify("Pick a file first.")
        return
    info = files.stat(vpath)
    if info == None:
        return
    saved = files.copy(vpath, "/project/" + info["name"])
    ui.set_text("lbl_result", "Bundled in project: " + saved["virtual_path"])
    status.notify("Saved to " + saved["virtual_path"])

def list_all_files():
    entries = files.list()
    if len(entries) == 0:
        ui.set_text("out_files", "Pseudo-FS is empty.")
        return
    out = ""
    first = True
    for e in entries:
        if not first:
            out += "\n"
        out += e["virtual_path"] + " (" + str(e["size_bytes"]) + " B)"
        first = False
    ui.set_text("out_files", out)

@on_toolbar_click("File Uploader")
def open_uploader():
    ui.create_window("Sandbox File Uploader", 520, 420)
    ui.add_label("lbl_note", "Enable external file access in Plugins > Permissions to pick files.")
    ui.add_file_picker("pick_file", "Select Image or Text File", "png,jpg,webp,txt,md,json", "on_asset_picked")
    ui.add_label("lbl_info", "Waiting for file...")
    ui.add_label("lbl_sha", "")
    ui.add_button("btn_storage", "Copy to /storage/", "copy_to_storage")
    ui.add_button("btn_project", "Copy to /project/", "copy_to_project")
    ui.add_button("btn_list", "Refresh File List", "list_all_files")
    ui.add_label("lbl_result", "")
    ui.add_text_area("out_files", "Click Refresh File List to inspect accessible mounts.")
    ui.show_window()
```

## 5. Dictionary and Thesaurus (`api.dictionaryapi.dev`)

Demonstrates a real REST/JSON plugin combining `http.encode_component`, `http.inspect_link`, `http.get`, `json.try_parse`, `json.stringify`, per-plugin `storage.*` history, Enter-to-submit `ui.add_input`, read-only `ui.add_text_area`, `"chip"` synonym buttons, and live `editor.replace_selection`. The full published plugin lives in `Mizumo-prjkt/dictionary-ensemble-plugin`.

- **Permissions needed**: `allowEditorRead`, `allowEditorWrite`, `allowStorage`, `allowUi`, `allowNetwork`, `allowedDomains: ["api.dictionaryapi.dev"]`
- **Risk level**: `elevated` (uses `http.get` and `editor.replace_selection`)

```python
# @name: Dictionary & Thesaurus
# @version: 1.0.0
# @author: Mizumo-prjkt
# @description: Look up definitions, examples, and synonyms via Free Dictionary API (dictionaryapi.dev).

API_BASE = "https://api.dictionaryapi.dev/api/v2/entries/en/"
SYNONYM_MAP = {}

def render_dict(word, body_text, synonyms):
    SYNONYM_MAP = {}
    ui.create_window("Dictionary & Thesaurus", 520, 480)
    ui.add_input("inp_word", "Word to look up (e.g. ephemeral)", word, "on_lookup")
    ui.add_button("btn_lookup", "Look Up", "on_lookup", "primary")
    ui.add_button("btn_sel", "Use Selection", "on_use_selection", "tonal")
    ui.add_text_area("out_entry", body_text, True, "Definitions & Examples")
    if len(synonyms) > 0:
        ui.add_label("lbl_syns", "Synonyms (click to replace active selection, or look up):")
        idx = 0
        for syn in synonyms:
            if idx >= 8:
                break
            wid = "syn_" + str(idx)
            SYNONYM_MAP[wid] = syn
            ui.add_button(wid, syn, "on_synonym_click", "chip")
            idx += 1
    ui.show_window()

def lookup_word(raw_word):
    word = str(raw_word).strip().strip(".,!?;:\"'()[]{}").strip()
    if word == "":
        render_dict("", "Enter a word and press Enter.", [])
        return
    url = API_BASE + http.encode_component(word.lower())
    if not http.inspect_link(url).get("safe", False):
        render_dict(word, "URL rejected by safety guard.", [])
        return
    resp = http.get(url)
    code = int(resp.get("status", 0))
    if code == 404:
        err = json.try_parse(resp.get("body", ""), {})
        render_dict(word, str(err.get("title", "No Definitions Found")) + "\n\n" + str(err.get("message", "")), [])
        return
    if not resp.get("ok", False):
        render_dict(word, "Request failed (HTTP " + str(code) + ").", [])
        return
    entries = json.try_parse(resp.get("body", ""), [])
    if type(entries) == "list" and len(entries) > 0:
        first = entries[0]
        meanings = first.get("meanings", [])
        lines = [str(first.get("word", word))]
        syns = []
        for m in meanings:
            lines.append("[" + str(m.get("partOfSpeech", "term")) + "]")
            for s in m.get("synonyms", []):
                if not (str(s) in syns):
                    syns.append(str(s))
            for d in m.get("definitions", []):
                lines.append("  - " + str(d.get("definition", "")))
        storage.set("last_word", json.stringify({"word": word}))
        render_dict(word, "\n".join(lines), syns)
        return
    render_dict(word, "Unexpected response format.", [])

@on_toolbar_click("Dictionary")
@on_context_menu("Look Up Word in Dictionary")
def open_dict():
    sel = str(editor.get_selection()).strip()
    if sel != "":
        lookup_word(sel)
        return
    render_dict("", "Select a word or type one above, then click Look Up.", [])

def on_lookup(widget_id):
    lookup_word(ui.get_text("inp_word"))

def on_use_selection(widget_id):
    lookup_word(editor.get_selection())

def on_synonym_click(widget_id):
    if widget_id == None:
        return
    syn = SYNONYM_MAP.get(str(widget_id), "")
    if syn == "":
        return
    if str(editor.get_selection()).strip() != "":
        editor.replace_selection(syn)
        status.notify("Replaced selection with \"" + syn + "\".")
    else:
        lookup_word(syn)
```

## Do and Don't

| Do | Don't |
|---|---|
| Test each snippet locally with `ensemble plugin install --local <file.er>` or in Plugin Manager. | Expect `allow_external_files`, `allow_network`, or `allow_browser` to turn on automatically. |
| Guard `words = trimmed.split()` lengths before indexing (`if count > 140:` ensures `words[0..2]` exist). | Index `list[0]` without checking `len(list)`. |
| Use `"\n".join(lines)` or loop concatenation (`+=`) for multi-line UI text. | Index `list[0]` without checking `len(list)`. |
| Keep examples self-contained with clear headers and plain-text labels. | Hardcode OS paths or redirect-prone third-party URLs in sample scripts. |

## Common Errors and Recovery

| Error When Running Examples | Cause | Recovery |
|---|---|---|
| `PermissionError: editor overlay access is disabled` | `allow_editor_overlays` is off (Example 2) | Enable **Editor Overlays** in Plugins > Permissions. |
| `PermissionError: linter diagnostics access is disabled` | `allow_linter_diagnostics` is off (Example 2) | Enable **Linter Diagnostics** in Plugins > Permissions. |
| **Select Image or Text File** button is disabled | `allow_external_files` is off (Example 4) | Enable **Allow grabbing files outside Ensemble's boundary** in Plugins > Permissions. |
| `Cannot save '...' to /project/ because no project is open.` | Clicked **Copy to /project/** with no active project | Open or create an `.ao3proj` / `.eff` project first. |

## Related Pages

- [Plugins Overview](README.md)
- [Language Syntax](language-syntax.md)
- [API Reference](api-reference.md)
- [Pseudo-FS and File Picker](pseudo-fs-and-file-picker.md)
- [Packaging and CI](packaging-and-ci.md)
- [Do and Don't](dos-and-donts.md)
