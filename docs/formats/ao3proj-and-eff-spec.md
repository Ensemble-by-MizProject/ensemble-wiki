[Home](../../README.md) / Formats / `.ao3proj` and `.eff` Specification

# `.ao3proj` and `.eff` Archive Specification

| Field | Value |
|---|---|
| Audience | Format implementers, backup/export tool authors, security auditors, AI agents |
| Source Crates | `ensemble-core` (`archive.rs`, `serializer.rs`, `crypto.rs`, `agentic.rs`, `project.rs`) |
| Applies To | Ensemble Desktop v1.3.0+, legacy v1.1/v1.2 migration |

Ensemble persists projects as pure-Rust, in-memory-decompressed archive containers with zero external subprocesses.

---

## Container Formats and Magic Bytes

| Format | Enum (`ProjectFormatType`) | Magic Header | Status / Notes |
|---|---|---|---|
| PKZIP `.ao3proj` | `ModernArchiveZip` | `50 4B 03 04` (`ZIP_MAGIC`), `50 4B 05 06` (`ZIP_EMPTY_MAGIC`), `50 4B 07 08` (`ZIP_SPANNED_MAGIC`) | Standard portable Deflate archive (Unix entry mode `0600`). |
| Zstandard `.ao3proj` | `ModernArchiveZstd` | `28 B5 2F FD` (`ZSTD_MAGIC`) | Zstandard (level 3) compressed GNU TAR container. Beta native codec option; note `ProjectSaveOptions::default()` sets `use_zstd: true`, while UI defaults may select PKZIP for broad tool compatibility. |
| Ensemble Fanfic File `.eff` | `EnsembleFanficFileEff` | `45 46 46 01 54 41 4B 4F 30 33 0D 0A` (`b"EFF\x01TAKO03\r\n"`) | Beta Preview (gated by Settings > Flags). Prefixes a TAR+ZSTD or PKZIP payload and embeds a `mimetype` entry equal to `application/vnd.ensemble.takoluka+eff`. |
| Legacy JSON v1 `.ao3proj` | `LegacyJsonV1` | Optional UTF-8 BOM + whitespace + `{` or `[` | Disabled by default (planned removal in 1.5.x). Enable in Settings > Flags to open and re-save as modern archive. |

### `.eff` MIME Type

```text
EFF_MAGIC     = b"EFF\x01TAKO03\r\n"   (12 bytes)
EFF_MIME_TYPE = "application/vnd.ensemble.takoluka+eff"
```

When saving `.eff`, `compress_eff_archive` inserts `"mimetype"` containing `EFF_MIME_TYPE`, encodes the inner TAR+ZSTD or PKZIP container, and prepends `EFF_MAGIC`.

---

## Archive Extraction Safety Caps

Enforced by `ZstdArchive` in `crates/ensemble-core/src/archive.rs` before any file is parsed:

| Constant | Limit | Protection |
|---|---|---|
| `MAX_COMPRESSED_ARCHIVE_BYTES` | `128 MiB` (`134,217,728` B) | Rejects oversized compressed files before full read |
| `MAX_DECOMPRESSED_ARCHIVE_BYTES` | `256 MiB` (`268,435,456` B) | Caps cumulative extracted bytes across all entries |
| `MAX_ARCHIVE_ENTRY_BYTES` | `64 MiB` (`67,108,864` B) | Caps each individual file via bounded `.take()` reader |
| `MAX_ARCHIVE_ENTRIES` | `4,096` | Prevents inode/memory exhaustion via entry flooding |
| `MAX_DECOMPRESSION_RATIO` | `100x` | Zip-bomb guard (enforced once output exceeds `RATIO_CHECK_MIN_BYTES`) |
| `RATIO_CHECK_MIN_BYTES` | `1 MiB` (`1,048,576` B) | Avoids false positives on tiny compressible text files |

Path and entry hygiene (`validate_archive_entry_path`):
- Rejects `\0` and all control characters.
- Normalizes `\` to `/`, rejects leading `/` and Windows drive prefixes (`C:`).
- Strips leading `./`, rejects empty segments, `.`, and `..`.
- Rejects symlinks and non-regular TAR entries (FIFO, device, hardlink).
- Writes saved archives with `write_private_file` (`0600` Unix / owner-only DACL Windows).

---

## Archive Directory Layout

```text
mimetype                              # (.eff only) "application/vnd.ensemble.takoluka+eff"
metadata.xml                          # Core project metadata, chapter index, manifests
history.cmt                           # Human-readable snapshot/commit log
history/
  <hash>.diff                         # Snapshot diff files
chapters/
  chapter_1.html                      # 1-based chapter HTML files (saved in chapter order)
  chapter_2.html
stylesheet/
  workskin.css                        # Scoped AO3 #workskin CSS
lore/
  metadata.xml                        # Lore summary counts & timestamps
  lore_data.json                      # Lore entities
  history.json                        # Timeline events
  conflicts.json                      # Open continuity conflicts
  resolved.json                       # Resolved canon rulings
  plans.json                          # Arc/chapter plans
  references.json                     # Canon citations
  graphs/
    data.grph                         # Default visual lore graph (GRPH_MAGIC_BYTES + DSL)
    <name>.grph                       # Optional named graphs
plugin-assets/
  <plugin_id>/<filename>              # Per-plugin project-embedded binary/text assets
agentic-datas/
  index.json                          # Quota usage, limits, shared & per-agent file index
  agent_model_history.xml             # Audit log of AI/user edits
  agentifiers.json                    # AES-256-CBC-HMAC-SHA256 encrypted agent registry
  shared/<rel_path>                   # Cross-agent workspace notes (5 MiB total cap)
  <agent_name>/<rel_path>             # Per-agent workspace files (20 MiB total cap)
```

---

## `metadata.xml` Schema

Root element:
- `.ao3proj`: `<ao3project version="2.0">` (loader also accepts `<project>` and `<ensembleproject>`).
- `.eff`: `<ensembleproject version="3.0" format="eff" mime="application/vnd.ensemble.takoluka+eff">`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ao3project version="2.0">
    <metadata>
        <title>Example Story</title>
        <author>alice</author>
        <rating>Teen And Up Audiences</rating>
        <archiveWarnings>
            <warning>No Archive Warnings Apply</warning>
        </archiveWarnings>
        <categories>
            <category>Gen</category>
        </categories>
        <fandoms>
            <fandom>Original Work</fandom>
        </fandoms>
        <relationships>
            <relationship>Character A &amp; Character B</relationship>
        </relationships>
        <characters>
            <character>Character A</character>
        </characters>
        <tags>
            <tag>Found Family</tag>
        </tags>
        <created>2026-12-25T00:00:00+00:00</created>
        <modified>2026-12-25T05:00:00+00:00</modified>
        <lastModifiedBy>alice</lastModifiedBy>
        <lastModifiedAt>2026-12-25T05:00:00+00:00</lastModifiedAt>
    </metadata>
    <chapters>
        <chapter id="uuid-here" order="0" file="chapters/chapter_1.html">Chapter 1</chapter>
    </chapters>
    <stylesheets>
        <stylesheet file="stylesheet/workskin.css"/>
    </stylesheets>
    <agentic-datas enabled="true" index="agentic-datas/index.json"
        history="agentic-datas/agent_model_history.xml"
        agentifiers="agentic-datas/agentifiers.json"
        sharedBytes="0" localizedBytes="0"
        maxSharedBytes="5242880" maxLocalizedBytes="20971520"/>
    <lore enabled="true" version="1.0" defaultGraph="lore/graphs/data.grph"
        metadata="lore/metadata.xml" entityCount="0" conflictCount="0" planCount="0"/>
</ao3project>
```

---

## Plugin Assets (`plugin-assets/<plugin_id>/<filename>`)

Validated by `Ao3Project::validate_plugin_asset_rel_path`:

| Constraint | Value |
|---|---|
| `MAX_PLUGIN_ASSET_FILE_BYTES` | `16 MiB` (`16,777,216` B) per asset file |
| `MAX_PLUGIN_ASSETS_TOTAL_BYTES` | `64 MiB` (`67,108,864` B) across the entire project |
| `MAX_PLUGIN_ASSET_FILENAME_CHARS` | `96` characters |
| `plugin_id` rules | 1 to 64 chars, ASCII alphanumeric / `_` / `-`, cannot start with `.` |
| `filename` rules | 1 to 96 chars, ASCII alphanumeric / `.` / `_` / `-`, cannot start with `.`, no `..`, `/`, `\`, or `\0` |

---

## `agentic-datas/` Quotas and Structures

Enforced on both write and archive deserialization (`crates/ensemble-core/src/agentic.rs`):

| Constant | Value | Scope |
|---|---|---|
| `MAX_SHARED_BYTES` | `5 MiB` (`5,242,880` B) | Total bytes under `agentic-datas/shared/` |
| `MAX_LOCALIZED_BYTES` | `20 MiB` (`20,971,520` B) | Total bytes across all `agentic-datas/<agent_name>/` folders |

Path and name sanitization:
- `sanitize_path` normalizes `\` to `/`, removes leading `/`, drops `.`, and pops segments on `..` (never escaping the namespace).
- `sanitize_agent_name` lowercases and retains only ASCII alphanumeric, `_`, and `-` (falling back to `"default_agent"`).

`agentic-datas/index.json` records `version` (`"1.0"`), `projectIdentifier`, `lastUpdated`, `limits`, `usage`, `sharedFiles[]`, and `agents{}`.

`agentic-datas/agent_model_history.xml` stores `<agent-model-history version="1.0" projectIdentifier="...">` with `<entry id timestamp agent model role action [chapterIndex] [wordCountDelta]><summary>...</summary>[<details>...</details>]</entry>`.

---

## Cryptographic Envelope (`AesCipher`)

Used to encrypt `agentic-datas/agentifiers.json` and export/import protected agent identity bundles (`crates/ensemble-core/src/crypto.rs`).

Algorithm: **Encrypt-then-MAC** using **AES-256-CBC (PKCS#7)** + **HMAC-SHA256** + **PBKDF2-SHA256**.

```json
{
  "cipher": "aes-256-cbc-hmac-sha256",
  "version": 2,
  "iterations": 600000,
  "salt": "<base64 16 bytes>",
  "iv": "<base64 16 bytes>",
  "ciphertext": "<base64 bytes>",
  "hmac": "<base64 32 bytes>"
}
```

| Constant / Parameter | Value | Notes |
|---|---|---|
| `cipher` | `"aes-256-cbc-hmac-sha256"` | Verified before decryption |
| `salt` / `iv` | `16` bytes each | Random via `rand::thread_rng()` |
| Derived key material | `64` bytes | Bytes `0..32` = AES-256 enc key; bytes `32..64` = HMAC-SHA256 mac key |
| MAC construction | `HMAC-SHA256(mac_key, salt \|\| iv \|\| ciphertext)` | Verified with constant-time `ct_ne` before AES decryption |
| Envelope v1 (read-only compat) | `1,024` iterations | Legacy Ensemble v1.1/v1.2 (`iterations` field omitted) |
| Envelope v2 (default secret) | `10,000` iterations | Used when passphrase is empty (`default_project_secret()`) |
| Envelope v2 (user passphrase) | `600,000` iterations | Current OWASP-aligned PBKDF2 work factor |
| Allowed v2 range | `1,024` .. `2,000,000` | Out-of-range counts are rejected to prevent DoS |

Note: The empty-passphrase default key (`b"Ensemble::Agentic::IdentityMasterSecret::v1"`) is a hardcoded public constant intended only for obfuscation/integrity of project metadata, not secrecy against someone with the file. Pass a user passphrase when confidentiality is required.

---

## Legacy JSON v1 Schema

Accepted only when `allow_legacy_json: true`:

```json
{
  "formatVersion": 1,
  "title": "Legacy Story",
  "workSkinCss": "",
  "chapters": [
    { "id": "uuid", "title": "Chapter 1", "order": 0, "html": "<p>Text</p>" }
  ]
}
```

Projects loaded from Legacy JSON v1 set `project.is_legacy_format = true` so the UI prompts authors to migrate via Save As.

---

## Common Errors and Recovery

| Validation Stage / Error | Cause | Recovery |
|---|---|---|
| `INVALID_MAGIC_BYTES` | File is not `.eff`, ZSTD, PKZIP, or Legacy JSON v1 | Check file extension/corruption or restore from backup snapshot. |
| `Ensemble Fanfic File (.eff) support is currently a Beta Preview` | `.eff` flag disabled in Settings > Flags | Enable **Ensemble Fanfic File (.eff) Format & MIME Scheme (Beta Preview)**. |
| `Legacy JSON .ao3proj format is disabled by default` | Legacy JSON flag disabled | Enable **Legacy JSON .ao3proj Support**, open, then Save As modern archive. |
| `MISSING_MANIFEST` | Archive lacks `metadata.xml` | Verify zip layout; `metadata.xml` must sit at archive root (not nested in a folder). |
| `AGENTIC_DATA_QUOTA_EXCEEDED` | Shared > `5 MiB` or localized > `20 MiB` | Prune old agent scratch files inside the archive before reopening. |
| `HMAC verification failed` | Wrong passphrase or tampered envelope JSON | Confirm passphrase and verify file integrity. |

---

## Related Pages

- [AO3 HTML and Work Skin](ao3-html-and-workskin.md)
- [Lore Graph Overview](../lore-graph/README.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
- [MCP Server Reference](../mcp/README.md)
