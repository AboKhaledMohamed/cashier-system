# 07 — Business Rules and Validation

## Pricing & totals (POS)

- Line: `item_subtotal = qty × unit_price`; `item_discount_amount = item_subtotal × pct / 100` (pct clamped 0–100); tax per item when enabled; `item_total = after_discount + item_tax`.
- Invoice: `invoice_discount_amount = (subtotal − Σitem_discounts) × invoicePct/100`; `beforeTax = subtotal − Σitem_discounts − invoice_discount`; `tax_amount = beforeTax × tax_rate/100` when `tax_enabled`; `total = beforeTax + tax − points_discount`.
- Tax: computed twice in parallel — per line (`item_tax_amount` inside `item_total` for display/loyalty) and once at invoice level (`cart.tax_amount` = beforeTax × rate, the value persisted on the invoice). The persisted invoice total = beforeTax + invoice-level tax − points_discount, so line-level tax amounts are informational/rounding-divergent; `tax_inclusive` flag is read but no inclusive extraction math exists — flag effectively unused.
- Per-user max discount: `max_discount_pct` (cashier default 10, admin/manager 100) — enforced in UI permission layer.
- Customer-specific `allowed_discount_pct` exists in schema.

## Payment rules

- Cash: `paid` may exceed total → `change_amount = paid − total`.
- Credit (آجل): requires customer; paid must be < total; `credit_amount = total − paid`.
- Credit sale effects: customer `current_balance`, `credit_used`, `total_debts` all += credit_amount.
- Collections reduce balances with `MAX(0, …)` floor.

## Loyalty

- Earn: **per line** `item_loyalty_points = floor(item_total / 100)` (POSPage.tsx `recalculateCartItem`) — hardcoded 1 point per full 100 EGP of the line total, independent of `points_per_pound` setting (setting exists but is not used in this formula). Invoice `points_earned` = Σ line points.
- Redeem: minimum `min_redeem_points` (default 100); discount = points × `pound_per_point` (default 0.1).
- Balances tracked with before/after snapshots in `loyalty_transactions`.

## Stock rules

- Services (`is_service=1`) never generate stock movements.
- UI blocks overselling: cannot add/increase qty beyond `product.stock` (warning toast). Backend does **not** enforce it — direct IPC call can drive stock negative.
- Low stock notification when `0 ≤ stock ≤ stock_alert` after a sale or manual update.
- Returns validate cumulative returned qty per product ≤ original invoice qty.
- Void restores full quantities; purchase delete does **not** reverse stock (asymmetry — existing behavior).

## Numbering & identity

- Invoice/return/purchase/adjustment numbers: prefix + 3-digit zero-padded increment of last row by `created_at`. Duplicate risk if rows are deleted — accepted existing behavior.
- Duplicate checks: product name (case-insensitive) or barcode; customer/supplier name or phone; category delete blocked when referenced.

## RBAC permission matrix (defaults; each flag individually overridable per user)

| Permission | admin | manager | cashier |
|---|---|---|---|
| view costs | ✓ | ✓ | ✗ |
| apply discount | ✓ (100%) | ✓ (100%) | ✓ (max 10%) |
| void invoice | ✓ | ✓ | ✗ |
| manage/add/edit/delete products | ✓ | ✓ | ✗ |
| manage inventory | ✓ | ✓ | ✗ |
| view reports | ✓ | ✓ | ✓ |
| manage customers (edit/delete) | ✓ | ✓ | ✗ (add only) |
| manage suppliers (edit/delete) | ✓ | ✓ | ✗ (add only) |
| manage users / settings / audit log / delete invoices / give rewards | ✓ | ✗ | ✗ |
| record expenses / process returns | ✓ | ✓ | ✓ |

Protected: `user-admin-001` cannot be deleted, deactivated, or have role changed.

## Validation rules (backend-enforced)

- Login: user must exist and `is_active=1`; Arabic errors "اسم المستخدم غير موجود" / "كلمة المرور غير صحيحة".
- Password change: min 6 chars (UI), forced-change flow; new ≠ admin123 (UI rule).
- Expense creation validates user and category exist.
- Returns validate existence of invoice/user/customer/products.
- Only one open cash session; closing a closed session errors.
- Void only allowed on `مكتمل` invoices.
- Settings update whitelisted to 28 columns.
- Trust level mapped EN→AR, default `جيد`; `trust_score` CHECK 0–100.

## State transitions

- Invoice: `معلق` (suspended) → deleted on resume (re-created fresh) or deleted manually; `مكتمل` → `ملغي` (void) or `مرتجع` (return); delete return on a fully-returned invoice restores status `مكتمل`.
- Purchase: `مسودة` (no stock effect) → `مستلم` (stock-in); `ملغي` excluded from lists.
- Cash session: `open` → `closed` (terminal).
- Adjustment: created directly as `مكتمل`.
