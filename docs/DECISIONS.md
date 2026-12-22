# Architecture Decision Records (`docs/DECISIONS.md`)

This log captures key architectural decisions, root causes of non-obvious bugs solved during development, and permanently rejected anti-patterns so future sessions never re-introduce resolved regressions.

---

## ADR-001: Software-First Local Desktop Core Before Optional USB-C Hardware
- **Status:** Accepted (`v1.0.0`)
- **Context:** Building a custom E27 circadian bulb fails physically (7×–25× insufficient daytime eye-level `m-EDI`, additive non-negativity violations at night) and commercially (`$300k–$550k+` in lighting certifications and patent exposure). Meanwhile, multi-spectral optical ICs (`TCS3448-DOLM`) had zero open distributor stock in late 2026 while post-cloud shutdowns (Lightify, Insteon, Wemo, Sengled) created strong demand for 100% local utilities.
- **Decision:** Ship Circadian Desk as a complete, permanently free, MIT-licensed Windows desktop utility first (`$0` hardware required), with optional local Hue/WiZ/HA lamp sync and an open USB-serial protocol for a future gated wired USB-C `V1A` spectral sensor.
- **Consequences:** Zero inventory/EMC/customs risk on Day 1; hardware manufacturing only triggers after sustained software traction and pre-funded crowdfunding demand.

## ADR-002: Zero-Admin `Magnification.dll` Fallback with Neutral `MagUninitialize()`
- **Status:** Accepted (`v1.0.0`)
- **Context:** Stock Windows 10/11 GDI `SetDeviceGammaRamp` hard-rejects color temperatures below `~3400K` unless the user runs an administrator installer, writes `GdiIcmGammaRange=256` to `HKLM`, and reboots. However, leaving `Magnification.dll` initialized at an identity matrix (`6500K`) unnecessarily disables DWM Multiplane Overlays (MPO) and adds VRR/G-Sync overhead.
- **Decision:** Automatically use `Magnification.dll` (`MagSetFullscreenColorEffect` 5×5 GPU matrix with strictly `0.0` translation offsets so `#000000` OLED pixels stay pure off) for zero-admin deep warmth, and immediately call `MagUninitialize()` whenever the effective matrix is neutral (`>= 6450K`, `sw_dim = 1.0`), paused, in HDR, or in fullscreen games/creative apps.
- **Consequences:** Works with `asInvoker` zero-admin privileges, zero Registry hacks, zero reboot, true OLED blacks, and native MPO/VRR bypass during daytime and gaming.

## ADR-003: Accurate Win11 HDR/ACM Detection (`type=15`, 0-Based Enum) & Automatic HDR Auto-Pause
- **Status:** Accepted (`v1.0.0` — Root Cause Fix)
- **Root Cause Solved:** An earlier probe passed `DISPLAYCONFIG_DEVICE_INFO_TYPE = 16` (`SET_HDR_STATE`!) instead of `15` (`GET_ADVANCED_COLOR_INFO_2`), returning `ERROR_INVALID_PARAMETER (87)` on Windows 11 Build `26300.9974`, while legacy `type = 9` bit `0x2` conflated SDR Auto Color Management (ACM) with HDR. Stacking an SDR color matrix on Windows HDR was the #1 Day-1 uninstall trigger for display utilities.
- **Decision:** Query `type = 15` (`size = 36`) using the zero-based `wingdi.h` enum (`0 = SDR`, `1 = WCG/ACM`, `2 = HDR`), falling back to `type = 9` only on pre-24H2 builds. Automatically pause color filtering (`MagUninitialize()`) and freeze DDC/CI whenever `activeColorMode == 2` (HDR), surfacing a calm `HDR Active` indicator and auto-resuming when HDR turns off.
- **Consequences:** Zero HDR washout, zero false HDR warnings on SDR ACM laptops, and clean deferment of high-risk dynamic `MHC2 ICC v4` profiles to `v1.1`.

## ADR-004: Modern Standby (`S0ix`) Wake Recovery via Hidden `WS_POPUP` Window
- **Status:** Accepted (`v1.0.0` — Root Cause Fix)
- **Root Cause Solved:** `SleepHandoffGuard` originally used an `HWND_MESSAGE` (`-3`) message-only window. Per Win32 specification, `HWND_MESSAGE` windows do not receive broadcast power messages (`WM_POWERBROADCAST`), and Modern Standby (`S0ix`) laptops never fire legacy `PBT_APMSUSPEND` reliably without explicit display-state and suspend-resume registrations.
- **Decision:** Use a hidden top-level `WS_POPUP` window registered with `RegisterPowerSettingNotification(GUID_CONSOLE_DISPLAY_STATE)` and `PowerRegisterSuspendResumeNotification`, plus `WM_DISPLAYCHANGE` handling with a `1.5s` settle delay and dispatcher cache reset on wake.
- **Consequences:** Reliable phase-aware smart-lamp handoff on sleep and automatic display re-sync on Modern Standby wake.

## ADR-005: MIRED Interpolation, `Y_lut` Double-Dimming Compensation & OLED `>= 42 nit` Floor
- **Status:** Accepted (`v1.0.0`, synced in `v1.0.1` UI)
- **Root Cause Solved:** Linear Kelvin ramps jump noticeably at low temperatures, and applying GPU warm matrices drops emitted white luminance (`Y_lut ≈ 35–65%`) on top of hardware backlight dimming — making `2200K–2700K` look harshly double-dimmed. Furthermore, QD-OLED panels emit `+44–66%` higher melanopic DER at identical CCT, and driving OLEDs below `~35–40 nits` triggers near-black chrominance shift and deep PWM flicker.
- **Decision:** Interpolate in MIRED space (`1e6 / K`) with von Kries rate limiting (`<= 4.5 mired/min`), compensate backlight percentage for `Y_lut(cct, panel)` in both Python and the Web UI slider readout (`v1.0.1`), support `wled_ips`/`p3_ips`/`woled`/`qd_oled` profiles with `>= 42 nit` OLED floor, and default Comfort evening to a crisp halogen-white `3000K–3200K @ 50–55 nits`.
- **Consequences:** Eliminates Day-1 "muddy orange" shock while preserving `~85–90%` corneal melanopic reduction and consistent hero/slider nit readouts.

## ADR-006: DDC/CI (`VCP 0x10`) EEPROM Wear Guard
- **Status:** Accepted (`v1.0.0`)
- **Context:** External monitors store DDC/CI brightness in NVRAM/EEPROM rated for `100k–250k` write cycles, and rapid slider writes can lock up monitor I²C scalers.
- **Decision:** Throttle DDC/CI writes with `>= 450 ms` minimum interval, `>= 2%` automatic deadband (with final-value flush on manual release), transient retry, and defensive read-before-write backup/restore. Never use DDC/CI RGB Gain (`0x16/0x18/0x1A`) for continuous ramps.
- **Consequences:** Safe external monitor longevity and deterministic exit restoration.

## ADR-007: Official PSF CPython + `--onedir --noupx` for Public Releases & `$0` Microsoft Store MSIX
- **Status:** Accepted (`v1.0.0` — Root Cause Fix)
- **Root Cause Solved:** Building Windows releases with `uv` / `python-build-standalone` bundles an unsigned `python3*.dll`, which Windows 11 Smart App Control (SAC) blocks immediately. Meanwhile, `$400+` EV certificates lost instant SmartScreen bypass in March 2024, and Azure Artifact Signing excludes individual developers outside US/Canada.
- **Decision:** Adopt a 3-tier `$0` distribution stack: (1) Microsoft Store MSIX (`$0` individual registration, auto-signed by Microsoft via `CodeIntegrity.cat`, zero SmartScreen/SAC); (2) GitHub Actions releases built strictly with official `python.org` PSF-signed CPython (`actions/setup-python@v5`), PyInstaller `--onedir --noupx`, `SHA256SUMS.txt`, and `actions/attest-build-provenance@v2` + WinGet + Scoop; (3) SignPath Foundation (`$0` OSS HSM signing) once eligible.
- **Consequences:** First-try Microsoft Store approval (`9NM27LBC38HN`) and reproducible, verifiable open-source Windows binaries at `$0` signing cost.

## ADR-008: MSIX Clean Storage (`%LOCALAPPDATA%\CircadianDesk\`) & Native `windows.startupTask`
- **Status:** Accepted (`v1.0.0`, polished in `v1.0.1`)
- **Context:** Store Policy `10.2.7` requires clean uninstall of app data, Policy `10.1.2` requires interactive launch to show UI, and Policy `10.2.8` governs background startup tasks.
- **Decision:** Store all writable files under `%LOCALAPPDATA%\CircadianDesk\` (virtualized to MSIX `LocalCache` and removed on uninstall) with one-time migration from `~/.circadian_orchestrator/config.json`. Branch startup behavior via `is_packaged_msix()` (`GetCurrentPackageFullName`): under MSIX, never write `HKCU\Run` — expose `windows.startupTask` (`--background`, default `Enabled="false"`) and render a direct **`Open Startup Apps →`** button (`v1.0.1`).
- **Consequences:** Clean Store certification compliance with seamless UX across both MSIX and Portable editions.

## ADR-009: Zero-Chevron Custom Time Popover & Background Poll Guard
- **Status:** Accepted (`v1.0.0`, bug fixed in `v1.0.1`)
- **Root Cause Solved:** Native Chromium `<input type="time">` suffers from locale AM/PM inconsistencies and accidental mouse-wheel scroll jumps; native `<select>` breaks the Braun aesthetic. After introducing custom time popovers, the 2-second `/api/state` poll invoked `setDashMode(mode, false)`, which unconditionally called `closePopover()` and snapped open popovers shut while editing `Every Day` mode.
- **Decision:** Ban `<input type="time">` and `<select>` in `web_ui.py`; track `modeChanged = (dashMode !== mode)` before mutating `dashMode`, close popovers only on `byUser || modeChanged`, and skip overwriting schedule controls inside `renderState()` while `activePicker` is open (`v1.0.1`).
- **Consequences:** Locale-independent 24-hour `HH:MM` editing that never closes unexpectedly during background polling.

## ADR-010: Zero-Pixel Foreground Auto-Pause & Rejection of Video Popup Toasts
- **Status:** Accepted (`v1.0.0`)
- **Context:** Users need automatic color accuracy in Photoshop/Lightroom/Figma/DaVinci Resolve and fullscreen games, plus control over evening videos/movies. However, screen pixel capture (`DXGI`/`BitBlt`) breaks HDCP, conflicts with anti-cheat, and destroys privacy trust; interactive "Video detected — pause?" popups require browser-title/SMTC snooping, cause notification fatigue, and trigger the Streisand effect.
- **Decision:** Read only the foreground `.exe` filename in RAM (`GetForegroundWindow` + `QueryFullProcessImageNameW`) and DWM fullscreen bounds; pair silent deterministic app/game Auto-Pause with instant global hotkeys (`Ctrl+Alt+P` Pause 2h, `Ctrl+Alt+M` Movie Mode 2.5h) and zero popups.
- **Consequences:** High privacy trust on HN/Reddit and effortless handling of both evening streams and movies.

## ADR-011: Strictly Deferred `v1.1` Features (User-Signal Gated)
- **Status:** Accepted (`v1.0.0`)
- **Decision:** Explicitly defer to `v1.1` until real user demand validates them: dynamic per-monitor `MHC2 ICC v4` profile generation (`mscms.dll` — high 24H2 NVIDIA/AMD driver/MPO risk; note live ABI verified as 5-arg `ColorProfileGetDeviceCapabilities` taking `sourceId`), undocumented `0xFFFFFFEE` (`SET_SDR_WHITE_LEVEL`), raw `ctypes` WinRT `LightSensor` / `wbemprox.dll` COM Fn-key listeners, offline NOAA solar twilight region picker, and asymmetric weekend social-jetlag ODE.
- **Consequences:** Kept `v1.0` rock-solid and fast to certify while preserving verified ABI notes for `v1.1`.

## ADR-012: Permanently Rejected Anti-Patterns
- **Status:** Binding Guardrail
- **Rejected:**
  1. **Global `WH_MOUSE_LL` / `WH_KEYBOARD_LL` tray mouse-wheel hooks:** Trigger AV/SmartScreen false positives in PyInstaller binaries (replaced by zero-hook live tray hover tooltip + draggable 24h SVG curve scrubber).
  2. **Cloud weather / IP-geolocation APIs & outbound telemetry:** Violate the zero-outbound-internet guarantee.
  3. **3-primary RGB "zero-color-shift blue blocking" claims:** Mathematically `0.0%` ($\dim(\ker M_{3\times 3}) = 0$).
  4. **`$400+` EV certificates & bundled-shipping hardware underpricing:** Replaced by `$0` MS Store MSIX + `$0` SignPath Foundation OSS signing and separate Crowd Supply/Mouser shipping economics.
  5. **Nagware, padlocks, subscriptions, or medical/sleep-cure marketing claims:** Core desktop software stays permanently free, quiet, and strictly optical visual-comfort scoped.

## ADR-013: MSIX Day-2 Startup Retention (Option B2 Banner) & OLED CTA-861.3 Full-Frame Peak
- **Status:** Accepted (`v1.0.2`)
- **Context:**
  1. Store Policy `10.2.8` requires `windows.startupTask` `Enabled="false"` on fresh MSIX installs. In `v1.0.1`, the muted onboarding footer link was easily missed, creating high Day-2 reboot churn, AND `daemon.py` only read `get_windows_autostart_enabled()` once at boot so turning the switch ON in Windows Settings never updated `/api/state` live. Raw `ctypes` WinRT `StartupTask.RequestEnableAsync()` was rejected because a headless tray/browser daemon has no top-level Win32 `HWND` (`IInitializeWithWindow`), creating high crash risk.
  2. Desktop QD-OLED/WOLED monitors (`AW3225QF`, `PG32UCDM`, `32GS95UE`) report `~1000 nits` (2–10% HDR window peak) in CTA-861.3 byte `4` (`CV_max`), while sustained 100% SDR peak (`CV_max_full_frame`, byte `5`) is `~250 nits`. Reading byte `4` caused daytime SDR brightness to over-dim (`~23%` DDC/CI).
  3. Manual sliders and 24h curve scrubbing called `_estimate_screen_nits()` without `Y_lut` retention, causing Hero nits to read ~2× higher than the Brightness slider preview during scrubbing.
- **Decision:**
  1. Keep single-screen untouched onboarding (no second blocking modal); display a calm, non-blocking, 1-click permanently dismissible (`localStorage`) dashboard top banner (`#msixStartupBanner`) strictly when `is_packaged_msix && !start_with_windows && !dismissed`, paired with a 4-second throttled read-only `get_windows_autostart_enabled()` poll (`State in (2, 4)`) so the banner auto-vanishes with a brief green checkmark the moment the user flips Windows Startup Apps ON. Also reassure users that closing the browser tab leaves Circadian Desk running quietly in the System Tray (`^`).
  2. Prefer CTA-861.3 byte `5` (`CV_max_full_frame`) when `100 <= nits <= 1000`, falling back cleanly to byte `4` (`CV_max`) whenever byte `5 == 0`.
  3. Pass `compensate_lut=True` with live `manual_cct` and effective `panel_type` into `_estimate_screen_nits()` during manual overrides and curve scrubbing.
- **Consequences:** 100% Store Policy `10.2.8` & `10.1.2` compliant with zero blocking modals, zero COM/WinRT crash risk, accurate OLED SDR daytime brightness, and locked Hero/Slider nit parity during live scrubbing.

## ADR-014: Zero-Telemetry 3-Layer Feedback & Policy-Safe Single-Shot Review Architecture
- **Status:** Accepted (`v1.0.3`)
- **Context:**
  1. Zero-telemetry local utilities receive vague bug reports (*"doesn't dim my monitor"*) without basic EDID/DDC/HDR context, yet automated crash reporting or phone-home analytics violate our zero-outbound-network guarantee.
  2. Early Microsoft Store organic reviews meaningfully improve Store discoverability and trust, but popup/toast prompts, repeated nags, and sentiment/review gating violate Microsoft Store Policies `10.2.8` / `10.1.2` and Developer Code of Conduct §3.
  3. Embedding external URLs directly inside `web_ui.py` would break our core security invariant (`0` `http://` / `https://` strings inside the offline loopback HTML/CSS/JS cockpit).
- **Decision:**
  1. **Layer 1 — Local Sanitized Diagnostics (`GET /api/diagnostics`):** Expose a 1-click **`Copy Diagnostic Info`** button in Settings returning a ~10–12 line plain-text summary (version, `MSIX`/`Portable`, Windows build, backend & monitor count, panel/peak nits & EDID source, DDC/CI & gamma state, HDR/ACM, Auto-Pause, schedule, light mode name only) with strict stripping of IPs, MACs, serial numbers, usernames, Hue keys, and MQTT passwords.
  2. **Layer 2 — Standalone Pure-Software Feedback Page (`landing/feedback.html`):** Pair the no-login Web3Forms form with native zero-JS `<details>`/`<summary>` 30-second Quick-Fix FAQs (DDC/CI OSD & dock/KVM, HDR/Games auto-pause, Store startup toggle), a `Copy Diagnostic Info` tip, and a 2-line GDPR Art. 13 transparency notice. Keep zero commercial/hardware mentions on `feedback.html`.
  3. **Layer 3 — Single-Shot Passive Store Review Strip (`POST /api/review-strip`):** Persist only local counters in `config.json` (`active_usage_days` unique `YYYY-MM-DD`, capped at 30; `successful_transitions`; `review_prompt_dismissed`). Render a calm passive Settings strip strictly when `not review_prompt_dismissed and len(active_usage_days) >= 7 and successful_transitions >= 10`, guaranteeing users have experienced real multi-day reliability before seeing it. Provide three equal-weight neutral actions (*Rate on Microsoft Store*, *Direct Feedback (Not a Store Review)* explicitly labeled as non-Store, and *Don't show again*) — any action sets `review_prompt_dismissed = True` permanently.
  4. **Zero-URL Cockpit Invariant:** Route external opens strictly through whitelisted `windows_display.py` helpers (`open_store_review()` for `ms-windows-store://review/?ProductId=9NM27LBC38HN`, `open_feedback_page()` for `feedback.html`), keeping `web_ui.py` at **`0` `http://` / `https://` strings**.
- **Consequences:** Actionable zero-PII bug reports, strict Store Policy `10.2.8` / `10.1.2` / Dev Code §3 compliance, zero popup fatigue or review gating, and intact loopback-only Web UI isolation.
