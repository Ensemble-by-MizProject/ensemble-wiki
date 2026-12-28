[Home](../../README.md) / CLI / Reference

# Ensemble CLI Reference

| Field | Value |
| --- | --- |
| Audience | Writers, plugin/skill maintainers, automation engineers, AI coding agents |
| Source Files | `crates/ensemble-tauri/src/cli_plugins.rs`, `crates/ensemble-tauri/src/lib.rs`, `crates/ensemble-net/src/plugin_fetcher.rs` |
| Applies To | Ensemble Desktop v1.3.0+ |

The Ensemble desktop binary exposes separated command groups for **plugins**, **skills**, **cloud agents**, **local `llama.cpp`**, and **MCP diagnostics**.

```text
ensemble plugin <list|install|uninstall> ...
ensemble skill  <list|install|uninstall> ...
ensemble agent  <status|usage|models|chats|install|ask|orchestrate|haa2a> ...
ensemble llama  <prompt> ...
ensemble --mcp-bridge
ensemble --mcp-status
```

> **Feature gate**: `plugin install`, `plugin uninstall`, `skill install`, and `skill uninstall` require enabling **CLI Plugin & Skill Installer** (`flag_cli_plugin_installer`) in **Settings > Flags** after acknowledging the experimental warning. `list`, `agent status/usage/models`, `--mcp-bridge`, and `--mcp-status` work without turning on that flag.

---

## Marketplace Default vs. Direct GitHub (`-gh` / `--gh`)

Starting in v1.3.0, `plugin` and `skill` are **separate subcommands** (the old unified `skill` alias on `plugin` has been removed):

- **Default (no `-gh` flag)**: Fetches from the official **Ensemble Marketplace** (`plugins.json` for `plugin`, `catalog.json` for `skill`), verifying manifests and revocations.
- **Direct GitHub (`-gh` or `--gh`)**: Queries the target GitHub repository directly (`owner/repo` or `https://github.com/owner/repo`). Note that Ensemble normalizes shorthand `-gh` to `--gh` before clap argument parsing.
- **Official CI Verification Gate**: Direct GitHub (`-gh`) installs check whether the repository contains Ensemble's official CI workflow reference:
  - Plugins: `ensemble-by-mizproject/ensemble-plugin-scan-ci@`
  - Skills: `ensemble-by-mizproject/ensemble-skillchecks-ci@`
  - If the repo lacks official CI verification (or a verified release), **Ensemble blocks installation by default** and directs the maintainer to add Ensemble's CI tools.
- **Unverified Override Flags (Dangerous)**:
  - `--allow-unverified-plugins` (for `ensemble plugin install -gh`)
  - `--allow-unverified-skills` (for `ensemble skill install -gh`)
  - **Security warning**: Using `--allow-unverified-plugins` or `--allow-unverified-skills` can endanger your computer by allowing untrusted scripts or unreviewed skill instructions from a repository without Ensemble CI checks. Only pass these flags for code you have personally audited.

---

## `ensemble plugin`

Manages sandboxed `.er` plugins.

| Command | Flags / Args | Behavior |
| --- | --- | --- |
| `ensemble plugin list` | none | Prints installed `.er` plugins with status (`enabled`, `disabled`, or `quarantined`). |
| `ensemble plugin install <SOURCE>` | `-y`/`--yes`, `--overwrite` | Installs a verified `.er` plugin from the **Ensemble Marketplace** (`plugins.json`). |
| `ensemble plugin install -gh <OWNER/REPO>` | `--allow-unverified-plugins`, `-y`/`--yes`, `--overwrite` | Fetches a plugin directly from GitHub. Requires passing `ensemble-plugin-scan-ci` and verified release assets (`<id>.er`, `plugin-manifest.json`, `behavioral-audit-report.json`, `SHA256SUMS.txt`) unless `--allow-unverified-plugins` is supplied. |
| `ensemble plugin install --local <PATH>` | `-y`/`--yes`, `--overwrite` | Inspects and installs a local `.er` file or directory (rejects symlinks). Installs with `allow_network: false`, `allow_browser: false`, and `allow_external_files: false`. |
| `ensemble plugin uninstall [TARGET]` | `-y`/`--yes` | Removes an installed `.er` plugin, its `secret_uidp` store directory, and manifest entry. |

### Examples

```bash
# List installed plugins
ensemble plugin list

# Install from Marketplace
ensemble plugin install ao3_pacing_coach

# Install a verified release directly from GitHub
ensemble plugin install -gh owner/my-ensemble-plugin

# Install a local plugin during development
ensemble plugin install --local ./plugins/ao3_pacing_coach.er

# Uninstall
ensemble plugin uninstall ao3_pacing_coach -y
```

---

## `ensemble skill`

Manages pure Markdown (`SKILL.md`) writing guides.

| Command | Flags / Args | Behavior |
| --- | --- | --- |
| `ensemble skill list` | none | Lists installed community skills under `~/.config/Ensemble/skills/community/`. |
| `ensemble skill install <SOURCE> [SLUGS]` | `--only <SLUGS>`, `-y`/`--yes`, `--overwrite` | Installs a skill or bundle from the **Ensemble Marketplace** (`catalog.json`). Use comma-separated slugs to pick specific skills. |
| `ensemble skill install -gh <OWNER/REPO> [SLUGS]` | `--allow-unverified-skills`, `--only <SLUGS>`, `-y`/`--yes`, `--overwrite` | Fetches directly from GitHub. Requires `ensemble-skillchecks-ci` and a sealed release (`vMAJOR.MINOR.PATCH-YYYYMMDD.<12hex>`) unless `--allow-unverified-skills` is supplied. |
| `ensemble skill install --local <PATH>` | `--only <SLUGS>`, `-y`/`--yes`, `--overwrite` | Imports a local `.md` skill (with required YAML frontmatter), `.tar.gz`/`.tgz`/`.zip` sealed archive, or directory. Rejects symlinks. |
| `ensemble skill uninstall [TARGET]` | `-y`/`--yes` | Removes a community skill while guaranteeing path confinement inside `community/`. |

### Examples

```bash
# List installed community skills
ensemble skill list

# Install one skill from a Marketplace bundle
ensemble skill install slow-burn-pack --only pacing-arc

# Install directly from a CI-verified GitHub skill repo
ensemble skill install -gh alice-writes/slow-burn-skills

# Import a local sealed archive or Markdown skill
ensemble skill install --local ./slow-burn-pacing/SKILL.md
```

---

## `ensemble agent`

Controls third-party cloud agent integrations (**Google Antigravity** via local `agy` CLI and **OpenAI Codex** via local `codex app-server`).

| Command | Flags / Args | Behavior |
| --- | --- | --- |
| `ensemble agent status` | none | Shows CLI detection, version, sign-in state, plugin/MCP connection, synced skill count, and Chromium setup status for all registered providers. |
| `ensemble agent usage` | none | Fetches live cloud quota / rate-limit buckets across registered cloud agents. Cloud agents only; `llama.cpp` stays standalone. |
| `ensemble agent models [PROVIDER]` | positional `PROVIDER` (default `antigravity`) | Lists available models for `antigravity` or `codex` and flags orchestrator-capable entries. |
| `ensemble agent chats` | `--project <KEY>` | Lists persisted `chat-xxxx` threads, kinds (`direct`, `orchestrate`, `haa2a`), message counts, and per-agent stats for a project. |
| `ensemble agent install [PROVIDER]` | positional `PROVIDER` (default `antigravity`) | Runs native integration setup (`antigravity`: installs/updates `~/.gemini/config/plugins/ensemble/`, syncs skills, registers MCP; `codex`: registers `ensemble --mcp-bridge` via `codex mcp add`). |
| `ensemble agent ask <PROMPT>` | `--provider`, `--model`, `--effort <low\|medium\|high\|xhigh>`, `--conversation <THREAD_ID>`, `--full-power`, `--side-question` | Sends a prompt to the chosen cloud agent CLI and streams its reply. `--side-question` runs an isolated ephemeral prompt without continuing a thread. |
| `ensemble agent orchestrate <GOAL>` | `--planner-provider`, `--planner-model`, `--worker-provider`, `--worker-model`, `--effort`, `--max-review-rounds <1..=3>`, `--no-review`, `--full-power` | Runs the 3-stage verified **Agent A plans -> Agent B executes -> Agent A checks** orchestrator with live quota fallback and `VERDICT: APPROVED` / `VERDICT: REVISE` review loops. |
| `ensemble agent haa2a <PROMPT>` | `--provider`, `--order <in-order\|all-at-once>`, `--agents <SPEC>`, `--execute-with <MODEL>`, `--full-power`, `--effort` | Runs a Human and Agent to Agent group chat turn in order or concurrently, or delegates planning and execution to a lower-cost model via `--execute-with`. |

### Examples

```bash
ensemble agent status
ensemble agent usage
ensemble agent models antigravity
ensemble agent models codex
ensemble agent chats --project harbor-rain
ensemble agent install antigravity
ensemble agent install codex
ensemble agent ask --provider antigravity --model gemini-helium-low --side-question "Reply with exactly OK"
ensemble agent ask --provider codex "Suggest a title for a story about a lighthouse."
ensemble agent orchestrate --planner-provider codex --worker-provider antigravity --max-review-rounds 2 "Check chapter 1 pacing and suggest three scene beats"
ensemble agent haa2a --order all-at-once --execute-with gemini-helium-low "Brainstorm chapter 2 ending beats"
```

---

## Other Binary Flags

| Command | Purpose |
| --- | --- |
| `ensemble --mcp-bridge` | Runs the stdio-to-Local-OS-IPC MCP relay with zero TCP ports. |
| `ensemble --mcp-status` | Probes `mcp.json`, tests IPC reachability, and executes `initialize` + `ping`. |
| `ensemble llama ...` | One-shot read-only loopback `llama.cpp` prompt client. See [Local AI and llama.cpp](../mcp/local-ai-and-llama-cpp.md). |

---

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success or interactive cancel |
| `1` | Validation, CI gate rejection, network, or IO error |
| `2` | Blocked because `flag_cli_plugin_installer` is disabled in Settings > Flags |

## Related Pages

- [Plugins Packaging and CI](../plugins/packaging-and-ci.md)
- [Skills Sealed Releases and CI](../skills/sealed-releases-and-ci.md)
- [Google Antigravity Integration](../agents/antigravity.md)
- [OpenAI Codex Integration](../agents/codex.md)
- [Third-Party Agent Crate Architecture](../agents/third-party-integrations.md)
