[Home](../../README.md) / Security / Built-in Browser Settings

# Built-in Browser Settings

| Field | Value |
|---|---|
| Audience | Desktop users, plugin authors, security auditors, AI agents |
| Source Crates | `ensemble-tauri` (`commands/theme.rs`, `commands/browser.rs`) |
| UI Location | `Settings > Browser` (`src/screens/SettingsScreen.tsx`) |
| Applies To | Ensemble Desktop v1.3.0+ (built-in AO3 browser and plugin browser sessions) |

Ensemble lets users configure default privacy, scripting, and media safeguards for both the built-in AO3 browser session and per-plugin browser sessions. Preferences are stored in `ui_preferences.json` so legacy `ensemble-theme::AppSettings` deserialization stays compatible.

---

## Configuration Schema (`ui_preferences.json`)

| Key | Type | Default | Valid Range | Purpose |
|---|---|---|---|---|
| `browserDisableJavascript` | `boolean` | `false` | `true` / `false` | Disables JavaScript in newly opened browser sessions via `WebviewBuilder::disable_javascript()`. |
| `browserSendDoNotTrack` | `boolean` | `true` | `true` / `false` | Sends `DNT: 1` on plugin preflight HTTP requests and sets `navigator.doNotTrack` / `window.doNotTrack` to `'1'` across frames. |
| `browserDisableGifRender` | `boolean` | `false` | `true` / `false` | Blocks `.gif` rendering in DOM/CSS (when JS is active) and cancels `.gif` / `data:image/gif` downloads in Rust. |
| `browserRejectOversizedImages` | `boolean` | `true` | `true` / `false` | Rejects downloaded image files exceeding `browserMaxImageDownloadMb` and cancels oversized image fetches/renders. |
| `browserMaxImageDownloadMb` | `integer` | `5` | `1` to `100` MB | Maximum allowed image download size. Out-of-range values are normalized (`0` resets to `5`; values above `100` clamp to `100`). |

---

## Enforcement Layers

1. **JavaScript Execution (`WebviewBuilder::disable_javascript()`):**
   - Built-in AO3 sessions initialize `javascript_enabled = !browserDisableJavascript`.
   - Plugin browser sessions initialize `javascript_enabled = false` whenever `browserDisableJavascript` is `true`, otherwise using the plugin's requested `js_opt` (default `false`).
   - Users can still toggle per-session controls from the browser chrome toolbar, which recreates the child content WebView with the updated flags.
2. **Do Not Track (`DNT: 1`):**
   - Plugin preflight checks (`preflight_plugin_no_redirect`) attach the `DNT: 1` header when `send_do_not_track` is enabled.
   - All browser sessions with `send_do_not_track` enabled inject `DNT_INIT_SCRIPT` across frames so `navigator.doNotTrack` and `window.doNotTrack` return `'1'`.
3. **GIF Render & Download Blocking:**
   - **Native Rust `on_download` guard:** Runs for both built-in and plugin sessions, even when JavaScript is disabled. Rejects targets matching `.gif` extensions or `data:image/gif` URLs (`is_gif_download_target`) and records a blocked notice on the session.
   - **Media guard script (when JavaScript is enabled):** Injects a stylesheet hiding `img[src*=".gif" i]` / `picture source[type="image/gif" i]`, strips matching `src`, `srcset`, and inline `background-image` URLs via `MutationObserver`, and marks blocked elements with `data-ensemble-gif-blocked="true"`.
4. **Oversized Image Download Rejection:**
   - **Native Rust `on_download` guard:** Recognizes image extensions (`.gif`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.avif`, `.bmp`, `.ico`, `.svg`, `.tif`, `.tiff`, `.jfif`) and `data:image/` URLs (`is_image_download_target`). Once a download finishes, if `file_len > browserMaxImageDownloadMb * 1024 * 1024`, the file is deleted immediately and a blocked event is recorded.
   - **Media guard script (when JavaScript is enabled):** Monitors `PerformanceObserver` resource entries for `initiatorType === 'img'` and wraps `window.fetch` responses with `content-type: image/*` and `content-length` exceeding `MAX_BYTES`, stripping oversized image sources (`data-ensemble-image-blocked="true"`).

---

## WebView Boundary Notes

- Tauri v2's cross-platform WebView API (`wry` on WebKitGTK / WebView2 / WKWebView) does not expose a native per-MIME network interceptor for subresource `<img>` requests when JavaScript is disabled.
- Because of that platform boundary:
  - **When JavaScript is disabled:** Native Rust `on_download` still enforces `.gif` and oversized image download caps, and scripts cannot run on the page.
  - **When JavaScript is enabled:** Both the DOM/`PerformanceObserver`/`fetch` media guard and the native Rust `on_download` guard run together.
- Defaults apply when opening new sessions; open sessions keep their active settings until toggled or reopened.

---

## Clearing Browsing Data (`browser_clear_browsing_data`)

Users can clear browser cache, cookies, or both from **Settings > Browser > Browsing Data (Cache & Cookies)**.

- **Isolated scope:** Targets only open built-in AO3 and plugin browser child webviews (`label != "main"`), never the main Ensemble editor webview or saved `.ao3proj`/`.eff` projects.
- **Cache (`clearCache: true`):** Clears `window.caches`, `sessionStorage`, and `localStorage` on open browser views, drains pending AO3 webview download state, and deletes `ensemble_ao3_dl_*` temp files.
- **Cookies (`clearCookies: true`):** Deletes cookies via `wv.cookies()` / `wv.delete_cookie(...)` (falling back to `clear_all_browsing_data()` when both flags are enabled or `cookies()` is unavailable) and calls `Ao3Session::logout()`.
