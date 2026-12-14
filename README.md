<div align="center">

<img src="assets/icon.png" width="88" height="88" alt="Haloa Tool Icon" />

# Haloa Tool

**A free, notarized macOS menu bar utility combining real-time system monitoring, dynamic menu bar animations, dual-fan control, steady thermal ranking, and per-app resource management.**

English | [简体中文](README.zh-CN.md)

[![Platform](https://img.shields.io/badge/macOS-14.0%2B-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://haloa.cc/zh-hans/apps/haloa/)
[![Architecture](https://img.shields.io/badge/Arch-Apple%20Silicon%20%26%20Intel-34C759?style=flat-square)](#installation--security)
[![Price](https://img.shields.io/badge/Price-100%25%20Free-FF9500?style=flat-square)](https://haloa.cc/zh-hans/apps/haloa/)
[![Signed & Notarized](https://img.shields.io/badge/Apple-Notarized-5856D6?style=flat-square)](#installation--security)
[![Website](https://img.shields.io/badge/Website-haloa.cc-1D2C4A?style=flat-square)](https://haloa.cc/zh-hans/apps/haloa/)

**[Official Website & Interactive Demo](https://haloa.cc/zh-hans/apps/haloa/)** &nbsp;·&nbsp; **[Download Latest Release](https://github.com/Mazrer/Haloa-Tool/releases/latest)** &nbsp;·&nbsp; **[Report a Bug](https://github.com/Mazrer/Haloa-Tool/issues/new/choose)**

</div>

<p align="center">
  <img src="assets/hero-showcase.png" alt="Haloa Tool Overview, Dual-Fan Control, and App Memory Manager" width="100%" />
</p>

---

## Why Haloa Tool?

Instead of running three separate menu bar tools for an animated CPU runner, hardware sensors/fans, and app memory cleanup, **Haloa Tool** brings them together in a clean native SwiftUI interface—completely **free**, with **no subscriptions, no ads, and no telemetry**.

> **Interactive Preview on the Web:** Try the browser-based desktop and menu bar simulation directly on the [Haloa Tool Official Page](https://haloa.cc/zh-hans/apps/haloa/) before installing. **Haloa Tool supports instant switching between English, Simplified Chinese (`简体中文`), and Traditional Chinese (`繁體中文`) right inside General Settings.**

---

## Key Features

### 1. Live System Overview & Menu Bar Animations
- **Independent Menu Bar Items:** Show a live animated runner (or rotating symbol) alongside crisp monospaced system metrics (`CPU`, `Memory`, `Storage`, `Battery`, and `Network ↑ / ↓` rates), or toggle them individually in Settings.
- **CPU-Driven Animation Speed:** Choose from **8 built-in animated characters** (`Cat`, `Dog`, `Slime`, `Water Drop`, `Coffee`, `Newton's Cradle`, `Engine`, `Mochi`), **4 rotating symbols**, or import your own **custom PNG frame sequences**.
- **At-a-Glance Metrics & Battery Status:** Real-time CPU usage, memory usage + pressure banner, physical interface upload/download speed (excluding loopback & virtual tunnel noise), battery status, disk occupancy, fan RPM, and VPN (`TUN` / proxy) state.

### 2. Dual-Fan Control & Steady Thermal Ranking
<p align="center">
  <img src="assets/fan-thermal.png" alt="Dual-Fan Speed Control and Steady Thermal Ranking" width="92%" />
</p>

- **Independent Left / Right Fan Control:** Switch between **System Control**, **Haloa Auto** (temperature-linked cooling), or **Low / Medium / High** speed presets on supported Macs, with Apple hardware thermal protection respected at all times.
- **Live Temperature Sensors:** Displays peak CPU / GPU die temperatures plus secondary sensors (`Battery`, `Storage`, `Airflow`, `Wireless`) in a compact layout.
- **Heat-Inertia Thermal Ranking:** Estimates sustained thermal load per app from kernel CPU time, idle wakeups, and disk writes using asymmetric heat accumulation—smoothing out 1–2s bursts so real sustained heat sources stay clear.
- **Zero Terminal Hacks Required:** Fan control uses an embedded privileged helper (`org.marzer.HaloaTool.FanControlHelper`) registered on demand via Apple's `SMAppService` only when you explicitly enable fan control. Read-only monitoring works right out of the box without installing the helper.

### 3. Per-App Network Bandwidth & Storage Insights
<p align="center">
  <img src="assets/monitor-network-storage.png" alt="Per-App Real-Time Network Bandwidth and Startup Disk Details" width="92%" />
</p>

- **Per-App Network Ranking:** Inspect which apps are consuming upload/download bandwidth in real time, including proxy traffic attribution and caching across quick reopens.
- **Startup Disk & Purgeable Space:** View startup volume name, file system (`APFS`), used/available/total capacity, and macOS purgeable space at a glance.
- **Safe External Drive Ejection:** Detects connected external disks and volumes and ejects them safely without force-unmounting busy apps.

### 4. App Memory / CPU Manager & Native Settings
<p align="center">
  <img src="assets/settings-window.png" alt="Haloa Tool Native Settings Window" width="92%" />
</p>

- **Top 10 Resource Consumers:** Quickly spot memory-heavy or CPU-heavy apps, batch-quit idle clutter, and shield critical apps with a **Protected Apps** list.
- **Smart Cache Reclaim:** One-click reclaim of purgeable memory caches without touching your personal files or closing open apps.
- **Native macOS Settings:** Configure appearance (`Light` / `Dark` / `System`), **UI language (`English` / `简体中文` / `繁體中文` / `Follow System`)**, Launch at Login, Dock icon visibility, sampling interval, and menu bar items.

---

## Multi-Language Interface

Switch instantly between **English**, **Traditional Chinese (`繁體中文`)**, and **Simplified Chinese (`简体中文`)** in **Settings → General → Language**—no restart required.

<p align="center">
  <img src="assets/showcase-en.png" alt="Haloa Tool English Interface" width="96%" />
</p>

<p align="center">
  <img src="assets/showcase-zh-hant.png" alt="Haloa Tool Traditional Chinese Interface" width="96%" />
</p>

---

## Installation & Security

1. **Download** the latest signed & Apple-notarized Universal `.dmg` (Apple Silicon + Intel) from **[GitHub Releases](https://github.com/Mazrer/Haloa-Tool/releases/latest)** or the **[Official Website](https://haloa.cc/zh-hans/apps/haloa/)**. *(Users in Mainland China can also scan via the official website for mirror/cloud-drive delivery.)*
2. **Install:** Open the DMG, drag `Haloa Tool.app` into `/Applications`, and launch it from `/Applications`.
3. **Requirements:** **macOS 14.0 (Sonoma) or later** · Apple Silicon & Intel.
4. **Trust & Safety:** Official release packages are signed with an Apple **Developer ID Application** certificate and **notarized by Apple**—never disable Gatekeeper or run `sudo` scripts from untrusted sources.

> **Using Fan Control:** Regular system monitoring works immediately without elevated privileges. If you want to adjust fan speeds on a Mac with controllable fans, open **Fan Speed** in the overview popover, enable fan control, and approve Haloa Tool in **System Settings → General → Login Items & Extensions**.

---

## Language Support

Haloa Tool supports **English**, **Simplified Chinese (`简体中文`)**, and **Traditional Chinese (`繁體中文`)** with instant switching in **General Settings** (plus automatic **Follow System** detection). Feedback or additional localization requests are welcome in [Issues](https://github.com/Mazrer/Haloa-Tool/issues).

---

## About This Repository

**Haloa Tool is 100% free software** and will never charge for subscriptions, licenses, or fan control unlocks.

- This repository serves as the **official public distribution hub** for signed/notarized releases, changelogs, documentation, and community issue tracking.
- Source code is kept private because the app depends directly on Haloa's internal shared UI kit (`MarzerUI`) used across our other macOS products.
- We deeply appreciate and properly credit every open-source project that inspired or powers parts of Haloa Tool in [`NOTICES.md`](NOTICES.md).

---

## Acknowledgments & Open Source Notices

Haloa Tool builds on or references insights from the following open-source projects—see [`NOTICES.md`](NOTICES.md) for full license attribution:

- **[RunCat Neo](https://github.com/runcat-dev/RunCatNeo)** *(Apache-2.0)* — Foundation architecture and menu bar runner system
- **[SystemInfoKit](https://github.com/Kyome22/SystemInfoKit)** *(Apache-2.0)* — System metrics & hardware data collection
- **[Stats](https://github.com/exelban/stats)** — Sensor mapping & SMC reference
- **[Vitals](https://github.com/imeelinew/Vitals)** — App resource management reference
- **[Kick](https://github.com/ofbakirci/kick)** — External storage & disk identity reference
- **[swift-async-algorithms](https://github.com/apple/swift-async-algorithms)** & **[swift-collections](https://github.com/apple/swift-collections)** *(Apache-2.0)*

---

<div align="center">

### Explore More Mac Apps by Haloa

Visit **[haloa.cc](https://haloa.cc/)** to discover other handcrafted macOS tools (AirCalendar, PasteNook, Clipture, TeachingInk, EchoKeys, LociMark, Haloa Astro).

Questions or feedback? Open an [Issue](https://github.com/Mazrer/Haloa-Tool/issues) or email **[hello@haloa.cc](mailto:hello@haloa.cc)**.

</div>
