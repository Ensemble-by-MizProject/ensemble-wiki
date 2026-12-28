[Home](../../README.md) / [Plugins](README.md) / Packaging and CI

# Packaging, Releases, CI, and CLI

| Field | Value |
|---|---|
| Audience | Plugin authors, repository maintainers, CI operators, AI coding agents |
| Source Crates | `crates/ensemble-tauri/src/cli_plugins.rs`, `guidelines/plugins/PLUGIN-DISTRIBUTION.md` |
| Applies To | GitHub Releases distribution, `ensemble-plugin-scan-ci@v1`, `ensemble plugin` CLI |

Ensemble distributes executable `.er` plugins strictly through **immutable GitHub Releases** verified by automated CI. Unlike community skills (`SKILL.md`), plugins must never be installed from mutable branches such as `main` or `master`.

## Skills vs. Plugins Distribution

| Axis | Community Skills (`SKILL.md`) | Sandbox Plugins (`.er`) |
|---|---|---|
| Format | Plain Markdown (`.md`), max 256 KB | Python-like `.er` script, max 256 KB |
| Runtime | Read as context by MCP-connected AI agents | Executed inside `#![forbid(unsafe_code)]` Rust AST sandbox |
| CI Action | `Ensemble-by-MizProject/ensemble-skillchecks-ci` | `Ensemble-by-MizProject/ensemble-plugin-scan-ci@v1` |
| Hosting Model | GitHub repos with sealed release tags | **GitHub Releases only**, tagged `v<MAJOR>.<MINOR>.<PATCH>` |
| Required Release Assets | `bundle-manifest.json`, `skills-index.json`, `verdict-summary.md`, checksums, archives | `<plugin-id>.er`, `plugin-manifest.json`, `behavioral-audit-report.json`, `SHA256SUMS.txt` |
| Starter Template | Community skills repo layout | `Ensemble-by-MizProject/ensemble-plugin-template-sample` |

## Versioning and Tag Rules

- Every release tag MUST match `v<MAJOR>.<MINOR>.<PATCH>` (strict SemVer, no leading zeros, no pre-release suffix).
- The version string (without leading `v`) MUST match identically in three places:
  1. `# @version: X.Y.Z` in `<plugin-id>.er`
  2. `"version": "X.Y.Z"` in `plugin-manifest.json`
  3. The GitHub Release tag `vX.Y.Z`

## 4 Required GitHub Release Assets

Each release tag `vX.Y.Z` must attach these four artifacts:

| # | Asset Filename | Purpose |
|---|---|---|
| 1 | `<plugin-id>.er` | Single-file plugin source matching `entryFile` in `plugin-manifest.json` (<= 256 KB, UTF-8, no NUL bytes, no symlinks) |
| 2 | `plugin-manifest.json` | Schema v1 declaration of plugin identity, version, metadata, and least-privilege permissions |
| 3 | `behavioral-audit-report.json` | Machine-readable CI audit report containing static audit summary, behavioral check results, and SHA-256 digest of the `.er` file |
| 4 | `SHA256SUMS.txt` | Standard `sha256sum -c` compatible digest file covering the first three assets |

Ensemble Desktop rejects any release missing an asset, carrying a mismatched SHA-256 digest, or reporting a `BLOCK` verdict.

## `plugin-manifest.json` Schema (`schemaVersion: 1`)

```json
{
  "schemaVersion": 1,
  "id": "ao3_pacing_coach",
  "name": "AO3 Pacing Coach",
  "version": "1.0.0",
  "author": "Ensemble-by-MizProject",
  "description": "Flags long paragraphs and monologue streaks with non-destructive editor overlays and linter hints.",
  "entryFile": "plugins/ao3_pacing_coach.er",
  "homepage": "https://github.com/Ensemble-by-MizProject/ensemble-plugin-template-sample",
  "license": "MIT",
  "permissions": {
    "allowEditorRead": true,
    "allowEditorWrite": false,
    "allowEditorOverlays": true,
    "allowLinterDiagnostics": true,
    "allowStorage": false,
    "allowUi": true,
    "allowNetwork": false,
    "allowBrowser": false,
    "allowExternalFiles": false,
    "allowedDomains": []
  }
}
```

### Manifest Permission Key Mapping

| `plugin-manifest.json` Key (camelCase) | Rust `PluginPermissions` Field (snake_case) | Manifest Default |
|---|---|---|
| `allowEditorRead` | `allow_editor_read` | `false` |
| `allowEditorWrite` | `allow_editor_write` | `false` |
| `allowEditorOverlays` | `allow_editor_overlays` | `false` |
| `allowLinterDiagnostics` | `allow_linter_diagnostics` | `false` |
| `allowStorage` | `allow_storage` | `false` |
| `allowUi` | `allow_ui` | `false` |
| `allowNetwork` | `allow_network` | `false` |
| `allowBrowser` | `allow_browser` | `false` |
| `allowExternalFiles` | `allow_external_files` | `false` (added with pseudo-FS; older manifests omit it and default to `false` via `#[serde(default)]`) |
| `allowedDomains` | `allowed_domains` | `[]` |

Note on `linter.*` and check count:
- `PLUGIN-DISTRIBUTION.md` currently lists 6 behavioral checks and old names `linter.report_info`/`linter.clear`. The live Rust runtime (`crates/ensemble-plugin-engine/src/behavioral.rs` and `sandbox.rs`) runs **7** behavioral checks (adding `vfs_isolation_probe`) and exposes `linter.report_error`, `linter.report_warning`, `linter.add_diagnostic`, and `linter.clear_diagnostics`. See [API Reference](api-reference.md) and [Permissions and Security](permissions-and-security.md) for the exact live contracts.

## Mandatory CI Pipeline (`ensemble-plugin-scan-ci@v1`)

Every plugin repository must run `Ensemble-by-MizProject/ensemble-plugin-scan-ci@v1` before publishing a release:

1. **Static Audit (`static_audit.py`)**:
   - File hygiene: `.er` extension, <= 256 KB, valid UTF-8, no NUL bytes, non-empty, no symlinks.
   - Header metadata (`# @name:`, `@version:`, `@author:`, `@description:`) and strict SemVer check.
   - Unicode Tag smuggling (`U+E0000..U+E007F`), Variation Selectors Supplement (`U+E0100..U+E01EF`), BiDi Trojan Source controls (`U+202A..U+202E`, `U+2066..U+2069`, `U+061C`), and invisible zero-width characters.
   - URL security (homograph, Punycode `xn--`, non-HTTPS).
   - Hijack and injection patterns (`<script`, `onerror=`, `onload=`, `eval(`, `exec(`, `__import__`, `os.system`, `subprocess.`, prompt overrides).
   - API/capability detection cross-checked against `plugin-manifest.json`.
2. **Sandboxed Behavioral Probes (`behavioral_sandbox.py`)**:
   - Safe mini-AST evaluator (never uses Python `eval` or `exec`) running top-level code, lifecycle decorators, `ui.add_button` callbacks, and `ui.add_input` submit callbacks against synthetic AO3 chapter and Work Skin CSS fixtures.
   - Supports the `json.*` namespace (`parse`, `try_parse`, `stringify`), `http.encode_component`, and `type()` parity starting in `ensemble-plugin-scan-ci` **`v1.1.0`** (`@v1`).
   - Verifies resource bounds, hook execution, permission isolation, clipboard null guarantee, HTTPS/no-redirect enforcement, and overlay/diagnostic descriptor hygiene.
   - Note: Ensemble Desktop's Rust behavioral runner additionally executes `vfs_isolation_probe` (check #7) to confirm host paths trap with `SecurityError` and `/picked/` stays denied by default.

### Standard Release Workflow

1. Update `# @version:` in `plugins/<plugin-id>.er` and `"version"` in `plugin-manifest.json`.
2. Open a pull request so `.github/workflows/plugin-release.yml` runs `ensemble-plugin-scan-ci@v1` and confirms a passing verdict.
3. Merge to default branch, then create and push an annotated SemVer tag:
   ```bash
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```
4. GitHub Actions scans the tagged commit and attaches the 4 release assets only when the verdict passes.

### Local Pre-Release Check

```bash
python3 /path/to/ensemble-plugin-scan-ci/scripts/run_action.py \
  --plugin-file plugins/<plugin-id>.er \
  --manifest-file plugin-manifest.json \
  --output-dir dist/plugin-release
```

Inspect `dist/plugin-release/verdict-summary.md`, `dist/plugin-release/behavioral-audit-report.json`, and `dist/plugin-release/SHA256SUMS.txt` before pushing a tag.

## CLI Reference (`ensemble plugin` vs `ensemble skill`)

Starting in v1.3.0, `ensemble plugin` and `ensemble skill` are **separate subcommands** (the old `skill` alias on `plugin` has been removed). See the complete [CLI Reference](../cli/README.md) for all flags and `ensemble agent` commands.

`install` and `uninstall` require enabling **CLI Plugin & Skill Installer** (`flag_cli_plugin_installer`) under **Ensemble -> Settings -> Flags** after acknowledging the experimental warning. `list` always works.

| Command | Flags / Args | Behavior |
|---|---|---|
| `ensemble plugin list` | none | Prints all installed `.er` plugins (`enabled`, `disabled`, or `quarantined`). |
| `ensemble plugin install <SOURCE>` | `-y`/`--yes`, `--overwrite` | Installs a verified `.er` plugin from the **Ensemble Marketplace** (`plugins.json`). |
| `ensemble plugin install -gh <OWNER/REPO>` | `--allow-unverified-plugins`, `-y`/`--yes`, `--overwrite` | Fetches directly from GitHub. Blocks repos missing official `ensemble-plugin-scan-ci` checks unless `--allow-unverified-plugins` is supplied (**danger**: allowing untrusted scripts can endanger your computer). |
| `ensemble plugin install --local <PATH>` | `-y`/`--yes`, `--overwrite` | Inspects a local `.er` file or directory (rejects symlinks), prints SHA-256, detected domains, capabilities (`overlays`, `diagnostics`, `browser`, `clipboard-read (returns null)`), and `LOCAL_SERVICE_WARNING` if loopback detected. Installs passing `.er` plugins with `allow_network: false`, `allow_browser: false`, and `allow_external_files: false`. |
| `ensemble plugin uninstall [TARGET]` | `-y`/`--yes` | Uninstalls an `.er` plugin (removes `.er` file, `secret_uidp` store dir, and manifest entry). Supports interactive selection or comma-separated IDs/names. |

Exit codes: `0` on success or user cancel, `1` on validation/CI gate/inspection/IO error, `2` when `flag_cli_plugin_installer` is disabled.

## Reporting Security Issues

Submit reports privately via **GitHub Private Vulnerability Reporting** (never post live exploits or malicious payloads in public issues):

- **Malicious `.er` plugin or compromised release**: `https://github.com/Ensemble-by-MizProject/ensemble-vulnerability-reports/security/advisories/new`
- **Sandbox bypass or Ensemble Desktop vulnerability**: `https://github.com/Ensemble-by-MizProject/ensemble/security/advisories/new`

## Do and Don't

| Do | Don't |
|---|---|
| Pin every release to an annotated `vMAJOR.MINOR.PATCH` tag. | Tell users to download raw `.er` files from `main` or `master`. |
| Keep version strings identical across `.er` headers, `plugin-manifest.json`, and Git tag. | Ship a manifest whose version or `entryFile` disagrees with the attached `.er` asset. |
| Attach all 4 required release assets including `SHA256SUMS.txt`. | Upload only the `.er` file without the manifest or audit report. |
| Keep `allowNetwork`, `allowBrowser`, and `allowExternalFiles` `false` unless actually needed. | Declare extra permissions "for future updates". |

## Common Errors and Recovery

| Symptom / Error | Cause | Recovery |
|---|---|---|
| `Refusing symlink path '...'` | Local install target is a symbolic link | Pass the regular `.er` file or directory directly. |
| `Unsupported file '...'. Expected a .er plugin, .md skill, or directory.` | Wrong extension passed to `--local` | Verify file ends in `.er` (plugin) or `.md` (skill). |
| `Plugin '<id>' already exists at '...'` | Existing plugin file in plugins dir and `--overwrite` not passed | Confirm prompt interactively or pass `--overwrite` intentionally. |
| `CLI plugin and skill installation is disabled.` (exit code `2`) | `flag_cli_plugin_installer` is off | Enable it in Settings -> Flags after acknowledging the warning. |
| Release rejected by Ensemble Desktop | Missing asset, SHA-256 mismatch, or `BLOCK` verdict | Re-run `ensemble-plugin-scan-ci@v1` locally, resolve all blocking findings, and publish a new patch tag. |

## Related Pages

- [Plugins Overview](README.md)
- [Permissions and Security](permissions-and-security.md)
- [API Reference](api-reference.md)
- [Skills](../skills/README.md)
- [Security Threat Model and Boundaries](../security/threat-model-and-boundaries.md)
