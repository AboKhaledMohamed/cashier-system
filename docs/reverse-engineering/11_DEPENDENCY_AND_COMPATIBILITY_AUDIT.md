# 11 — Dependency and Compatibility Audit

## Original dependency inventory (runtime-relevant only)

| Package | Version | Purpose | License | .NET replacement |
|---|---|---|---|---|
| better-sqlite3 | ^11.10.0 | SQLite embedded DB (native) | MIT | System.Data.SQLite or Microsoft.Data.Sqlite (see below) |
| bcrypt | ^5.1.1 | present but **unused** | MIT | none (PBKDF2 via .NET `Rfc2898DeriveBytes`) |
| electron | ^33.4.11 | shell | MIT | WPF/.NET Framework 4.8 runtime |
| react / react-router 7 | 18.3 / 7.13 | UI SPA | MIT | WPF views + navigation |
| @mui/material 7, radix-ui kit | — | widgets | MIT | WPF native controls + styling |
| recharts | 2.15 | dashboard charts | MIT | LiveCharts/WpfPlot or custom drawing; Simple alternative: OxyPlot (net48 OK) |
| lucide-react / icons | 0.487 | icons | ISC | Segoe MDL2/Fluent icons or embedded PNGs |
| sonner | 2.0 | toasts | MIT | custom toast/notification control |
| i18next | 25 | installed but UI is hardcoded Arabic | MIT | resx resources or hardcoded Arabic initially |
| tailwind 4 | 4.1 | styling | MIT | WPF styles/resource dictionaries |
| date-fns, clsx, cmdk, vaul, motion, embla, react-dnd, input-otp, react-slick, react-popper, react-day-picker, react-hook-form, canvas-confetti, next-themes | — | assorted UI sugar | — | mostly droppable; reimplement only used behaviors |

## Windows 7 SP1 / .NET Framework 4.8 compatibility analysis

### Critical decision: SQLite library

| Candidate | net48 support | x86 native | Win7 SP1 | Verdict |
|---|---|---|---|---|
| **System.Data.SQLite 1.0.118/119** | yes (net46 binaries work) | yes, mixed-mode x86/x64 | yes | **Recommended** — mature, single-file mixed-mode interop |
| Microsoft.Data.Sqlite 6.0.x | net461+ via netstandard2.0 | eSQLite3 native x86 available | mostly, but requires VC++ runtime 2015-2022 on Win7 | viable but more deployment friction |
| Microsoft.Data.Sqlite ≥7/8 | drops netfx support gradually | — | risky | avoid |

VC++ redistributable note: System.Data.SQLite mixed-mode also needs MSVC runtime statically linked (it is — static). Confirm during spike.

### .NET Framework 4.8 on Windows 7 SP1

- Supported, requires SP1 + specific updates (KB3140245 chain historically; installer should bundle offline ndp48 redist ~111 MB or use web bootstrapper).
- TLS: nothing network-dependent in app — irrelevant.

### Other compatibility constraints

- WPF is fully available on net48/Win7. RTL (`FlowDirection="RightToLeft"`) supported.
- Printing: `System.Printing` + `PrintDialog` native Win32 — works on Win7. Thermal receipt via raw `PrintDocument` or POS driver; verify with user's printer model — OPEN QUESTION.
- No WebView2, no WinRT, no Windows App SDK — per constraints.
- C# language version: 7.3 max for net48 with classic compiler; can use newer with LangVersion but keep conservative syntax.
- Single x86 build preferred: confirm System.Data.SQLite x86 mixed assembly. If any dependency turns out x64-only → STOP and escalate per migration rules.

### Font/RTL rendering

Original uses Cairo/Tajawal web fonts. WPF fallback: install/bundle Cairo font (OFL license — embedding allowed with license copy) or use Segoe UI (good Arabic support, no install needed on Win7+).

## License audit

All runtime deps MIT/ISC/BSD — permissive. No GPL contamination. SQLite itself is public domain. System.Data.SQLite is public domain. Cairo/Tajawal fonts: SIL OFL.

## High-risk items

1. Arabic string enums in DB — must round-trip exactly (encoding UTF-8).
2. better-sqlite3 WAL file reuse: the .NET app can open the same DB file — validate schema compatibility by reading `user_version`/`schema_version` on first run.
3. PBKDF2 verification must match exactly (hex lowercase, `salt:hash` split) so existing passwords keep working — implement byte-identical verification in C#.
