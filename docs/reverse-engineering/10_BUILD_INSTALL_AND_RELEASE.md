# 10 — Build, Install and Release

## Toolchain (original)

- Node + npm; dev: `vite --port 3000` + `electron .` (`dev:electron` with concurrently/wait-on).
- Native rebuild: `@electron/rebuild -f -w better-sqlite3` (postinstall `electron-builder install-app-deps`).
- Build: `vite build` → `dist/`, then `electron-builder --win --config electron-builder.json` → NSIS installer in `release/`.
- `installer.nsh` — custom NSIS script (small, 472 bytes).

## Package contents

- asar-packed app with `dist/**`, `electron/**`, better-sqlite3 + bcrypt (+bindings, file-uri-to-path) unpacked as native `.node` modules.
- Product name inconsistencies: `package.json` build.productName = "نظام الكاشير الذكي" / appId `com.smartpos.cashier`; `electron-builder.json` productName = "SmartCashier" / appId `com.smartcashier.pos`. The json config wins when passed via `--config`.
- Installer: non-one-click NSIS, Arabic (language 1025), user can change install dir, desktop+start-menu shortcuts, **`requireAdministrator`**, `deleteAppDataOnUninstall: true`, artifact `SmartCashier-Setup-<version>.exe`.

## Runtime prerequisites (original)

None beyond Windows — Electron bundles Chromium/Node. No .NET, no external DB, no internet.

## Update mechanism

**None.** New version = manually install over. Documented gap.

## .NET port packaging plan

- MSBuild/`dotnet publish` won't apply — use classic `.sln` + MSBuild, `net48`, platform **x86** preferred.
- Dependencies: SQLite — **System.Data.SQLite** is the only game in town for .NET Framework 4.8 (Microsoft.Data.Sqlite requires .NET Standard 2.0/2.1 issues on net48: actually Microsoft.Data.Sqlite 6.x supports net461+ via .NET Standard 2.0 and works on net48 with eSQLite3 native bits — verify x86). Safer: System.Data.SQLite 1.0.x with mixed-mode x86 assembly. Decide in dependency audit phase — see 11.
- Installer: WiX or Inno Setup or NSIS — must detect/install **.NET Framework 4.8** (Windows 7 SP1 needs it; offline redistributable `ndp48-x86-x64-allos-enu.exe` bundled or downloaded). Windows 10 1803+ ships 4.7.2+, Win11 ships 4.8.1 — check-and-skip logic required.
- Per-machine install to `Program Files (x86)` with data in `%LOCALAPPDATA%\smartpos` (same path as original → data continuity).
- Uninstaller must NOT delete `%LOCALAPPDATA%\smartpos` without explicit user consent.
- No admin requirement for running the app; installer elevation only.
