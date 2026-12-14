# Haloa Tool GitHub Release & Distribution Guide

> Internal checklist for publishing and maintaining the `Mazrer/Haloa-Tool` closed-source distribution repository.

## 1. GitHub Repository Setup

- **Owner / Repo Name:** `Mazrer/Haloa-Tool` (Public)
- **Website Field:** `https://haloa.cc/zh-hans/apps/haloa/` *(update to `https://haloa.cc/en/apps/haloa/` once the English landing page is live)*
- **Description (copy-paste):**
  > Free, notarized macOS menu bar system monitor, animated CPU runner, dual-fan controller & steady thermal ranking.
- **Recommended Topics (for GitHub search & discovery):**
  `macos`, `menubar`, `system-monitor`, `fan-control`, `apple-silicon`, `swiftui`, `runcat`, `free-mac-app`

## 2. First-Time Push to GitHub

After creating an empty `Haloa-Tool` repository under `github.com/Mazrer` (without README/license):

```bash
cd /Users/marzerwong/Developer/04-Web-And-Releases/Haloa-Tool
git remote add origin ssh://git@ssh.github.com:443/Mazrer/Haloa-Tool.git
git push -u origin main
```

## 3. Publishing a Notarized Release

1. Build a **Universal (arm64 + x86_64)** Release DMG, sign with `Developer ID Application`, and notarize & staple via `notarytool` + `stapler`.
2. Compute SHA-256:
   ```bash
   shasum -a 256 Haloa-Tool-<version>-macOS-universal.dmg
   ```
3. Create a GitHub Release tagged `v<version>` (for example `v1.0.3`):
   - Upload `Haloa-Tool-<version>-macOS-universal.dmg`.
   - Include concise English + Chinese release notes, minimum macOS requirement (`macOS 14.0+`), and the SHA-256 checksum.
4. Direct download URL for overseas website & `latest.json`:
   ```text
   https://github.com/Mazrer/Haloa-Tool/releases/latest/download/Haloa-Tool-<version>-macOS-universal.dmg
   ```
   *(Or host the exact same DMG on `https://dl.haloa.cc/` via Cloudflare R2.)*

## 4. Free Overseas Exposure Checklist (No Paid Ads)

Complete these after **English UI localization** + **English landing page (`haloa.cc/en/apps/haloa/`)** + **first notarized GitHub Release** are live:

1. **Product Hunt** — Launch with `hero-showcase.png` + interactive demo link (`haloa.cc`).
2. **Reddit (`r/macapps`, `r/mac`)** — Honest indie share highlighting 100% free, Apple notarized, no subscription, animated menu bar runner + dual-fan control.
3. **Directory Listings** — Submit to **AlternativeTo** (alternatives to iStat Menus / Macs Fan Control / RunCat), **MacUpdate**, and **`jaywcjlove/awesome-mac`**.
4. **Homebrew Cask** — Once stable, open a PR to `Homebrew/homebrew-cask` using the GitHub Release DMG URL and SHA-256.
