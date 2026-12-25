[Home](../../README.md) / Formats / AO3 HTML and Work Skin

# AO3 HTML and Work Skin Specification

| Field | Value |
|---|---|
| Audience | Authors, Work Skin designers, AI agents, frontend/editor developers |
| Source Crates | `ensemble-html` (`whitelist.rs`, `sanitizer.rs`, `linter.rs`, `formatter.rs`) |
| Applies To | Chapter HTML, Rich Text export, Raw HTML editor, Work Skin CSS (`stylesheet/workskin.css`) |

Ensemble enforces Archive of Our Own (AO3) HTML compatibility locally before authors paste or post chapters, preventing silent stripping, broken layout, or XSS payloads.

---

## Exact Allowed HTML Tags (64)

From `ALLOWED_TAGS` in `crates/ensemble-html/src/whitelist.rs`:

| Category | Count | Tags |
|---|---|---|
| Structural & Grouping | 11 | `center`, `details`, `div`, `figcaption`, `figure`, `hr`, `p`, `pre`, `summary`, `table`, `title` |
| Headings | 6 | `h1`, `h2`, `h3`, `h4`, `h5`, `h6` |
| Lists & Definitions | 6 | `dd`, `dl`, `dt`, `li`, `ol`, `ul` |
| Table Parts | 9 | `caption`, `col`, `colgroup`, `tbody`, `td`, `tfoot`, `th`, `thead`, `tr` |
| Quotes & Citations | 4 | `address`, `blockquote`, `cite`, `q` |
| Inline Formatting & Semantics | 24 | `a`, `abbr`, `acronym`, `b`, `big`, `br`, `code`, `del`, `dfn`, `em`, `i`, `ins`, `kbd`, `s`, `samp`, `small`, `span`, `strike`, `strong`, `sub`, `sup`, `tt`, `u`, `var` |
| Media | 1 | `img` |
| Ruby (CJK Annotations) | 3 | `rp`, `rt`, `ruby` |

Verify total: `11 + 6 + 6 + 9 + 4 + 24 + 1 + 3 = 64` exact tags.

Note: Although `center`, `big`, `acronym`, `tt`, and `strike` are retained in the AO3 whitelist for compatibility, modern semantic tags are preferred.

### Exact Allowed Attributes (10)

```text
align, alt, axis, class, height, href, name, src, title, width
```

Any other attribute (including `style`, `dir`, `id`, `onclick`, `onerror`, `data-*`) is stripped by `Ao3HtmlSanitizer`.

### Tag Normalizations (3)

| Input Tag | Normalized Output |
|---|---|
| `<b>` | `<strong>` |
| `<i>` | `<em>` |
| `<strike>` | `<s>` |

### Void Tags (6)

`Ao3TagWhitelist::is_void_tag` treats these 6 tags as self-closing (`<tag />`):

```text
br, hr, img, col, input, wbr
```

Note: `input` and `wbr` are recognized as void tags for parser safety, though neither is in `ALLOWED_TAGS` (so they are stripped during sanitization).

---

## `Ao3HtmlSanitizer` Rules and URL Safety

`Ao3HtmlSanitizer::sanitize_detailed(html)` executes in this order:

1. **Quote unescaping:** Normalizes double-escaped `&amp;quot;`/`&quot;` and `&amp;apos;`/`&apos;`/`&#39;` entities.
2. **HTML comment removal:** Strips all `<!-- ... -->` comments.
3. **Dangerous element stripping:** Completely removes `script`, `style`, `iframe`, `object`, `embed`, and `noscript` tags **including their inner content**.
4. **Tag & attribute filtering:**
   - Normalizes `b`/`i`/`strike` to `strong`/`em`/`s`.
   - Drops any tag not in `ALLOWED_TAGS`.
   - Auto-closes mismatched or unclosed open tags.
   - Drops any attribute not in `ALLOWED_ATTRIBUTES`.
   - Preserves valid HTML entities when escaping raw text (`&`, `<`, `>`).
   - Emits `<p></p>` when output would be empty.
5. **Post-pass defense:** Re-strips any residual `<script>`/`<style>` tags or `style=` attributes.

### URL Scheme Validation (`is_safe_ao3_url`)

Before checking schemes, the sanitizer decodes basic HTML entities (`#x..`, `#..`, `&colon;`, `&tab;`, `&newline;`, `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&nbsp;`) and strips all ASCII control characters and ASCII whitespace. This stops obfuscated payloads like `java&#x09;script:` or `\0javascript:`.

| Attribute | Allowed Values | Blocked Values |
|---|---|---|
| `src` | Strict `https://` URLs only | Empty, `http://`, `data:`, `javascript:`, relative paths |
| `href` | Empty string, `#fragment`, `http://`, `https://`, `mailto:`, or scheme-less relative path (no `:` before first `/`, `?`, or `#`) | Protocol-relative (`//`, `\\`, `/\`, `\/`), `javascript:`, `vbscript:`, `data:`, `file:`, etc. |

---

## HTML Linter (`HtmlLinter::lint_html`)

`HtmlLinter` reports `CodeDiagnosticIssue { start_pos, length, message, is_error }` for the Raw HTML editor:

| Rule | Severity | Condition |
|---|---|---|
| Inline `style=` attribute | Warning | Matches `\bstyle\s*=...`; instructs author to use Work Skin CSS classes instead. |
| Disallowed HTML tag | Error | Any tag name not in `ALLOWED_TAGS`. |
| Mismatched / unclosed XML syntax | Error | Parsed via `quick_xml::Reader` with `check_end_names = true` on `<root>...</root>`; reports approximate line number. |

---

## CSS Linter and Validator (`CssLinter`)

### `CssLinter::lint_css(css, project)`

1. **Comment and string masking:** `build_css_selector_masked` replaces comment contents, quoted strings, and `{ ... }` declaration bodies with spaces (preserving `\n` offsets) so class names inside strings or values are never misread as selectors.
2. **Duplicate selector normalization:** `normalize_css_selector` collapses whitespace, normalizes `,` (no space before, single space after), and normalizes combinators `>`, `+`, `~` (single space on both sides) outside `(...)` and `[...]`. `@`-rules are excluded from top-level duplicate detection. Duplicate normalized selectors emit a **Warning**.
3. **Unclosed comment check:** Missing `*/` emits an **Error**.
4. **Brace balance check:** Unexpected `}` or unclosed `{` emits an **Error**.
5. **Cross-chapter orphaned class detection:** When `project` is supplied, scans `class="..."` across all chapters and records `orphaned_warnings` for any class used in chapter HTML but missing from `workskin.css`.

### `CssLinter::validate_css(css)` (Hard Save/Syntax Check)

Returns `Result<(), Vec<String>>` reporting line numbers for:
- Unclosed `/*` comments.
- Unclosed string literals (`"` or `'`, including newlines inside quotes).
- Unexpected `}` or unclosed `{`.
- Malformed declarations inside `{ ... }` missing `:` (excluding `@`-rules) or starting with `:`.

---

## Formatter, Tag Breadcrumbs, and Autoblocks (`HtmlFormatter`)

### `format_html_source(raw_html)`

- Normalizes CRLF/CR to LF.
- Inserts blank lines (`\n\n`) between `</p><p>`, block-level siblings (`div`, `blockquote`, `h1`-`h6`, `ul`, `ol`, `dl`, `pre`, `table`, `center`, `details`, `figure`, `p`), and around `<hr />`.
- Indents `<li>` elements by 2 spaces inside `<ul>`/`<ol>`.
- Loops up to 8 passes to expand nested container boundaries (`<div><blockquote><p>`).
- Collapses 3+ consecutive newlines down to `\n\n`.

### `try_expand_autoblock(abbr)`

Matches `^([a-zA-Z0-9]+)(?:#([a-zA-Z0-9_-]+))?(?:\.([a-zA-Z0-9_.-]+))?$`:
- Void tags expand to `<tag class="..." />`.
- Non-void tags expand to `<tag class="...">\n\n</tag>`.
- Note: Any `#id` portion is matched by the regex but intentionally omitted from output because AO3 strips `id=` attributes from chapter HTML.

### `wrap_or_insert_tag(selected, tag, default_class, default_inner)`

Special templates exist for `hr`/`br` (`<tag />`), `details` (includes `<summary>Spoiler / Author Note</summary>`), `ruby` (`<ruby>Base<rt>annotation</rt></ruby>`), `div`, `blockquote`, and `a` (`<a href="#">...</a>`).

### `Ao3HtmlExporter::wrap_inline(text, style)`

Wraps escaped text in strict inside-out order: `code` -> `sup` -> `sub` -> `s` -> `u` -> `em` -> `strong` -> `a` -> `span.class`.

---

## Common Errors and Recovery

| Diagnostic | Cause | Recovery |
|---|---|---|
| `Inline style= attributes are disallowed by AO3` | Pasted inline styles from Google Docs/Word | Move styling rules into `workskin.css` scoped under `#workskin .my-class` and apply `class="my-class"`. |
| `<img>` loses `src` after sanitize | Image uses `http://`, `data:`, or local path | Host the image on an HTTPS server and update `src="https://..."`. |
| `Duplicate selector` warning on differently spaced rules | e.g., `#workskin p>em` and `#workskin p > em` | Merge declarations into a single `#workskin p > em { ... }` block. |
| `Class '.foo' is used in: Chapter 1` | Missing Work Skin rule for chapter HTML class | Define `#workskin .foo { ... }` in Work Skin CSS or remove the unused class name. |

---

## Related Pages

- [`.ao3proj` and `.eff` Archive Specification](ao3proj-and-eff-spec.md)
- [Skills Overview](../skills/README.md)
- [MCP Server Reference](../mcp/README.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
