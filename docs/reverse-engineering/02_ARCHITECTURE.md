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

## Mermaid — startup and shutdown

```mermaid
flowchart TD
  A[app.whenReady] --> B[compute dbPath %LOCALAPPDATA%/smartpos/smartpos.db]
  B --> C[initDatabase: mkdir, open better-sqlite3, pragmas WAL/FK/UTF8/busy_timeout]
  C --> D[ensureShopSettingsColumns: backward-compat ALTERs]
  D --> E[createSchema: CREATE TABLE IF NOT EXISTS x17 + views + trigger]
  E --> F[runMigrations 2..7, tracked in schema_version]
  F --> G[seedData: admin user + category + expense cats, only if no admin]
  G --> H[registerAllHandlers: 17 modules ~90 ipcMain.handle]
  H --> I[setupAutoBackup: setInterval 1h + setTimeout 30s]
  I --> J[createWindow 1400x900, preload, contextIsolation]
  J --> K{isDev?}
  K -->|dev| L[loadURL localhost:3000 + devtools]
  K -->|prod| M[loadFile dist/index.html]
  L --> N[ready-to-show -> show]
  M --> N
  X[window-all-closed] --> Y[db.close + app.quit]
  ERR[any startup error] --> Z[dialog.showErrorBox Arabic + app.quit]
```

## Mermaid — IPC structure

```mermaid
flowchart LR
  subgraph Renderer
    P[POSPage/...] --> CTX[ShopContext loaders]
    P --> API[api/index.ts typed wrapper]
    CTX --> API
    API --> PRE[window.electronAPI - preload contextBridge]
  end
  subgraph Main
    PRE -->|invoke 'domain:method'| HND[handlers/*.js]
    HND -->|validation Arabic errors| TXN[db.transaction]
    TXN --> DB[(SQLite WAL)]
    HND -->|throw Error| PRE
  end
  HND -->|result object| PRE --> P
  P -->|reload affected collections| CTX
```

## Mermaid — data flow & persistence (sale example)

```mermaid
flowchart TD
  UI[Cashier input: scan/click/qty/discount] --> STATE[React cart state - client-side calc]
  STATE --> CALC[calculateCart: subtotal, item discounts, invoice discount, tax, points, total]
  CALC --> PAY{payment method}
  PAY -->|cash| V1[paid >= total? change calc]
  PAY -->|credit| V2[customer required, paid < total]
  V1 --> CALL[api.invoices.create payload]
  V2 --> CALL
  CALL --> TRX[(SQLite transaction)]
  TRX --> R1[invoices row F-xxx]
  TRX --> R2[invoice_items rows]
  TRX --> R3[products.stock -= qty]
  TRX --> R4[stock_movements rows]
  TRX --> R5[customers balances/loyalty]
  TRX --> R6[cash_sessions totals]
  TRX --> R7[audit_log row]
  TRX --> R8[notifications if low stock]
  TRX --> RESP[saved invoice]
  RESP --> UI2[receipt modal + optional print]
  RESP --> REFRESH[loadProducts + dashboard stats reload]
```
