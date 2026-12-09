# 05 — Data Model and Storage

## Storage

Single SQLite file at `%LOCALAPPDATA%\smartpos\smartpos.db` (fallback `userData`). Pragmas: `journal_mode=WAL`, `foreign_keys=ON`, UTF-8, `busy_timeout=5000`. Created/migrated/seeded on app start. Schema is authored inline in `electron/database.js` (`createSchema`) + versioned migrations 2–7 in `runMigrations` tracked in `schema_version`. Backups are file copies named `smartpos-backup-<ISO-timestamp>.db` in settings-defined folder or `userData/backups`.

## Tables (17) — column details in `electron/database.js` lines 90–765

| Table | Purpose / key columns | Notes |
|---|---|---|
| `shop_settings` | Singleton row (CHECK id=1): shop identity, currency EGP/ج.م, receipt config (width 58/80mm/A4), tax (rate/name/inclusive), loyalty (points_per_pound, pound_per_point, min_redeem), backup config, dark_mode | single row enforced |
| `users` | id TEXT pk, username unique, password_hash `salt:hash` PBKDF2, role admin/manager/cashier, 25 permission ints, pin_code, must_change_password, is_active | soft delete; `user-admin-001` protected |
| `categories` | tree via parent_id, color, pos_order | soft delete, deletion blocked if used |
| `suppliers` | contact info, current_balance, total_purchases, last_purchase_date | soft delete |
| `customers` | contact+address parts, credit_limit/current_balance/credit_used, trust_score 0–100 + trust_level (ممتاز/جيد/متوسط/ضعيف), loyalty_points, totals, blacklist, reminder config | soft delete |
| `products` | name, barcode unique + alt, price/wholesale/min, cost, units+conversion, type & storage enums, stock/stock_alert/max/reorder, expiry+production dates, tax overrides, pos_order/color, is_service | soft delete; `updated_at` trigger |
| `cash_sessions` | user, opening/closing/expected/difference, totals (cash/credit/deferred sales, returns, expenses, collections), invoices_count, status open/closed | one open at a time (app-level) |
| `invoices` | number unique `F-xxx`, type بيع/مرتجع, customer+user snapshots, totals, payment_method نقدي/آجل, paid/change/credit, loyalty points, status مكتمل/معلق/ملغي/مرتجع, void_reason, printed_count | status CHECK predates new return statuses (migration 4 note) |
| `invoice_items` | per-line qty/unit/prices/discount/tax/total, product snapshot | cascade delete |
| `returns` | number `R-xxx`, original invoice ref, reason/type enums, refund amount+method, session ref | |
| `return_items` | qty_returned, refund per line, restock flag, condition enum | |
| `purchases` | number `P-xxx`, supplier snapshot, totals incl shipping, paid/remaining, payment_status enum, status مسودة/مستلم/ملغي, supplier_invoice_ref | |
| `purchase_items` | per-line incl expiry_date | |
| `stock_movements` | ledger: type enum (شراء/بيع/مرتجع_بيع/مرتجع_شراء/جرد/هالك/رصيد_افتتاحي), qty before/change/after, unit_cost, ref_type/ref_id, user | never deleted |
| `inventory_adjustments` + `adjustment_items` | `ADJ-xxx`, type جرد_كامل/تعديل_يدوي, per-item system vs actual | |
| `payments` | direction تحصيل/سداد, party customer/supplier, amount, method, optional invoice/purchase/session links | |
| `expense_categories` / `expenses` | 7 seeded categories; expense amount/description/method/date/session/user | |
| `loyalty_transactions` | type اكتساب/استخدام/تعديل_يدوي, balance before/after, source فاتورة/مرتجع/يدوي | |
| `notifications` | type enum (نقص_مخزون/انتهاء_صلاحية/دين_متأخر/إغلاق_صندوق/نسخة_احتياطية/نظام), is_read | |
| `audit_log` | autoincrement, user snapshot, action, entity type/id, description, old/new JSON | |
| `backup_log` | type تلقائي/يدوي, file path/name/size, status نجح/فشل | |
| `schema_version` | migration tracking | versions 1–7 |

## Views
- `v_daily_summary` — per-day invoice counts/sales/returns/net.
- `v_low_stock` — active non-service products at/below alert with status نفذ/منخفض/طبيعي.
- `v_expiring_soon` — products expiring within their `expiry_alert_days` with days remaining.

## Triggers
- `trg_products_updated` — maintains `products.updated_at`.

## ID & numbering conventions
- Row ids: `generateId(prefix)` = `prefix-<base36 timestamp>-<8 hex>` e.g. `inv-lx…-ab12cd34`.
- Human numbers: invoices `F-001+`, returns `R-001+`, purchases `P-001+`, adjustments `ADJ-001+` — computed as max+1 from the most recent row (not concurrency-safe; single-user app).

## Data retention
No purging except backup rotation (`backup_keep_days`, default 30). `deleteAppDataOnUninstall: true` in NSIS config — uninstall **deletes** `%APPDATA%` app data (note: DB lives in LOCALAPPDATA; verify exact path behavior in installer testing).

## Migration notes for .NET port
The schema is 100% portable: SQLite file can be reused as-is by Microsoft.Data.Sqlite or System.Data.SQLite. Enum values are Arabic strings — must be preserved exactly for compatibility. WAL mode fine. The double-write columns (customer balances etc.) are maintained by application logic, not triggers — the port must reproduce every increment/decrement exactly or provide a rebuild/verification routine.
