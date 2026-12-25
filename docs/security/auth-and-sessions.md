# Authentication, RFC 7009 Revocation & Device Sessions

This document specifies how **Ensemble Desktop** (`crates/ensemble-account` + `crates/ensemble-tauri/src/commands/account.rs`) and **MizProject Web** (`mizproject-web`) issue, rotate, check, and revoke sessions across devices.

> **Offline-First Principle:** Drafting, `.ao3proj`/`.eff` archives, local plugins, local skills, and Lore Graphs work without signing in. MizProject Account is only required for attributed Marketplace comments and cross-device skill sync.

---

## 1. Short-Lived Tokens & Refresh Rotation

Ensemble Desktop authenticates using **OAuth 2.0 Authorization Code + PKCE (S256)** over a loopback redirect (`http://127.0.0.1:<port>/auth/callback`).

| Token / Session | Lifetime | Storage & Behavior |
| --- | --- | --- |
| Authorization code (`miz_ac_*`) | `60 seconds` | Single-use, SHA-256 hashed server-side. |
| Access token (`miz_at_*`) | `15 minutes` (`900s`) | Short-lived Bearer token, SHA-256 hashed server-side. |
| Refresh token (`miz_rt_*`) | `30 days` | Single-use rotating token grouped by `family_id`. |
| Better Auth web session | `7 days` max | Rolls hourly (`updateAge: 3600s`), `freshAge: 15m`, cookie cache `5m`. |

### Refresh Token Rotation & Reuse Detection
1. On every refresh call (`POST /api/v1/ensemble/auth/refresh`), the server marks the presented refresh token row as `rotated_at = NOW()` and inserts a new access/refresh pair sharing the same `family_id`.
2. If an already-rotated or already-revoked refresh token is ever replayed, the server immediately revokes **every row in that `family_id`** and returns `401`.
3. On the desktop client, `ensure_valid_session` proactively rotates access tokens with fewer than `60 seconds` remaining and atomically persists the rotated pair via `write_private_file` (`0600` on Unix).
4. Active session lookups update `last_seen_at` (best-effort) so device lists reflect recent activity.

---

## 2. RFC 7009 Token Revocation

### Endpoint Contract: `POST /api/v1/ensemble/auth/revoke`
- **Primary Content-Type (RFC 7009 Section 2.1):** `application/x-www-form-urlencoded` with `token` and optional `token_type_hint` (`refresh_token` or `access_token`).
- **Backward Compatibility:** Also accepts `application/json` (`{ token, token_type_hint }`) and `Authorization: Bearer <token>` fallback.
- **Response Headers:** `Cache-Control: no-store`, `Pragma: no-cache`, `X-Content-Type-Options: nosniff`.

| Condition | HTTP Status | Response Body |
| --- | --- | --- |
| Valid, already-revoked, or unknown token (RFC 7009 Section 2.2) | `200 OK` | `{ "revoked": true }` |
| Missing `token` | `400 Bad Request` | `{ "error": "invalid_request", "error_description": "..." }` |
| Invalid `token_type_hint` (RFC 7009 Section 2.2.1) | `400 Bad Request` | `{ "error": "unsupported_token_type", "error_description": "..." }` |
| Auth store unreachable or query failure | `503 Service Unavailable` (+ `Retry-After: 30`) | `{ "error": "temporarily_unavailable", "error_description": "..." }` |

When `token_type_hint` is supplied, the server queries that hash column first and falls back to the other column because RFC 7009 treats `token_type_hint` as advisory. Revoking a matched token revokes the entire `family_id`.

### Desktop Sign-Out Contract
1. `account_sign_out` sends `POST /api/v1/ensemble/auth/revoke` with form-encoded `token=<refresh_token>&token_type_hint=refresh_token`.
2. It inspects the HTTP response. Only `200 OK` sets `revocationConfirmed: true`.
3. **Local credentials are ALWAYS cleared unconditionally** (`clear_account_session`), even if the server returns `503`, `4xx`/`5xx`, times out, or is unreachable.
4. If revocation was not confirmed, Ensemble sets `revocationWarning` and displays it both as a toast and as a persistent `role="alert"` notice inside the Titlebar Account popover:
   > You are signed out on this device, but we could not confirm that your session ended on the server because MizProject Auth Service did not respond.

---

## 3. Sign Out of All Devices

### Endpoint Contract: `POST /api/v1/ensemble/auth/revoke-all`
- Accepts either an Ensemble Desktop **Bearer** access token or a **Better Auth** web session cookie.
- Marks every non-revoked desktop token row for `user_key` as `revoked_at = NOW()`.
- For Better Auth accounts (`auth:<userId>`), also attempts `DELETE FROM session WHERE "userId" = <userId>` to terminate web browser sessions.
- Returns `200 OK` `{ revoked: true, desktopSessionsRevoked, webSessionsRevoked }` with `Cache-Control: no-store`, `Pragma: no-cache`, or `503` with `Retry-After: 30` if revocation could not be confirmed.

On **Ensemble Desktop**, `account_sign_out_all_devices` performs this request, unconditionally wipes local credentials, and surfaces the same unconfirmed-revocation warning if the server did not return `200 OK`.

On **MizProject Web** (`/settings` > Synced Skills & Sessions), users can click **Sign Out of All Devices** (two-step confirmation), which calls `/api/v1/ensemble/auth/revoke-all`, `authClient.revokeSessions()`, and `authClient.signOut()`, displaying the warning if the server did not confirm.

---

## 4. Device Login Check & Session Management

### Endpoints
| Method & Path | Auth | Behavior |
| --- | --- | --- |
| `GET /api/v1/ensemble/me` | Bearer or Web Cookie | Verifies active session and returns `user`, `granted_scopes`, `skill_sync_mode`, `synced_skills_count`, and `session: { active, family_id, device_label, checked_at }`. |
| `GET /api/v1/ensemble/sessions` | Bearer or Web Cookie | Returns active device families with `familyId`, `deviceLabel`, `scope`, `createdAt`, `lastSeenAt`, `isCurrent`, and `current_family_id`. |
| `DELETE /api/v1/ensemble/sessions?family_id=<id>` | Bearer or Web Cookie | Revokes one specific device family and returns the remaining list. |
| `DELETE /api/v1/ensemble/sessions?all=true` | Bearer or Web Cookie | Revokes all desktop device families for the authenticated user. |

### Desktop Verification Flow (`account_check_device_session`)
- Runs on-demand via **Check Status** inside the Titlebar Account popover, on startup status checks, and every **5 minutes** while signed in and focused.
- Calls `ensure_valid_session` followed by `GET /api/v1/ensemble/me`.
- If `/me` returns `401`, performs **one** refresh rotation and retries `/me` once.
- If refresh or retry still returns `401` (`DeviceLoginCheckResult::RevokedRemotely`), clears local credentials immediately, emits `account-status-changed`, and shows:
  > This device was signed out remotely. Sign in again to reconnect.
- If the server is temporarily unreachable, preserves local state and reports `offlineWarning`.

### Desktop Tauri Commands
| Command | Purpose |
| --- | --- |
| `account_get_status` | Loads local session and refreshes sync state (clears local session on `401`). |
| `account_begin_oauth_sign_in` | Starts loopback PKCE S256 sign-in flow. |
| `account_sign_out` | RFC 7009 revoke + unconditional local credential wipe + confirmation status. |
| `account_sign_out_all_devices` | Revokes all sessions server-side + unconditional local wipe + confirmation status. |
| `account_list_device_sessions` | Lists active desktop sessions with `isCurrent` and `lastSeenAt`. |
| `account_revoke_device_session` | Revokes a single device family (clears local session if it matches current). |
| `account_check_device_session` | Checks remote validity of the current device session. |

---

## 5. Do's & Don'ts

### Do
- Always clear local credentials on sign-out regardless of server response.
- Treat `revocationConfirmed === false` as a user-visible warning state, never silent success.
- Persist rotated refresh tokens immediately after calling `/auth/refresh`.
- Use `application/x-www-form-urlencoded` when calling `/api/v1/ensemble/auth/revoke` from RFC 7009 clients.

### Don't
- Do not ignore HTTP status codes from revocation endpoints.
- Do not return `404` for unknown tokens on `/auth/revoke` (leaks token existence; violates RFC 7009 Section 2.2).
- Do not reuse a previously rotated refresh token; doing so revokes the entire session family.
- Do not commit or log raw `miz_at_*`, `miz_rt_*`, or `miz_ac_*` tokens.
