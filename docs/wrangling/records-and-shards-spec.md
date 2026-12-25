[Home](../../README.md) / Wrangling / Public Wrangling Records and Shards

# Public Wrangling Records and Shards Specification

| Field | Value |
|---|---|
| Audience | Tag wranglers, contributors, autocomplete tooling developers, AI agents |
| Source Crates | `ensemble-net` (`crates/ensemble-net/src/wrangling.rs`) |
| Applies To | `Ensemble-by-MizProject/ensemble-public-wrangling-records`, Ensemble Desktop v1.3.0+ |

Ensemble powers offline-capable AO3 tag autocomplete (fandoms, characters, relationships, and freeform tags) using a bundled starter index plus optional, strictly validated JSON release shards from `Ensemble-by-MizProject/ensemble-public-wrangling-records`.

---

## Release Discovery and Strict SemVer Tags

To avoid GitHub REST API rate limits, Ensemble discovers the latest wrangling release over Git Smart HTTP:

```text
GET https://github.com/Ensemble-by-MizProject/ensemble-public-wrangling-records.git/info/refs?service=git-upload-pack
```

- Parses `refs/tags/<tag>` lines (preferring peeled `^{}` commit SHAs for annotated tags).
- Ignores all branches (`refs/heads/*`).
- Validates strict SemVer tags via `parse_strict_semver_tag`: exact `v<MAJOR>.<MINOR>.<PATCH>` (three `u64` segments, no prerelease or build suffix).
- Selects the highest `(major, minor, patch)` version tuple.

### Download URLs

- Manifest: `https://github.com/{owner}/{repo}/releases/download/{tag}/manifest.json`
- Shard: `https://github.com/{owner}/{repo}/releases/download/{tag}/{shard.filename}`

### Hard Safety Caps and Redirect Allowlist

| Constant | Limit |
|---|---|
| `MAX_WRANGLING_INFO_REFS_BYTES` | `1 MiB` (`1,048,576` B) |
| `MAX_WRANGLING_MANIFEST_BYTES` | `1 MiB` (`1,048,576` B) |
| `MAX_WRANGLING_SHARD_BYTES` | `4 MiB` (`4,194,304` B) |
| `MAX_WRANGLING_SHARDS` | `128` shards per manifest |
| `MAX_ENTRIES_PER_SHARD` | `25,000` entries per shard |
| `REQUEST_TIMEOUT` | `15s` |
| Max redirects | `5` hops (`attempt.previous().len() >= 5`) |

Allowed HTTPS redirect hosts: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. Non-HTTPS redirects are blocked immediately.

---

## JSON-Only Validation and SHA-256 Verification

Every remote and cached wrangling file passes four strict checks before being parsed or stored:

1. **Filename validation (`validate_json_asset_filename`):**
   - Non-empty, max `120` characters.
   - Must end in lowercase `.json`.
   - Must not contain `/`, `\`, `..`, or `\0`.
   - Only lowercase ASCII letters (`a-z`), digits (`0-9`), `.`, `-`, and `_`.
2. **Content-Type validation (`validate_json_content_type`):**
   - Permits missing header, `application/json`, `text/plain`, `application/octet-stream`, or any `*+json` media type.
   - Rejects HTML, ZIP, JavaScript, or other unexpected MIME types.
3. **JSON-only body check (`validate_json_only_bytes`):**
   - Non-empty, within byte cap, zero `\0` bytes.
   - Strips optional UTF-8 BOM (`EF BB BF`).
   - First non-whitespace byte must be `{` or `[`.
   - Must be valid UTF-8.
4. **Size, SHA-256, and schema check:**
   - Exact byte length must match `shard.byteSize`.
   - Computed lowercase 64-char hex SHA-256 must match `shard.sha256` (case-insensitive).
   - `schemaVersion` must equal `1` and `category` must match `shard.category`.

If any shard fails verification during `sync_from_github_release`, the existing local cache is left untouched. If a cached shard is tampered with on disk, `load_index()` rejects the cache and falls back safely to the bundled starter index (`source: "bundled-starter"`).

---

## Schemas

### `manifest.json` (`WranglingManifest`)

```json
{
  "schemaVersion": 1,
  "repository": "Ensemble-by-MizProject/ensemble-public-wrangling-records",
  "releaseTag": "v1.0.0",
  "commitSha": "0123456789abcdef0123456789abcdef01234567",
  "generatedAt": "2026-12-25T00:00:00Z",
  "totals": {
    "fandoms": 1200,
    "characters": 4500,
    "relationships": 1800,
    "freeforms": 900
  },
  "shards": [
    {
      "category": "fandoms",
      "bucket": 1,
      "filename": "wrangling-fandoms-01.json",
      "count": 1200,
      "byteSize": 98412,
      "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "minKey": "A...",
      "maxKey": "Z..."
    }
  ]
}
```

Valid `category` values (`WranglingTagKind::from_category`):
- `"fandom"` / `"fandoms"` -> `Fandom`
- `"character"` / `"characters"` -> `Character`
- `"relationship"` / `"relationships"` -> `Relationship`
- `"freeform"` / `"freeforms"` / `"tag"` / `"tags"` -> `Freeform`

### Shard File (`wrangling-<category>-<bucket>.json`)

```json
{
  "schemaVersion": 1,
  "category": "characters",
  "bucket": 1,
  "entries": [
    {
      "name": "Furina (Genshin Impact)",
      "aliases": ["Furina", "Focalors"],
      "fandoms": ["Genshin Impact (Video Game)"]
    }
  ]
}
```

---

## Local Cache Layout

Stored at `AppPaths::app_config_dir()/wrangling_cache/` (written via `write_private_file`):

| File | Purpose |
|---|---|
| `manifest.json` | Verified release manifest |
| `wrangling-*.json` | Verified JSON data shards |
| `cache_meta.json` | `{ installedTag, latestAvailableTag, lastCheckedAt, lastSyncedAt, lastError }` |

When syncing a new release, old `wrangling-*.json` files are removed only after **every** incoming shard downloads and passes SHA-256 and schema verification.

---

## Search Scoring and Fandom Boosting

`LoadedWranglingIndex::search_with_context` returns between `1` and `40` `WranglingSuggestion` entries sorted by `(score, index)` ascending (lower score ranks higher).

### Text Match Scores (`score_entry_text`)

| Match Type | Score | `matchedAlias` Set? |
|---|---|---|
| Exact canonical `name` match | `0` | No |
| Canonical `name` starts with query | `10` | No |
| Any alphanumeric word in `name` starts with query | `20` | No |
| Any alias starts with query | `30` | Yes |
| Canonical `name` contains query | `40` | No |
| Any alias contains query | `50` | Yes |

### Fandom Context Boosting

When `fandom_context` is non-empty and `kind` is `Character` or `Relationship`:
- **Empty query (`q == ""`):** Returns only entries matching an active fandom (`base_score = 0`).
- **Non-empty query:** Entries matching an active fandom receive a **`-100` score bonus**, ranking ahead of non-matching exact matches.

---

## Dynamic Relationship Synthesis (`/` and `&`)

For `Relationship` queries, after matching predefined ships from `relationships`, Ensemble dynamically synthesizes romantic (`/`) and platonic (`&`) pairs using an augmented character pool (project `character_context` entries first, then indexed characters, deduplicating by canonical name/alias).

Synthesized suggestions set `synthesized: true`.

### Branch A: Explicit Pair Separator (`/` or `&`)

Triggered when `query` contains `/` or `&` (uses the last occurrence via `rfind`):
- Resolves `left_raw` against the character pool (exact name or alias) to its canonical name and fandoms.
- Scores every other partner in the pool against `right_raw` (empty right side accepts all partners with text score `0`).
- Priority adjustments:
  - Partner is in project `character_context`: `-200`
  - Partner shares a fandom with `active_fandoms` or `left_fandoms`: `-100`
- Formats romantic pairs as `<Left>/<Right>` (no spaces) and platonic pairs as `<Left> & <Right>` (spaces around `&`).

### Branch B: No Separator Present

1. **Empty query with 2+ `character_context` characters:** Generates both `A/B` and `A & B` for all pairs in context (reserving up to `4` slots when `active_fandoms` is empty and results are full).
2. **Non-empty query with fewer than 6 predefined results:**
   - Finds the top matching character in the pool (`-200` in context, `-100` active fandom match, plus text score).
   - Pairs that character with every other context character (`/` and `&`).
   - Emits two interactive pair starters with `completionPrefix`: `<Top>/...` (`"<Top>/"`) and `<Top> & ...` (`"<Top> & "`).
   - Fallback (when no context partner exists): appends up to `2` same-fandom romantic co-star pairs (`<Top>/<Co>`).

---

## Contributing Wrangling Records

Submit new fandoms, canonical character names, aliases, or ship tags through the GitHub Issue templates at:

```text
https://github.com/Ensemble-by-MizProject/ensemble-public-wrangling-records/issues/new/choose
```

Keep submissions aligned with official AO3 canonical tag formatting (exact capitalization, parenthetical disambiguation, `/` for romantic, `&` for platonic).

---

## Common Errors and Recovery

| Error / Behavior | Cause | Recovery |
|---|---|---|
| `No strict SemVer release tags (vX.Y.Z)` | Repo lacks a `vMAJOR.MINOR.PATCH` tag | Publish a strict SemVer tag (`v1.0.0`) with attached `manifest.json` and shard JSON assets. |
| `Blocked unexpected Content-Type` | Server returned HTML error page or ZIP instead of JSON | Confirm the release asset URL points to a raw `.json` file on GitHub Releases. |
| `Shard '...' SHA-256 verification failed` | Download corrupted or manifest digest stale | Re-run release packaging so `manifest.json` hashes match uploaded shards. |
| Autocomplete shows `bundled-starter` unexpectedly | Local cache missing, corrupt, or tampered | Trigger a manual wrangling sync in Settings to refresh verified shards. |

---

## Related Pages

- [Skills Overview](../skills/README.md)
- [Marketplace Submission and CI](../marketplace/submission-and-ci.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
- [Home](../../README.md)
