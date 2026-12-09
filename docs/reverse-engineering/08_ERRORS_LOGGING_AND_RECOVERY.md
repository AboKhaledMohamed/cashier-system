# 08 — Errors, Logging and Recovery

## Error paths

- **Startup failure** (DB init/handler registration): `dialog.showErrorBox('خطأ في التشغيل', …)` then `app.quit()` (`main.js`).
- **IPC handler errors**: thrown `Error` with Arabic message → rejected promise in renderer → `notify.error(err.message)` toast. No structured error codes; message strings are the contract.
- **Validation errors** (thrown in main): missing invoice/user/customer/product/category, duplicate name/phone/barcode, credit-overpayment, return qty exceeded, double session open, void of non-completed invoice, protected admin operations, backup restore always throws.
- **Renderer**: `ErrorBoundary` component wraps the app; form-level inline errors (e.g. inventory form); toast for API failures.
- **Debug noise**: several handlers log `[DEBT-TEST]`, `[DEBUG]` verbose console output (returns, invoices) — should not be carried into the port.

## Logging

- No log files. `console.log`/`console.error` only (visible in devtools / stdout). `better-sqlite3` opened with `verbose: console.log` — every SQL statement is logged in dev.
- `audit_log` table is the durable business-event log (login, sales, voids, returns, deletions, price changes with old/new JSON, purchases, collections, settings, sessions, adjustments).
- `backup_log` records backup success/failure with error message.

## Retry & recovery behavior

- **No retries anywhere.** SQLite `busy_timeout=5000` absorbs transient locks.
- All multi-write operations are wrapped in better-sqlite3 `db.transaction` → atomic rollback on throw (sales, voids, returns, purchases, payments, adjustments).
- Backup failure is logged to `backup_log` with status `فشل`; app continues.
- Auto-backup timer errors are caught and logged, timer continues.
- Migration failure: duplicate-column errors are tolerated (migration marked applied); other errors abort startup (fatal dialog).
- Restore is deliberately unsupported in-app (manual file replacement).

## Diagnostic behavior

- Dev mode opens detached DevTools automatically.
- `test-scripts/` contains a manual test checklist, OWASP security test script, IPC validation script, and SQL test queries — useful as a behavioral spec for the port.
- No crash reporting, no telemetry, no diagnostic export.

## .NET port guidance

- Keep Arabic error messages verbatim — users know them.
- Add a real log file (e.g. `%LOCALAPPDATA%\smartpos\logs\app.log`) — improvement over original, note as intentional change.
- Keep transaction-per-operation semantics exactly; use SQLite transactions in the service layer.
