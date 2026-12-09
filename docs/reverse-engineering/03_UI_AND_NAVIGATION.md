# 03 — UI and Navigation

## Window

Single `BrowserWindow` 1400×900 (min 1024×700), title "الكاشير الذكي — Smart Cashier", auto-hidden menu bar, dark RTL Arabic UI. HashRouter (`file://` compatible).

## Routes (`src/app/routes.tsx`)

| Path | Page | Guard permission |
|---|---|---|
| `/` | redirect → `/login` | — |
| `/login` | LoginPage | — |
| `/dashboard` | DashboardPage | none |
| `/pos` | POSPage | none |
| `/notifications` | NotificationsPage | none |
| `/inventory` | InventoryPage | `can_manage_inventory` |
| `/customers` | CustomersPage | `can_add_customers` |
| `/suppliers` | SuppliersPage | `can_add_suppliers` |
| `/reports` | ReportsPage | `can_view_reports` |
| `/purchases` | PurchasesPage | `can_manage_inventory` |
| `/returns` | ReturnsPage | `can_process_returns` |
| `/expenses` | ExpensesPage | `can_record_expenses` |
| `/users` | UsersPage | `can_manage_users` |
| `/settings` | SettingsPage | `can_manage_settings` |

All non-login routes render inside `Layout` = Sidebar + Header + content. Sidebar items hidden when permission missing (`Sidebar.tsx`).

## Page inventory

### LoginPage
Split screen, branding + feature bullets, username/password with show/hide, inline error. On `must_change_password=1` → forced password-change dialog (new + confirm, min 6 chars, ≠ admin123).

### DashboardPage
KPI cards (monthly sales/invoices/debt/expenses; today's sales/returns/expenses/collections/net), 7-day sales chart, top products today, low stock/expiry alerts, quick links. Data: `reports:getDashboardStats`.

### POSPage (the core screen, 1748 lines)
Left: search box + product grid colored by category, barcode input. Right: cart panel — customer selector, items table with qty steppers and per-line discount, invoice discount %, loyalty redemption, payment method toggle (cash/credit), paid amount + change, totals breakdown. Dialogs: receipt preview, suspended invoices list, customer quick-add. Keyboard: F2/F4/F9/F10/F12. Print via `window.print()` with receipt markup.

### InventoryPage
Product table with search + category filter, inline add/edit form (name, barcode, prices, cost, stock, units, category, production/expiry dates), delete with confirm (soft), low-stock highlights, stock movement history per product, inventory adjustments.

### CustomersPage
Cards/table of customers with credit limit usage bars, trust level badges, blacklist, add/edit dialogs with full address fields, debt collection dialog, debt history view, segmentation.

### SuppliersPage
Parallel to customers: balance tracking, payment (سداد) dialog, purchase totals.

### PurchasesPage
Purchase invoice creation with item rows (product, qty, unit price, expiry), supplier select, paid amount, shipping/discount, draft vs received, list with payment status badges, delete.

### ReturnsPage
Find original invoice, select items + quantities with max validation, reason/type/condition selects, refund calc, list of returns with delete reversal.

### ExpensesPage
Expense list by date range/category, add/edit dialog with category select (or new category), amount, method, description, link to open session.

### CashSessionPage (note: NOT in routes.tsx — orphaned?)
Open session dialog (opening balance), active session dashboard with live totals, close dialog (counted balance, variance display), session history list. **Observation: `CashSessionPage.tsx` exists but is not registered in `routes.tsx`; session open/close UI may be embedded elsewhere (POS/Layout). Needs runtime verification — see OPEN_QUESTIONS.**

### UsersPage
User table, add/edit with role select + permission checkboxes grid, activate/deactivate, delete protection for main admin.

### SettingsPage
Left tab rail: عام / بيانات الشركة / الفواتير والضرائب / النسخ الاحتياطي / النظام. Forms for shop info, currency, tax, receipt, loyalty, backup schedule/time/path/retention + manual backup button + next-backup calc, system stats (DB size etc).

### NotificationsPage
List of notifications by type with icons, mark read/all, delete.

## Global components
`Layout`, `Sidebar` (permission-filtered nav), `Header` (title, NotificationBell, user menu/logout), `ErrorBoundary`, `ConfirmDialog`, `EmptyState`, `KPICard`, toast system (sonner), full shadcn-style `ui/` kit.

## Keyboard behavior
- POS: F2 focus search, F4 suspend, F9 suspended list, F10 checkout no-receipt, F12 checkout+print.
- Forms/dialogs: Enter submit, Escape close, Ctrl+S save, Ctrl+P print (`useKeyboard.ts`).
