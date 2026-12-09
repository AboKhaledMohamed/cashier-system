# 01 — Feature Inventory

Evidence status: **V** = Verified (read line-by-line), **P** = Partially Verified (structure scanned), **U** = Unknown.

## Authentication & users

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-001 | Login with username/password; inactive users rejected; errors in Arabic | V | `handlers/auth.js` login; `pages/LoginPage.tsx` |
| FEAT-002 | Forced password change when `must_change_password=1` (min 6 chars, not `admin123`) | V | `LoginPage.tsx`; `auth.js forcePasswordChange` |
| FEAT-003 | Logout with audit entry | V | `auth.js logout` |
| FEAT-004 | User management CRUD; roles admin/manager/cashier; ~25 granular permissions; role-based default permission templates; PIN code field; cannot delete/deactivate/demote `user-admin-001`; soft delete; default password `1234` | V | `handlers/users.js`, `pages/UsersPage.tsx` |
| FEAT-005 | Permission-based UI: sidebar filtered, route guards, per-button checks, max discount % per user | V | `Sidebar.tsx`, `PermissionRouteGuard.tsx`, `usePermissions.tsx` |

## POS / sales

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-010 | POS screen: product search by name/barcode, barcode lookup, category-colored product grid, add to cart | V | `pages/POSPage.tsx`, `handlers/products.js` |
| FEAT-011 | Cart: qty +/-, line edit, per-item discount % clamped 0–100, per-item tax calc, line totals, remove item | V | `POSPage.tsx` |
| FEAT-012 | Invoice-level discount %; totals chain: subtotal − item discounts − invoice discount + tax − loyalty points discount | V | `POSPage.tsx` lines ~230–260 |
| FEAT-013 | Payment methods: cash (نقدي) with change calc, credit (آجل) requiring customer, partial payment on credit | V | `POSPage.tsx`, `invoices.js` create |
| FEAT-014 | Loyalty points: earn per pound, redeem ≥ `min_redeem_points`, value `pound_per_point` | V | `POSPage.tsx`, `invoices.js` |
| FEAT-015 | Suspend/resume invoice (F4 suspend, F9 list) — in-memory list in POS AND DB-backed `invoices:suspend`/`resumeSuspended` | V | `POSPage.tsx`, `invoices.js` |
| FEAT-016 | Complete sale (F10, no receipt) and complete+print (F12, `window.print()`); receipt view with shop header | V | `POSPage.tsx` |
| FEAT-017 | Keyboard shortcuts: F2 search focus, F4 suspend, F9 suspended list, F10 checkout w/o receipt, F12 checkout+print; Ctrl+S/Ctrl+P/Escape/Enter in forms | V | `POSPage.tsx`, `hooks/useKeyboard.ts` |
| FEAT-018 | Invoice numbering `F-001`+ from last created row | V | `invoices.js getNextNumber` |
| FEAT-019 | Void invoice with reason: restores stock, reverses credit, adjusts session, audit | V | `invoices.js` void |
| FEAT-020 | Hard delete invoice (admin permission `can_delete_invoices`) — no stock reversal | V | `invoices.js` delete |
| FEAT-021 | Invoice list with filters (date range, customer, status, payment method, type), 500-row cap, items embedded | V | `invoices.js` getAll |

## Returns

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-025 | Create return `R-001`+ against original invoice; per-product cumulative qty validation; reasons (عيب_مصنعي/تالف/خطأ_في_الطلب/انتهاء_صلاحية/غير_ذلك); types (استبدال/استرداد_نقدي/رصيد_للعميل); condition (سليم/تالف/منتهي) | V | `handlers/returns.js` create |
| FEAT-026 | Restock optional per item; stock movement `مرتجع_بيع`; customer debt reduced if original was credit; cash session adjusted if cash; original invoice status → `مرتجع` and total reduced by refund | V | `returns.js` |
| FEAT-027 | Delete return: full reversal (stock, debt, session, invoice status/total, loyalty, audit rows) | V | `returns.js` delete |

## Purchases & suppliers

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-030 | Purchase invoice `P-001`+ with items, shipping cost, discount, tax; draft (مسودة) vs received (مستلم); payment status auto (غير_مدفوع/جزئي/مدفوع) | V | `handlers/purchases.js` |
| FEAT-031 | On receive: stock-in movements `شراء`, product cost overwritten by latest unit price, expiry date updated; supplier balance += remaining | V | `purchases.js` |
| FEAT-032 | Purchase delete — hard delete of purchase+items **without** reversing stock or supplier balance (behavioral note/risk) | V | `purchases.js` delete |
| FEAT-033 | Supplier CRUD with duplicate name/phone checks, balance tracking, soft delete | V | `handlers/suppliers.js` |
| FEAT-034 | Supplier payment (سداد): reduces supplier balance, updates linked purchase paid/remaining/status | V | `handlers/payments.js` |

## Customers & credit

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-040 | Customer CRUD: rich address fields, national id, credit limit, trust score/level (mapped EN→AR), blacklist flag, birthdate, duplicate name/phone checks | V | `handlers/customers.js`, `pages/CustomersPage.tsx` |
| FEAT-041 | Debtors list, per-customer debt history (credit invoices + payments) | V | `customers.js` getDebtors/getDebtHistory |
| FEAT-042 | Debt collection (تحصيل): reduces balance, `total_paid` += amount, updates cash session if cash, audit | V | `payments.js` |
| FEAT-043 | Credit sale side effects: balance/credit_used/total_debts += credit_amount, total_purchases/last dates updated | V | `invoices.js` create |
| FEAT-044 | Customer segmentation component | P | `components/CustomerSegmentation.tsx` |

## Inventory

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-050 | Product CRUD: barcode + alt barcode, prices (sale/wholesale/min), cost, units & conversion, product/storage types, expiry tracking, POS ordering/color, service flag; duplicate name/barcode validation | V | `handlers/products.js` |
| FEAT-051 | Soft delete products; blocked-from-hard-delete when referenced (soft always) | V | `products.js` delete |
| FEAT-052 | Manual stock update with reason → movement `جرد`; initial stock → movement `رصيد_افتتاحي` | V | `products.js` updateStock/create |
| FEAT-053 | Inventory adjustments `ADJ-001`+ (full count or manual) with per-item diffs and movements | V | `handlers/inventory.js` |
| FEAT-054 | Stock movement ledger view per product, movement types, before/after quantities | V | `inventory.js`, `components/StockMovementHistory.tsx` |
| FEAT-055 | Low stock view `v_low_stock` (نفذ/منخفض/طبيعي) and expiring-soon view `v_expiring_soon` | V | `database.js` views, `products.js` |
| FEAT-056 | Low-stock notification auto-created when stock hits alert level after sale/manual update | V | `invoices.js`, `products.js` |
| FEAT-057 | Category CRUD; delete blocked when active products reference it | V | `handlers/categories.js` |

## Cash register

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-060 | Open session with opening balance; only one open session allowed | V | `handlers/cashSessions.js` |
| FEAT-061 | Close session: closing balance counted, variance = closing − expected, daily totals (cash/deferred sales, returns, expenses, collections, invoice count) | V | `cashSessions.js`, `pages/CashSessionPage.tsx` |
| FEAT-062 | Session detail with linked invoices/expenses/payments; history list | V | `cashSessions.js` |
| FEAT-063 | Expected balance maintained incrementally by sales, expenses, collections, returns | V | all handlers |

## Expenses

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-065 | Expense CRUD with categories (7 seeded), cash expenses reduce session expected balance; delete reverses | V | `handlers/expenses.js`, `pages/ExpensesPage.tsx` |
| FEAT-066 | Custom expense categories | V | `expenses.js createCategory` |

## Reports & dashboard

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-070 | Dashboard: monthly + today sales/invoices/returns/expenses/collections/net, debts, low-stock & expiry counts, 7-day chart, top-10 products today | V | `handlers/reports.js` getDashboardStats, `pages/DashboardPage.tsx` |
| FEAT-071 | Sales report (invoices+items, summary, daily breakdown), products report with profit, customers report, suppliers report, expenses report, profit report (gross/net) | V | `reports.js` |
| FEAT-072 | Reports page tabs: sales/inventory/purchases, date filters, print stylesheet | P | `pages/ReportsPage.tsx` |

## System

| ID | Feature | Evidence | Source |
|---|---|---|---|
| FEAT-075 | Notifications: types (low stock, expiry, overdue debt, cash close, backup, system), unread list, mark read/all, delete; bell in header | V | `handlers/audit.js`, `components/NotificationBell.tsx`, `pages/NotificationsPage.tsx` |
| FEAT-076 | Audit log: actions (login/logout/sale/void/return/delete/price change/purchase/collection/settings/cash open-close/inventory) with filters | V | `handlers/audit.js`, all handlers |
| FEAT-077 | Settings: shop info, currency, receipt header/footer/logo/width, tax (rate/name/inclusive), loyalty params, backup config, dark mode; 5 tabs (general/company/billing/backup/system) | V | `handlers/settings.js`, `pages/SettingsPage.tsx` |
| FEAT-078 | Manual backup: copy SQLite file to backup dir, log to `backup_log` | V | `audit.js` backup:create |
| FEAT-079 | Automatic backup: hourly check, schedule daily/weekly/monthly/manual at configured time, retention cleanup by `backup_keep_days` | V | `electron/main.js` setupAutoBackup |
| FEAT-080 | Backup restore — intentionally disabled; error tells user to replace DB file manually | V | `audit.js` backup:restore |
| FEAT-081 | Backup folder picker via native dialog | V | `audit.js` selectFolder |
| FEAT-082 | RTL Arabic dark UI, themes, Cairo/Tajawal fonts | V | `src/styles/*`, `theme.css` |

**Total features: ~60. Fully traced: ~55. Partially traced: 5 (P). Unknown: see OPEN_QUESTIONS.**
