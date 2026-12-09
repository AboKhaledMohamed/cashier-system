# 04 — Workflow and Data Flows (end-to-end traces)

## WF-1: Sale (POS checkout) — FEAT-010..018

1. Cashier scans barcode or clicks product tile → `POSPage` adds/increments `CartItem` in React state; per-item totals computed client-side: `item_subtotal = qty × unit_price`; `item_discount_amount = subtotal × pct/100` (clamped 0–100); `item_tax = (after_discount × tax_rate/100)` if tax enabled; `item_total = after_discount + tax`.
2. Cart totals (`POSPage.tsx` ~L230): `items_discount_total = Σ item discounts`; `invoice_discount_amount = (subtotal − items_discount) × invoicePct/100`; `beforeTax = subtotal − items_disc − invoice_disc`; `tax_amount = beforeTax × rate/100` (if enabled); `points_discount = pointsToRedeem × pound_per_point`; `total = beforeTax + tax − points_discount`.
   - Note: item-level tax is computed per line AND tax is also computed on the whole — verify exact combined behavior in testing; the UI uses one canonical `cart` object.
3. Validation: credit payment requires a customer; paid amount on credit must be < total; empty cart blocked.
4. `api.invoices.create(payload)` → `invoices.js` `invoices:create` — **single SQLite transaction**:
   - invoice number `F-xxx` = last sell invoice number +1 (zero-padded 3);
   - insert invoice row (status `مكتمل`);
   - per item: insert `invoice_items`; if not service: `stock −= qty`, insert `stock_movements` (type `بيع`, before/after); if stock ≤ alert → insert notification `نقص_مخزون`;
   - if credit: customer `current_balance/credit_used/total_debts += credit_amount`, `total_purchases += total`, last dates set; cash-with-customer: only totals/dates;
   - loyalty: earn → balance up + `loyalty_transactions` (اكتساب); redeem → balance down (استخدام);
   - cash session: cash → `total_sales_cash += total`, `expected_balance += paid − change`, `invoices_count +1`; credit → `total_sales_deferred += credit`, partial cash part added;
   - audit row `بيع_جديد`.
5. Renderer reloads products + dashboard stats, shows receipt (or skips on F10), optionally `window.print()`.

## WF-2: Void invoice — FEAT-019

`invoices:void` transaction: status → `ملغي` with reason; per item restore stock + movement `مرتجع_بيع`; if credit reversed customer balances with `MAX(0,…)`; cash session decremented (cash only); audit `إلغاء_فاتورة`. Only allowed when status = `مكتمل`.

## WF-3: Return — FEAT-025/026

`returns:create` transaction: validates invoice exists, per-product cumulative returned qty ≤ invoiced qty (joins all previous returns), user/customer/products exist → inserts return `R-xxx` + items; restock items → stock up + movement; credit-origin → customer debt reduced + audit `تخفيض_دين`; cash-origin → session `total_returns +=`, `total_sales_cash −=`, `expected −=`; original invoice status → `مرتجع` **and its `total` is reduced by refund_amount** (reporting impact); audit `مرتجع`.
Delete return reverses everything including invoice total and status → `مكتمل`.

## WF-4: Purchase receipt — FEAT-030/031

`purchases:create` transaction: number `P-xxx`; payment_status derived from paid vs total; unless draft: per item stock += qty + movement `شراء`; **product cost overwritten with purchase unit price**; expiry updated; supplier balance += remaining (only if unpaid remainder), `total_purchases += total`; audit `شراء_جديد`.

## WF-5: Debt collection — FEAT-042

`payments:create` direction `تحصيل`, party customer: insert payment; customer `current_balance/credit_used` −= amount (floor 0), `total_paid += amount`, `last_payment_date`; if cash + session → `total_collections`/`expected_balance +=`; audit `تحصيل_دين`.
Direction `سداد` to supplier: supplier balance down; linked purchase `paid/remaining/payment_status` updated.

## WF-6: Cash session lifecycle — FEAT-060/061

Open: rejects if another open session exists; `expected_balance = opening_balance`. During the day every cash sale/collection adds, expenses and cash returns subtract. Close: `difference = closing_balance − expected_balance`, status closed, audit.

## WF-7: Login — FEAT-001/002

`auth:login` → user by username AND `is_active=1` → PBKDF2 verify (10000 iter sha512, salt:hash hex) → `last_login_at` update → audit `تسجيل_دخول` → user object **without password_hash**. If `must_change_password` → forced change flow (`auth:forcePasswordChange`, no old password needed).

## WF-8: Backup — FEAT-078/079

Manual: `backup:create` copies the live DB file into backup dir (settings path or `userData/backups`), logs `backup_log` (type يدوي). Auto: hourly timer in main process; runs only during the configured hour when due per schedule; retention deletes `smartpos-backup-*.db` older than `backup_keep_days`. File copy of a WAL-mode live DB is a raw `fs.copyFileSync` — not a consistent snapshot in theory; low risk at small scale but noted.

## WF-9: Stock adjustment — FEAT-053

`inventory:createAdjustment`: number `ADJ-xxx`; per item `qty_system` vs `qty_actual`; nonzero diff → product.stock = actual + movement `جرد`; audit.

## WF-10: Settings update — FEAT-077

`settings:update` whitelists 28 columns, updates row id=1, audit `تغيير_إعدادات` (only when `user_id` passed).

## Cross-cutting: every mutation path

`UI event → electronAPI.X.y(args) → ipcRenderer.invoke → handler validation (Arabic error strings) → db.transaction → result → renderer re-fetches affected collections → toast success/error`. Errors thrown in main propagate to renderer as rejected promises with `Error: …` messages shown via `notify.error`.
