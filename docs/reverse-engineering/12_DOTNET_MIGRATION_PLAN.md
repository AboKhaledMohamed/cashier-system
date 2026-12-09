# 12 — .NET Migration Plan

## Target architecture

```
SmartPos.sln
├─ SmartPos.UI (WPF, net48, x86)
│   ├─ Views/ (windows + pages), ViewModels/, Controls/, Resources/ (RTL styles, fonts)
│   └─ Printing/ (receipt + report rendering)
├─ SmartPos.Application — use-case services (SaleService, ReturnService, PurchaseService,
│    PaymentService, CashSessionService, InventoryService, AuthService, SettingsService,
│    ReportService, BackupService, NotificationService) — mirrors electron/handlers 1:1
├─ SmartPos.Domain — entities, enums (Arabic-valued string constants), validation, RBAC rules
├─ SmartPos.Infrastructure — SQLite (System.Data.SQLite), schema+migrations ported from
│    database.js, repositories/Dapper-or-raw-ADO, file backup, logging
└─ SmartPos.Tests — xUnit/MSTest: business rules, pricing math, RBAC, DB integration
```

Single process — all Electron IPC replaced by direct service calls on UI thread marshaling; DB writes on background thread with results marshaled back via Dispatcher to keep UI responsive.

## Module mapping

| Source | Destination |
|---|---|
| `handlers/invoices.js` | `SaleService` + `InvoiceRepository` (FEAT-010..021) |
| `handlers/returns.js` | `ReturnService` (FEAT-025..027) |
| `handlers/purchases.js` / `suppliers.js` | `PurchaseService`, `SupplierService` |
| `handlers/customers.js` / `payments.js` | `CustomerService`, `PaymentService` |
| `handlers/products.js` / `categories.js` / `inventory.js` | `InventoryService`, `CatalogService` |
| `handlers/cashSessions.js` / `expenses.js` | `CashSessionService`, `ExpenseService` |
| `handlers/reports.js` | `ReportService` |
| `handlers/auth.js` / `users.js` | `AuthService`, `UserService` + service-layer permission enforcement (hardening) |
| `handlers/settings.js` / `audit.js` / notifications / backup | `SettingsService`, `AuditService`, `NotificationService`, `BackupService` |
| `main.js` backup scheduler | `BackupScheduler` (System.Threading.Timer) |
| `POSPage.tsx` | `PosView` + `PosViewModel` — biggest UI effort |
| `window.print()` | `ReceiptPrinter` (PrintDocument, 58/80mm) + report print visuals |

## Data compatibility decision

**Reuse the exact schema and SQLite file format** so existing user databases open directly. Port migrations 1–7 as idempotent schema-ensuring code. Keep Arabic enum strings byte-identical. Verify PBKDF2 compatibility on first login test.

## Implementation phases (vertical slices, each ending build-and-test)

1. **Foundation** — solution, x86 net48, System.Data.SQLite spike on target OS matrix, schema init, PBKDF2 auth, login window, shell navigation with RBAC sidebar.
2. **POS slice** — the crown jewel: catalog display, cart math, checkout transaction, receipt print, shortcuts F2/F4/F9/F10/F12, cash session awareness.
3. **Inventory slice** — products/categories CRUD, stock ledger, adjustments, low-stock/expiry, notifications.
4. **Sales docs slice** — invoice list/void/delete, suspended invoices, returns workflow.
5. **Purchasing slice** — suppliers, purchases, stock-in, supplier payments.
6. **Customers & credit slice** — CRUD, debt ledger, collections, loyalty.
7. **Cash sessions & expenses slice**.
8. **Reports & dashboard slice** — KPIs, charts (OxyPlot), print.
9. **System slice** — settings tabs, users management, audit view, backup manual+auto+scheduler.
10. **Packaging** — Inno Setup/NSIS installer with net48 detection, x86 release, compatibility matrix testing.

## Risks (ranked)

1. **POS fidelity** — 1748 lines of dense client logic; mitigated by line-by-line port map in traceability CSV.
2. **Receipt printing on thermal printers** — original punts to browser print; port must render properly. Needs user's printer model (open question).
3. **Win7 testing** — needs a real Win7 SP1 VM; cannot verify on Linux dev machine.
4. **Totals double-counting between item tax and invoice tax** — ambiguity in original math; must pin down with test cases before porting (open question).
5. **Orphaned CashSessionPage** — discover where session open/close actually lives in UI at runtime.

## Acceptance criteria (global)

- Every FEAT row in FEATURE_TRACEABILITY.csv marked Passed with evidence.
- Existing Electron-created database opens and all records render identically.
- Sale/void/return/purchase/payment transactions are atomic and produce identical DB rows as the original given the same inputs.
- x86 binary launches on Win7 SP1 x86 (with net48 installed), Win10, Win11.
- Installer detects/installs net48, does not wipe data on uninstall.
