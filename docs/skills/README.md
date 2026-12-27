[Home](../../README.md) / [Skills](README.md)

# Ensemble Skills System

| Field | Value |
|---|---|
| Audience | Skill authors, fandom contributors, security reviewers, AI coding agents |
| Source Crates | `ensemble-mcp`, `ensemble-net`, `ensemble-core` |
| Applies To | Ensemble Desktop v1.3.0+, `ensemble-skillchecks-ci`, `ensemble-marketplace-repository` |

Ensemble skills are pure Markdown (`SKILL.md`) guidance documents served to AI co-authoring agents over MCP. They teach agents story-craft workflows, fandom canon discipline, AO3 HTML compliance, and studio conventions without shipping executable code or granting host OS access.

Every skill in Ensemble passes the same dual-pass static security firewall (`validate_skill_markdown` and `prompt_guard::detect_suspicious_directives`) before local import, before remote install, at MCP runtime (`fetch_skill` and `resources/read`), and in CI via `skill-scanner`.

---

## Two Skill Tracks

Choose the track that matches your scope before authoring files:

| Axis | Track 1: Community / Custom `SKILL.md` | Track 2: Built-In (Bundled) Core Skill |
|---|---|---|
| Intended Scope | Single-fandom dossiers, personal style guides, niche workflows, ship or trope helpers | Fandom-agnostic writing craft, AO3 HTML/metadata rules, localization, safety, MCP workflows |
| Source & Storage | User-imported `.md` at `~/.config/Ensemble/skills/community/<author>/<skill-name>/SKILL.md` | Checked into `resources/agent-kit/skills/ensemble-<name>/SKILL.md` and compiled via `include_str!` |
| Canonical MCP URI | `ensemble://skills/community/<author>/<skill-name>` | `ensemble://guide/<short-name>` |
| Legacy Compiled Guide | Excluded from `ensemble://guide/co-authoring` (fetched on demand) | Included in `ensemble://guide/co-authoring` unless disabled by the user |
| Distribution | Imported via **Skills > Import Local Skill** (`.md`, `.tar.gz`/`.tgz`, `.zip`), pinned GitHub URL, or Marketplace | Shipped offline inside every binary, installer, and AppImage |
| User Control | Toggleable (`skills_state.json`) and uninstallable | Toggleable (`skills_state.json`), protected from deletion |

Note: Legacy local disk imports placed directly at `<skills_root>/<slug>/SKILL.md` (outside `community/`) remain readable and map to `ensemble://skills/community/local/<slug>`.

---

## Built-In Bundled Skills (14 Offline Guides)

`BUNDLED_SKILLS` in `crates/ensemble-mcp/src/skills_bundle.rs` compiles 14 offline skills into the Ensemble binary:

| Slug | Canonical URI | Taxonomy (`category/subcategory`) | Focus |
|---|---|---|---|
| `ensemble-studio` | `ensemble://guide/studio` | `craft/prose-and-dialogue` | Core MCP workflow, live-state querying, voice preservation, approval batching, `#workskin` HTML |
| `ensemble-canon-research` | `ensemble://guide/canon-research` | `canon/timeline-and-continuity` | Official canon guidelines, browser-first anti-bot research, offline author fallback, author-directive primacy, `[Verified Canon]` vs `[AU / Twist Divergence]` |
| `ensemble-fandom-indexing` | `ensemble://guide/fandom-indexing` | `utility/research-and-intake` | Structured fandom indexing, continuity cut-offs, canon-vs-fanon triage, `fandom_index.md` + Lore Graph sync |
| `ensemble-crossover-guide` | `ensemble://guide/crossover-guide` | `canon/crossover-integration` | Crossover topology, power-system interaction rulings, cast friction, voice contrast, information asymmetry, offline author collaboration, AO3 crossover hygiene |
| `ensemble-crackfic-oneshot` | `ensemble://guide/crackfic-oneshot` | `craft/genre-and-tone` | Comedic timing, grammar, dialogue structure, and AO3 formatting for crackfics and oneshots |
| `ensemble-original-worldbuilding` | `ensemble://guide/original-worldbuilding` | `lore/descriptive-world` | Original fiction worldbuilding persisted to `.grph` Lore Graph and Lore Database |
| `ensemble-mature-gore` | `ensemble://guide/mature-gore` | `craft/genre-and-tone` | Graphic violence, body horror, combat/medical trauma, Dead Dove darkfic, cloud ToS and local AI guidance |
| `ensemble-mature-relationships` | `ensemble://guide/mature-relationships` | `craft/character-and-relationships` | Mature/Explicit intimacy, AO3 `/` vs `&` shipping precision, poly vs love triangles, consent tagging |
| `ensemble-localization` | `ensemble://guide/localization` | `utility/localization-and-scripts` | Translation and cross-cultural localization, dialects, honorifics, idioms, regional varieties |
| `ensemble-rtl-cjk` | `ensemble://guide/rtl-cjk` | `publishing/html-and-accessibility` | Right-to-left (Arabic, Hebrew, Persian, Urdu) and CJK formatting, punctuation, and typography |
| `ensemble-shipping-guidelines` | `ensemble://guide/shipping-guidelines` | `craft/character-and-relationships` | Romantic (`/`) and platonic (`&`) dynamics, relationship arc pacing, chemistry |
| `ensemble-lore-graph` | `ensemble://guide/lore-graph` | `lore/lore-graph-templates` | `.grph` DSL authoring, node spacing, and Lore Database entity synchronization |
| `ensemble-gender-orientations` | `ensemble://guide/gender-orientations` | `craft/character-and-relationships` | Gender identity, pronoun continuity, LGBTQ+ and ace/aro/queerplatonic craft |
| `ensemble-reader-evaluation` | `ensemble://guide/reader-evaluation` | `utility/beta-and-proofing` | Reader-perspective beta audit, comprehension checks, rating/warning alignment |

---

## Canonical Skill Taxonomy (5 Categories / 18 Subcategories)

Both bundled and community skills declare `category` and `subcategory` in YAML frontmatter for filtering in Ensemble Desktop, `mizproject-web`, and `ensemble-marketplace-repository`:

| Category | Valid Subcategories |
|---|---|
| `craft` | `prose-and-dialogue`, `pacing-and-structure`, `character-and-relationships`, `genre-and-tone` |
| `canon` | `fandom-mechanics`, `fandom-dossier`, `timeline-and-continuity`, `crossover-integration` |
| `lore` | `descriptive-world`, `magic-and-power-systems`, `factions-and-politics`, `lore-graph-templates` |
| `publishing` | `workskin-and-layout`, `tagging-and-metadata`, `html-and-accessibility` |
| `utility` | `beta-and-proofing`, `research-and-intake`, `localization-and-scripts` |

---

## Unified Local Package Import (`.tar.gz`, `.tgz`, `.zip`, `.md`)

Ensemble Desktop and `ensemble plugin install --local <path>` support importing:
- CI-sealed `.tar.gz` / `.tgz` and `.zip` skill bundle archives (`<= 5 MiB` compressed, `<= 10 MiB` uncompressed, no symlinks, traversal, or embedded scripts; verifies `contentSha256` and per-skill SHA-256 digests when `package-meta.json` / `skills-index.json` / `bundle-manifest.json` are present).
- Standalone `.md` files with **required bundled YAML frontmatter** (`name`, `author`, `version`, and `description`) so every imported skill lands cleanly under `skills/community/<author>/<slug>/SKILL.md` with canonical MCP URI `ensemble://skills/community/<author>/<slug>`.

---

## Skills vs Plugins

| Feature | Skills (`SKILL.md`) | Plugins (`.er`) |
|---|---|---|
| Format | Pure UTF-8 Markdown (`.md`, max `256 KB`) | Sandboxed `.er` AST script (`#![forbid(unsafe_code)]`) |
| Execution | Read-only prompt guidance for AI agents | Runs inside Ensemble's Rust interpreter with `ResourceGuard` |
| Distribution | Single-skill or multi-skill GitHub repo with sealed `vMAJOR.MINOR.PATCH-YYYYMMDD.<12hex>` tag | GitHub Releases verified by `ensemble-plugin-scan-ci` |
| CI Action | `Ensemble-by-MizProject/ensemble-skillchecks-ci` | `Ensemble-by-MizProject/ensemble-plugin-scan-ci` |
| Runtime Enforcement | Static dual-pass firewall + `revocations.json` | Capability permissions, HTTPS domain quarantine, pseudo-FS |

---

## Documentation Map

| Page | Contents |
|---|---|
| [Authoring `SKILL.md`](authoring-skill-md.md) | YAML frontmatter, slug rules, reserved namespaces, SemVer, directory layout, URIs, AI writing craft |
| [Security Scanner Rules](security-scanner-rules.md) | Every finding code, byte caps, Unicode/bidi/emoji bans, 37 blocked code languages, 14 CLI patterns, 23 download extensions, 51 allowed reference domains |
| [Sealed Releases and CI](sealed-releases-and-ci.md) | Zero-quota `info/refs` sealed tag discovery, `bundle-manifest.json`, bounded ZIP fetch, provenance, CI workflow |
| [Do's and Don'ts](dos-and-donts.md) | Quick author and reviewer checklist tables |

## Official Templates

- **Single-skill template:** `Ensemble-by-MizProject/ensemble-skill-community-template`
- **Multi-skill bundle template:** `Ensemble-by-MizProject/ensemble-skill-community-template-bundled`
- **Descriptive world-mechanics template:** `Ensemble-by-MizProject/ensemble-skill-community-descriptive-template`
- **Skill CI action:** `Ensemble-by-MizProject/ensemble-skillchecks-ci` (`v1.2.0` / moving `v1`)

---

## Common Errors and Recovery

| Symptom | Cause | Recovery |
|---|---|---|
| Skill is missing from `list_skills` | Directory or `SKILL.md` is a symlink, slug fails `validate_skill_slug`, or file is outside `community/<author>/<slug>/` | Replace symlinks with regular UTF-8 `.md` files and rename folders to lowercase `[a-z0-9][a-z0-9_-]*` (2 to 64 chars). |
| `fetch_skill` returns disabled error | Canonical URI is listed in `skills_state.json` `disabledUris` | Re-enable the skill in Ensemble **Skills** UI (revoked skills cannot be re-enabled). |
| `Multiple skills share slug` error | Two different authors installed the same `<slug>` | Pass the full URI `ensemble://skills/community/<author>/<slug>` or `<author>/<slug>`. |
| `Cannot delete bundled skill` | Attempted uninstall of an `ensemble://guide/*` skill | Built-in skills are compiled into the binary; toggle them OFF instead of uninstalling. |
| `revoked by global security advisory` | File SHA-256, commit, repo, or numeric `ownerId` matches `revocations.json` | Leave disabled and click **Uninstall**. Do not attempt to bypass the advisory. |

---

## Related Pages

- [Authoring `SKILL.md`](authoring-skill-md.md)
- [Security Scanner Rules](security-scanner-rules.md)
- [Sealed Releases and CI](sealed-releases-and-ci.md)
- [Do's and Don'ts](dos-and-donts.md)
- [Marketplace Submission and CI](../marketplace/submission-and-ci.md)
- [MCP Server Reference](../mcp/README.md)
- [Plugin Development](../plugins/README.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
