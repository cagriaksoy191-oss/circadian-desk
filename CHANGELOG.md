# Changelog

All notable user-facing changes to **Circadian Desk** are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] — 2026-11-30

### Added
- **Planckian `2200K → 6500K` Color Temperature Slider Track:** Styled `#manualCctSlider` with physically mapped Kelvin-to-sRGB stops (`2200K` warm amber through `6500K` daylight cool) and a dynamic thumb color (`cctToHex`) matching the selected CCT in real time.
- **Clear `PEAK | PANEL` Control Separation:** Added crisp muted `PEAK` and `PANEL` micro-labels with a subtle vertical divider under the 24-hour curve so peak-nit (`Auto / 300 / 500 / 800`) and panel-spectrum (`Auto / W-LED / P3 / WOLED / QD-OLED`) controls are visually distinct.
- **Dedicated MSIX Startup Action Button:** Replaced the disabled toggle switch under Microsoft Store (MSIX) installations with a clean inline **`Open Startup Apps →`** button (`ms-settings:startupapps`) in both onboarding and the main dashboard while keeping full DOM compatibility.
- **Live Microsoft Store Distribution Links:** Updated public documentation and landing page with the approved Microsoft Store product link (`9NM27LBC38HN`) and automatic `winget install 9NM27LBC38HN --source msstore` command.
- **Persistent Project Architecture & Engineering Docs:** Added `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, and `docs/TESTING.md`.

### Fixed
- **Schedule Popover Auto-Close Bug (`Every Day` Mode):** Fixed an issue where the 2-second background `/api/state` poll closed an open time-picker popover while editing wake/sleep hours (`renderState()` now defers overwriting while a picker is active, and `setDashMode()` only closes popovers on explicit user interaction or real mode changes).
- **Brightness Slider Nit Consistency (`Y_lut` Compensation):** Aligned the live Brightness slider nit preview (`estNits`) with `photobiology.estimate_lut_luminance_retention()` across `wled_ips`, `p3_ips`, `woled`, and `qd_oled` panels so the slider readout matches the hero emitted-nit readout.

### Changed
- Bumped package, PyInstaller PE version, WinGet manifests, and MSIX manifest version from `1.0.0` (`1.0.0.0`) to `1.0.1` (`1.0.1.0`).

---

## [1.0.0] — 2026-11-27

### Added
- **Initial Public Release & Microsoft Store Certification (`9NM27LBC38HN`):**
  - **Physically Calibrated Photobiology Engine:** Continuous MIRED-space (`10^6 / K`) circadian curve, von Kries rate limiting (`<= 4.5 mired/min`), 8-second gentle first-evening activation glide, 1D-LUT white-luminance (`Y_lut`) double-dimming compensation, panel spectrum profiles (`W-LED IPS`, `DCI-P3 IPS`, `WOLED`, `QD-OLED`), mandatory `>= 42 nit` OLED hardware floor, and analytical EDID physical size ($\Omega_{\text{proj}}$) + gamut + bounded Dark/Light Mode (`AppsUseLightTheme`) corneal `m-EDI` estimation.
  - **Windows 11 `24H2/25H2/26H2` Display Pipeline:** Accurate `DISPLAYCONFIG_DEVICE_INFO_GET_ADVANCED_COLOR_INFO_2` (`type=15`) SDR / WCG (ACM) / HDR probing with automatic **Windows HDR Auto-Pause**, neutral `>= 6450K` `MagUninitialize()` teardown (preserving native DWM MPO / VRR), zero-admin `Magnification.dll` 5×5 GPU color matrix (`0.0` black-level offset), native laptop `WmiMonitorBrightness` and debounced external `DDC/CI` (`VCP 0x10`, `>= 450 ms` / `2%` deadband) EEPROM wear guard, and **Modern Standby (`S0ix`)** `WS_POPUP` suspend/resume recovery.
  - **Zero-Pixel Auto-Pause & Local Braun UI (`127.0.0.1:8765`):** Untouched first-run setup gate (`Every Day`, `Weekdays / Weekends`, `Custom 7 Days`), interactive draggable **24-Hour SVG Curve Scrubber**, live Brightness/Kelvin override sliders, foreground `.exe` & DWM fullscreen Auto-Pause (Photoshop, Lightroom, Figma, DaVinci Resolve, fullscreen games), native Win32 System Tray with live telemetry hover tooltip, global hotkeys (`Ctrl+Alt+P` Pause 2h, `Ctrl+Alt+M` Movie Mode 2.5h), 1-click Windows Night Light / Color Filter / Startup Apps shortcuts, and offline 7-day SVG compliance reports (`/report`).
  - **Local Smart-Light Orchestration:** Zero-dependency local LAN drivers for Philips Hue (CLIP API v2), WiZ (UDP `38899`), and Home Assistant MQTT Auto-Discovery (7 native entities), plus open USB-serial protocol support for optional `OLGA-8` spectral hardware.
  - **Zero-Cost Reproducible Distribution:** Microsoft Store MSIX (`1.0.0.0`, `runFullTrust`, `windows.startupTask`, `%LOCALAPPDATA%\CircadianDesk\`, `PRIVACY.md`), GitHub Actions official PSF CPython `--onedir --noupx` Portable ZIP with SLSA build provenance (`actions/attest-build-provenance`), `SHA256SUMS.txt`, WinGet manifests, and Scoop bucket support.
