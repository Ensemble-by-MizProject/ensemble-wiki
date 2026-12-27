[Home](../../README.md) / Marketplace / Submission and CI

# Marketplace Submission, Feeds, and CI

| Field | Value |
|---|---|
| Audience | Skill and plugin publishers, marketplace maintainers, security auditors |
| Source Crates | `ensemble-mcp` (`community_registry.rs`), `ensemble-net` (`skill_fetcher.rs`) |
| Applies To | `ensemble-marketplace-repository`, `ensemble-vulnerability-reports`, `mizproject-web`, Ensemble Desktop |

Ensemble's marketplace uses static, Git-backed JSON feeds (`schemaVersion: 1`) hosted on public GitHub repositories so clients never rebuild websites or exhaust API quotas.

---

## Canonical Repositories and Endpoints

| Component | Primary URL / Repo | CDN Fallback |
|---|---|---|
| Marketplace Registry | `https://github.com/Ensemble-by-MizProject/ensemble-marketplace-repository` | N/A (source repo) |
| Skills Catalog (`catalog.json`) | `https://raw.githubusercontent.com/Ensemble-by-MizProject/ensemble-marketplace-repository/main/catalog.json` | `https://cdn.jsdelivr.net/gh/Ensemble-by-MizProject/ensemble-marketplace-repository@main/catalog.json` |
| Plugins Catalog (`plugins.json`) | `https://raw.githubusercontent.com/Ensemble-by-MizProject/ensemble-marketplace-repository/main/plugins.json` | `https://cdn.jsdelivr.net/gh/Ensemble-by-MizProject/ensemble-marketplace-repository@main/plugins.json` |
| Revocations (`revocations.json`) | `https://raw.githubusercontent.com/Ensemble-by-MizProject/ensemble-vulnerability-reports/main/revocations.json` | `https://cdn.jsdelivr.net/gh/Ensemble-by-MizProject/ensemble-vulnerability-reports@main/revocations.json` |
| Web Portal (`mizproject-web`) | `https://mizproject.bluepearl394.workers.dev` | Secondary static mirror on Vercel |

In debug builds only, `ENSEMBLE_MARKETPLACE_CATALOG_URL`, `ENSEMBLE_MARKETPLACE_PLUGINS_URL`, `ENSEMBLE_MARKETPLACE_REVOCATIONS_URL`, and `ENSEMBLE_MARKETPLACE_WEB_URL` accept `http://127.0.0.1:<port>` or `http://localhost:<port>` loopback overrides. Release builds ignore all overrides.

---

## ETag / `304 Not Modified` Conditional Sync

`fetch_feed_json` (`crates/ensemble-net/src/skill_fetcher.rs`) minimizes bandwidth and respects offline resilience:

1. Sends `If-None-Match: <cached_etag>` with `User-Agent: Ensemble-Desktop/1.3.0` and a `15s` timeout.
2. Enforces `MAX_FEED_BYTES` (`5 MiB`) and restricts redirects (max `3` hops) strictly to `raw.githubusercontent.com` and `cdn.jsdelivr.net`.
3. On HTTP `304 Not Modified`, reuses cached `catalog_cache.json` or `revocations_cache.json` without re-downloading.
4. If primary (`raw.githubusercontent.com`) fails, automatically falls back to `cdn.jsdelivr.net`.
5. Local caches are stored privately via `write_private_file` (`0600` Unix / owner-only DACL Windows) so revocations remain enforced offline.

---

## `repos.json` (Curated Input and Anti-Repojacking)

Maintainer-approved list of indexed repositories in `ensemble-marketplace-repository`:

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-25T00:00:00Z",
  "repositories": [
    {
      "repo": "alice-writes/slow-burn-skills",
      "ownerId": 12345678,
      "ownerLogin": "alice-writes",
      "trustedBy": "Mizumo-prjkt",
      "approvedAt": "2026-12-25T00:00:00Z",
      "notes": "Verified original fandom-agnostic pacing guides."
    }
  ]
}
```

### Anti-Repojacking (`ownerId`)

`ownerId` is the permanent numeric GitHub user or organization ID. Even if a GitHub username is renamed, deleted, and re-registered by an attacker, CI checks that the live repository's numeric `ownerId` still matches `repos.json`. Reserved `ownerLogin` values (`community`, `local`, `ensemble`, `bundled`, `system`, `official`) are rejected.

---

## `catalog.json` (CI-Generated Index)

Contains `packs[]` (repository summaries) and flat `skills[]` (individual skill breakdown entries):

| Section | Key Fields |
|---|---|
| Root (`CatalogDto`) | `schemaVersion` (`1`), `generatedAt` (RFC 3339 UTC), `packs[]`, `skills[]` |
| `packs[]` (`CatalogPackDto`) | `repo`, `owner`, `ownerId`, `branch` (optional), `releaseTag`, `contentSha256`, `ciVerdict`, `category` (optional), `subcategory` (optional), `commitSha`, `skillCount`, `skillIds[]`, `fetchedAt` |
| `skills[]` (`CatalogSkillDto`) | `id`, `slug`, `author`, `ownerId`, `repo`, `branch` (optional), `releaseTag`, `contentSha256`, `ciVerdict`, `commitSha`, `title`, `description`, `version`, `category` (optional), `subcategory` (optional), `tags[]`, `fandom`, `byteSize`, `sha256`, `rawUrl`, `installSpec`, `deepLink` |

`installSpec` works via copy/paste even when OS `ensemble://` protocol handlers are unavailable (such as portable Linux AppImages). `deepLink` never auto-installs; it always fetches directly from GitHub, verifies `sha256`, re-runs the dual-pass static scanner locally, and opens the human review modal.

---

## `revocations.json` (Global Kill Switch)

Hosted in `Ensemble-by-MizProject/ensemble-vulnerability-reports`:

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-12-25T04:00:00Z",
  "advisories": [
    {
      "advisoryId": "ENSEMBLE-ADV-2026-001",
      "severity": "critical",
      "scope": "sha256",
      "reason": "Embedded prompt-injection directive attempting to bypass approval.",
      "reportedAt": "2026-12-25T02:00:00Z",
      "affected": {
        "sha256": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
        "repo": "example-user/bad-skills",
        "ownerId": 99999999,
        "commitSha": "fedcba9876543210fedcba9876543210fedcba98",
        "slug": "bad-helper"
      }
    }
  ]
}
```

### Supported Revocation Scopes

| Scope | Effect on Skills (`match_skill_revocation`) | Effect on Packs (`match_pack_revocation`) |
|---|---|---|
| `sha256` | Blocks exact `SKILL.md` SHA-256 anywhere, even if copied to another repo | Ignored at pack level so clean skills in mixed packs stay visible |
| `commit` | Blocks every skill from `repo` + `commitSha` | Blocks matching pack commit |
| `repo` | Blocks every skill from `repo` across all commits | Blocks entire repo pack |
| `owner_id` | Blocks every skill from numeric GitHub `ownerId` (survives renames) | Blocks all packs from `ownerId` |

Severity values: `"critical"`, `"high"`, `"medium"`, `"low"`.

Matched local skills are forced `enabled = false`, blocked from MCP `fetch_skill` and `resources/read`, and cannot be re-enabled in UI. Automated merges into `revocations.json` are forbidden; every advisory requires maintainer review.

---

## Automated Submission PR Flow

1. **Reading & installing require zero login.** Only uploaders submitting a repository via `mizproject-web` (`/submit`) sign in with GitHub OAuth.
2. **Minimal OAuth scope:** Requests `read:user` only (never `repo` write scope).
3. **Identity check:** Verifies uploader `login` and permanent numeric `id` (`ownerId`).
4. **Structured PR / Issue:** Opens a review submission against `ensemble-marketplace-repository` (`entries/skills/<category>/<github_id>/<owner>--<repo>.json` with optional validated `subcategory` for skills). Submissions are **never auto-merged**; maintainers perform supply-chain trust review before merging to `main`.
5. **CI Index & Catalog Build (`.github/workflows/build-index.yml`):**
   - Runs automatically on pushes touching `entries/**` on `main` and via `workflow_dispatch`.
   - Rebuilds `plugins.json`, `repos.json`, and `catalog.json` (`schemaVersion: 1`) from approved entries, downloading `bundle-manifest.json` and `skills-index.json` from each skill repository's sealed GitHub Release (allowlisted GitHub hosts only) and preserving `category`, `subcategory`, `fandom`, and `tags`.
   - Retains prior cached `catalog.json` entries for a repository if a transient release fetch fails, preventing whole-index outages.

---

## Private Vulnerability Reporting

Never open public issues for unpatched vulnerabilities, sandbox escapes, or malicious payloads.

| Issue Type | Private Advisory URL | Draft Template |
|---|---|---|
| Ensemble Desktop, Rust core, Plugin Sandbox, Browser, MCP | `https://github.com/Ensemble-by-MizProject/ensemble/security/advisories/new` | Draft A in [Threat Model & Security Boundaries](../security/threat-model-and-boundaries.md) |
| Compromised Skill (`SKILL.md`), Malicious Plugin (`.er`), Repojacking | `https://github.com/Ensemble-by-MizProject/ensemble-vulnerability-reports/security/advisories/new` | Draft B in [Threat Model & Security Boundaries](../security/threat-model-and-boundaries.md) |

---

## Common Errors and Recovery

| Symptom | Cause | Recovery |
|---|---|---|
| `Unsupported catalog schemaVersion` | Feed returned a version other than `1` | Wait for CDN sync or check local debug override endpoint. |
| Skill missing from `catalog.json` | Missing sealed release tag, failed `skill-scanner`, `ownerId` mismatch, or active revocation | Check CI logs in `ensemble-marketplace-repository` and confirm repo has a passing `ensemble-ci-checks` release. |
| `revocations.json` still blocks skill offline | Expected behavior using `revocations_cache.json` | If an advisory was lifted, reconnect and trigger a manual refresh in Marketplace/Skills. |

---

## Related Pages

- [Skills Overview](../skills/README.md)
- [Sealed Releases and CI](../skills/sealed-releases-and-ci.md)
- [Wrangling Records and Shards](../wrangling/records-and-shards-spec.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
- [Plugin Development](../plugins/README.md)
