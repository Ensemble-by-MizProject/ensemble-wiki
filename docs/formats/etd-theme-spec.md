# Ensemble Theme Design (`.etd`) Specification

`.etd` is Ensemble's declarative theme package format implemented in `crates/ensemble-theme/src/etd.rs`. It allows authors and designers to customize colors, typography, spacing, button press/hover responses, right-click context menus, and titlebar layout (including Apple/macOS-style left traffic-light window controls) without executing arbitrary JavaScript or component code.

> **Security Principle:** `.etd` archives are pure data. `theme.ts` is parsed statically in Rust and is **never** passed to `eval()`, a JavaScript engine, or a React runtime.

---

## 1. Container Format & Hard Bounds

Every `.etd` file consists of a **12-byte magic header** followed immediately by a standard **PKZIP** payload:

| Property | Value |
| --- | --- |
| File extension | `.etd` |
| Magic header (12 bytes) | `ETD\x01ADACHI\r\n` |
| `mimetype` ZIP entry (stored uncompressed) | `application/vnd.ensemble.adachirei+etd` |
| Max compressed file size | `4 MB` (`4 * 1024 * 1024` bytes) |
| Max total decompressed size | `8 MB` (`8 * 1024 * 1024` bytes) |
| Max single entry size | `512 KB` (`512 * 1024` bytes) |
| Max archive entries | `32` |
| Max decompression ratio | `100x` (enforced once total output exceeds `256 KB`) |

### Container Security Guards
- Rejects missing or mismatched 12-byte magic header.
- Rejects missing or mismatched `mimetype` entry.
- Rejects any ZIP entry containing `..`, `.`, empty path segments, backslashes (`\`), absolute paths (`/`), drive prefixes (`C:`), control characters, or NUL bytes.
- Rejects Unix symbolic links (`(unix_mode & 0o170000) == 0o120000`).
- Local file import and starter export are gated through `ApprovedPathStore` in `crates/ensemble-tauri/src/path_guard.rs` (only paths chosen via native file dialogs or inside the app config `themes/` directory are accepted).

### Standard Archive Layout

```text
my-theme.etd
├── [12-byte magic header]
└── [PKZIP payload]
    ├── mimetype             # Uncompressed ASCII: application/vnd.ensemble.adachirei+etd
    ├── theme.xml            # Required manifest and chrome properties
    ├── theme.ts             # Optional declarative token & chrome config (static AST subset)
    └── styles/theme.css     # Optional sanitized stylesheet layer
```

---

## 2. `theme.xml` Manifest Schema

Parsed with `quick-xml`. The root element must be `<ensembletheme version="1.0" format="etd">`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ensembletheme version="1.0" format="etd">
  <metadata>
    <id>my-cupertino-theme</id>
    <name>My Cupertino Theme</name>
    <version>1.0.0</version>
    <author>Author Name</author>
    <description>Short description of visual and chrome adjustments.</description>
    <baseMode>reversi</baseMode>
    <license>MIT</license>
  </metadata>
  <chrome>
    <windowControls style="macos" position="left" order="close,minimize,maximize" />
    <titlebar heightPx="38" titleAlign="center" density="compact" />
    <contextMenu style="macos-glass" animation="pop" radiusPx="12" blurPx="16" />
    <buttons response="spring" pressScale="0.96" hoverLiftPx="1" radiusPx="10" />
    <spacing density="comfortable" baseUnitPx="4" panelGapPx="12" sidebarWidthPx="244" />
    <typography uiFont="Plus Jakarta Sans, sans-serif" proseFont="Literata, serif" monoFont="IBM Plex Mono, monospace" />
  </chrome>
  <files>
    <script src="theme.ts" />
    <stylesheet src="styles/theme.css" />
  </files>
</ensembletheme>
```

### Metadata Rules
| Element | Rule |
| --- | --- |
| `<id>` | Required. Lowercase slug matching `^[a-z0-9][a-z0-9_-]{1,63}$`. |
| `<name>` | Required. Non-empty display name. |
| `<version>` | Defaults to `1.0.0`. |
| `<author>` | Defaults to `Unknown`. |
| `<description>` | Optional summary. |
| `<baseMode>` | `reversi` (default), `paper-light`, or `darker` (aliases: `dark`, `light`, `oled`). |
| `<license>` | Defaults to `MIT`. |

### Chrome Properties & Clamped Ranges
| Element | Attribute | Allowed Values / Range | Default |
| --- | --- | --- | --- |
| `<windowControls>` | `style` | `default` (`windows`/`material`), `macos` (`apple`/`cupertino`), `minimal` | `default` |
| `<windowControls>` | `position` | `right`, `left` | `right` |
| `<windowControls>` | `order` | Comma-separated subset of `close`, `minimize`, `maximize` | `minimize,maximize,close` |
| `<titlebar>` | `heightPx` | `32` to `52` | `40` |
| `<titlebar>` | `titleAlign` | `left`, `center` | `center` |
| `<titlebar>` | `density` | `compact`, `comfortable`, `spacious` | `comfortable` |
| `<contextMenu>` | `style` | `default` (`material-expressive`), `macos-glass` (`apple-glass`/`glass`), `compact`, `tonal`, `sharp` | `default` |
| `<contextMenu>` | `animation` | `default`, `pop`, `slide`, `none` | `default` |
| `<contextMenu>` | `radiusPx` | `4` to `24` | `12` |
| `<contextMenu>` | `blurPx` | `0` to `28` | `0` |
| `<buttons>` | `response` | `default`, `spring`, `snappy`, `subtle`, `flat` | `default` |
| `<buttons>` | `pressScale` | `0.92` to `1.0` | `0.97` |
| `<buttons>` | `hoverLiftPx` | `0.0` to `3.0` | `0.0` |
| `<buttons>` | `radiusPx` | `0` to `999` | `10` |
| `<spacing>` | `density` | `compact`, `comfortable`, `spacious` | `comfortable` |
| `<spacing>` | `baseUnitPx` | `3` to `8` | `4` |
| `<spacing>` | `panelGapPx` | `4` to `28` | `12` |
| `<spacing>` | `sidebarWidthPx` | `180` to `340` | `240` |
| `<typography>` | `uiFont`, `proseFont`, `monoFont` | Safe font list matching `^[A-Za-z0-9 ,\-"'_]{1,120}$` (no `;` or `{`) | Built-in defaults |

---

## 3. Declarative `theme.ts` Specification (Static Only)

`theme.ts` uses TypeScript authoring ergonomics (comments, `import type`, unquoted keys, single quotes, trailing commas, `as const`, `satisfies ...`), **but is parsed strictly as data in Rust**. Values in `theme.ts` override defaults from `theme.xml`.

### Accepted Export Shapes
- `export default defineTheme({ ... });`
- `export default { ... };`
- `export const theme = defineTheme({ ... });`
- `export const theme = { ... };`

### Allowed Top-Level Keys
Only these 9 sections are accepted; any other top-level key causes a blocking `TS_UNKNOWN_KEY` error:
`tokens`, `chrome`, `spacing`, `radius`, `motion`, `titlebar`, `contextMenu`, `buttons`, `typography`.

### Allowed `tokens` Keys & CSS Variables
| Token Key | CSS Custom Property | Validation |
| --- | --- | --- |
| `surfaceBase` | `--color-surface-base` | Hex (`#RGB`/`#RGBA`/`#RRGGBB`/`#RRGGBBAA`) or `rgb()`/`rgba()` |
| `surfaceContainer` | `--color-surface-container` | Color |
| `surfaceContainerHigh` | `--color-surface-container-high` | Color |
| `surfaceElevated` | `--color-surface-elevated` | Color |
| `textPrimary` | `--color-text-primary` | Color |
| `textSecondary` | `--color-text-secondary` | Color |
| `accentPrimary` | `--color-accent-primary` | Color |
| `accentPrimaryHover` | `--color-accent-primary-hover` | Color |
| `accentOnPrimary` | `--color-accent-on-primary` | Color |
| `accentText` | `--color-accent-text` | Color |
| `accentTonalBg` | `--color-accent-tonal-bg` | Color |
| `accentOnTonal` | `--color-accent-on-tonal` | Color |
| `borderSubtle` | `--color-border-subtle` | Color |
| `borderOutline` | `--color-border-outline` | Color |
| `focusRing` | `--color-focus-ring` | Color |
| `statusSuccess` | `--color-status-success` | Color |
| `statusWarning` | `--color-status-warning` | Color |
| `statusDanger` | `--color-status-danger` | Color |
| `elevationOverlay` | `--elevation-overlay` | `none` or strict box-shadow syntax |

### Blocked Constructs in `theme.ts`
Any occurrence produces a blocking error and prevents installation:
- **Imports & code execution:** runtime `import `, `import(`, `require(`, `function `, `=>`, `class `, `new `, `eval(`, `Function(`, `setTimeout`, `setInterval`, `${` interpolation, and any function call other than the single top-level `defineTheme(`.
- **Network & IPC:** `fetch(`, `XMLHttpRequest`, `WebSocket`, `invoke(`, `__TAURI__`.
- **Globals & DOM:** word-boundary `window`, `document`, `globalThis`, `dangerouslySetInnerHTML`, `innerHTML`. (Identifier keys such as `windowControlsStyle` and `windowControlsPosition` are allowed.)
- **UI Components & Hooks:** `React`, `createElement`, `useState`, `useEffect`, `useRef`, `useMemo`, `useCallback`, `onClick`, `onChange`, `onKeyDown`, `onMouse`, and JSX tags (`<Tag ...>`).
- **Trailing statements:** anything outside the single declarative export.

---

## 4. `styles/theme.css` Sanitizer

The optional stylesheet is checked before installation and injected strictly via `styleEl.textContent` inside `<style id="ensemble-etd-theme-css">`.

### Blocked CSS Constructs
- `@import`, `@font-face`
- `url(`, `image-set(`
- `expression(`, `-moz-binding`, `behavior:`
- `javascript:`, `vbscript:`, `data:`
- `<script`, `</style`
- `content: attr(`

### Protected Security & Approval Selectors
Rules referencing any of these selectors are blocked (`CSS_PROTECTED_MODAL`) so a theme can never hide, obscure, or spoof safety prompts:
- `[role="alertdialog"]` / `[role='alertdialog']`
- `.security-review`
- `.mcp-approval`
- `.insecure-http-warning`
- `.plugin-security`
- `.skill-security`
- `[data-protected-modal]`

Ensemble's `ModalDialog` sets `role="alertdialog"` and `data-protected-modal="true"` on all plugin/skill security review, MCP approval/warning, insecure HTTP warning, and `.etd` inspection dialogs.

---

## 5. WCAG 2.2 AA Contrast Checks

During inspection, Ensemble calculates contrast ratios against the selected `baseMode` for:
- `textPrimary` on `surfaceBase`
- `textSecondary` on `surfaceContainer`
- `accentText` on `surfaceContainer`
- `accentOnPrimary` on `accentPrimary`

Pairs below `4.5:1` produce non-blocking warnings inside the `.etd` inspection modal and theme summary card so authors can spot legibility problems before installing.

---

## 6. Runtime Hooks & Tauri IPC

When enabled via **Settings > Flags > User-Generated Themes for Ensemble (.etd, Beta)**, `src/lib/etdTheme.ts` applies:
- Overridden CSS custom properties (`--color-*`, `--titlebar-height`, `--sidebar-width`, `--etd-btn-*`, `--etd-ctx-*`, `--etd-panel-gap`, `--font-*`).
- Root attributes on `document.documentElement`: `data-etd-active`, `data-etd-win-controls`, `data-etd-win-controls-pos`, `data-etd-title-align`, `data-etd-btn-response`, `data-etd-ctx-menu`, `data-etd-ctx-anim`, `data-etd-density`.
- Sanitized stylesheet inside `<style id="ensemble-etd-theme-css">`.

All `.etd` animations collapse cleanly under `@media (prefers-reduced-motion: reduce)`.

### Registered Tauri Commands
| Command | Purpose |
| --- | --- |
| `pick_etd_theme_file` | Opens native `.etd` picker and registers the path in `ApprovedPathStore`. |
| `inspect_etd_theme` | Validates header, MIME, XML, TS, CSS, and WCAG contrast without installing. |
| `install_etd_theme` | Re-validates and writes the archive privately to `<app_config_dir>/themes/<id>.etd`. |
| `list_etd_themes` | Lists valid installed `.etd` theme summaries. |
| `apply_etd_theme` | Activates an installed `.etd` theme (or clears to built-in when `null`). |
| `remove_etd_theme` | Deletes an installed `.etd` file and clears active state if selected. |
| `export_starter_etd_theme` | Exports the built-in Cupertino starter `.etd` template via native save dialog. |

---

## 7. Do's & Don'ts

### Do
- Keep every color pairing at or above `4.5:1` contrast (use `#f07a7a`-class tints for dark-mode accent text instead of raw `#990000`).
- Use `defineTheme({ ... })` with only allowed sections and token keys.
- Test both focused and unfocused window states if you configure `windowControls style="macos"`.
- Respect `prefers-reduced-motion` when tuning button response or context menu animation.

### Don't
- Do not include runtime functions, React components, JSX, hooks, `fetch()`, `window`, `document`, or `invoke()` in `theme.ts`.
- Do not use `@import`, `url()`, `data:`, or external font loading in `styles/theme.css`.
- Do not target security, approval, or `alertdialog` modal selectors in CSS.
- Do not ship symlinks or path-traversal entries inside the `.etd` archive.
