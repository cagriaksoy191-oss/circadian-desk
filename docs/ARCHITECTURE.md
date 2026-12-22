# Circadian Desk — System Architecture

**Version:** `1.0.3` · **License:** MIT · **Runtime:** 100% Python 3.10+ Standard Library (`0` external runtime dependencies; `pyserial` optional only for USB optical hardware)

Circadian Desk is a local-first Windows 10/11 display comfort and local smart-light orchestrator. It binds strictly to `127.0.0.1` loopback, performs zero outbound internet requests, never captures screen pixels or window titles, and restores every display parameter deterministically on pause, HDR activation, sleep, or exit.

---

## 1. Repository & Module Map

```text
.
├── AGENTS.md / CLAUDE.md          # Agent routing rules & engineering guardrails
├── README.md / ROADMAP.md         # Public user overview & gated v1.1 roadmap
├── CHANGELOG.md                   # Semantic version history
├── PRIVACY.md                     # Store Policy 10.5.1 zero-telemetry declaration
├── CODE_SIGNING_POLICY.md         # MSIX, CI-only build provenance & SignPath policy
├── docs/
│   ├── ARCHITECTURE.md            # This document
│   ├── DECISIONS.md               # ADRs (ADR-001..ADR-014) & rejected anti-patterns
│   ├── TESTING.md                 # Test, syntax, screenshot & packaging verification guide
│   └── screenshots/               # 2x HiDPI showcase PNGs generated via headless Edge/Chrome
├── landing/                       # Zero-build static GitHub Pages site (index.html, styles.css, app.js)
├── .github/workflows/
│   ├── release.yml                # Official PSF CPython Windows CI build, MSIX, SLSA attestation
│   └── pages.yml                  # GitHub Pages deployment for landing/
└── prototype/
    ├── desktop_entry.py           # Frozen GUI entrypoint for CircadianDesk.exe (--background/--version)
    ├── build_windows.py           # PyInstaller (--onedir/--onefile --noupx), PE metadata, MSIX staging & PNG icons
    ├── spectral/
    │   └── photobiology.py        # MIRED curve, Y_lut, panel m-DER, OLED floor, EDID corneal m-EDI, closed-loop
    ├── orchestrator/
    │   ├── daemon.py              # Main control loop, CLI, single-instance mutex, first-evening ramp, sleep handoff
    │   ├── config.py              # %LOCALAPPDATA%\CircadianDesk persistence, local review counters & legacy migration
    │   ├── web_ui.py              # Offline 127.0.0.1:8765 Braun Bento UI + CSRF-guarded JSON API
    │   ├── tray_win32.py          # Stdlib ctypes Shell_NotifyIconW tray, Braun .ico, Ctrl+Alt+P/M hotkeys
    │   ├── telemetry.py           # UTF-8 CSV logging + 100% offline SVG/HTML & Markdown 7-day reports
    │   ├── mqtt_ha.py             # Zero-dependency Home Assistant MQTT Auto-Discovery (7 entities)
    │   ├── serial_reader.py       # Resilient exponential-backoff USB-CDC reader for optional OLGA-8 hardware
    │   ├── display/
    │   │   ├── windows_display.py # WMI, debounced DDC/CI, GDI/Magnification, type=15 HDR/ACM, S0ix, EDID, MSIX & whitelisted URI launchers
    │   │   └── app_watcher.py     # Zero-pixel foreground .exe & DWM fullscreen Auto-Pause
    │   └── lights/
    │       ├── base.py            # Common LightDriver protocol
    │       ├── hue_v2.py          # Local LAN Philips Hue CLIP API v2 driver
    │       ├── wiz_udp.py         # Local LAN WiZ UDP (38899) driver + discovery
    │       ├── none_bulb.py       # Display-only null driver (default)
    │       └── mock_bulb.py       # Deterministic test/simulation driver
    ├── firmware/
    │   └── pico_as7343.py         # MicroPython RP2350A + OLGA-8 (AS7341/AS7343/TCS3448) 100 ms mains-null firmware
    ├── packaging/
    │   ├── msix/                  # AppxManifest.xml (1.0.3.0, runFullTrust, startupTask) & Store guide
    │   └── winget/                # WinGet manifests (CircadianDesk.CircadianDesk)
    ├── scripts/
    │   └── capture_screenshots.py # Automated headless 2x HiDPI screenshot capture (zero display mutation)
    └── tests/
        └── test_pipeline.py       # Deterministic unit & integration suite (never invokes --monitor)
```

---

## 2. Photobiology & Display Metrology Engine (`prototype/spectral/photobiology.py`)

Circadian Desk implements CIE S 026:2018 melanopic Equivalent Daylight Illuminance (`m-EDI`) and Brown et al. (2022) visual-comfort guidelines (healthy daytime-active adults aged 18–55: daytime `>= 250 lx`, evening `<= 10 lx`, night `<= 1 lx` room reference).

### 2.1 Continuous MIRED Interpolation & von Kries Kinetics
- Color temperature transitions are interpolated in **MIRED space** ($M = 10^6 / T$), matching human perceptual uniformity across warm and cool regions instead of producing harsh low-Kelvin jumps.
- Rate limiting (`clamp_mired_step`, default `<= 4.5 mired/min`) keeps transitions below human chromatic-adaptation JND thresholds.
- On initial activation during evening/night after first-run onboarding, `compute_first_evening_ramp_step()` glides smoothly over ~8–10 seconds in logarithmic nits and MIRED so the screen never shocks the user.

### 2.2 `Y_lut(cct, panel)` Compensation & Panel Spectrum Profiles
- Applying RGB warm-shift gains via a 1D LUT or 3×3/5×5 color matrix attenuates emitted white luminance (`Y_lut`, down to ~35–65% at `2200K–2700K`). Without compensation, combining GPU warmth with backlight dimming causes severe **double-dimming**.
- `nits_to_backlight_pct(..., compensate_lut=True)` divides target emitted luminance by `estimate_lut_luminance_retention(cct_k, panel_type)` before inverting the panel's backlight gamma curve ($\gamma \approx 2.0$ laptop WMI; $\gamma \approx 1.2$ external DDC/CI).
- Supported panel spectrum profiles (`PANEL_TYPES`):
  - `wled_ips` (baseline W-LED ~450 nm blue + YAG phosphor)
  - `p3_ips` (KSF/PFS DCI-P3 IPS, `+18–29%` melanopic DER → `-150K` evening offset)
  - `woled` (WRGB OLED, `>= 42 nit` hardware floor)
  - `qd_oled` (457 nm blue + narrow QD green/red, `+44–66%` melanopic DER → `-350K` evening offset, `>= 42 nit` hardware floor)
- **OLED Safety Floor (`OLED_SAFE_MIN_NITS = 42.0`):** Prevents near-black chrominance shift, mura, and deep low-luminance PWM flicker on WOLED/QD-OLED panels.
- **Comfort vs. Strict Modes:**
  - **Comfort (Default):** Readable halogen-white evening/night floor (`3000K–3200K @ 50–55 nits`), cutting corneal melanopic load by ~85–90% without Day-1 orange shock.
  - **Strict Circadian (Optional):** Deep `2200K` evening/night (`30 nits` LCD / `>= 42 nits` OLED hardware floor) aligned to `<= 5 lx` high-sensitivity presets.

### 2.3 Analytical Corneal `m-EDI` Model
$$E_{v,\text{mel}}^{D65} = L_{\text{white}} \cdot \text{APL}_{\text{eff}} \cdot \Omega_{\text{proj}} \cdot \gamma_{\text{mel}}(\text{CCT}, \text{Panel})$$
- **Projected Solid Angle ($\Omega_{\text{proj}}$):** Computed directly from EDID physical panel dimensions (`width_mm × height_mm`, e.g., `345×215 mm` 16" laptop @ 550 mm → `0.225 sr`; 27" monitor @ 600 mm → `0.460 sr`).
- **Bounded Theme APL (`APL_eff`):** Read-only `HKCU\...\AppsUseLightTheme` maps Dark Mode to `0.35`, Light Mode to `0.75`, and unknown to `0.50` (conservatively capped at ~2× to account for pupil dilation and mixed white web content).
- **Closed-Loop Sensor Path (Optional USB-C `V1A` Hardware):** Self-bulb subtraction, gain-normalized integrator $e[k+1] = (1 - K \cdot g)e[k]$ with anti-windup, 8-bit `>= 1.5× MinLevel` deadband, `100 ms` 50/60 Hz mains-null integration, `k = 2` (`±17%`) 3-state reporting (`ControlAction.compliance_status`: `"SAGLANDI" / "BELIRSIZ" / "SAGLANMADI"`, displayed as `MET / UNCERTAIN / UNMET` in UI), `< 0.3 lx` dark noise-floor flag, transient shadow median rejection, and additive non-negativity guard (`u = 0`, `Unlinked Light — Switch Off`).

---

## 3. Windows 11 Display, Power & Packaging Pipeline (`windows_display.py`, `app_watcher.py`, `tray_win32.py`)

```mermaid
flowchart LR
    T["5s Loop (daemon.py)"] --> G{"Awaiting Setup / HDR / Fullscreen / App Auto-Pause / Manual?"}
    G -->|"Paused / HDR / Neutral >=6450K"| R["MagUninitialize() + DDC Freeze / Restore"]
    G -->|"Active Curve / Override"| C["MIRED + Y_lut + Panel Profile (photobiology.py)"]
    C --> W["Laptop WMI Backlight (WmiMonitorBrightness)"]
    C --> D["External DDC/CI (dxva2.dll, 450ms debounce, 2% deadband)"]
    C --> M["Color Matrix: GDI LUT or Zero-Admin Magnification.dll (0.0 black offset)"]
    C --> L["Optional LAN Lights: Hue CLIP v2 / WiZ UDP / HA MQTT"]
    P["Modern Standby S0ix (WS_POPUP + GUID_CONSOLE_DISPLAY_STATE)"] -->|"Suspend"| SH["OS Sleep Handoff + Restore Gamma"]
    P -->|"Resume / WM_DISPLAYCHANGE"| RS["1.5s Settle + Cache Reset + Re-sync"]
```

- **HDR / ACM Detection & Auto-Pause (`DISPLAYCONFIG_DEVICE_INFO_GET_ADVANCED_COLOR_INFO_2`):** Queries `type = 15` (`size = 36`) using the zero-based `DISPLAYCONFIG_ADVANCED_COLOR_MODE` enum (`0 = SDR`, `1 = WCG/ACM`, `2 = HDR`), falling back to legacy `type = 9` only on pre-24H2 builds. Whenever `activeColorMode == 2` (HDR), Circadian Desk automatically calls `MagUninitialize()`, freezes DDC/CI writes, surfaces an `HDR Active` status pill, and resumes automatically when HDR turns off.
- **Zero-Admin Color Warmth & Neutral Teardown:** Standard Windows GDI `SetDeviceGammaRamp` rejects `< 3400K` without admin Registry edits (`GdiIcmGammaRange=256`) and a reboot. Circadian Desk falls back automatically to `Magnification.dll` (`MagSetFullscreenColorEffect` 5×5 GPU matrix with `0.0` translation offsets so `#000000` OLED pixels remain pure off). Whenever the target matrix is identity (`>= 6450K` with `sw_dim = 1.0`), `_restore_magnification_effect()` calls `MagUninitialize()` so DWM Multiplane Overlays (MPO), DirectFlip, and G-Sync/FreeSync VRR stay completely native.
- **Defensive Backlight & DDC/CI EEPROM Guard:** Original brightness is always read and backed up before any write; displays that cannot be read are never mutated. External `dxva2.dll` DDC/CI (`VCP 0x10`) writes enforce `>= 450 ms` debounce, `>= 2%` automatic deadband, final-value flush on slider release, and transient retries to protect monitor I²C buses and `100k–250k` cycle NVRAM/EEPROMs.
- **Modern Standby (`S0ix`) Protection:** `SleepHandoffGuard` runs a hidden top-level `WS_POPUP` window (never `HWND_MESSAGE`) subscribed to `RegisterPowerSettingNotification(GUID_CONSOLE_DISPLAY_STATE)`, `PowerRegisterSuspendResumeNotification`, and `WM_DISPLAYCHANGE`. On suspend it pushes a phase-aware warm scene to linked smart bulbs and restores display gamma; on wake it resets dispatcher caches after a `1.5s` settle delay.
- **Read-Only Conflict & EDID Probes:** Reads Windows Night Light state (`HKCU\...\bluelightreductionstate`), Accessibility Color Filters (`HKCU\Software\Microsoft\ColorFiltering\Active`), `AppsUseLightTheme`, competing color tools (`CreateToolhelp32Snapshot`), and EDID DTD physical size, CTA-861.3 luminance, and CIE 1931 gamut primaries.
- **Zero-Pixel Auto-Pause (`app_watcher.py`):** Calls `GetForegroundWindow` + `QueryFullProcessImageNameW` (process `.exe` filename in RAM only — zero pixel reads, zero window titles) + `DwmGetWindowAttribute(DWMWA_EXTENDED_FRAME_BOUNDS)` vs `rcMonitor` for Chromium/game borderless fullscreen detection.
- **Single-Instance Mutex, CLI & MSIX Identity:**
  - `--version` resolves immediately before mutex, config, or sockets (WinGet/CLI validation safety).
  - Win32 named mutex `Local\CircadianDesk_SingleInstance_v1` prevents duplicate instances; interactive relaunch opens the existing `http://127.0.0.1:<port>` tab (Microsoft Store Policy `10.1.2`), whereas `--background` exits silently.
  - All writable files (`config.json`, `app.log` capped at 2 MB, `desk_log.csv`, `room_profile.json`, reports) reside in `%LOCALAPPDATA%\CircadianDesk\` (automatically virtualized and removed on MSIX uninstall per Store Policy `10.2.7`), with one-time auto-migration from legacy `~/.circadian_orchestrator/config.json`.
  - `is_packaged_msix()` (`GetCurrentPackageFullName`) branches startup management: MSIX uses native `windows.startupTask` (`Enabled="false"`, `--background`) + `ms-settings:startupapps` (never writes `HKCU\Run`); unpackaged Portable ZIP uses opt-in user-level `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

---

## 4. Offline Local Control Panel & HTTP API (`prototype/orchestrator/web_ui.py`)

The local server binds exclusively to `127.0.0.1` (default port `8765`, auto-fallback if occupied). All state-mutating `POST` routes enforce strict loopback `Host` and `Origin`/`Referer` CSRF checks (returning `403` on cross-origin requests) and zero external network assets.

| Method & Route | Purpose |
| :--- | :--- |
| `GET /` | Single-file Braun Bento HTML/CSS/JS cockpit (0 external URLs, 0 `type="time"`, 0 `<select>`) |
| `GET /api/state` | Polled every 2s: live phase, target/emitted nits, CCT, corneal `m-EDI`, capabilities (HDR/ACM/Night Light/EDID/MSIX), active overrides, 49-point 24h curve |
| `GET /report` | Self-contained offline 7-day SVG compliance report viewer |
| `POST /api/onboarding` | Confirms first-run wake/sleep schedule, clears `AWAITING_SETUP`, triggers gentle first-evening ramp |
| `POST /api/settings` | Updates schedule (`Every Day`, `Weekdays/Weekends`, `Custom 7 Days`), Comfort/Strict mode, peak nits, panel profile, Auto-Pause, and autostart |
| `POST /api/override` | Live manual Brightness / Kelvin slider overrides, 24h SVG Curve Scrubber preview, or `Return to Auto Curve` |
| `POST /api/pause` | Instant 2-hour Pause or Resume (JSON key `minutes`, e.g. `{"minutes": 120}` or `{"minutes": 0}`) |
| `POST /api/movie` | 2.5-hour Movie Mode (`~3400K` soft warmth preserving dark-scene contrast) |
| `GET /api/diagnostics` | Returns sanitized ~10–12 line plain-text summary + `fields` dict (zero IPs, MACs, serials, usernames, Hue keys, or MQTT secrets) for 1-click clipboard copy |
| `POST /api/review-strip` | Single-shot passive Store review strip action (`store_review`, `direct_feedback`, `dismiss`); permanently sets `review_prompt_dismissed = True` and delegates external opens to whitelisted `windows_display.py` helpers (`open_store_review()`, `open_feedback_page()`) so `web_ui.py` keeps `0` `http://`/`https://` URLs |
| `POST /api/open-settings` | Strictly whitelisted Windows Settings launcher (`nightlight`, `colorfilter`, `display`, `startupapps` → `ms-settings:*` only) |

---

## 5. Local Smart-Light & Smart-Home Drivers

- **Display-Only Default (`lights/none_bulb.py`):** Zero LAN traffic unless explicitly configured.
- **Philips Hue (`lights/hue_v2.py`):** Local LAN HTTPS CLIP API v2 with `CommandDispatcher` deduplication and 10-minute Conflict-Observer backoff when external wall switches/scenes override the lamp.
- **WiZ (`lights/wiz_udp.py`):** Local LAN UDP (`38899`) control and subnet discovery (`--wiz-discover`).
- **Home Assistant (`mqtt_ha.py`):** Pure-stdlib MQTT v3.1.1 client publishing 7 Home Assistant Auto-Discovery entities (`m_edi`, `compliance`, `phase`, `cct`, `monitor_brightness`, `unlinked_light`, `sensor_occluded`).

---

## 6. Build, CI/CD & Distribution Pipeline

- **Release CI (`.github/workflows/release.yml`):** Runs on `windows-latest` using official `python.org` PSF-signed x64 CPython (`actions/setup-python@v5`, verified via `Get-AuthenticodeSignature`), builds `--onedir --noupx` PyInstaller output with embedded `asInvoker` + `PerMonitorV2` Win32 manifest and PE version info (`1.0.3.0`), generates transparent Braun PNG MSIX assets (`< 204,800 B`), runs `makepri.exe` + `makeappx.exe` to produce the Store `.msix`, runs non-display GUI smoke checks (`--version`, `--simulate --light none`), emits `SHA256SUMS.txt` + SLSA build provenance (`actions/attest-build-provenance@v2`), and supports conditional SignPath Foundation OSS signing (`signpath/github-action-submit-signing-request@v3`).
- **Landing Site CI (`.github/workflows/pages.yml`):** Publishes `landing/` cleanly to GitHub Pages.
- **Distribution Channels:** Microsoft Store (`9NM27LBC38HN`, auto-signed MSIX + `winget --source msstore`), GitHub Releases Portable ZIP, WinGet community manifests (`prototype/packaging/winget/`), and Scoop bucket (`cagriaksoy191-oss/scoop-circadiandesk`).
