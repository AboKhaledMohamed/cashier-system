# 00 — Executive Overview

## Purpose

**نظام الكاشير الذكي (Smart Cashier / SmartPOS)** is an Arabic-language, RTL, offline-first Point-of-Sale desktop application for a small retail shop (Egyptian market, currency EGP "ج.م"). It is built with **React 18 + Vite + Tailwind (renderer)** inside **Electron 33**, with a **better-sqlite3** embedded database in the Electron main process. Packaged for Windows with electron-builder/NSIS.

## Target users

Small-shop owner (admin), manager, and cashiers. All UI text is Arabic; the permission model supports three roles (`admin`, `manager`, `cashier`) with ~25 granular permission flags.

## Major capabilities

| Area | Capability |
|---|---|
| POS | Barcode/name search, cart, per-item & invoice discounts, VAT (inclusive/exclusive), loyalty points earn/redeem, cash & credit (آجل) payment, partial payment, suspended invoices, receipt printing (browser `window.print()`), keyboard-driven workflow (F2/F4/F9/F10/F12) |
| Inventory | Products (rich metadata: expiry, storage type, units, wholesale/min price), categories, stock movements ledger, manual adjustments (جرد), low-stock & expiry alerts |
| Sales docs | Invoices with auto-numbering `F-001`, void, hard delete, return workflow (`R-001`) with partial return validation |
| Purchases | Supplier invoices `P-001`, draft/received status, stock-in with cost update, supplier balance tracking |
| Customers/Suppliers | CRUD, credit limits, trust levels, blacklisting, debt ledgers, collections (تحصيل) and payments (سداد) |
| Cash register | Open/close cash sessions, expected vs. actual drawer, variance, per-session sales/expenses/collections |
| Expenses | Categorized daily expenses linked to cash session |
| Reports | Dashboard KPIs, sales/products/customers/suppliers/expenses/profit reports, 7-day chart, printable |
| System | User management with RBAC, audit log, notifications, automatic + manual SQLite file backups, settings (shop, tax, loyalty, backup, receipt) |

## Entry points

- `electron/main.js` — Electron main: window, DB init, backup scheduler
- `electron/preload.js` — contextBridge API `window.electronAPI` (~90 IPC methods)
- `electron/handlers/*.js` — 17 handler modules, all business logic and SQL
- `electron/database.js` — schema, migrations, seed, password hashing
- `src/main.tsx` → `src/app/App.tsx` → `src/app/routes.tsx` (HashRouter, 13 routes)
- `src/app/context/ShopContext.tsx` — central React state loading via IPC

## Confidence level

**High** for backend behavior: every IPC handler, the full schema, migrations, and the POS sale flow were read line-by-line. **Medium** for fine visual details of secondary pages (Customers/Suppliers/Purchases/Reports internals were scanned structurally, not line-by-line). No runtime observation was performed (Linux analysis machine, no Windows run). Details in `OPEN_QUESTIONS_AND_ASSUMPTIONS.md`.
