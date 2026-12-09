# 06 — Interprocess and External Integrations

## IPC surface

One bridge: `window.electronAPI` exposed via `contextBridge` in `electron/preload.js`. All calls are `ipcRenderer.invoke` → `ipcMain.handle` request/response. **No** `send`/`on` push channels, no main→renderer events.

Namespaces and channels (89 total):

| Namespace | Channels |
|---|---|
| auth | login, logout, changePassword, forcePasswordChange |
| settings | get, update |
| users | getAll, getById, create, update, delete, toggleActive |
| categories | getAll, create, update, delete |
| products | getAll, getById, getByBarcode, create, update, delete, updateStock, getLowStock, getExpiringSoon, search |
| customers | getAll, getById, create, update, delete, search, getDebtors, getDebtHistory |
| suppliers | getAll, getById, create, update, delete |
| invoices | getAll, getById, create, void, delete, getByCustomer, getNextNumber, getSuspended, suspend, resumeSuspended, deleteSuspended |
| returns | getAll, getById, create, delete, getByInvoice |
| purchases | getAll, getById, create, update, delete, getNextNumber |
| expenses | getAll, create, update, delete, getCategories, createCategory |
| cashSessions | getAll, getCurrent, open, close, getById |
| payments | getAll, create, getByParty |
| inventory | getStockMovements, createAdjustment, getAdjustments |
| reports | getDailySummary, getSalesReport, getProductsReport, getCustomersReport, getSuppliersReport, getExpensesReport, getProfitReport, getDashboardStats |
| audit | getAll |
| notifications | getAll, getUnread, markRead, markAllRead, delete |
| backup | create, getLog, restore, selectFolder |

## OS integrations

| Integration | Where | Notes |
|---|---|---|
| File system | DB file, backup copy/cleanup, folder creation | `fs` in main process only |
| Native dialogs | `dialog.showOpenDialog` (backup folder picker), `dialog.showErrorBox` (fatal startup error) | electron API |
| Printing | `window.print()` in renderer — Chromium print preview / silent system dialog | receipt + reports printing |
| Native module | better-sqlite3 `.node` binary, unpacked from asar, rebuilt per Electron ABI (`@electron/rebuild`) | x86/x64 native bitness matters |
| Tray / hotkeys / startup / notifications OS-level | **None** — no tray, no global hotkeys, no autostart, no Windows toast notifications | confirmed absent in main.js |

## External services

**None.** No HTTP calls, no update mechanism (no electron-updater), no telemetry, no licensing, no cloud sync. Fully offline.

## Child processes / shell

**None.** No `child_process`, no PowerShell/CMD/registry access anywhere in the app code.

## .NET replacement guidance

The entire IPC layer collapses into direct in-process service calls in a single-process WPF app. The only OS integrations to reproduce: file copy/backup, a folder-picker dialog, and printing (WPF `PrintDocument`/`PrintDialog` instead of browser print). Receipt printing should be implemented with proper 58/80mm thermal formatting rather than imitating `window.print()`.
