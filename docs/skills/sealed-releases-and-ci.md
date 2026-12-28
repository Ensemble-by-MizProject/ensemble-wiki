[Home](../../README.md) / [Skills](README.md) / Sealed Releases and CI

# Sealed Releases, Provenance, and CI

| Field | Value |
|---|---|
| Audience | Skill repository maintainers, marketplace operators, security auditors, AI agents |
| Source Crates | `ensemble-net` (`skill_fetcher.rs`), `ensemble-mcp` (`community_registry.rs`), `.github/workflows/skills-security-scan.yaml` |
| Applies To | Remote community skill repos, `ensemble-skillchecks-ci`, Ensemble Desktop v1.3.0+ |

Mutable Git branches (`main`, `origin`) can receive unexpected commits or payload drift after human review. Ensemble retired mutable branch-based fetching (`main` XOR `origin` fallback) in favor of **immutable sealed release tags** produced by `ensemble-ci-checks` (`Ensemble-by-MizProject/ensemble-skillchecks-ci`) and discovered with zero GitHub REST API quota usage.

---

## Zero-Quota `info/refs` Tag Discovery

Instead of calling `api.github.com/repos/{owner}/{repo}/branches` (limited to 60 unauthenticated requests/hour per IP), Ensemble queries Git Smart HTTP directly:

```text
GET https://github.com/{owner}/{repo}.git/info/refs?service=git-upload-pack
```

Parser behavior (`crates/ensemble-net/src/skill_fetcher.rs`):
- Parses Git `pkt-line` framing (4-hex-digit lengths, `0000` flush packets, NUL-delimited capabilities) with zero `git` binary dependency.
- Ignores all branch refs (`refs/heads/*`) completely.
- Reads only `refs/tags/` entries matching the exact sealed tag format.
- Prefers peeled commit SHAs (`refs/tags/<tag>^{}`) for annotated tags so downloads always pin to the commit tree.
- Selects the highest tag sorted lexicographically by `(major, minor, patch, date_yyyymmdd, raw)`.

### Sealed Release Tag Format

```text
v<MAJOR>.<MINOR>.<PATCH>-<YYYYMMDD>.<12-lowercase-hex>
```

Example: `v1.2.0-20261225.a1b2c3d4e5f6`

Strict validation rules in `parse_sealed_release_tag`:
- Must begin with lowercase `v`.
- `MAJOR`, `MINOR`, `PATCH` must be ASCII digits with no leading zeros (except `"0"`).
- Separated from suffix by `-`.
- `YYYYMMDD` must be exactly 8 ASCII digits.
- Separated from checksum prefix by `.`.
- Checksum prefix must be exactly 12 lowercase hex characters (`0-9`, `a-f`).

### Discovery Error Codes

| Error Code | Condition |
|---|---|
| `NO_SEALED_RELEASE_TAG` | Repository has no valid `refs/tags/vMAJOR.MINOR.PATCH-YYYYMMDD.<12hex>` tag (or none pointing to the requested commit SHA). |
| `INVALID_SEALED_TAG` | Requested tag string fails `parse_sealed_release_tag`. |
| `TAG_NOT_FOUND` | Requested valid sealed tag does not appear in repository `info/refs`. |
| `INVALID_COMMIT_SHA` | Requested commit SHA is not a 40-character hex string. |

---

## `bundle-manifest.json` Verification

Before staging or installing any skill from a sealed release, Ensemble downloads:

```text
https://github.com/{owner}/{repo}/releases/download/{releaseTag}/bundle-manifest.json
```

Schema (`SealedBundleManifest`):

```json
{
  "schemaVersion": "1",
  "versionId": "v1.2.0-20261225.a1b2c3d4e5f6",
  "tagName": "v1.2.0-20261225.a1b2c3d4e5f6",
  "commitSha": "0123456789abcdef0123456789abcdef01234567",
  "generatedAt": "2026-12-25T04:00:00Z",
  "repository": "alice-writes/slow-burn-skills",
  "verdict": "PASS",
  "contentSha256": "a1b2c3d4e5f60000000000000000000000000000000000000000000000000000",
  "skills": [
    {
      "slug": "slow-burn-pacing",
      "author": "alice-writes",
      "uri": "ensemble://skills/community/alice-writes/slow-burn-pacing",
      "path": "slow-burn-pacing/SKILL.md",
      "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "verdict": "PASS",
      "declaredVersion": "1.2.0",
      "category": "craft",
      "subcategory": "pacing-and-structure",
      "fandom": "Original Fiction",
      "tags": ["romance", "slow-burn", "pacing"]
    }
  ]
}
```

Checks enforced by `validate_sealed_bundle_manifest`:
1. `release_tag` passes `parse_sealed_release_tag`.
2. `verdict` is `"PASS"` or `"WARN"` (anything else fails).
3. `manifest.versionId == parsed_tag.raw`.
4. If `tagName` is present and non-empty, `manifest.tagName == parsed_tag.raw`.
5. `contentSha256` is a 64-character hex SHA-256 digest starting with the 12-char `content_sha_prefix` from the tag.
6. If both `manifest.commitSha` and `expected_commit_sha` are present, they match case-insensitively.

### Deterministic Pack Digest

`compute_pack_content_sha256` sorts `(slug, lowercase_sha256)` pairs and hashes:

```text
<slug>\t<sha256>\n
```

For single-skill installs, `verify_single_skill_against_sealed_manifest` confirms the slug exists in `manifest.skills`, has verdict `PASS` or `WARN`, and matches `entry.sha256`.

---

## Bounded In-Memory Fetch Limits and Redirect Allowlists

All remote downloads happen strictly in memory with zero disk writes prior to human review approval.

| Constant | Limit | Applies To |
|---|---|---|
| `MAX_FEED_BYTES` | `5 MiB` (`5,242,880` B) | `catalog.json`, `plugins.json`, `revocations.json` |
| `MAX_INFO_REFS_BYTES` | `1 MiB` (`1,048,576` B) | Git Smart HTTP `info/refs` response |
| `MAX_MANIFEST_BYTES` | `1 MiB` (`1,048,576` B) | `bundle-manifest.json` |
| `MAX_COMPRESSED_ZIP_BYTES` | `5 MiB` (`5,242,880` B) | `codeload.github.com` ZIP archive |
| `MAX_UNCOMPRESSED_ZIP_BYTES` | `10 MiB` (`10,485,760` B) | Total decompressed bytes across extracted ZIP entries |
| `MAX_SKILL_MARKDOWN_BYTES` | `256 KiB` (`262,144` B) | Single `SKILL.md` file (raw or from ZIP) |
| `MAX_SKILLS_PER_REPO` | `100` | Maximum `<slug>/SKILL.md` entries extracted per repo |
| `REQUEST_TIMEOUT` | `15s` | All GitHub and feed requests |
| `HEALTH_TIMEOUT` | `3s` | Optional `/api/health` portal reachability check |
| Redirect hop limit | `3` | Custom `reqwest::redirect::Policy` (`attempt.previous().len() >= 3`) |

### Allowed HTTPS Redirect Hosts

| Client | Allowed Hosts |
|---|---|
| GitHub client (`build_github_client`) | `github.com`, `codeload.github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` |
| Feed client (`build_feed_client`) | `raw.githubusercontent.com`, `cdn.jsdelivr.net` (plus `http://127.0.0.1:<port>` or `http://localhost:<port>` in debug builds only) |

Note: Release builds always ignore `ENSEMBLE_MARKETPLACE_*` environment overrides.

### ZIP Extraction Safety (`extract_skills_from_zip_bytes`)

- Strips the single root archive directory (`<repo>-<commit_sha>/`).
- Rejects `\`, leading `/`, `\0`, `..` path segments, and symlinks (`entry.is_symlink()` or Unix mode `(mode & 0o170000) == 0o120000`).
- Accepts only exact 3-segment `<root>/<slug>/SKILL.md` entries whose `<slug>` passes `validate_slug_chars`.
- Tracks non-Markdown files inside candidate skill folders in `extra_non_md_files` as non-blocking warnings.
- Bounds decompression using `(&mut entry).take((read_cap + 1) as u64)` so ZIP header sizes are never blindly trusted.

---

## Local Provenance (`community_sources.json`)

Written atomically with `write_private_file` (`0600` Unix / owner-only DACL Windows) at `~/.config/Ensemble/skills/community_sources.json`:

```json
{
  "schemaVersion": 1,
  "skills": {
    "alice-writes/slow-burn-pacing": {
      "repo": "alice-writes/slow-burn-skills",
      "ownerId": 12345678,
      "branch": "main",
      "releaseTag": "v1.2.0-20261225.a1b2c3d4e5f6",
      "commitSha": "0123456789abcdef0123456789abcdef01234567",
      "version": "1.2.0",
      "sha256": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "installedAt": "2026-12-25T05:10:00Z",
      "installMode": "single"
    }
  }
}
```

- `installMode` values: `"single"`, `"pack-selected"`, `"local-archive"`, `"local-md"`.
- Offline `.tar.gz`/`.tgz` and `.zip` skill package imports (`crates/ensemble-mcp/src/skill_archive.rs`) enforce the same archive safety guards (5 MiB compressed, 10 MiB uncompressed, zero symlinks/hardlinks/traversal/scripts), verify `contentSha256` (`<slug>\t<sha256>\n`) when CI manifests are present, and require bundled YAML frontmatter (`name`, `author`, `version`, `description`) on every imported skill.
- Collision detection warns and requires explicit overwrite when `<author>/<slug>` already exists from a local `.md` import or a different repo under the same owner.
- Manual update checks group installed skills by `repo`, probe `info/refs` once per repo, and fetch only installed skills when `commitSha` changes. If `sha256` changed without a SemVer `version` bump, the review modal warns explicitly.

---

## CI Workflow (`.github/workflows/skills-security-scan.yaml`)

Ensemble's own repository runs **Skills Security Scan** on `ubuntu-24.04` with least-privilege `permissions: contents: read` and SHA-pinned GitHub Actions:

1. **Triggers:** `pull_request` and `push` touching `resources/agent-kit/**`, `crates/ensemble-mcp/src/skill_security.rs`, `crates/ensemble-mcp/src/skills_bundle.rs`, `crates/ensemble-mcp/src/bin/skill_scanner.rs`, `crates/ensemble-core/src/prompt_guard.rs`, or the workflow file itself, plus `workflow_dispatch`.
2. **Verify Zero Unexpected Script Extensions:** Fails if any `.sh`, `.py`, `.js`, `.mjs`, `.cjs`, `.ts`, `.ps1`, `.psm1`, `.bat`, `.cmd`, or `.exe` file exists under `resources/agent-kit`.
3. **Run `skill-scanner` Binary:**
   `cargo run --locked -p ensemble-mcp --bin skill-scanner -- resources/agent-kit/skills resources/agent-kit/agy-plugin/rules`
4. **Run Validator Tests:**
   - `test_all_bundled_skills_pass_security_validation_and_include_rule_of_thumb`
   - `test_skill_security_rejects_non_md_injections_links_and_cli`
   - `test_skill_scanner_cli_accepts_clean_and_rejects_malicious_files`

---

## Common Errors and Recovery

| Error | Cause | Recovery |
|---|---|---|
| `NO_SEALED_RELEASE_TAG` | Repo only has branches or unsealed tags like `v1.0.0` | Run `Ensemble-by-MizProject/ensemble-skillchecks-ci` to generate and push a sealed `vX.Y.Z-YYYYMMDD.<12hex>` tag and GitHub Release. |
| `Sealed release manifest ... returned HTTP 404` | Tag exists without an attached `bundle-manifest.json` release asset | Re-run the release sealing workflow so `bundle-manifest.json` is uploaded to the GitHub Release. |
| `Manifest contentSha256 prefix does not match sealed tag suffix` | Tag suffix does not match the first 12 hex chars of `contentSha256` | Regenerate the release from CI; never hand-edit `bundle-manifest.json` or manually create sealed tags. |
| `Blocked redirect outside the GitHub HTTPS allowlist` | Redirect pointed to a non-GitHub or `http://` host | Host skill repos directly on `https://github.com/<owner>/<repo>`. |
| `Skill 'X' already exists from a local .md import` | Local and remote skills share `<author>/<slug>` | Confirm explicit overwrite in the review modal or uninstall the conflicting local skill first. |

---

## Related Pages

- [Skills Overview](README.md)
- [Authoring `SKILL.md`](authoring-skill-md.md)
- [Security Scanner Rules](security-scanner-rules.md)
- [Do's and Don'ts](dos-and-donts.md)
- [Marketplace Submission and CI](../marketplace/submission-and-ci.md)
- [CLI Reference](../cli/README.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
