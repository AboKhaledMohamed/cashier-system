# Open Questions and Assumptions

## Open questions (need user input or runtime observation)

1. **Receipt printer**: which printer model/paper width is used in production? Original uses browser `window.print()`; the port needs a real print path. Evidence needed: printer model, sample printed receipt photo.
2. ~~CashSessionPage orphaned~~ **RESOLVED statically — significant finding**: `cashSessions.open`/`close` IPC handlers are **never invoked from any UI code**. `CashSessionPage.tsx` exists but is not routed; `NotificationBell`/`NotificationsPage` navigate to `/cash-session` which is **not a registered route** (dead link). Only `cashSessions.getCurrent` is read. Conclusion: the entire cash-register open/close workflow is dormant in the current build — all session totals stay 0 and invoices record null session ids unless the page is manually wired. The .NET port must implement this feature properly (it is specced and backend-complete).
3. ~~Tax double-counting~~ **RESOLVED statically**: invoice total uses invoice-level tax only (beforeTax × rate); per-line tax is display-only and stored per line. Small rounding divergence possible between Σ line totals and invoice total. `tax_inclusive` is read but never applied — dead setting.
4. **`tax_inclusive` behavior**: flag exists but inclusive extraction math was not located in scanned POS code. Unknown.
5. **Payment methods beyond cash/credit**: POS header comments mention شبكة/فودافون/انستاباي but code only implements cash/credit (`PaymentMethod = 'cash' | 'credit'`). Confirm not needed.
6. ~~Loyalty earn~~ **RESOLVED**: per line `floor(item_total / 100)` — 1 point per full 100 EGP, `points_per_pound` setting unused in formula.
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
