# Direct AO3 Upload (Beta) & Isolated Cookie Vault

Ensemble includes an opt-in Beta integration powered by the dedicated `#![forbid(unsafe_code)]` Rust crate `crates/ensemble-to-ao3` that lets authors upload chapters directly to an **existing** Archive of Our Own (AO3) work without manual copy-paste.

## Enabling the Beta Flag

Direct upload is off by default. Turn it on in **Settings > Flags**:

- **Label:** `Allow Upload of Fanworks to Archive of Our Own Directly (Beta)`
- **Scope:** Enables direct AO3 communication, unlocks the **Settings > AO3 Direct Upload** tab, adds **Upload to AO3 (Beta)...** to the Editor copy/export menu, and unlocks editing the **AO3 Work URL** field inside **Project Description / Properties**.
- **Limitation:** Direct upload does **not** create new fanworks from scratch. The project must link to an existing `https://archiveofourown.org/works/<id>` URL.

## Isolated Encrypted Cookie Vault

The `ensemble-to-ao3` crate manages its own session storage completely separate from the legacy import cookie helper and from MizProject Account sessions:

- **Directory:** `<AppConfig>/ao3_direct_upload/`
- **Per-install key:** `vault.key` (32 random bytes from `OsRng`, written with owner-only file permissions `0600` on Unix / protected DACL on Windows).
- **Encrypted cookies:** `cookies.vault` (AES-256-CBC + HMAC-SHA256 with 600,000 PBKDF2-SHA256 iterations via `ensemble_core::AesCipher::encrypt_envelope`).
- **Non-secret status cache:** `auth_meta.json` (plus an in-memory `AppState` status cache) stores only non-secret auth metadata (`authenticated`, `username`, `pseuds`, `cookieCount`, boolean flags, and timestamps) with zero cookie values or cookie names. Opening Settings reads cached metadata immediately without triggering vault decryption.
- **Non-blocking background crypto:** Every vault encrypt, decrypt, and secure-wipe operation runs on a Tokio `spawn_blocking` worker thread while emitting live `"ao3-upload-stage"` events (`decrypting`, `encrypting`, `verifying`, `inspecting`, `uploading`, `idle`) so the desktop UI stays responsive and displays a Material 3 Expressive loading indicator during active decryption.
- **Domain lock:** Only cookies scoped to `archiveofourown.org` (or `.archiveofourown.org`) are accepted or sent.
- **No secret exposure:** Raw cookie values are never returned to the frontend or written to logs.
- **One-click wipe:** Clicking **Clear Auth & Cookies** overwrites and removes `cookies.vault`, `vault.key`, and `auth_meta.json` while also deleting AO3 cookies from the built-in browser webview.

## Default Upload Modes

Configure your default behavior in **Settings > AO3 Direct Upload**:

1. **Save as Draft (Default):** Uses AO3's native `save_button=Save Draft` submit action on `/works/<id>/chapters/new`.
2. **Ask Before Every Upload:** Offers both **Save as Draft on AO3** and **Publish to AO3** buttons in the upload review modal.
3. **Always Publish Immediately:** Posts new chapters immediately with `post_without_preview_button=Post` after all safety checks pass.

> Note: AO3 does not expose a Save Draft button when editing an already-posted chapter (`/chapters/<id>/edit`). Updating an existing posted chapter always submits `_method=patch` with `update_button=Update` and shows an explicit caution notice first.

## Pre-Flight Safety Checks

Before any `POST` or `PATCH` executes, `verify_upload_safety` fetches the live work, `/navigate` chapter index, and `/edit` chapter list and blocks uploads on any mismatch:

- **Existing HTTPS AO3 URL:** Rejects `http://`, foreign hosts, `/works/new`, userinfo, and custom ports.
- **Author Identity Match:** Signed-in AO3 user must appear on the work's byline with edit controls, and a non-Anonymous local project author must match a remote author username or pseud.
- **Exact Work Title & Fandom Match:** Normalized local title must exactly match the remote AO3 work title, and fandoms must overlap when both sides define them.
- **Chapter Structure Conflict Protection:** Blocks immediately if unposted remote drafts exist, if AO3 has more chapters than the local project, or if any shared chapter position or title differs, showing a per-chapter conflict table.
- **Bound Verification Token:** Execution requires a SHA-256 `verification_token` bound to the exact staged inspection and chapter HTML hash.

## Cloudflare vs. AO3 Error Classification

Live AO3 responses normally include `server: cloudflare` and `cf-ray` headers. `classify_http_response` never treats those headers alone as a failure. Instead it distinguishes:

- `cloudflare_challenge`: `cf-mitigated: challenge`, Turnstile, or JS challenge interstitials. Shown as a distinct warning asking you to finish the browser check in the built-in AO3 Sign-In Browser and re-capture your session.
- `cloudflare_blocked`: Error 1020, WAF block pages, or HTTP 403 blocks.
- `rate_limited`: HTTP 429 or AO3 "Retry later" notices (with `Retry-After` guidance when provided).
- `ao3_maintenance`: HTTP 503 or upstream downtime notices.
- `session_expired`: Redirects to `/users/login` or `Lost Cookie Home`.
