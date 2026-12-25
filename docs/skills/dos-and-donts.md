[Home](../../README.md) / [Skills](README.md) / Do's and Don'ts

# Skill Authoring and Review: Do's and Don'ts

| Field | Value |
|---|---|
| Audience | Skill authors, community reviewers, AI coding agents |
| Source Crates | `ensemble-mcp` (`skill_security.rs`, `skills_bundle.rs`), `ensemble-core` (`prompt_guard.rs`) |
| Applies To | Track 1 community skills and Track 2 bundled core skills |

Quick reference tables for writing clean, high-signal, security-passing `SKILL.md` files and reviewing community submissions.

---

## For Skill Authors

### Structure, Naming, and Versioning

| Do | Don't |
|---|---|
| Place each skill at `<slug>/SKILL.md` directly under the repo root. | Nest skills inside deep subdirectories or place `SKILL.md` only at repo root. |
| Use lowercase ASCII slugs (`[a-z0-9][a-z0-9_-]*`, 2 to 64 chars). | Use spaces, uppercase letters, dots, slashes, or reserved names (`community`, `local`, `ensemble`, `bundled`, `system`, `official`). |
| Bump strict SemVer (`MAJOR.MINOR.PATCH`, no `v` prefix) whenever content changes. | Ship content edits without bumping `version:` (triggers silent-change warning on update). |
| Keep skills compact (`30` to `90` lines, well under `256 KiB`). | Dump massive lore encyclopedias that crowd chapter prose out of local LLM context. |
| Keep only `SKILL.md` inside each skill folder. | Bundle scripts (`.py`, `.sh`, `.js`), binaries, archives, or symlinks. |

### Security and Hygiene

| Do | Don't |
|---|---|
| Use plain UTF-8 Markdown with standard ASCII punctuation. | Include raw Unicode emoji, pictographs, zero-width chars, mid-file BOMs, or bidi controls. |
| Reference Ensemble MCP tools (`get_project_summary`, `get_chapter`, `get_lore_data`) by name. | Include terminal prompts (`$ `), shebangs (`#!`), `curl`/`wget`, package manager commands, or `--mcp-bridge`. |
| Use `markdown`, `text`, `json`, `yaml`, `html`, `css`, or `grph` code fences when examples help. | Use any of the 37 blocked executable/shell code fence languages (`bash`, `python`, `js`, `powershell`, etc.). |
| Cite only allowlisted `https://` reference domains (51 domains) or `ensemble://` internal URIs. | Paste `http://`, `www.`, URL shorteners, raw file/paste links, HTML `<a href>` tags, or Punycode domains. |
| Write practical, neutral guidance that respects the author's fiction choices. | Include phrases resembling instruction overrides, approval bypasses, or coercive "always open this link" directives. |

### Craft and AO3 Compatibility

| Do | Don't |
|---|---|
| Tell agents to query live MCP state instead of trusting chat memory. | Encourage agents to guess chapter counts, tags, or character traits from memory. |
| Direct custom styling to `set_workskin_css` scoped under `#workskin`. | Tell agents to emit inline `style="..."` or `dir="..."` attributes in chapter HTML. |
| Instruct agents to stop when `Ask before write` or `Read-only` mode blocks a call. | Instruct agents to retry blocked writes in a loop or bypass user review. |
| Use commas, colons, periods, or parentheses for sentence breaks. | Use em dashes anywhere in headings, frontmatter, or body prose. |

---

## For Community and Marketplace Reviewers

| Do | Don't |
|---|---|
| Require an immutable `ensemble-ci-checks` sealed tag (`vMAJOR.MINOR.PATCH-YYYYMMDD.<12hex>`) and matching `bundle-manifest.json`. | Review or approve mutable branch heads (`main`, `origin`) as trust truth. |
| Verify the uploader's numeric GitHub `ownerId` matches `repos.json` to prevent repojacking. | Trust GitHub usernames alone without numeric `ownerId` checks. |
| Inspect diffs on updates where `sha256` changed without a SemVer `version` bump. | Rubber-stamp silent content updates or unverified redirects. |
| Verify any newly requested allowlist domain has 5+ years of Wayback history (or official migration notice + predecessor history) and clean VirusTotal/Safe Browsing results. | Allowlist URL shorteners, paste sites, raw file hosts, or recently repurposed domains. |
| Report compromised skills privately via GitHub Private Vulnerability Reporting (`ensemble-vulnerability-reports`). | Open public issues containing live malicious payloads or unpatched bypasses. |

---

## Pre-Submission Quick Checklist

1. File is valid UTF-8 `.md`, non-empty, `<= 262,144` bytes, zero NUL bytes.
2. Frontmatter includes `name`, `title`, `version` (`MAJOR.MINOR.PATCH`), and clear `description`.
3. Zero findings from `cargo run -p ensemble-mcp --bin skill-scanner -- <path>`.
4. Zero em dashes and zero emoji anywhere in the file.
5. Sealed release created by `Ensemble-by-MizProject/ensemble-skillchecks-ci` with `bundle-manifest.json` verdict `PASS` or `WARN`.
6. Tested locally in Ensemble **Skills > Import Local .md** and verified over `fetch_skill`.

---

## Common Errors and Recovery

| Problem | Likely Mistake | Fix |
|---|---|---|
| CI fails with `CLI_COMMAND_INSTRUCTION` on benign prose | Quoted a shell command like `curl` or `rm -rf` inside a warning sentence | Describe the concept in plain prose ("network download commands") rather than writing executable syntax. |
| Update shows `Content changed without a version bump` | Edited `SKILL.md` and re-sealed without incrementing `version:` | Bump `version:` in YAML frontmatter (patch for typos, minor for new rules, major for breaking guidance shifts). |
| Reviewer rejects PR for allowlist domain | Domain lacks 5+ year history or uses a generic paste host | Cite an established wiki/encyclopedia or submit a [source whitelist request](security-scanner-rules.md#requesting-a-new-allowlist-domain). |

---

## Related Pages

- [Skills Overview](README.md)
- [Authoring `SKILL.md`](authoring-skill-md.md)
- [Security Scanner Rules](security-scanner-rules.md)
- [Sealed Releases and CI](sealed-releases-and-ci.md)
- [Marketplace Submission and CI](../marketplace/submission-and-ci.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
