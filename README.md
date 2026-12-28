# Ensemble Wiki

Official technical reference and developer handbook for **Ensemble** (`Ensemble-by-MizProject/ensemble`), a local-first desktop writing studio for longform fanfiction and Archive of Our Own (AO3) workflows built with Tauri v2 and Rust.

This wiki is written for both **human developers** and **AI coding agents**. Every API signature, limit, magic byte, permission flag, and security rule is extracted directly from the Rust source code.

> **For AI Agents:** Start with [`llms.txt`](llms.txt) and [`docs/agent-guide/README.md`](docs/agent-guide/README.md) before reading topic pages or making edits.

---

## Start Here by Role

| Role | What You Are Building | Start Here | Next Step |
| --- | --- | --- | --- |
| **Plugin Developer** | Sandboxed `.er` scripts, UI windows, overlays, linter diagnostics, pseudo-FS file pickers | [Plugins Overview](docs/plugins/README.md) | [API Reference](docs/plugins/api-reference.md) and [Pseudo-FS File Picker](docs/plugins/pseudo-fs-and-file-picker.md) |
| **Skill Author** | Offline `SKILL.md` writing guides validated by Ensemble's firewall | [Skills Overview](docs/skills/README.md) | [Authoring SKILL.md](docs/skills/authoring-skill-md.md) and [Security Scanner Rules](docs/skills/security-scanner-rules.md) |
| **AI Agent / MCP Integrator** | Co-authoring clients, tool callers, Antigravity (`agy`), OpenAI Codex (`codex`), local `llama.cpp` | [AI Agent Guide](docs/agent-guide/README.md) | [Antigravity](docs/agents/antigravity.md), [Codex](docs/agents/codex.md), and [MCP Tools Reference](docs/mcp/tools-reference.md) |
| **Format & Lore Tooling** | External readers/writers for `.ao3proj`, `.eff`, `.grph`, or AO3 HTML | [Architecture Overview](docs/getting-started/architecture-overview.md) | [Archive Spec](docs/formats/ao3proj-and-eff-spec.md) and [.grph DSL Spec](docs/lore-graph/grph-dsl-specification.md) |
| **Wrangling Contributor** | Public JSON fandom, character, ship, and freeform tag shards | [Wrangling Records Spec](docs/wrangling/records-and-shards-spec.md) | [Marketplace Submission & CI](docs/marketplace/submission-and-ci.md) |
| **Security Reviewer** | Auditing sandbox boundaries, revocation feeds, or reporting flaws | [Threat Model & Boundaries](docs/security/threat-model-and-boundaries.md) | [Permissions & Security](docs/plugins/permissions-and-security.md) |

---

## Complete Documentation Map

### Architecture & Onboarding
- [Architecture Overview](docs/getting-started/architecture-overview.md): Workspace crates, Tauri v2 shell, cross-platform `AppPaths`, and security boundaries.
- [AI Agent Guide](docs/agent-guide/README.md): Required reading order, content trust boundaries, revision-safe edits, and common failure recovery.

### Plugins (`.er` Sandboxed Scripts)
- [Plugins Overview](docs/plugins/README.md): Mental model, `#![forbid(unsafe_code)]` AST interpreter, and 5-minute quickstart.
- [Language Syntax](docs/plugins/language-syntax.md): Keywords, blocked identifiers, operators, decorators, headers, and methods.
- [API Reference](docs/plugins/api-reference.md): Every global built-in and all 10 namespaces (`editor`, `storage`, `status`, `plugins`, `ui`, `http`, `linter`, `browser`, `clipboard`, `files`).
- [Pseudo-FS & File Picker](docs/plugins/pseudo-fs-and-file-picker.md): Isolated `/picked/`, `/storage/`, and `/project/` mounts, `allow_external_files` opt-in, quotas, and zero host path leakage.
- [Permissions & Security](docs/plugins/permissions-and-security.md): Capability flags, loopback & homograph guards, clipboard null guarantee, static risk levels, and 7 behavioral audit checks.
- [Packaging & CI](docs/plugins/packaging-and-ci.md): GitHub Releases distribution, `plugin-manifest.json`, `ensemble-plugin-scan-ci@v1`, and `ensemble plugin` CLI commands.
- [Do and Don't](docs/plugins/dos-and-donts.md): Security, UX, performance, and authoring rules.
- [Examples](docs/plugins/examples.md): Copy-pasteable working `.er` plugins.

### MCP Server & Local AI
- [MCP Overview](docs/mcp/README.md): Local OS IPC setup, `--mcp-bridge`, agent installer, and `mcp.json` discovery.
- [Tools Reference](docs/mcp/tools-reference.md): All 39 MCP tools with exact `camelCase` parameters, annotations, and security modes.
- [Resources Reference](docs/mcp/resources-reference.md): All 9 static `ensemble://` resources, 13 bundled skills, and community URI template.
- [Transports & Security](docs/mcp/transports-and-security.md): IPC ACLs, opt-in Streamable HTTP, approval flow, audit log, and bridge reconnect replay.
- [Local AI & llama.cpp](docs/mcp/local-ai-and-llama-cpp.md): Strict loopback `llama.cpp` connector, `--include-project` trust rule, and Hardware Readiness scoring.
- [Do and Don't](docs/mcp/dos-and-donts.md): Operational checklist for MCP clients and authors.

### Skills (`SKILL.md` Guides)
- [Skills Overview](docs/skills/README.md): Track 1 (community) vs Track 2 (bundled) architecture.
- [Authoring SKILL.md](docs/skills/authoring-skill-md.md): Frontmatter, slugs, reserved namespaces, strict SemVer, and URIs.
- [Security Scanner Rules](docs/skills/security-scanner-rules.md): All finding codes, Unicode/bidi bans, blocked languages, CLI patterns, and domain allowlist.
- [Sealed Releases & CI](docs/skills/sealed-releases-and-ci.md): Zero-quota `info/refs` sealed tag discovery, bounded ZIP fetch, provenance, and CI workflow.
- [Do and Don't](docs/skills/dos-and-donts.md): Authoring rules that pass the firewall on the first run.

### Lore Graph & Database
- [Lore Graph Overview](docs/lore-graph/README.md): Visual `.grph` maps and structured JSON lore records.
- [.grph DSL Specification](docs/lore-graph/grph-dsl-specification.md): Binary magic header, grammar, node/box/connector/followup syntax, colors, and auto-layout.
- [Lore Database & MCP](docs/lore-graph/lore-database-and-mcp.md): Archive JSON schemas and `manage_lore_data` CRUD workflow.

### Third-Party Cloud Agents & CLI
- [Antigravity Integration](docs/agents/antigravity.md): Native `agy` CLI setup, collapsible Settings accordion, AGY grouped model picker, **Agent Chat** drawer, `chat-xxxx` IDs + per-agent stats, Safe Mode, MCP-governed chapter access, 3-stage verified Orchestrate, and HAA2A group chat.
- [OpenAI Codex Integration](docs/agents/codex.md): Native `codex app-server --listen stdio://` client, `codex mcp add ensemble` bridge registration, read-only sandbox & declined approvals, ephemeral side questions, context window resolution, rate limits, and Linux smoke test.
- [Third-Party Agent Integrations](docs/agents/third-party-integrations.md): Pure Rust `ensemble-third-party-agents-integration` crate architecture, `CloudAgentProvider`, Peer Quota Board, 3-stage verified orchestrator, HAA2A room runner, and adding new providers.
- [CLI Reference](docs/cli/README.md): Separated `ensemble plugin`, `ensemble skill`, and `ensemble agent` (`chats`, `orchestrate`, `haa2a`) commands, Marketplace default, `-gh` CI gate, and `--allow-unverified-*` danger flags.

### Project Formats, Customization & AO3 Compatibility
- [.ao3proj & .eff Spec](docs/formats/ao3proj-and-eff-spec.md): PKZIP default, Beta ZSTD, `.eff` magic & MIME, archive caps, `metadata.xml`, `plugin-assets/`, `agentic-datas/`, and AES v1/v2 crypto.
- [Appearance, Textures & Live Preview](docs/customization/appearance-and-textures.md): Built-in accent color, surface tint, paper/linen/matte texture, corners, density, button feel, and interactive preview (replaces retired `.etd` packages).
- [AO3 HTML & Work Skin](docs/formats/ao3-html-and-workskin.md): Allowed 64 tags, 10 attributes, sanitizer rules, HTML/CSS linter rules, and formatter.

### Ecosystem, Wrangling & Security
- [Wrangling Records & Shards](docs/wrangling/records-and-shards-spec.md): Strict SemVer tag releases, JSON-only validation, SHA-256 verification, search scoring, and ship synthesis.
- [Marketplace Submission & CI](docs/marketplace/submission-and-ci.md): Registry schemas, `ownerId` anti-repojacking, ETag/304 sync, and automated PR pipeline.
- [Auth, RFC 7009 & Device Sessions](docs/security/auth-and-sessions.md): Short-lived 15m tokens, rotating refresh families, RFC 7009 revocation, unconditional local sign-out, sign out of all devices, and device login check.
- [Built-in Browser Settings](docs/security/builtin-browser-settings.md): Defaults for Disable JavaScript, Do Not Track (`DNT: 1`), Disable GIF Rendering, and Reject Oversized Image Downloads (`5 MB` default, `1` to `100 MB` cap).
- [Direct AO3 Upload (Beta)](docs/security/ao3-direct-upload.md): Dedicated `ensemble-to-ao3` crate, isolated AES-256-CBC encrypted cookie vault, strict author/work/chapter-structure safety checks, Cloudflare classification, and draft/ask/publish upload modes.
- [Threat Model & Boundaries](docs/security/threat-model-and-boundaries.md): End-to-end trust boundaries, invariants, and private vulnerability reporting.

---

## Core Security Invariants at a Glance

| Boundary | Guarantee |
| --- | --- |
| **Plugin Runtime** | `#![forbid(unsafe_code)]` AST interpreter, 8 MB script RAM cap, 150,000 steps, 250 ms execution timeout, 5 MB isolated storage. |
| **Plugin File Picker** | Off by default (`allow_external_files: false`). User-picked files are copied into an isolated pseudo-FS (`/picked/`, `/storage/`, `/project/`). Host directory paths are never exposed to plugins. |
| **Clipboard Access** | Always returns `None` (`null`) unless the user explicitly provides pasted text. |
| **Network & Browser** | Network off by default, per-host allowlist, strict HTTPS (loopback HTTP requires exact host match for `http.*`, never exempt for `browser.open`), zero redirects, homograph/IDN quarantine. |
| **MCP Transport** | Primary Local OS IPC (0 TCP ports by default, same-UID / owner-only DACL). Opt-in loopback Streamable HTTP uses 256-bit Bearer token and Origin validation. |
| **Skills Firewall** | Markdown-only (`<= 256 KiB`), zero executable code blocks/CLI instructions, Unicode/bidi/emoji bans, 51 allowed reference domains, sealed release tags (`vMAJOR.MINOR.PATCH-YYYYMMDD.<12hex>`). |

---

## Repositories & Links

- Desktop Studio: [Ensemble-by-MizProject/ensemble](https://github.com/Ensemble-by-MizProject/ensemble)
- Web Portal & Marketplace: [MizProject Portal](https://mizproject.bluepearl394.workers.dev/apps/ensemble)
- Wrangling Records: [Ensemble-by-MizProject/ensemble-public-wrangling-records](https://github.com/Ensemble-by-MizProject/ensemble-public-wrangling-records)
- Vulnerability Reports: [Ensemble-by-MizProject/ensemble-vulnerability-reports](https://github.com/Ensemble-by-MizProject/ensemble-vulnerability-reports)
- AI Agent Index: [`llms.txt`](llms.txt)

*Ensemble is an independent open-source project under the MIT License and is not affiliated with Archive of Our Own or the OTW.*
