# Phase 4 — Review Report (pre-implementation gate)

## Totals

- Features discovered: **49 rows** in FEATURE_TRACEABILITY.csv covering ~60 granular capabilities
- Fully traced (line-by-line): **45** — includes every IPC handler, the whole schema/migrations, POS checkout transaction math, backup scheduler, RBAC templates
- Partially traced: **4** (FEAT-044 segmentation, FEAT-061 session UI wiring, FEAT-072 report tab internals, plus visual details of secondary pages)
- Unknown: see below — none blocking for backend logic; all blocking items are UI/visual/runtime

## Critical unknowns / blockers

1. ~~CashSessionPage routing~~ RESOLVED: cash-session open/close UI is entirely dormant — no UI invokes `cashSessions.open/close`; `/cash-session` links are dead routes. The backend is complete; the port must implement the full feature.
2. Tax math: item-level vs invoice-level interaction and `tax_inclusive` extraction — must be pinned before porting the sale calculator.
3. Receipt printing hardware/path — original just calls `window.print()`.
4. No Windows machine was available for runtime observation; all evidence is static.

## Data formats that must remain compatible

- SQLite file `%LOCALAPPDATA%\smartpos\smartpos.db` — exact schema (17 tables, 3 views, 1 trigger), Arabic enum strings, WAL mode, `schema_version` 1–7.
- PBKDF2-SHA512 `salt:hash` hex password format (10000 iterations) — existing passwords must keep working.
- Backup file naming `smartpos-backup-<ISO>.db` and `backup_log` rows.
- Human document numbering `F-`/`R-`/`P-`/`ADJ-` 3-digit sequences.

## High-risk dependencies / unsupported APIs

- better-sqlite3 native module → replaced by System.Data.SQLite (x86 mixed-mode, net48, Win7-compatible) — top spike item.
- bcrypt dependency is dead weight (unused).
- Electron/Chromium print → WPF printing rewrite.
- No network/update/tray/hotkeys/registry usage exists — nothing else to port.

## Features needing screenshots/runtime observation

POS layout fidelity, receipt layout, dashboard charts, settings tabs visuals, reports tables. Recommended: run the Electron app once on Windows and capture every screen before/during implementation.

## Notable behavioral findings (must reproduce or consciously fix)

- Purchase delete does NOT reverse stock or supplier balance (asymmetry vs returns/void).
- Returns reduce the original invoice `total` (affects historical sales reports).
- Negative stock allowed.
- Void/hard-delete audit attribution uses `'النظام'`/fallback user incorrectly.
- Backup = raw file copy of live WAL database (torn-copy risk); restore intentionally unimplemented.
- Permissions enforced only in UI, never in backend handlers.
- `deleteAppDataOnUninstall: true` wipes user data silently.
- Verbose `[DEBUG]`/`[DEBT-TEST]` console logging in production paths.
- Repo also contains `docs.md`/`docs2.md` with design spec incl. multi-branch sync aspirations — not implemented in code; treat as reference only.

## Proposed migration order

Foundation (auth+shell+DB) → POS slice → Inventory → Sales docs/returns → Purchasing → Customers/credit → Cash sessions/expenses → Reports/dashboard → System/settings/backup → Packaging/compatibility matrix. Details in `12_DOTNET_MIGRATION_PLAN.md`.

## Gate status

**Ready to proceed to implementation** for foundation + POS, provided the user (a) confirms target .NET Framework 4.8/x86/Win7 requirement, (b) answers open questions 1–3 or accepts documented assumptions, (c) confirms SQLite library choice spike. Awaiting user direction before Phase 5/6 per skill rules.
