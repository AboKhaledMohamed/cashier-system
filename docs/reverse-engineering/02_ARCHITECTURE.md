# 02 — Architecture

## Process architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Electron main process (Node.js)                              │
│  electron/main.js                                            │
│   ├─ BrowserWindow (1400x900, min 1024x700, no menu bar)     │
│   ├─ electron/database.js — better-sqlite3 singleton (WAL)   │
│   ├─ electron/handlers/*.js — 17 modules, ~90 ipcMain.handle │
│   └─ Auto-backup scheduler (setInterval 1h + startup 30s)    │
└──────────────▲──────────────────────────────────────────────┘
               │ IPC invoke/handle (contextBridge)
┌──────────────┴──────────────────────────────────────────────┐
│ Renderer (Chromium) — React 18 SPA, HashRouter               │
│  src/app/App.tsx → routes.tsx                                │
│   ├─ context/ShopContext.tsx — central state, loads via IPC  │
│   ├─ pages/*.tsx — 13 pages                                  │
│   ├─ components/ (Layout, Sidebar, Header, ui/* shadcn-style)│
│   └─ api/index.ts — typed wrapper over window.electronAPI    │
└──────────────────────────────────────────────────────────────┘
```

## Module map

| Module | Responsibility |
|---|---|
| `electron/main.js` | window lifecycle, DB init, backup scheduling, startup error dialog |
| `electron/database.js` | schema DDL, 7 migrations, seed (admin user, 1 category, 7 expense categories), PBKDF2 password hashing, `generateId` |
| `electron/preload.js` | exposes `electronAPI` with 16 namespaces |
| `electron/handlers/` | auth, users, categories, products, customers, suppliers, invoices, returns, purchases, expenses, cashSessions, payments, inventory, reports, settings, audit (+notifications+backup), index registrar |
| `src/app/context/ShopContext.tsx` | React state: currentUser, settings, products, customers, categories, session, notifications, dashboard stats; loaders |
| `src/app/hooks/usePermissions.tsx` | permission checks against currentUser |
| `src/app/utils/` | toast helpers, currency/number/phone formatters |

## Key dependencies (runtime)

- **better-sqlite3 ^11.10.0** — native module, synchronous SQLite. Packaged unpacked from asar.
- **bcrypt ^5.1.1** — listed & unpacked but **not actually used**; hashing is PBKDF2 via node `crypto` in `database.js`.
- Electron 33, electron-builder 25, Vite 6, React 18.3, react-router 7 (HashRouter for `file://`).
- UI: Radix primitives, MUI 7, lucide-react, recharts, sonner, tailwind 4, i18next (installed; app text is hardcoded Arabic), motion, react-dnd, others. Many are dead weight for a WPF port.

## Mermaid — sale flow

```mermaid
sequenceDiagram
  participant U as Cashier
  participant POS as POSPage.tsx
  participant Ctx as ShopContext
  participant Pre as preload electronAPI
  participant H as invoices.js handler
  participant DB as SQLite

  U->>POS: scan barcode / click product
  POS->>POS: cart state (qty, discounts, tax, loyalty)
  U->>POS: F12 complete+print
  POS->>Pre: invoices.create(data)
  Pre->>H: ipcMain.handle('invoices:create')
  H->>DB: transaction: insert invoice+items, deduct stock,
         insert movements, update customer debt/loyalty,
         update cash session, insert audit + notifications
  DB-->>H: saved invoice (real number F-xxx)
  H-->>POS: invoice
  POS->>Ctx: loadProducts(), loadTodayStats()
  POS->>POS: show receipt → window.print()
```

## Data flow general pattern

`React view → component event → window.electronAPI.X.y() → ipcRenderer.invoke('X:y') → handler in electron/handlers → better-sqlite3 (transaction) → result → React state refresh via ShopContext loaders → visible UI update`.

There are no push events main→renderer; renderer re-fetches after mutations. No websockets, no network calls, no external services — fully offline.
