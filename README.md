# myMouse

A lightweight, native macOS menu-bar utility that helps you instantly **locate** and **center** your mouse cursor across large, ultrawide, and multi-monitor displays.

> This repository hosts official signed and notarized binary releases of **myMouse** and serves as its public issue tracker and update feed. GitHub's auto-generated *Source code* links on each release contain only this README — download `myMouse-vX.Y.Z-macos.dmg` to install.

## Download & Install

1. Open the [**Latest Release**](https://github.com/STEAMforVietnam/myMouse-releases/releases/latest) page and download `myMouse-vX.Y.Z-macos.dmg`.
2. Open the disk image and drag **myMouse.app** into **Applications**.
3. Launch **myMouse** from Applications — it lives quietly in your menu bar (no Dock icon).

**Requirements:** macOS 14.0 (Sonoma) or later on Apple Silicon (`arm64`).

## Features

- **Locate Cursor (`⌃⌥L`, customizable):** Plays an unmistakable, click-through **Expanding Radar** animation at your cursor — even over fullscreen apps and across every Space. Supports outward or inward rings, custom color, radius, duration, ring count, and respects macOS **Reduce Motion**.
- **Center Cursor (`⌃⌥C`, customizable):** Warps your cursor directly to the center of your focused window's display, your cursor's current display, or cycles across connected displays.
- **No Extra Permissions Required:** Works out of the box without Accessibility or Input Monitoring prompts.
- **Verified Software Updates:** Checks for updates daily and shows a subtle dot on the menu-bar icon when a new version is available. Every update is verified over HTTPS against its published SHA-256 checksum and Apple Developer ID signature before installation.

## Verifying a Download

Every release is signed with **Developer ID Application: STEAM for Vietnam Foundation**, notarized by Apple, and published alongside a `SHA256SUMS.txt` file.

```bash
# Verify the downloaded archive checksum
shasum -a 256 --ignore-missing -c SHA256SUMS.txt

# Verify Gatekeeper and notarization on the installed app
spctl -a -vv /Applications/myMouse.app
```

## Feedback & Bug Reports

Found a bug or have a suggestion? Open an issue in the [**Issues**](https://github.com/STEAMforVietnam/myMouse-releases/issues) tab (or click **Report an Issue** in **Settings → About**).
