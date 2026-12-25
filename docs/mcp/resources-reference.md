[Home](../../README.md) / [MCP](README.md) / Resources Reference

# MCP Resources Reference

| Audience | Source Crates | Applies To |
| --- | --- | --- |
| MCP client developers, AI agents, skill authors | `ensemble-mcp` (`src/resources.rs`, `src/skills_bundle.rs`) | Ensemble v1.3.0 |

Ensemble exposes **9 static `ensemble://` resources**, **13 bundled offline skill resources** (`ensemble://guide/*`), and **1 dynamic resource template** for custom and community skills. Every `resources/list`, `resources/templates/list`, and `resources/read` call is gated by `check_read_allowed` (so disabling `allowMcpAccess` blocks resource access immediately).

> **Note on dynamic listing**: `resources/list` returns the 9 static resources followed by every **enabled** and **security-passed** skill returned by `list_available_skills()` (including both the 13 bundled skills and any installed community/local skills that pass validation). Disabled or revoked skills are omitted from `resources/list` and rejected with `invalid_request` on direct `resources/read`.

## Static Resources (9)

| URI | Name | MIME Type | Description |
| --- | --- | --- | --- |
| `ensemble://project/summary` | Project Summary | `application/json` | Title, author, rating, chapter count, total word count, active chapter index, dirty flag, file name, work skin presence/length, and history commit count. |
| `ensemble://project/workskin.css` | Work Skin CSS | `text/css` | Raw AO3 Work Skin CSS stylesheet for the currently open project (empty string if no project is open). |
| `ensemble://project/problems` | AO3 Linter Problems | `application/json` | Full `HtmlLinter` report across all chapters plus `CssLinter` report for Work Skin CSS (`chapterIndex: -1` for CSS issues). |
| `ensemble://project/history` | Project Revision History | `application/json` | Up to the 50 most recent revision commits stored in the `.ao3proj` archive (`commitCount`, `commits`). |
| `ensemble://project/agentic` | Agentic Workspace Summary | `application/json` | Byte lengths of `instructions.md`, `style_guide.md`, `outline.md`, `character_notes.md`, and `research.md`, plus `historyEntryCount` and `sharedFiles`. |
| `ensemble://project/lore_graph` | Story Lore Graph (`.grph`) | `text/plain` | Primary lore graph (`"data"`) serialized in `.grph` DSL syntax. |
| `ensemble://project/lore` | Story Lore Database | `application/json` | Structured JSON containing `entities`, `historyEvents`, `conflicts`, `resolvedConflicts`, `plans`, and `references`. |
| `ensemble://project/metadata.xml` | AO3 Project Metadata XML | `application/xml` | Standard AO3 metadata XML manifest generated from the open project. |
| `ensemble://guide/co-authoring` | Ensemble Co-Authoring Guide | `text/markdown` | Compiled co-authoring rules concatenating all **currently enabled** bundled skills (with frontmatter stripped) for older or fileless MCP harnesses. |

## Bundled Offline Skills (13)

All 13 skills are embedded at compile time inside `BUNDLED_SKILLS` (`crates/ensemble-mcp/src/skills_bundle.rs`), require zero external network host, and pass `validate_skill_markdown()` before extraction.

| # | Slug | Canonical URI | Title | Scope / Purpose |
| --- | --- | --- | --- | --- |
| 1 | `ensemble-studio` | `ensemble://guide/studio` | Ensemble Studio Core Co-Authoring Guide | Core MCP workflow, live-state querying over harness memory, voice preservation, approval batching, AO3 `#workskin` HTML, and continuity guardrails. |
| 2 | `ensemble-canon-research` | `ensemble://guide/canon-research` | Canon Research, Crossovers & OC Integration | Official canon guidelines, browser-first anti-bot research, niche fandom collaboration, and `[Verified Canon]` vs `[AU / Twist Divergence]` tagging. |
| 3 | `ensemble-fandom-indexing` | `ensemble://guide/fandom-indexing` | Mainstream & Niche Fandom Indexing & Lore Dossiers | Continuity cut-offs, canon-vs-fanon triage, author-led niche intake, provenance tags, and persistent `fandom_index.md` + Lore Graph sync. |
| 4 | `ensemble-crackfic-oneshot` | `ensemble://guide/crackfic-oneshot` | Unhinged Comedy & Oneshot Stupidity Craft | Crackfic and unhinged oneshot drafting focused on comedic timing, grammar, dialogue structure, and AO3 formatting. |
| 5 | `ensemble-original-worldbuilding` | `ensemble://guide/original-worldbuilding` | Original Fiction Worldbuilding & Immersion | Original worldbuilding persisted to `.grph` Lore Graph and Lore Database with multi-sided plausibility. |
| 6 | `ensemble-mature-gore` | `ensemble://guide/mature-gore` | Gore, Graphic Violence & Dark Horror Fiction Guide | Graphic violence, body horror, combat/medical trauma, Dead Dove darkfic, cloud ToS honesty, and local AI guidance. |
| 7 | `ensemble-mature-relationships` | `ensemble://guide/mature-relationships` | Mature Relationships, Explicit Intimacy & AO3 Shipping Guide | Mature/Explicit intimacy, AO3 `/` vs `&` shipping precision, poly vs love triangles, background ship discipline, dark romance consent tagging, and local AI guidance. |
| 8 | `ensemble-localization` | `ensemble://guide/localization` | Translation and Cross-Cultural Localization Guide | Self-translation, dialects, honorifics, idioms, local objects/customs, and regional varieties without stereotypes or stiff literal phrasing. |
| 9 | `ensemble-rtl-cjk` | `ensemble://guide/rtl-cjk` | RTL and CJK Formatting & Typography | Arabic, Hebrew, Persian, Urdu, Chinese, Japanese, and Korean script-native punctuation and AO3-safe directional styling. |
| 10 | `ensemble-shipping-guidelines` | `ensemble://guide/shipping-guidelines` | Character Interaction, Relationship Pacing & Shipping Roadmap | Romantic (`/`) and platonic (`&`) dynamics, tag-to-arc roadmaps, chemistry, and preserving author ship choices. |
| 11 | `ensemble-lore-graph` | `ensemble://guide/lore-graph` | Lore Graph Authoring & `.grph` DSL Guide | Creating, organizing, and syncing `.grph` Lore Graphs and Lore Database entities via MCP without overlapping nodes or invalid DSL. |
| 12 | `ensemble-gender-orientations` | `ensemble://guide/gender-orientations` | Gender Identity, Pronoun Continuity & Orientation Craft | LGBTQ+ characters, trans/non-binary/genderfluid headcanons, genderbend AUs, ace/aro-spectrum dynamics, queerplatonic bonds, and pronoun continuity. |
| 13 | `ensemble-reader-evaluation` | `ensemble://guide/reader-evaluation` | Reader-Perspective Beta Evaluation & Comprehension Audit | Readability, clarity, pacing, tag/rating/warning alignment, and genre-appropriate execution including crackfics, chatfics, parodies, and experimental works. |

> **Progressive Disclosure Tip**: Prefer reading individual `ensemble://guide/<slug>` URIs (or calling `fetch_skill`) on demand instead of pulling the full compiled `ensemble://guide/co-authoring` guide, which saves context tokens.

## Dynamic Resource Template (1)

| URI Template | Name | MIME Type | Description |
| --- | --- | --- | --- |
| `ensemble://skills/community/{author}/{skillName}` | Community / Custom Ensemble Skill | `text/markdown` | Resolves an enabled, security-validated custom or community skill installed in Ensemble. |

### Resolution Rules

- **Community skills** live under `<local_skills_root>/community/{author}/{skillName}/SKILL.md`.
- **Legacy local skills** directly under `<local_skills_root>/{skillName}/SKILL.md` resolve under the `local` author namespace (`ensemble://skills/community/local/{skillName}`).
- **Security checks**: Symlinks are ignored. Files larger than `256 KB` (`MAX_SKILL_BYTES`), files failing static validation, or skills matched by the revocation cache cannot be read via MCP.
- **Alternative tool access**: Clients that prefer tool calls over MCP resources can discover and read the exact same skills using `list_skills` and `fetch_skill`.

## Common Errors and Recovery

| Error | Cause | Fix |
| --- | --- | --- |
| `Resource not found: ensemble://...` | Unknown URI or misspelled skill slug | Run `resources/list` or `list_skills` to inspect exact canonical URIs. |
| `invalid_request` when reading a skill URI | Skill is disabled in `skills_state.json`, revoked by an advisory, or failed static security checks | Enable the skill in Ensemble (if not revoked/blocked) or check its security report before retrying. |
| JSON response contains `"error": "No project is currently open in Ensemble."` | Project resource read with no open `.ao3proj` | Open a project in Ensemble and re-read the resource. |
| `ensemble://guide/co-authoring` omits a skill you expected | That skill URI is listed in `disabled_uris` inside `skills_state.json` | Re-enable the skill in Ensemble Settings/Skills to include it in the compiled guide. |

## Related Pages

- [Wiki Home](../../README.md)
- [MCP Overview](README.md)
- [Tools Reference](tools-reference.md)
- [Transports and Security](transports-and-security.md)
- [Skills System Overview](../skills/README.md)
- [Lore Graph Overview](../lore-graph/README.md)
- [AI Agent Operating Protocol](../agent-guide/README.md)
