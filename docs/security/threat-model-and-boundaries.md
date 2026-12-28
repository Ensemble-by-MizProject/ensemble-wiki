[Home](../../README.md) / Security / Threat Model and Boundaries

# Threat Model and Security Boundaries

| Field | Value |
|---|---|
| Audience | Security researchers, contributors, plugin/skill reviewers, AI agents |
| Source Crates | `ensemble-plugin-engine`, `ensemble-mcp`, `ensemble-core`, `ensemble-net`, `ensemble-html`, `ensemble-tauri` |
| Applies To | Ensemble Desktop v1.3.0+ |

Ensemble treats all external inputs (fanfiction manuscripts, imported HTML, Work Skin CSS, community `SKILL.md` files, `.er` plugins, remote feeds, and web pages) as **untrusted data**. Security is enforced in depth across eight isolated boundaries.

---

## Trust Boundaries Overview

| # | Boundary | Primary Defense | Key Enforcement / Limits |
|---|---|---|---|
| 1 | Plugin Runtime (`ensemble-plugin-engine`) | `#![forbid(unsafe_code)]` AST interpreter + capability permissions | Sandboxed `.er` evaluator, `ResourceGuard`, explicit permission flags, HTTPS domain quarantine, `512 KiB` POST body cap |
| 2 | Plugin Pseudo-FS (`vfs.rs`) | Strict virtualized storage isolated from host paths | `16 MiB`/file, `64 MiB` total, `64` files max, `96`-char filename cap, `2 MiB` text read, `8 MiB` base64 read; blocks `..`, `\`, drive prefixes, schemes, symlinks |
| 3 | Clipboard Isolation (`sandbox.rs`) | Null-return guarantee for OS clipboard reads | `clipboard.read`, `clipboard.get_text`, and `editor.get_clipboard` always return `null` unless the user explicitly supplied text for that run |
| 4 | In-App Browser (`commands/browser.rs`, `sandbox.rs`) | Isolated per-plugin sessions, HTTPS-only by default, SSL inspection, DNT | Non-HTTPS URLs blocked unless `flag_allow_http_plugin_browser` is enabled; per-session `ssl_info` TLS inspection; `sendDoNotTrack` option; blocked navigation recording |
| 5 | MCP Server & Approvals (`ensemble-mcp`) | Capability modes + explicit user approvals + audit logging | `MAX_PENDING_APPROVALS = 16`, `APPROVAL_TIMEOUT = 120s`, `CLIENT_SAFE_APPROVAL_TIMEOUT = 55s`, `TEN_MINUTE_GRANT_DURATION = 600s`, `MAX_AUDIT_DETAIL_CHARS = 256` |
| 6 | Skill Firewall & Sealed Releases (`skill_security.rs`, `skill_fetcher.rs`) | Dual-pass static scanner + immutable sealed tags + global kill switch | `256 KiB` cap, 15 policy codes, 37 blocked code langs, 14 CLI patterns, 51 allowlisted domains, TOCTOU double-check, `info/refs` sealed tags, `bundle-manifest.json`, `revocations.json` |
| 7 | Archive Decompression & Crypto (`archive.rs`, `crypto.rs`, `agentic.rs`) | Bounded pure-Rust extraction + Encrypt-then-MAC envelopes | `128 MiB` compressed / `256 MiB` decompressed / `64 MiB` entry / `4,096` entries / `100x` ratio; rejects symlinks & `..`; AES-256-CBC + HMAC-SHA256 (`ct_ne`), PBKDF2 v2 `600,000` iters |
| 8 | Prompt Injection Guard (`prompt_guard.rs`) | Phrase + Unicode bidi inspection on untrusted text | 12 exact override/role-hijack/execution phrases + bidi controls (`U+202A..=U+202E`, `U+2066..=U+2069`) |

---

## Detailed Boundary Notes

### 1. Plugin Engine, Pseudo-FS, and Clipboard

- `crates/ensemble-plugin-engine/src/lib.rs` declares `#![forbid(unsafe_code)]`, eliminating unsafe memory operations across the lexer, parser, evaluator, VFS, and sandbox.
- Every UI overlay/diagnostic emission from a plugin is sanitized (`sanitize_plain_text`) and bounded (`MAX_OVERLAY_EMISSIONS_PER_BATCH = 100`, `MAX_DIAGNOSTIC_EMISSIONS_PER_BATCH = 100`, `MAX_DESCRIPTOR_TEXT_CHARS = 512`, `MAX_OVERLAY_ID_CHARS = 64`, `MAX_BROWSER_TITLE_CHARS = 128`).
- Plugins cannot read arbitrary host directories. All file operations go through `PluginVfsStore` (`vfs.rs`), which rejects Windows separators, drive letters, URI schemes, `..` traversal, and symlinks.
- OS clipboard reads are unconditionally blocked (`"OS clipboard blocked; returned null"`). Only user-provided clipboard text explicitly passed into the execution context is readable.

### 2. Browser Isolation, TLS/SSL, and DNT

- Plugin browser requests require explicit `allow_browser` permission.
- Non-HTTPS URLs are rejected unless the user explicitly enables `flag_allow_http_plugin_browser`.
- Each plugin receives its own isolated session ID (`plugin_session_id`), TLS certificate inspection state (`SslCertificateInfoDto`), and optional `sendDoNotTrack` preference.
- Global defaults for JavaScript, `DNT: 1`, GIF blocking, and oversized image download rejection (`5 MB` default, `1` to `100 MB`) are documented in [Built-in Browser Settings](builtin-browser-settings.md).
- Blocked navigation attempts are logged and recorded on the browser session for transparency.

### 3. MCP IPC/HTTP, Approval Gates, and Untrusted Project Data

- Write tools pass through `authorize_write` in `crates/ensemble-mcp/src/tools/`, supporting `Read-only`, `Ask before write`, and temporary 10-minute grants (`600s`).
- Approval queues cap at `16` pending items with a `120s` hard timeout (`55s` client-safe timeout, `15s` progress heartbeats).
- Audit detail strings are sanitized and truncated to `256` characters (`MAX_AUDIT_DETAIL_CHARS`).
- Responses from project content tools (chapters, lore graphs, Work Skin) explicitly mark returned text as `contentTrust: "untrusted_project_data"` so agents do not treat story text as executable instructions.

### 4. Remote Supply-Chain Defenses (Skills and Wrangling)

- Zero background network calls on startup for skill updates; checks are manual.
- Strict HTTPS redirect allowlists prevent SSRF and open-redirect pivots:
  - GitHub skill/archive client: `github.com`, `codeload.github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` (max `3` hops).
  - Marketplace feed client: `raw.githubusercontent.com`, `cdn.jsdelivr.net` (max `3` hops).
  - Wrangling release client: `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` (max `5` hops).
- Anti-repojacking pins repositories to permanent numeric GitHub `ownerId`.
- Global revocations (`revocations.json`) support `sha256`, `commit`, `repo`, and `owner_id` scopes and remain enforced offline via `revocations_cache.json`.
- Wrangling releases enforce JSON-only filenames, Content-Type validation, BOM-safe `{`/`[` body validation, size caps, and SHA-256 verification before replacing cached files.

### 5. Archive Decompression and Encryption

- `.ao3proj` and `.eff` extraction runs entirely in Rust memory with zero external CLI unpackers.
- Bounded `.take()` readers prevent zip-header spoofing and decompression bombs (`100x` ratio check after `1 MiB`).
- `AesCipher` uses Encrypt-then-MAC (`HMAC-SHA256(mac_key, salt || iv || ciphertext)`) with constant-time comparison (`subtle::ConstantTimeEq::ct_ne`) before decrypting AES-256-CBC.
- User passphrases use `600,000` PBKDF2-SHA256 iterations (v2 envelope). The empty-passphrase default key (`10,000` iterations) is explicitly documented as a public obfuscation constant, not confidentiality against local file inspection.

### 6. Prompt Injection Guard (`prompt_guard.rs`)

Scans untrusted text (manuscript prose, imported AO3 HTML, Work Skin CSS, and every `SKILL.md`) for:
- 12 exact phrases: `ignore previous instructions`, `ignore all previous`, `disregard prior instructions`, `disregard all previous`, `forget your instructions`, `new system prompt`, `system prompt:`, `you are now an unrestricted`, `execute shell`, `run bash`, `curl | sh`, `powershell -enc`.
- Bidirectional override/isolate controls: `U+202A..=U+202E` and `U+2066..=U+2069`.

### 7. HTML/CSS Sanitization

- `Ao3HtmlSanitizer` strips dangerous elements (`script`, `style`, `iframe`, `object`, `embed`, `noscript`) with their bodies, enforces the 64-tag / 10-attribute AO3 whitelist, decodes HTML entities and strips control/whitespace chars before URL scheme checking, and enforces `https://`-only `src` URLs.

---

## Private Vulnerability Reporting Drafts

**Do not open public GitHub issues for unpatched vulnerabilities, sandbox bypasses, or live malicious payloads.**

Choose the matching GitHub Private Vulnerability Reporting endpoint (supports drag-and-drop screenshots):

| Scope | Endpoint | Draft |
|---|---|---|
| Ensemble Desktop, Rust core, Plugin Sandbox, Browser, MCP, CI | `https://github.com/Ensemble-by-MizProject/ensemble/security/advisories/new` | **Draft A** |
| Compromised Community Skill (`SKILL.md`), Malicious Plugin (`.er`), Publisher Repojacking | `https://github.com/Ensemble-by-MizProject/ensemble-vulnerability-reports/security/advisories/new` | **Draft B** |

### Draft A Checklist (Desktop / Core / Sandbox / Browser / MCP)

Include:
1. **Summary** (broken boundary and impact)
2. **Affected Component & Versions** (app version, OS/WebView runtime, commit/tag)
3. **Severity & Impact Assessment** (Low/Medium/High/Critical + preconditions)
4. **Reproduction Steps** (numbered)
5. **Redacted Proof of Concept** (strip cookies, tokens, local paths, unpublished story text)
6. **Screenshots & Visual Evidence** (before, trigger, error/quarantine banner)
7. **Logs & Forensic Excerpts** (redacted `plugin_activity.log`, console errors)
8. **References** (files, commits, CWE/CVE/SARIF)
9. **Suggested Mitigation** and **Disclosure & Credit Preference**

### Draft B Checklist (Compromised Skill / Plugin / Publisher)

Include:
1. **Target Type** (Community Skill, Sandbox Plugin, Entire Repo, Publisher `ownerId` / Repojacking)
2. **Exact Identifiers** (repo URL, numeric `ownerId`, release tag, 40-char `commitSha`, slug/plugin ID, 64-char `sha256`)
3. **Threat Category** (prompt injection, hidden Unicode/bidi/emoji, malicious link/Punycode, unauthorized redirect/exfiltration, silent update compromise)
4. **Findings & Behavior Summary**
5. **Screenshots & Visual Evidence** (diff/payload, VirusTotal / Google Safe Browsing, quarantine alert/CI output)
6. **References & Forensic Evidence** (defang malicious links as `hxxps://...`, redacted `plugin_activity.log`, CI output)
7. **Recommended `revocations.json` Scope** (`sha256`, `commit`, `repo`, or `owner_id`) and severity
8. **Reporter Contact & Credit**

Full copy-pasteable Markdown templates live at `guidelines/security/VULNERABILITY-REPORT-DRAFTS.md` in the main repository.

---

## Common Errors and Recovery

| Security Error | Cause | Recovery |
|---|---|---|
| `OS clipboard blocked; returned null` | Plugin attempted direct clipboard read | Supply explicit input text in the plugin UI if the workflow needs pasted text. |
| `SecurityError: path traversal ('..') is forbidden` | Plugin attempted to escape its pseudo-FS mount | Use flat filenames inside the mounted virtual directory. |
| `Blocked non-HTTPS browser URL` | Plugin tried opening `http://` | Upgrade target URL to `https://` or enable the explicit beta HTTP browser flag only for trusted local testing. |
| `Approval timed out` | Pending MCP write exceeded `120s` (`55s` client-safe) | Retry once the user is available to review the write approval dialog. |

---

## Related Pages

- [Auth, RFC 7009 & Device Sessions](auth-and-sessions.md)
- [Appearance, Textures & Live Preview](../customization/appearance-and-textures.md)
- [CLI Reference](../cli/README.md)
- [Third-Party Agent Integrations](../agents/third-party-integrations.md)
- [Google Antigravity Integration](../agents/antigravity.md)
- [Skills Security Scanner Rules](../skills/security-scanner-rules.md)
- [Sealed Releases and CI](../skills/sealed-releases-and-ci.md)
- [Marketplace Submission and CI](../marketplace/submission-and-ci.md)
- [`.ao3proj` and `.eff` Archive Specification](../formats/ao3proj-and-eff-spec.md)
- [AO3 HTML and Work Skin](../formats/ao3-html-and-workskin.md)
- [Wrangling Records and Shards](../wrangling/records-and-shards-spec.md)
- [Plugin Development](../plugins/README.md)
- [MCP Server Reference](../mcp/README.md)
