[Home](../../README.md) / [Skills](README.md) / Authoring `SKILL.md`

# Authoring `SKILL.md`

| Field | Value |
|---|---|
| Audience | Skill authors, community contributors, AI coding agents |
| Source Crates | `ensemble-mcp` (`skill_security.rs`, `skills_bundle.rs`), `ensemble-net` (`skill_fetcher.rs`) |
| Applies To | Track 1 community skills and Track 2 bundled core skills |

This page specifies the exact file format, YAML frontmatter parser behavior, naming rules, canonical URI mapping, and writing practices enforced by Ensemble.

---

## Directory Layout

### Community / Multi-Skill GitHub Repository (Track 1)

Place each skill inside its own top-level folder directly under the repository root containing exactly one `SKILL.md` file:

```text
repo-root/
  amazing-skill-1/
    SKILL.md
  slow-burn-pacing/
    SKILL.md
```

- Extra non-Markdown files inside a skill folder are ignored by the ZIP extractor and recorded as `extra_non_md_files` non-blocking warnings.
- Files nested deeper than `<slug>/SKILL.md` (more than 3 path segments after stripping `<repo>-<commit_sha>/`) are ignored.
- Symlinks (including Unix mode `(unix_mode & 0o170000) == 0o120000`), path traversal (`..`), backslashes (`\`), leading slashes (`/`), and NUL bytes (`\0`) cause immediate rejection of the entire archive.
- Maximum `100` skills per repository archive (`MAX_SKILLS_PER_REPO`).

### Local On-Disk Storage Layout

Ensemble stores imported skills under `~/.config/Ensemble/skills/` (platform config dir returned by `AppPaths::app_config_dir()`):

| Path | Purpose |
|---|---|
| `skills/community/<author>/<slug>/SKILL.md` | Installed community or local namespaced skill |
| `skills/<slug>/SKILL.md` | Legacy flat local import (maps to `ensemble://skills/community/local/<slug>`) |
| `skills/skills_state.json` | JSON `{ "disabledUris": [...] }` tracking enabled/disabled state |
| `skills/community_sources.json` | Per-skill provenance manifest (`repo`, `ownerId`, `releaseTag`, `commitSha`, `version`, `sha256`, `installedAt`, `installMode`) |
| `skills/revocations_cache.json` | Offline cache of `revocations.json` with `etag` |
| `skills/catalog_cache.json` | Offline cache of `catalog.json` with `etag` |

Note: Dev builds using loopback overrides write to `revocations_cache.local.json` and `catalog_cache.local.json`.

---

## File, Encoding, and Size Rules

| Constraint | Value | Source Constant / Rule |
|---|---|---|
| Extension | `.md` (case-insensitive) | `NON_MARKDOWN_FILE` |
| Encoding | Valid UTF-8, zero NUL bytes (`\0`) | `BINARY_OR_INVALID_UTF8` |
| Non-empty | `content.trim()` must be non-empty | `EMPTY_SKILL_FILE` |
| Maximum file size | `262,144` bytes (`256 KiB`) | `MAX_SKILL_BYTES` / `MAX_SKILL_MARKDOWN_BYTES` |
| Path safety | No `..` components, no empty filename, no symlinks | `PATH_TRAVERSAL`, `symlink_metadata` check |

---

## Slug and Namespace Rules

Both `<author>` and `<skill-name>` are validated by `validate_skill_slug`:

1. Trimmed and lowercased to ASCII (`to_ascii_lowercase()`).
2. Length must be between `2` and `64` characters inclusive.
3. Cannot contain `..`, `/`, or `\`.
4. First character must be ASCII alphanumeric (`a-z` or `0-9`).
5. All remaining characters must be lowercase ASCII letters (`a-z`), digits (`0-9`), hyphens (`-`), or underscores (`_`).

### Reserved Remote Author Namespaces

Remote GitHub repositories and marketplace registry submissions may **not** use any of these 6 author namespaces (`RESERVED_REMOTE_AUTHOR_NAMESPACES` / `RESERVED_REMOTE_AUTHORS`):

| Reserved Name | Reason |
|---|---|
| `community` | Collides with the `skills/community/` root folder |
| `local` | Reserved for local `.md` imports without an explicit author |
| `ensemble` | Reserved for official built-in skills |
| `bundled` | Reserved for compiled bundle slots |
| `system` | Reserved for internal runtime namespaces |
| `official` | Prevents impersonation of official Ensemble guides |

In flat legacy local imports (`import_validated_skill`), the folder slug `community` is also explicitly rejected.

---

## Strict SemVer Rules

`validate_semver` requires exact `MAJOR.MINOR.PATCH` format:

- Exactly 3 dot-separated components (`parts.next().is_some()` fails).
- Every component must be non-empty ASCII digits (`0-9`).
- No leading zeros (for example, `01.0.0` and `1.00.0` are rejected; `0.1.0` and `1.0.0` are valid).
- No `v` prefix (use `1.0.0`, not `v1.0.0`).
- No prerelease or build metadata suffixes (for example, `1.0.0-beta.1` and `1.0.0+001` are rejected).

Requirement by track:
- **Remote GitHub and marketplace skills:** `version` is **required**.
- **Track 2 bundled skills:** `version: 1.0.0` (defaults to `"1.0.0"` if omitted).
- **Local `.md` imports:** Strongly recommended; optional for backward compatibility.

---

## YAML Frontmatter Specification

`parse_skill_metadata` in `crates/ensemble-mcp/src/skills_bundle.rs` parses a line-oriented YAML frontmatter block delimited by `---` (`\n` or `\r\n`). Keep every value on a single line except `tags:` which supports three formats.

| Key | Required | Parser Behavior |
|---|---|---|
| `title` | Optional | Display title. Surrounding single or double quotes are stripped. |
| `name` | Required (local pkg & remote) | Lowercase slug matching folder name (`2` to `64` chars). Used as `title` fallback when `title` is empty. |
| `description` | Required (local pkg & remote) | One or two plain sentences (minimum `10` chars for local package imports) describing *what* the skill does and *when* agents should load it. |
| `version` | Required (local pkg & remote) | Strict SemVer string (`MAJOR.MINOR.PATCH`). Falls back to provenance `version` if missing on disk. |
| `author` | Required (local pkg), normalized (remote) | Handle slug used to assign `ensemble://skills/community/<author>/<slug>` during local `.md`, `.tar.gz`, and `.zip` imports. For remote GitHub repos, the lowercased GitHub `<owner>` always wins. |
| `category` | Recommended | Canonical top-level category (`craft`, `canon`, `lore`, `publishing`, or `utility`). Invalid values emit a non-blocking `INVALID_SKILL_CATEGORY` warning in CI. |
| `subcategory` | Recommended | Canonical subcategory matching `category` (18 total values across the 5 categories). Mismatches emit `SUBCATEGORY_CATEGORY_MISMATCH` and unknown values emit `INVALID_SKILL_SUBCATEGORY`. |
| `fandom` | Optional | Plain-text fandom or genre label used for catalog filtering. |
| `tags` | Optional | Accepts inline bracket array `[romance, slow-burn]`, comma-separated string `romance, slow-burn`, or YAML bullet list (`- romance` on following lines). |

If `title` is omitted from frontmatter, the parser uses the first `# Heading` line in the body; if none exists, it falls back to the folder slug.

### Starter Template

```markdown
---
name: slow-burn-pacing
title: Slow Burn Pacing
version: 1.0.0
author: alice-writes
category: craft
subcategory: pacing-and-structure
description: Track emotional beats, unspoken tension, and scene transitions across multi-chapter slow-burn drafts in Ensemble.
tags: [romance, slow-burn, pacing]
fandom: Original Fiction
---

# Slow Burn Pacing

Query `ensemble://project/summary` and recent chapters before planning a beat so pacing stays consistent with established tone.

## 1. Scene Progression

- Anchor each chapter around one visible shift in trust, distance, or shared stakes.
- Save beat notes in `outline.md` via `write_agentic_file` rather than keeping them only in chat history.
```

---

## Canonical URIs and Install Specs

| Form | Syntax | Notes |
|---|---|---|
| Bundled Skill URI | `ensemble://guide/<short-name>` | Served from `BUNDLED_SKILLS` |
| Community Skill URI | `ensemble://skills/community/<author>/<skill-name>` | Case-insensitive prefix match, both segments validated by `validate_skill_slug` |
| Legacy Local URI | `ensemble://skills/community/local/<slug>` | Maps flat `<skills_root>/<slug>/SKILL.md` |
| Repo Pack URL | `https://github.com/<owner>/<repo>` | Triggers sealed release discovery + in-memory ZIP |
| Single-Skill Spec (pinned SHA) | `<owner>/<repo>@<40-char-sha>#<slug>` | Fast-path raw fetch, validated against sealed manifest |
| Single-Skill Spec (sealed tag) | `<owner>/<repo>@v<M>.<m>.<p>-<YYYYMMDD>.<12hex>#<slug>` | Resolves tag via `info/refs`, verifies manifest |
| Single-Skill Spec (latest) | `<owner>/<repo>#<slug>` | Resolves latest sealed tag via `info/refs` |
| Deep Link | `ensemble://install-skill?repo=<owner>/<repo>&skill=<slug>&sha=<sha>&tag=<tag>&version=<ver>` | Never auto-installs; always opens human review modal |

---

## Writing High-Signal AI Guidance

1. **Stay compact:** Target `30` to `90` lines (`<= 6 KiB`). Small local models (Ollama, LM Studio, llama.cpp) perform better when skill guidance does not crowd chapter prose out of context.
2. **Ground in live MCP state:** Instruct agents to call `get_project_summary`, `get_chapter`, and `get_lore_data` instead of trusting chat memory.
3. **Respect approvals:** Tell agents never to retry denied writes when `Ask before write` or `Read-only` mode blocks a call.
4. **Stay AO3-safe:** Never suggest inline `style="..."` or `dir="..."` attributes in chapter HTML; route styling to `set_workskin_css` scoped under `#workskin`.
5. **Avoid unsafe patterns:** Zero shell commands, zero fenced executable code blocks, zero raw Unicode emoji, zero em dashes, and only allowlisted `https://` reference URLs.
6. **Cite plain names first:** Prefer work titles, episode numbers, chapter labels, and wiki page titles when a clickable URL is not necessary.
7. **Handle evolving live-service lore honestly:** For games and ongoing series that update past model training cutoffs, note curated HTTPS wiki sources, include a **No-Browser / Offline Fallback** telling agents without browser tools to ask the writer for excerpts instead of inventing mechanics, and state **Author-Directive Primacy** so custom AU rules always win.

---

## Common Errors and Recovery

| Error Message | Cause | Recovery |
|---|---|---|
| `Skill slug must be between 2 and 64 characters.` | Folder name is 1 char or over 64 chars | Rename the skill folder and `name:` field to 2 to 64 ASCII chars. |
| `Author namespace '<name>' is reserved` | Remote repo owner matches one of the 6 reserved names | Move the skill under a non-reserved GitHub account or org. |
| `Invalid SemVer version` | Used `v1.0.0`, `1.0`, `01.0.0`, or `1.0.0-alpha` | Change `version:` to exact `MAJOR.MINOR.PATCH` with no prefix, suffix, or leading zeros. |
| `Skill slug may only contain lowercase ASCII letters, digits, hyphens, and underscores.` | Folder contains spaces, dots, or non-ASCII characters | Replace unsupported characters with hyphens (`-`). |
| `Frontmatter not parsed` (missing title/tags) | Missing closing `---` or multi-line values | Ensure frontmatter starts at top of file with `---` and ends with `---` on its own line. |

---

## Related Pages

- [Skills Overview](README.md)
- [Security Scanner Rules](security-scanner-rules.md)
- [Sealed Releases and CI](sealed-releases-and-ci.md)
- [Do's and Don'ts](dos-and-donts.md)
- [AO3 HTML and Work Skin](../formats/ao3-html-and-workskin.md)
- [Agent Guide](../agent-guide/README.md)
