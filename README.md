# PerfMon v2.5.0 (`PM`) — Rust + Tauri v2 Native Suite

**Rust + Tauri v2 Native Task Manager, Sub-Millisecond Mach Telemetry & Desktop HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

PerfMon v2.5.0 upgrades the core runtime to a unified Rust + Tauri v2 native architecture across macOS and iOS—delivering a ~4.7 MB native binary footprint, sub-millisecond Mach/BSD hardware polling, negligible background CPU/RAM overhead, a full custom widget studio (tabbed Main/Header/Footer designer, toggleable chrome with full-card bleed, 12 telemetry card styles, custom Solid/Gradient/Wallpaper surfaces, multi-step undo & Copy Widget), magnetic 16pt desktop grid snapping, Dock-free background mode, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/PerfMon/releases/latest/download/PerfMon.dmg](https://github.com/LowEffortDigital/PerfMon/releases/latest/download/PerfMon.dmg)
- **All Releases**: [https://github.com/LowEffortDigital/PerfMon/releases](https://github.com/LowEffortDigital/PerfMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/perfmon.html](https://loweffort.digital/perfmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 50)

- **Unified Rust + Tauri v2 Architecture**: Re-engineered with a shared native Rust core (`rustc 1.100`, `tauri v2`, Mach/BSD/POSIX C FFI) targeting both **macOS 14+** and **iOS / iPadOS 16+** from a single high-performance codebase.
- **Ultra-Lightweight Footprint**: Native release binary reduced to ~5–9 MB with sub-millisecond IPC, minimal RSS footprint, and near-zero idle CPU overhead.
- **Desktop HUD & Multi-Monitor Parity**: Borderless Liquid Glass desktop HUD windows with `kCGDesktopIconWindowLevel + 2` wallpaper pinning or `NSFloatingWindowLevel` always-on-top mode, magnetic `16pt` desktop grid snapping (`18pt` screen margin), click-through support, and Dock-free accessory mode (`NSApplicationActivationPolicyAccessory`).
- **Low Effort Suite Style Sync**: Instant cross-app synchronization (`~/Library/Application Support/LowEffortSuite/theme_sync.json`) of 9 Studio Color Themes, custom accent swatches, suite monograms (`PM`, `EM`, `VM`, `WM`), and HUD opacity across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Highlighted Capabilities

- **Rust + Tauri v2 Native Engine**
- **~4.7 MB Ultra-Light Binary**
- **macOS & iOS Native Parity**
- **Low Effort Suite Theme & Icon Sync**
- **Active-Screen Multi-Display Widgets**
- **Per-Process & Socket Net Speeds**
- **Visual Widget Gallery**
- **12 Telemetry Card & Graph Styles**
- **Magnetic 16pt Desktop Grid Snap**
- **Dock-Free Background Mode**
- **Tabbed Main/Header/Footer Studio**
- **Sortable / Resizable Columns**
- **Modular Custom Desktop HUDs**
- **Menu Bar Builder (PM Icon)**
- **Apple Silicon GPU & Core Grids**
- **Privacy-First Local Execution**

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
