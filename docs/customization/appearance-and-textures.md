[Home](../../README.md) / Customization / Appearance and Textures

# Built-In Appearance Customization, Textures, and Live Preview

| Field | Value |
| --- | --- |
| Audience | Writers, contributors, UI designers, AI coding agents |
| Source Crates | `crates/ensemble-theme`, `crates/ensemble-tauri/src/commands/theme.rs`, `src/components/settings/AppearanceCustomizerCard.tsx`, `src/lib/themeDom.ts` |
| Applies To | Ensemble Desktop v1.3.0+ |

Ensemble replaces the retired `.etd` external theme package format with built-in, zero-code **color, surface tint, texture, corner, density, and button feel customization** paired with an **interactive live preview** inside **Settings > Appearance & Theme**.

All customization stays strictly inside Ensemble's verified Editorial Material 3 token pipeline. No external scripts, CSS files, or archive imports are executed or loaded.

## Why `.etd` Was Retired

External `.etd` theme archives required authors to author XML manifests, declarative `theme.ts` stubs, and sanitized CSS files just to adjust studio colors or spacing. Built-in customization gives writers immediate visual control with automatic WCAG 2.2 AA contrast protection and zero packaging overhead.

- `crates/ensemble-theme/src/etd.rs`, `src/lib/etdTheme.ts`, `src/components/settings/EtdThemeManagerCard.tsx`, and the `flag_user_generated_themes` experimental flag have been removed.
- Existing `settings.json` files containing legacy `flag_user_generated_themes` or `active_etd_theme_id` keys continue to deserialize cleanly because serde ignores unknown fields.

## Customization Settings Schema (`AppSettings`)

| JSON Key (`camelCase`) | Rust Field (`snake_case`) | Default | Allowed Values |
| --- | --- | --- | --- |
| `customAccentHex` | `custom_accent_hex` | `null` | `null` (editorial crimson) or valid 6-digit `#RRGGBB` |
| `customSurfaceTint` | `custom_surface_tint` | `"neutral"` | `"neutral"`, `"warm-paper"`, `"slate-ink"`, `"sage-mist"`, `"midnight-plum"` |
| `uiTexture` | `ui_texture` | `"none"` | `"none"`, `"paper-grain"`, `"linen-weave"`, `"soft-matte"` |
| `uiCornerStyle` | `ui_corner_style` | `"editorial"` | `"sharp"`, `"editorial"`, `"rounded"` |
| `uiDensity` | `ui_density` | `"comfortable"` | `"compact"`, `"comfortable"`, `"spacious"` |
| `uiButtonFeel` | `ui_button_feel` | `"standard"` | `"flat"`, `"standard"`, `"tactile"` |

Every field is normalized server-side in `crates/ensemble-tauri/src/commands/theme.rs` before saving to `<AppConfig>/settings.json`. Invalid enum values fall back safely to their defaults.

## DOM Attributes Applied by `themeDom.ts`

`applyDocumentTheme` sets semantic `data-*` attributes on `document.documentElement` so CSS custom properties react instantaneously across both `AO3 Reversi Dark` and `Paper Light`:

| Attribute | Values | CSS Effect |
| --- | --- | --- |
| `data-ui-texture` | `none`, `paper-grain`, `linen-weave`, `soft-matte` | Non-interactive SVG noise or CSS weave overlay (`opacity: 0.025` to `0.04`, `pointer-events: none`) |
| `data-ui-corners` | `sharp`, `editorial`, `rounded` | Scales `--radius-xs`, `--radius-sm`, `--radius-md`, `--radius-lg` |
| `data-ui-density` | `compact`, `comfortable`, `spacious` | Scales `--space-sm`, `--space-md`, `--space-lg` |
| `data-ui-btn-feel` | `flat`, `standard`, `tactile` | Adjusts hover/active press feedback under `@media (prefers-reduced-motion: no-preference)` |

## Interactive Live Preview and Contrast Guardrails

Inside **Settings > Appearance & Theme > Colors, Textures & UI Feel**, every tweak updates the embedded mini-studio preview immediately without mutating your real workspace until you select **Apply Changes**:

- **Live preview elements**: Mini titlebar pill, active chapter row, prose paragraph with inline CSS class badge, primary/tonal/outlined buttons, text input, context menu sample, switch control, and Saved/Warning/Error status badges.
- **Dark / Light toggle**: Preview your palette against both `AO3 Reversi Dark` and `Paper Light` before committing.
- **WCAG 2.2 AA contrast badges**: Real-time `Btn X.XX:1` and `Text X.XX:1` ratio chips compute luminance contrast against the previewed button fill and container surface.
- **Discard and Reset**: **Discard** reverts uncommitted draft controls; **Reset Customization** restores built-in Editorial Material 3 defaults.

## Surface Tint Palette Reference

| Tint | Dark Surface Base | Light Surface Base | Character |
| --- | --- | --- | --- |
| `neutral` | `#141213` | `#faf7f4` | Signature charcoal / warm editorial paper |
| `warm-paper` | `#1a1512` | `#f5eee4` | Soft cream and sepia drafting warmth |
| `slate-ink` | `#11161d` | `#eef3f8` | Cool blue-gray inkroom tones |
| `sage-mist` | `#111815` | `#eef5f0` | Muted green-gray calm canvas |
| `midnight-plum` | `#17121c` | `#f4eef8` | Subtle plum-tinted low-light mood |

## Related Pages

- [Architecture Overview](../getting-started/architecture-overview.md)
- [Threat Model and Security Boundaries](../security/threat-model-and-boundaries.md)
- [CLI Reference](../cli/README.md)
