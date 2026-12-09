# Open Questions and Assumptions

## Open questions (need user input or runtime observation)

1. **Receipt printer**: which printer model/paper width is used in production? Original uses browser `window.print()`; the port needs a real print path. Evidence needed: printer model, sample printed receipt photo.
2. **CashSessionPage orphaned**: `src/app/pages/CashSessionPage.tsx` exists but is not in `routes.tsx`. Where do cashiers open/close the drawer in practice — embedded in POS or a dialog elsewhere? Evidence needed: run the app, or user explanation.
3. **Tax double-counting**: per-item tax is computed on cart lines AND a whole-invoice tax is computed (`beforeTax × rate`). Are these summed or is one display-only? The saved `tax_amount` sent to backend is the invoice-level `cart.tax_amount`, while items carry `item_tax_amount` — exact effective math needs runtime verification with a test sale.
4. **`tax_inclusive` behavior**: flag exists but inclusive extraction math was not located in scanned POS code. Unknown.
5. **Payment methods beyond cash/credit**: POS header comments mention شبكة/فودافون/انستاباي but code only implements cash/credit (`PaymentMethod = 'cash' | 'credit'`). Confirm not needed.
6. **Loyalty earn calculation**: exact formula/rounding for `points_earned` computed client-side (points_per_pound × total?) — verify in cart calc at runtime.
7. **Database path on real installs**: `%LOCALAPPDATA%\smartpos\smartpos.db` — matches `مكان الداتا.txt`? confirm production path with user.
8. **Backup restore**: user workflow today is manual file replacement — acceptable to keep, or should port implement real restore? Recommend implementing.
9. **Multi-user concurrency**: single-machine single-window assumed — confirm no multi-terminal requirement.
10. **Barcode scanners/weights**: any USB scanner (HID keyboard wedge assumed) or scale integration? Unknown.

## Assumptions (recorded per skill rules)

| # | Assumption | Impact if wrong | Test to validate |
|---|---|---|---|
| A1 | Single-user, single-terminal desktop app | Architecture simplification invalid | user interview |
| A2 | Arabic UI only; i18n libs unused | extra resx work wasted | grep shows no i18next usage in pages — verified statically, low risk |
| A3 | Windows printer via standard driver, 80mm default | receipt layout rework | test print on target hardware |
| A4 | Existing DB must be opened in place (same file, same schema) | migration tooling needed otherwise | open copy of production DB with ported app |
| A5 | `admin123` forced-change is active in production | security posture differs | query production DB `must_change_password` |

## Missing evidence

- No runtime observation performed (no Windows machine in analysis environment).
- Secondary pages (Purchases/Reports/Customers internals) scanned structurally, not line-by-line — visual details partially verified.
- `docs.md` / `docs2.md` (88–98 KB) exist in repo — appear to be prior documentation; not yet mined for behavioral spec. Should be reviewed in implementation phase.
