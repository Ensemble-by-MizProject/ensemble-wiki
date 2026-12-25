[Home](../../README.md) / [Plugins](README.md) / Pseudo-FS and File Picker

# Pseudo-FS and File Picker

| Field | Value |
|---|---|
| Audience | Plugin authors, desktop UI contributors, security reviewers, AI coding agents |
| Source Crates | `crates/ensemble-plugin-engine/src/vfs.rs`, `crates/ensemble-plugin-engine/src/sandbox.rs`, `crates/ensemble-core/src/project.rs`, `crates/ensemble-core/src/serializer.rs`, `crates/ensemble-tauri/src/commands/plugins.rs` |
| Applies To | Ensemble Desktop (`ao3-typewriter` v1.3.x+) |

Ensemble plugins never touch your real filesystem. Whenever a plugin needs to accept images, notes, JSON templates, or other attachments from your computer, it operates inside an **isolated virtual pseudo-filesystem (pseudo-FS)** with three flat mounts: `/picked/`, `/storage/`, and `/project/`.

## Why the Pseudo-FS Exists

- **Zero host path exposure**: Plugins never learn your username, home directory, OS layout, drive letters (`C:\`), or source folder path. `PluginVfsEntry` only returns `virtual_path`, `mount`, `name`, `size_bytes`, `mime_type`, `sha256`, and `modified_at`.
- **Opt-in external access**: Grabbing files from outside Ensemble's boundary is gated by `allow_external_files`, which is **off (`false`) by default**.
- **Archive portability**: Files copied into `/project/` travel cleanly inside `.ao3proj` and `.eff` archives under `plugin-assets/<plugin_id>/<filename>`.

## Virtual Mounts

| Mount | Backing Location | Read Permission | Write Permission | Delete Permission | Purpose |
|---|---|---|---|---|---|
| `/picked/` | `<plugin_store_dir>/<secret_uidp>/vfs/picked/` | `allow_external_files` | **Read-only to plugins** (only the host file picker imports files here) | `allow_external_files` | Staging inbox for files the user explicitly selected via the OS file picker |
| `/storage/` | `<plugin_store_dir>/<secret_uidp>/vfs/storage/` | `allow_storage` | `allow_storage` | `allow_storage` | Per-plugin persistent file storage across projects and sessions |
| `/project/` | Active `Ao3Project.plugin_assets` map, persisted as `plugin-assets/<plugin_id>/<filename>` inside `.ao3proj` / `.eff` | `allow_storage` OR `allow_editor_read` | `allow_editor_write` | `allow_editor_write` | Project-bundled assets tied to the currently open manuscript |

Each plugin has a unique random `secret_uidp` directory (`uidp_<uuid><uuid>`), so one plugin cannot read another plugin's `/picked/` or `/storage/` mounts.

## Path Validation and Filename Sanitization

`parse_virtual_path` enforces strict two-segment virtual paths:

- Must begin with `/picked/`, `/storage/`, or `/project/`.
- Must contain **no** nested subdirectories (`/picked/sub/a.png` is rejected).
- Must contain **no** `..` traversal tokens, backslashes (`\`), colons (`:` / drive prefixes / URL schemes), NUL bytes, or control characters.
- Only ASCII alphanumeric characters, `.`, `_`, and `-` are allowed in filenames. Leading dots (such as `.env`) and `..` are rejected.
- Maximum filename length is **96 characters** (`MAX_VFS_FILENAME_CHARS`).

When the user picks a file from their computer via `pick_plugin_sandbox_files`:

1. `sanitize_host_basename` strips the directory path completely and keeps only the file's basename.
2. Characters outside `[A-Za-z0-9._-]` are replaced with `_`; `..` is replaced with `_`; leading dots are stripped. Empty names fall back to `file.bin`.
3. Long names are truncated to **96 characters** while preserving extensions shorter than 16 characters.
4. `dedupe_filename` appends `-2`, `-3`, ... up to `-999` if a file with the same name already exists in `/picked/`.
5. The returned `PluginVfsEntry` contains only the sanitized virtual path (for example `/picked/my_cover_image.png`).

## Symlink Rejection and Security Checks

Every read, import, stat, and delete uses `fs::symlink_metadata` before opening:

- **Symbolic links are rejected** with `SecurityError: symbolic links are blocked inside the plugin pseudo-FS.` (or `SecurityError: refusing to follow symbolic link.` on delete).
- **Non-regular files** (directories, FIFOs, device nodes, sockets) are rejected with `SecurityError: only regular files are allowed inside the plugin pseudo-FS.`.
- **Per-plugin VFS writes** use `ensure_private_dir` and `write_private_file` for restricted OS file permissions.

## Quotas and Limits

| Constant | Value | Scope |
|---|---|---|
| `MAX_VFS_FILE_BYTES` | 16 MiB (`16 * 1024 * 1024`) | Max size per file on import or write |
| `MAX_VFS_TOTAL_BYTES` | 64 MiB (`64 * 1024 * 1024`) | Combined disk quota for `/picked/` + `/storage/` per plugin |
| `MAX_VFS_FILE_COUNT` | 64 files | Combined file count limit for `/picked/` + `/storage/` per plugin |
| `MAX_VFS_TEXT_READ_BYTES` | 2 MiB (`2 * 1024 * 1024`) | Max size for `files.read_text()` |
| `MAX_VFS_BASE64_READ_BYTES` | 8 MiB (`8 * 1024 * 1024`) | Max raw input bytes for `files.read_base64()` |
| `MAX_VFS_FILENAME_CHARS` | 96 chars | Max sanitized filename length |
| `Ao3Project::MAX_PLUGIN_ASSET_FILE_BYTES` | 16 MiB | Max size per file in `/project/` |
| `Ao3Project::MAX_PLUGIN_ASSETS_TOTAL_BYTES` | 64 MiB | Total quota for all plugin assets in a project archive |
| `Ao3Project::MAX_PLUGIN_ASSET_FILENAME_CHARS` | 96 chars | Max filename length in `plugin-assets/<plugin_id>/<filename>` |

Note: `storage.*` key-value `.dat` files have a separate **5 MB** quota (`max_disk_storage_bytes`), independent of the 64 MiB pseudo-FS file quota.

## Project Archive Persistence (`plugin-assets/<plugin_id>/<filename>`)

When a plugin writes or copies a file into `/project/<filename>`:

1. `PluginSandbox` queues `PluginActionType::VfsSaveToProject` (Base64-encoded payload for the host command bridge).
2. The host calls `proj.put_plugin_asset(&plugin_id, &filename, bytes)` and marks the project dirty (`plugin:<plugin_id>`).
3. On save, `ProjectSerializer` writes every validated entry into the `.ao3proj` or `.eff` archive under `plugin-assets/<plugin_id>/<filename>`.
4. On load, `ProjectSerializer` validates every `plugin-assets/` path with `Ao3Project::validate_plugin_asset_rel_path`, checks the 16 MiB per-file and 64 MiB total quotas, and restores `project.plugin_assets`.

Only the owning plugin (`plugin_id`) sees its own `/project/` files via `proj.plugin_assets_for(&plugin_id)`.

## `ui.add_file_picker` and the Sandboxed Files Drawer

Plugins can offer file selection in two ways inside a plugin window (`PluginWindowModal.tsx`):

1. **Inline picker widget (`ui.add_file_picker`)**:
   ```python
   ui.add_file_picker("cover_pick", "Choose Cover Image", "png,jpg,webp", "on_file_picked")
   ```
   - Clicking **Choose File into Sandbox...** invokes the Tauri command `pick_plugin_sandbox_files`.
   - The button stays disabled until the user enables **Allow grabbing files outside Ensemble's boundary** (`allow_external_files`) in Plugins > Permissions.
   - Selected files are copied into `/picked/<safe_name>`.
   - `ui.get_text("cover_pick")` is set to `/picked/<safe_name>` (never the host path), and `on_file_picked(widget_id)` runs automatically.

2. **Collapsible Sandboxed Files (Pseudo-FS) drawer**:
   - Appears at the bottom of every plugin window modal.
   - Displays current disk usage (`totalDiskBytes / maxDiskBytes`), every virtual entry across `/picked/`, `/storage/`, and `/project/`, and one-click host actions backed by Tauri IPC commands:
     - `list_plugin_vfs_files` (Refresh)
     - `pick_plugin_sandbox_files` (Attach File into `/picked/`)
     - `copy_plugin_vfs_file` (Save Local to `/storage/`, or Save to Project under `/project/`)
     - `delete_plugin_vfs_file` (Remove entry)

## Copy-Upload Workflow Example

This minimal flow lets a user pick a file into `/picked/`, inspects its metadata without seeing any host path, saves a private copy into `/storage/`, and bundles a copy into `/project/` when `allow_editor_write` is enabled:

```python
# @name: Safe Asset Importer
# @version: 1.0.0
# @author: Ensemble Docs
# @description: Copies a user-picked file into /storage/ and /project/ using virtual paths only.

def on_file_picked(widget_id):
    vpath = ui.get_text(widget_id)
    if not vpath:
        return
    info = files.stat(vpath)
    if info == None:
        status.notify("Could not read picked file.")
        return

    name = info["name"]
    local_copy = files.copy(vpath, "/storage/" + name)
    ui.set_text("lbl_status", "Saved local: " + local_copy["virtual_path"] + " (" + str(local_copy["size_bytes"]) + " B)")

    if info["size_bytes"] <= 2097152:
        proj_copy = files.copy(vpath, "/project/" + name)
        ui.set_text("lbl_project", "Bundled: " + proj_copy["virtual_path"])
        status.notify("Copied to /storage/ and /project/")

@on_toolbar_click("Import Asset")
def open_importer():
    ui.create_window("Safe Asset Importer", 460, 320)
    ui.add_label("lbl_intro", "Pick a PNG, JPG, WebP, or TXT file. Host paths stay hidden.")
    ui.add_file_picker("asset_pick", "Attach Asset", "png,jpg,webp,txt", "on_file_picked")
    ui.add_label("lbl_status", "Waiting for file...")
    ui.add_label("lbl_project", "")
    ui.show_window()
```

Note: Using `files.copy(src, dest)` transfers raw bytes inside Rust without counting the file contents twice in script RAM or hitting `MAX_VFS_TEXT_READ_BYTES` (2 MiB) / `MAX_VFS_BASE64_READ_BYTES` (8 MiB).

## Do and Don't

| Do | Don't |
|---|---|
| Always pass virtual paths starting with `/picked/`, `/storage/`, or `/project/`. | Pass OS paths like `/etc/passwd`, `~/Documents/a.txt`, or `C:\file.png` (triggers `SecurityError`). |
| Use `files.copy` to move picked files into `/storage/` or `/project/`. | Try to write directly into `/picked/` (it is read-only to plugins). |
| Keep `allow_external_files` off unless your plugin genuinely needs user-picked files. | Pair `allow_external_files` with `http.post` unless required and clearly explained (static audit flags this as `alert`). |
| Check `files.stat(vpath)` and handle `None` before reading bytes. | Assume a file still exists in `/picked/` after a user clicks Remove in the drawer. |
| Respect the 2 MiB text read cap and 8 MiB Base64 read cap. | Call `files.read_text()` on binary files or oversized logs. |

## Common Errors and Recovery

| Error | Cause | Recovery |
|---|---|---|
| `SecurityError: path traversal ('..') is forbidden in virtual paths` | Path contains `..` | Use flat `/mount/filename` paths only. |
| `SecurityError: nested subdirectories are not supported inside the plugin pseudo-FS` | Path has more than two segments (e.g. `/storage/a/b.txt`) | Flatten names to `/storage/a_b.txt`. |
| `SecurityError: symbolic links are blocked inside the plugin pseudo-FS.` | User selected or placed a symlink | Choose a regular file instead of a shortcut or symlink. |
| `PermissionError: external file access (/picked/) is disabled...` | `allow_external_files` is `false` | Enable **Allow grabbing files outside Ensemble's boundary** in Plugins > Permissions. |
| `PermissionError: /picked/ is read-only to plugins; copy into /storage/ or /project/ instead` | Plugin called `write_text`, `write_base64`, or `copy` targeting `/picked/` | Change destination mount to `/storage/` or `/project/`. |
| `ResourceError: sandbox file limit reached (64 files).` | `/picked/` + `/storage/` already hold 64 files | Delete unneeded entries with `files.delete(...)` or the Sandboxed Files drawer. |
| `ResourceError: sandbox storage quota exceeded (67108864 bytes max).` | Combined `/picked/` + `/storage/` usage exceeds 64 MiB | Remove old staged files from `/picked/` after copying needed assets. |
| `ValueError: file is not valid UTF-8 text; use files.read_base64()` | Called `files.read_text` on a binary file (PNG, PDF, etc.) | Use `files.read_base64` or `files.copy` for binary data. |

## Related Pages

- [Plugins Overview](README.md)
- [API Reference](api-reference.md)
- [Permissions and Security](permissions-and-security.md)
- [Examples](examples.md)
- [Archive Formats (`.ao3proj` and `.eff`)](../formats/ao3proj-and-eff-spec.md)
- [Security Threat Model and Boundaries](../security/threat-model-and-boundaries.md)
