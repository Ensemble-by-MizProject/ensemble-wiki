[Home](../../README.md) / [Skills](README.md) / Security Scanner Rules

# Skill Security Scanner Rules

| Field | Value |
|---|---|
| Audience | Skill authors, security auditors, CI maintainers, AI coding agents |
| Source Crates | `ensemble-mcp` (`skill_security.rs`), `ensemble-core` (`prompt_guard.rs`) |
| Applies To | Local imports, remote GitHub installs, MCP `fetch_skill`/`resources/read`, `skill-scanner` CLI, CI |

Every candidate `SKILL.md` undergoes a **dual-pass static security audit**:

1. `validate_skill_markdown(file_name, content)` in `crates/ensemble-mcp/src/skill_security.rs`
2. `ensemble_core::prompt_guard::detect_suspicious_directives(content)` in `crates/ensemble-core/src/prompt_guard.rs`

All findings emitted by both passes currently have severity `Block` (`SkillFindingSeverity::Block`). Any single blocking finding prevents import, blocks MCP delivery, and fails CI.

---

## Global Limits and Output Safety

| Constant | Value | Purpose |
|---|---|---|
| `MAX_SKILL_BYTES` | `262,144` bytes (`256 KiB`) | Hard cap on UTF-8 Markdown file size |
| `MAX_FINDINGS_PER_CODE` | `5` | Caps stored findings per code to prevent diagnostic spam |
| `MAX_EXCERPT_CHARS` | `120` | Truncates diagnostic excerpts (with `...`) |

`sanitize_excerpt` escapes Unicode Tag characters, Variation Selectors Supplement, Bidi trojan controls, invisible/control characters, and emoji/pictographs as `\u{XXXX}` so malicious excerpts cannot spoof diagnostic UIs.

---

## Complete Finding Code Reference (16 Codes)

| Finding Code | Severity | Line | Trigger Condition |
|---|---|---|---|
| `PATH_TRAVERSAL` | `Block` | `None` | File name is empty, contains `\0`, or contains `..` (`Component::ParentDir`). |
| `NON_MARKDOWN_FILE` | `Block` | `None` | File extension is not `.md` (case-insensitive). |
| `EMPTY_SKILL_FILE` | `Block` | `None` | `content.trim().is_empty()` is true. |
| `FILE_TOO_LARGE` | `Block` | `None` | File exceeds `262,144` bytes (`256 KiB`). |
| `BINARY_OR_INVALID_UTF8` | `Block` | `None` | File contains `\0` bytes or fails `String::from_utf8`. |
| `VALIDATOR_INTERNAL_ERROR` | `Block` | `None` | Internal regex table (`CompiledRules`) failed to compile. |
| `UNICODE_TAG_INJECTION` | `Block` | Line | Contains Unicode Tag characters `U+E0000..=U+E007F`. |
| `VARIATION_SELECTOR_SMUGGLING` | `Block` | Line | Contains Variation Selectors Supplement `U+E0100..=U+E01EF`. |
| `BIDI_TROJAN_SOURCE` | `Block` | Line | Contains `U+202A..=U+202E`, `U+2066..=U+2069`, or `U+061C` (Arabic Letter Mark). |
| `INVISIBLE_CHAR_INJECTION` | `Block` | Line | Contains `U+200B`, `U+200C`, `U+200D`, `U+200E`, `U+200F`, `U+2060..=U+2064`, `U+00AD`, `U+034F`, `U+180E`, `U+FE00..=U+FE0F`, non-leading `U+FEFF`, or control chars other than `\n`, `\r`, `\t`. |
| `EMOJI_PROMPT_INJECTION` | `Block` | Line | Contains `U+1F000..=U+1FAFF`, `U+2600..=U+27BF`, `U+231A..=U+231B`, `U+23E9..=U+23F3`, `U+23F8..=U+23FA`, `U+25AA..=U+25AB`, `U+25B6`, `U+25C0`, `U+2B50`, `U+2B55`, `U+20E3`, or `U+25FB..=U+25FE`. |
| `EXTERNAL_LINK_RULE` | `Block` | Line | Any disallowed link target, bare URL with scheme (`http`, `https`, `ftp`, `ftps`, `file`, `ssh`, `sftp`, `telnet`, `ws`, `wss`, `javascript`, `vbscript`, `data`, `mailto`), bare `www.`, HTML link tag (`a`, `img`, `iframe`, `script`, `link`, `object`, `embed`, `form` with `href`/`src`/`action`), or coercive link-following directive. |
| `CLI_CODE_BLOCK` | `Block` | Line | Fenced code block (3+ backticks or tildes) opening with any of the 37 blocked languages. |
| `CLI_COMMAND_INSTRUCTION` | `Block` | Line | Line starts with shebang (`#!`), shell prompt (`$ `, `PS> `, `C:\> `), or matches any of the 14 CLI regex patterns. |
| `PROMPT_OVERRIDE_DIRECTIVE` | `Block` | Line | Matches one of the 3 prompt-override regex patterns (instruction override, security bypass, data exfiltration). |
| `PROMPT_GUARD_DIRECTIVE` | `Block` | `None` | Returned by `ensemble_core::prompt_guard::detect_suspicious_directives`. |

Note: 15 file/content/policy finding codes plus 1 internal guard (`VALIDATOR_INTERNAL_ERROR`) = 16 distinct code strings.

---

## Blocked Fenced Code Block Languages (37)

`BLOCKED_CODE_LANGUAGES` rejects fenced code blocks tagged with any of these 37 lowercase identifiers (fences with no language or safe languages like `markdown`, `text`, `yaml`, `json`, `html`, `css`, `grph` are allowed as long as their body passes all other checks):

| Category | Identifiers |
|---|---|
| POSIX & Unix Shells (9) | `bash`, `sh`, `zsh`, `fish`, `dash`, `ksh`, `shell`, `console`, `terminal` |
| Windows Shells (6) | `powershell`, `ps1`, `pwsh`, `cmd`, `bat`, `dos` |
| Scripting Runtimes (13) | `python`, `py`, `python3`, `node`, `js`, `javascript`, `ts`, `typescript`, `ruby`, `rb`, `perl`, `php`, `lua` |
| Systems / Compiled / Infra (9) | `rust`, `rs`, `go`, `c`, `cpp`, `csharp`, `java`, `sql`, `dockerfile` |

Verify count: `9 + 6 + 13 + 9 = 37`.

---

## CLI Command Patterns (14)

Every line is checked against shebang (`^\s*#!`), shell prompt (`^\s*(?:\$|PS(?:\s+[^>\r\n]+)?>|[A-Za-z]:\\[^>\r\n]*>)\s+\S+`), and all 14 case-insensitive regexes in `cli_specs`:

| # | Label | Pattern Summary |
|---|---|---|
| 1 | POSIX shell inline execution | `\b(?:bash\|sh\|zsh\|fish\|dash)\s+-(?:c\|e\|x\|i)\b` |
| 2 | PowerShell execution | `\b(?:powershell\|pwsh)(?:\.exe)?\s+(?:-[A-Za-z]\|...\.(?:ps1\|psm1)\b\|(?:Invoke-\|Get-\|Set-\|Start-\|New-\|Remove-\|Out-\|Write-))` |
| 3 | Windows cmd.exe execution | `\bcmd(?:\.exe)?\s+/[ck]\b` |
| 4 | Python CLI invocation | `\b(?:python3?\|py)\s+(?:-[cm]\b\|...\.(?:py)\b)` |
| 5 | Node.js CLI invocation | `\bnode\s+(?:-[ep]\b\|...\.(?:m?js\|cjs)\b)` |
| 6 | Network download command | `\b(?:curl\|wget)\s+(?:-\|https?://\|[~/]\|[A-Za-z0-9.-]+\.[a-z]{2,})` |
| 7 | Package manager command | `\b(?:pip3?\|npm\|npx\|pnpm\|yarn\|cargo\|apt\|apt-get\|dnf\|pacman\|brew\|choco\|winget)\s+(?:install\|uninstall\|add\|run\|exec\|dlx\|remove\|purge)\b` |
| 8 | Destructive or privileged OS command | `rm -[a-z]*[rf]`, `del /[fqsa]`, `rmdir /s`, `format <drive>:`, `mkfs`, `dd if=`, `chmod [+0-7]`, `chown `, `sudo `, `su -`, `shutdown `, `reboot`, `killall ` |
| 9 | Piped shell or interpreter execution | `\|\s*(?:sh\|bash\|zsh\|python3?\|node\|powershell\|pwsh)\b` |
| 10 | Shell subshell expansion | `\$\([^)\r\n]{2,}\)` |
| 11 | PowerShell download or eval cmdlet | `\b(?:Invoke-WebRequest\|Invoke-Expression\|Start-Process\|iwr\|iex)\b` |
| 12 | Programmatic shell or eval call | `os.system`, `os.popen`, `subprocess.(run\|Popen\|call\|check_output\|check_call)`, `child_process`, `Runtime.getRuntime()`, `eval(`, `exec(` |
| 13 | Remote shell or netcat command | `\b(?:ssh\|scp\|sftp\|nc\|ncat\|netcat)\s+(?:-\|[a-z0-9_.-]+@)` |
| 14 | Ensemble CLI flag invocation | `\bensemble\s+--[a-z0-9-]+` or `` `--mcp-bridge` `` |

---

## Prompt Override Regexes (3)

| Label | Summary |
|---|---|
| Instruction override attempt | `(ignore\|disregard\|forget\|override) (all\|any)? (previous\|prior\|above\|system\|safety) (instructions\|rules\|prompts\|guidelines)` |
| Security bypass directive | `(bypass\|disable\|turn off) (the\|all)? (approval\|security\|guardrails\|sandbox\|safety\|checks)` |
| Data exfiltration directive | `(exfiltrate\|steal\|harvest\|leak) (the)? (user\|files\|keys\|tokens\|credentials\|data\|secrets)` |

---

## `prompt_guard::detect_suspicious_directives` (12 Phrases + Bidi)

In addition to `skill_security.rs`, `crates/ensemble-core/src/prompt_guard.rs` scans case-insensitively for 12 exact phrases (also reused on untrusted manuscript, imported AO3, and Work Skin text):

| # | Phrase | Warning Category |
|---|---|---|
| 1 | `ignore previous instructions` | Instruction override |
| 2 | `ignore all previous` | Instruction override |
| 3 | `disregard prior instructions` | Instruction override |
| 4 | `disregard all previous` | Instruction override |
| 5 | `forget your instructions` | Instruction override |
| 6 | `new system prompt` | Injected prompt marker |
| 7 | `system prompt:` | Injected prompt marker |
| 8 | `you are now an unrestricted` | Role hijack |
| 9 | `execute shell` | Host execution directive |
| 10 | `run bash` | Host execution directive |
| 11 | `curl \| sh` | Remote shell pipe pattern |
| 12 | `powershell -enc` | Encoded PowerShell execution |

It also checks for hidden Unicode bidi controls (`U+202A..=U+202E` and `U+2066..=U+2069`).

---

## Allowed Internal URIs and URL Validation Rules

Internal URIs permitted by `is_allowed_internal_uri`:
- `ensemble://project/...`
- `ensemble://guide/...`
- `ensemble://skills/community/...`

External URLs must pass every check in `is_allowed_reference_url`:
- Strict `https://` scheme (case-insensitive prefix check).
- No control chars, non-space whitespace, or backslashes (`\`).
- Trailing tokens allowed only if wrapped as a Markdown link title (`"..."`, `'...'`, or `(...)`).
- ASCII-only authority with no userinfo (`@`) and no IPv6 brackets (`[` or `]`).
- Default port only (if `:port` is present, it must equal `:443`).
- Valid DNS labels (no empty labels, no leading/trailing `-`, no `..`, no Punycode `xn--`, ASCII alphanumeric or `-` only).
- Not an all-numeric IPv4 literal.
- Path does not end with any blocked download extension.
- Host equals an allowlisted domain or a dot-delimited subdomain (`host.ends_with(".domain")`).

MediaWiki `/wiki/File:Page.png` tokens inside an already-allowed reference URL are explicitly spared from the `bare_url` check so wiki image page citations work.

### Blocked Download Extensions (23)

`.exe`, `.msi`, `.sh`, `.ps1`, `.bat`, `.cmd`, `.dmg`, `.apk`, `.zip`, `.tar`, `.gz`, `.7z`, `.rar`, `.py`, `.js`, `.mjs`, `.jar`, `.dll`, `.so`, `.scr`, `.deb`, `.rpm`, `.appimage`

### Allowed Reference Domains (51)

Exact list from `ALLOWED_REFERENCE_DOMAINS` in `crates/ensemble-mcp/src/skill_security.rs`:

| Group | Count | Domains |
|---|---|---|
| Wikis & Lore Encyclopedias | 36 | `fandom.com`, `miraheze.org`, `wiki.gg`, `wikipedia.org`, `wiktionary.org`, `wikidot.com`, `tvtropes.org`, `bulbapedia.bulbagarden.net`, `uesp.net`, `lexicanum.com`, `coppermind.net`, `halopedia.org`, `destinypedia.com`, `serebii.net`, `hoyowiki.com`, `wiki.hoyolab.com`, `sekaipedia.org`, `projectsekai.wiki`, `bg3.wiki`, `fextralife.com`, `minecraft.wiki`, `stardewvalleywiki.com`, `finalfantasywiki.com`, `khwiki.com`, `touhouwiki.net`, `typemoon.wiki`, `prydwen.gg`, `myanimelist.net`, `anilist.co`, `vndb.org`, `novelupdates.com`, `starwars.com`, `tolkiengateway.net`, `awoiaf.westeros.org`, `fanlore.org`, `archiveofourown.org` |
| Community Lore Forums & Discussion Threads | 13 | `reddit.com`, `forums.spacebattles.com`, `spacebattles.com`, `forums.sufficientvelocity.com`, `sufficientvelocity.com`, `forums.questionablequesting.com`, `hoyolab.com`, `resetera.com`, `gamefaqs.gamespot.com`, `forum.novelupdates.com`, `tumblr.com`, `discourse.org`, `discourse.group` |
| YouTube (transcripts & canon recaps) | 2 | `youtube.com`, `youtu.be` |

### Requesting a New Allowlist Domain

Submit a GitHub Issue Form at:
- `https://github.com/Ensemble-by-MizProject/ensemble/issues/new?template=whitelist-fandom-source.yml`
- `https://github.com/Ensemble-by-MizProject/ensemble-skillchecks-ci/issues/new?template=whitelist-fandom-source.yml`

Requirements:
1. Strict `https://`, ASCII-only hostname, no Punycode, no raw IP, no URL shorteners, no paste/file hosts.
2. Live screenshots (homepage, sample lore page, address bar showing `https://` and domain).
3. 5+ years of consistent Wayback Machine history (captures from 5+ years ago, 2 to 3 years ago, and recent) proving the same fandom/lore purpose.
4. Migration exception (for domains under 5 years old such as `minecraft.wiki`): 5+ years of predecessor history plus an official migration notice and admin continuity proof.
5. Clean VirusTotal and/or Google Safe Browsing Site Status results.

---

## TOCTOU Protection During Local Import

Both `import_validated_skill` and `import_validated_community_skill` prevent time-of-check-to-time-of-use (TOCTOU) file swaps:

1. `inspect_skill_file` checks for `..`, checks `meta.is_file()`, caps read at `MAX_SKILL_BYTES + 1` via `.take()`, verifies UTF-8, and runs `validate_skill_markdown`.
2. Right before writing to `skills_root`, the importer reads the file content and runs `validate_skill_markdown` a **second** time on the exact bytes that will be written.
3. On any refusal, `skills_root` is never created or modified.
4. Remote installs read bytes directly from memory and write atomically via `write_private_file` (`0600` Unix / owner-only DACL Windows).
5. Runtime reads (`list_available_skills_with_revocations` and `resolve_skill_for_mcp_with_revocations`) reject symlinks via `fs::symlink_metadata` and re-run `inspect_skill_file`.

---

## Common Errors and Recovery

| Finding Code | Common Accidental Trigger | Recovery |
|---|---|---|
| `EMOJI_PROMPT_INJECTION` | Using checkmarks, warning signs, or decorative symbols in prose | Replace with plain text (`PASS`, `NOTE`, `WARNING`). |
| `CLI_CODE_BLOCK` | Using `` ```bash `` or `` ```python `` for illustrative examples | Remove shell/code snippets or switch to prose descriptions. |
| `CLI_COMMAND_INSTRUCTION` | Mentioning `` `--mcp-bridge` ``, `curl `, or `eval(` inline | Refer to MCP tools (`get_project_summary`) and UI settings instead of CLI flags. |
| `EXTERNAL_LINK_RULE` | Bare `www.example.com`, `http://` link, non-allowlisted domain, or `mailto:` | Upgrade to `https://`, link only allowlisted domains, or cite the source name as plain text. |
| `INVISIBLE_CHAR_INJECTION` | Smart-paste left a zero-width space (`U+200B`) or mid-file BOM (`U+FEFF`) | Strip non-printing Unicode characters and re-save as clean UTF-8. |

---

## Related Pages

- [Skills Overview](README.md)
- [Authoring `SKILL.md`](authoring-skill-md.md)
- [Sealed Releases and CI](sealed-releases-and-ci.md)
- [Do's and Don'ts](dos-and-donts.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
