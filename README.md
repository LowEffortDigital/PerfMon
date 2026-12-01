# PerfMon v2.5.0 (`PM`) — Native Task Manager & Hardware Telemetry Suite

**Native macOS & iOS Task Manager, Sub-Millisecond Mach Telemetry & Desktop HUD Suite — by [Low Effort Digital](https://loweffort.digital).**

PerfMon v2.5.0 delivers a ~4.7 MB native binary footprint across macOS and iOS, sub-millisecond Mach/BSD hardware polling, negligible background CPU/RAM overhead, a full custom widget studio (tabbed Main/Header/Footer designer, toggleable chrome with full-card bleed, 8 telemetry chart styles, custom Solid/Gradient/Wallpaper surfaces, 30-step undo & Copy Widget), magnetic 16pt desktop grid snapping, Dock-free accessory mode, per-process/socket network speeds, USB/Thunderbolt power & bottleneck diagnostics, startup manager, and Low Effort Suite theme sync.

---

## Downloads

- **macOS Universal/Apple Silicon Disk Image (`.dmg`, macOS 14+)**: [https://github.com/LowEffortDigital/PerfMon/releases/latest/download/PerfMon.dmg](https://github.com/LowEffortDigital/PerfMon/releases/latest/download/PerfMon.dmg)
- **All Releases**: [https://github.com/LowEffortDigital/PerfMon/releases](https://github.com/LowEffortDigital/PerfMon/releases)
- **Product Overview & Documentation**: [https://loweffort.digital/perfmon.html](https://loweffort.digital/perfmon.html)

---

## What's New in v2.5 (`v2.5.0`, Build 56)

- **Unified Native Architecture**: Shared native core (Mach/BSD/POSIX C FFI & IOKit) targeting both **macOS 14+** and **iOS / iPadOS 16+** from a single high-performance codebase.
- **Ultra-Lightweight Footprint**: Native release binary (~5 MB) with sub-millisecond hardware sampling, minimal RSS footprint, and near-zero idle CPU overhead.
- **Full 7-Tab Telemetry Suite**: Processes (19 customizable columns + secondary filters + trace recorder), Performance (per-core live waveforms, 5-segment RAM composition, per-volume & GPU specs), Disk Topology Map, Network Connection Flow Map (Reverse DNS PTR + Cloud Org badges), Devices & Buses (USB/Thunderbolt mA·W power & bottleneck health), Startup Apps Manager, and 5-section Settings.
- **Desktop HUD & Multi-Monitor Parity**: Borderless Liquid Glass desktop HUD windows with `kCGDesktopIconWindowLevel + 2` wallpaper pinning or `NSFloatingWindowLevel` always-on-top mode, magnetic `16pt` desktop grid snapping (`18pt` screen margin), click-through support, and Dock-free accessory mode (`NSApplicationActivationPolicyAccessory`).
- **Low Effort Suite Style Sync**: Instant cross-app synchronization of Studio Color Themes, custom accent swatches, suite monograms (`PM`, `EM`, `VM`, `WM`), and HUD opacity across **PerfMon**, **EventMon**, **VolMon**, and **WebMon**.

---

## Highlighted Capabilities

- **Native Mach & IOKit Engine**
- **~5 MB Ultra-Light Binary**
- **macOS & iOS Native Parity**
- **Low Effort Suite Theme & Icon Sync**
- **Active-Screen Multi-Display Widgets**
- **Per-Process & Socket Net Speeds**
- **Visual Widget Gallery**
- **8 Telemetry Chart & Card Styles**
- **Magnetic 16pt Desktop Grid Snap**
- **Dock-Free Background Mode**
- **Tabbed Main/Header/Footer Studio**
- **Sortable / Resizable Columns**
- **Modular Custom Desktop HUDs**
- **Menu Bar Builder (PM Icon)**
- **USB / Thunderbolt Power & Bus Health**
- **Startup & LaunchAgent Manager**
- **Apple Silicon GPU & Core Grids**
- **Privacy-First Local Execution**

---

## Privacy & License

- **100% On-Device Execution**: Zero cloud accounts required, zero third-party analytics SDKs, and zero PII harvesting. See [PRIVACY.md](PRIVACY.md) and [FEATURE_GUIDE.md](FEATURE_GUIDE.md).
- Licensed under the [MIT License](LICENSE) — Copyright © 2026 Low Effort Design Studios / Low Effort Digital.
