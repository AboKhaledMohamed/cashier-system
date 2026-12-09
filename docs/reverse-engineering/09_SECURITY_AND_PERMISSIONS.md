# 09 — Security and Permissions

## What the original does right

- `contextIsolation: true`, `nodeIntegration: false` in the renderer; only the whitelisted preload API is exposed.
- SQL injection: all queries use bound parameters (better-sqlite3 prepared statements). Settings column whitelist prevents injection into dynamic UPDATE.
- Passwords: PBKDF2-SHA512, 10000 iterations, 16-byte random salt, hex `salt:hash` format; hash never returned to renderer (`password_hash` stripped; USER_COLUMNS excludes it).
- `bcrypt` dependency is present but unused — hashing is the Node-crypto PBKDF2 above.

## Risks and weaknesses in the original (documented; fix in port, don't replicate blindly)

| Risk | Detail |
|---|---|
| **Seed credentials** | `admin / admin123` seeded; `must_change_password=1` on the seed row — but `seedData` inserts `must_change_password` … verify: the INSERT sets the column list including `must_change_password` with value position 9th of trailing ints — the seed actually passes `1` in that position (confirmed in `database.js` line ~797-808: values `1,1,100,1,1,1,1,1,` — the 8th value 1 maps to `must_change_password`). Note: migrations never re-apply it. |
| **Default password `1234`** for new users without forced change (`users:create` uses `hashPassword(data.password || '1234')`; `must_change_password` not set) | port should force change on first login — document as security change |
| **Permissions enforced only in UI** | every IPC handler is callable with any user_id; no server-side authorization checks. In a single-user desktop app this is moderate, but the port should enforce permissions in the service layer |
| **Installer requires Administrator** (`requestedExecutionLevel: requireAdministrator`) with `allowElevation` — unnecessary for the app itself; NSIS artifact only | port installer should install per-user or elevated-once without running the app elevated |
| **`sandbox: false`** in webPreferences | tighter in any web view; N/A in native port |
| **Backup copies the live DB with plain file copy** — possible torn copy under WAL write load | port should use SQLite backup API / VACUUM INTO |
| **Audit rows sometimes misattribute user** (`'النظام'` hardcoded user_name, fallback to first user) | fix attribution in port |
| **No secrets** in repo — confirmed no API keys/tokens; nothing to migrate |
| **Pin code stored plaintext** (`users.pin_code`) — sensitive if used for quick login | hash in port or drop |
| `deleteAppDataOnUninstall: true` — uninstall wipes user data **without consent prompt** | port uninstaller must ask |

## Permissions model

25 boolean flags per user (see 07 matrix) + `max_discount_pct`. Enforcement points in original: sidebar filtering, `PermissionRouteGuard`, `usePermissions` in pages. Backend: **none**.

## Input validation

Backend validates existence and duplicates; numeric ranges mostly unvalidated (negative prices/qty accepted by handlers). UI clamps discounts 0–100. Port: add server-side numeric validation, record as intentional hardening.

## Process execution / network

None — no shell-outs, no network. The port should stay equally offline; if printing spawns anything, use .NET APIs directly.
