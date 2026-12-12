# SysWrench — Official Windows Releases

[![Download Page](https://img.shields.io/badge/Download%20Page-sylvester--hentero.github.io-2563eb?style=for-the-badge)](https://sylvester-hentero.github.io/SysWrench-Releases/)
[![Latest Release](https://img.shields.io/github/v/release/sylvester-hentero/SysWrench-Releases?label=Latest%20Version&style=for-the-badge&color=0f766e)](https://github.com/sylvester-hentero/SysWrench-Releases/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078d4?style=for-the-badge)](https://sylvester-hentero.github.io/SysWrench-Releases/)
[![Telemetry](https://img.shields.io/badge/Telemetry%20%26%20Ads-Zero-16a34a?style=for-the-badge)](https://sylvester-hentero.github.io/SysWrench-Releases/)

**SysWrench** *(formerly FastFind)* is an ultra-fast Windows 10/11 power utility suite built with Rust + Tauri combining **instant NTFS `$MFT` search & Disk Usage treemap**, **Sysinternals-style Live Diagnostics**, **PowerToys-class Capture/OCR/Clipboard/Env Studio**, **Offline Media & Scan-to-PDF tools**, and a **100% reversible Windows Debloat, Repair & Cleaner suite** — with zero ads, zero telemetry, and zero paywalls.

> **Binary Releases Only:** This repository hosts **official compiled Windows releases, package manager manifests, and the GitHub Pages download site (`docs/index.html`) only** — no application source code is published here.

---

## Download SysWrench

### **[Open the Clean Download Page →](https://sylvester-hentero.github.io/SysWrench-Releases/)**

The download page automatically binds the latest published release with direct download buttons for each Windows package (or browse all versions on the [GitHub Releases](https://github.com/sylvester-hentero/SysWrench-Releases/releases) page):

| Package | File Pattern | Best For |
| :--- | :--- | :--- |
| **Windows Installer (NSIS)** | `SysWrench_*_x64-setup.exe` | **Recommended Desktop Install** — `currentUser` installer with Start Menu shortcut, 1-click Minisign in-app auto-updates, and automatic FastFind migration. |
| **Portable (ZIP)** | `SysWrench-v*-Windows-x64-Portable.zip` | **Testers, USB & Zero-Install** — unzip anywhere and run `SysWrench.exe`, `sw.exe` CLI, and optional `syswrench-svc.exe`. |
| **Enterprise Installer (MSI)** | `SysWrench_*_x64_en-US.msi` | **MSI / IT Deployment** — standard Microsoft Installer package. |
| **Checksums** | `SHA256SUMS.txt` | Verify file integrity via `Get-FileHash` in PowerShell. |

### Install via Scoop or WinGet

```powershell
# Scoop (adds SysWrench.exe and sw.exe CLI to PATH)
scoop bucket add syswrench https://github.com/sylvester-hentero/SysWrench-Releases
scoop install syswrench/syswrench
```

Verified WinGet v1.6 manifests (`winget/SysWrench.SysWrench*.yaml`) are published automatically with each release and can also be validated or submitted with `winget validate --manifest .\winget`.

---

## Upgrading from FastFind (Automatic In-Place Migration)

**FastFind v3.x was renamed to SysWrench starting with v4.0.0.** Existing FastFind users replace FastFind cleanly in place without losing configuration, index data, or history:

- **Installed FastFind (NSIS / Auto-Updater):** Running `SysWrench_*_x64-setup.exe` (or accepting the v4.0.0 bridge update in FastFind) stops running `FastFind.exe`/`FastFindSvc`, preserves your config/data from `%APPDATA%\FastFind` and `%LOCALAPPDATA%\FastFind`, silently removes the legacy FastFind install and shortcuts, and installs SysWrench.
- **First-Launch Migration:** On startup, SysWrench migrates legacy configuration, search index/history/logs, HKCU Explorer context menu verbs, `fastfind://` → `syswrench://` deep links, `Run` autostart, and `FastFindSvc` → `SysWrenchSvc`.
- **Portable ZIP Users:** When upgrading via the bridge Portable ZIP (or placing `SysWrench.exe` in a legacy `FastFind-Portable` folder), SysWrench automatically renames `FastFind.exe` → `SysWrench.exe`, `ff.exe` → `sw.exe`, and `fastfind-svc.exe` → `syswrench-svc.exe` and switches future checks to `SysWrench-Releases`.

---

## Key Capabilities

1. **Instant Search, `Alt+Space` Spotlight & `sw.exe` CLI** — Direct raw NTFS `$MFT` scanning (~1–3 s/M files when elevated) + live USN Change Journal updates, fallback scanning for USB/network/UNC paths, full-text PDF/Office search, Space Quick Look, F2 Batch Rename, 60 fps Disk Usage Treemap, and duplicate finder with perceptual `dHash` & BLAKE3 hard-linking.
2. **Sysinternals-Style Live Suite** — Virtualized Process Explorer Pro (with "Why is my PC slow right now?"), Live Network Monitor & 1-click reversible `SysWrench`-grouped Windows Firewall blocker, SetupDi Device & USB Ghost Inspector, Wi-Fi / LAN / ICMP Diagnostics, and SMART/NVMe Disk Health Pro.
3. **Native Productivity Suite** — DPAPI-encrypted Clipboard History & Pinboard Pro (`Win+Shift+V`), Screen Capture/Annotate/Offline WinRT OCR & QR decode, Color Picker 8x Loupe & DPI Ruler, Keep-Awake & Power Timers, Env Vars & PATH Studio, NTFS Link Manager, Window Tools, and marker-safe Hosts Editor.
4. **Offline Media & Document Toolkit + Native Scan to PDF** — Batch Image Converter (JPEG/PNG/WebP/BMP/GIF/ICO + WIC HEIC/AVIF), Offline PDF merge/split/rotate/compress/images-to-PDF, USB & Wi-Fi Scanner-to-Searchable-PDF via WinRT OCR, Hash Verifier, Safe Archive Studio, and Bulk File Splitter (`.swsplit.json`).
5. **Fresh PC Kit, Reversible Debloat & Safe Cleaner** — 60-app curated WinGet `.swkit` installer, journaled Debloat Studio with System Restore Points & 1-click Undo, Settings Migration (`.swmigrate` with Wi-Fi keys strictly stripped), Windows Update Pause/KB control, Guided `sfc`/`DISM` Repair, 80+ App Deep Clean, and `winapp2.ini` / Community Rules (`*.swrules.json`).
6. **Command Center, Smart Advisor & Zero-UAC Service** — 7-workspace Tool Hub (`Ctrl+K` Command Palette, `syswrench://tool/<id>` links), Diagnostics Pro, Autopilot, offline `.swreport` Multi-PC Fleet Dashboard, and optional `SysWrenchSvc` SCM background service.

---

## Quick Tips for Windows Users

- **Administrator Mode (Optional):** Right-click `SysWrench.exe` → **Run as administrator** (or install optional `SysWrenchSvc` inside the app) for 1–3 s raw NTFS `$MFT` indexing, live USN updates, DISM/CompactOS, SMART health counters, and Restore Point automation.
- **SmartScreen Notice:** Release assets include cryptographic **Minisign Ed25519** signatures for verified in-app updates. If Windows Defender SmartScreen prompts on first download, verify the file against `SHA256SUMS.txt` and click **More info → Run anyway**.
- **Issues & Feedback:** Open an issue in [SysWrench-Releases Issues](https://github.com/sylvester-hentero/SysWrench-Releases/issues) with your Windows 10/11 build and SysWrench version.
