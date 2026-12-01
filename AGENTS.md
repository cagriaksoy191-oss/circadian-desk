# AGENTS.md — Circadian Desk Engineering & Session Routing Guide

## 1. Project Overview
- **Product:** **Circadian Desk (`v1.0.1`)** — MIT-licensed, 100% local-first Windows 10/11 display backlight, GPU color-temperature, and optional local smart-light orchestrator (`Philips Hue CLIP v2`, `WiZ LAN UDP`, `Home Assistant MQTT`).
- **Live Distribution:** Approved & live on the **Microsoft Store** (`9NM27LBC38HN` · `winget install 9NM27LBC38HN --source msstore`, automatic Microsoft signing via `CodeIntegrity.cat`, zero SmartScreen/SAC) plus reproducible **GitHub Releases** (PSF CPython `--onedir --noupx`, `winget`, Scoop).
- **Runtime Core:** Pure Python 3.10+ standard library (**0 third-party runtime dependencies**; `pyserial` optional only for USB-C optical hardware bench units).
- **Scientific Scope:** Optical visual-comfort ergonomics aligned with **CIE S 026:2018** and **Brown et al. (2022)** (healthy daytime-active adults aged 18–55). Not a medical device; zero diagnostic, therapeutic, or sleep-cure claims.

## 2. Hard Engineering & Safety Guardrails
1. **Virtual environment required:** Always invoke `prototype\.venv\Scripts\python.exe` and `prototype\.venv\Scripts\pytest.exe`. Never rely on global `python` or global `pip install`.
2. **Never touch live display hardware in tests:** NEVER pass `--monitor` in automated tests, scripts, or CI smoke runs. Use injected mock backends or `--simulate --light none --ticks N`.
3. **Never mutate real host OS state in tests:** NEVER modify real `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, real `%LOCALAPPDATA%\CircadianDesk\config.json`, or live smart bulbs during tests. Always isolate via `tmp_path` and mocks.
4. **Official PSF CPython only for public releases:** NEVER ship public Portable ZIP or Microsoft Store `.msix` packages built with `uv` / `python-build-standalone` (unsigned `python3*.dll` is blocked by Windows 11 Smart App Control). All public binaries MUST come from `.github/workflows/release.yml` using `actions/setup-python@v5` (PSF-signed CPython) + `--onedir --noupx`.
5. **Strict `.gitignore` & privacy boundary:** NEVER commit `.gitignore`d internal files (`docs/internal/`, `*_TR.md`, `landing/LAUNCH_PLAYBOOK.md`, internal strategy/research files). Never place secrets, tokens, personal addresses, or internal playbooks into public tracked files.
6. **Offline Web UI invariants (`prototype/orchestrator/web_ui.py`):**
   - Strictly **`0`** external URLs (`http://` / `https://`) in HTML/CSS/JS — server binds strictly to `127.0.0.1` loopback with Host/Origin CSRF checks.
   - Strictly **`0`** `<input type="time">` and **`0`** `<select>` elements (custom zero-chevron Braun popovers avoid Chromium wheel-scroll jumps and AM/PM locale drift).
   - Inline `<script>` MUST pass `node --check` (`EXIT 0`).
7. **Permanent non-goals (never add):** Outbound internet telemetry/weather/GPS APIs, screen pixel capture (`DXGI`/`BitBlt`), `WH_MOUSE_LL`/`WH_KEYBOARD_LL` global hooks, `$400+` EV certs, nagware/subscriptions, or unphysical 3-primary RGB "zero-color-shift" claims.

## 3. Single-Source-of-Truth Documentation Map
| Document | Purpose |
| :--- | :--- |
| [`README.md`](README.md) | Public overview, live Microsoft Store (`9NM27LBC38HN`) & GitHub install, Win32 API & network table |
| [`ROADMAP.md`](ROADMAP.md) | Shipped `v1.0.x` milestones, user-signal-gated `v1.1` backlog, and permanent non-goals |
| [`CHANGELOG.md`](CHANGELOG.md) | Semantic versioned release history (`v1.0.0`, `v1.0.1`, …) |
| [`PRIVACY.md`](PRIVACY.md) | Store Policy `10.5.1` zero-telemetry, zero-pixel-capture, `%LOCALAPPDATA%` storage policy |
| [`CODE_SIGNING_POLICY.md`](CODE_SIGNING_POLICY.md) | MSIX signing, CI-only release governance, SLSA attestation, and SignPath Foundation policy |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Module map, MIRED/`Y_lut`/OLED photobiology, Win11 HDR/`S0ix`/MSIX pipeline, HTTP API, drivers, CI |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Architecture Decision Records (`ADR-001`–`ADR-012`), solved bug root causes, rejected patterns |
| [`docs/TESTING.md`](docs/TESTING.md) | Full test, JS syntax, HiDPI screenshot, MSIX staging, WinGet validation, and CI gate commands |
| `docs/internal/{HANDOFF,PROGRESS,RESEARCH_SYNTHESIS}.md` | *(Optional local-only, gitignored)* Cold-start session handoff, commit ledger, and 4-report research archive — read at session start if present on the developer workstation |

## 4. Key Codebase Routing
- **Photobiology Core:** `prototype/spectral/photobiology.py` (MIRED curve, von Kries kinetics, `Y_lut` compensation, `wled_ips`/`p3_ips`/`woled`/`qd_oled` `m-DER`, `>= 42 nit` OLED floor, EDID $\Omega_{\text{proj}}$ corneal `m-EDI`, closed-loop controller).
- **Windows Display & Power:** `prototype/orchestrator/display/windows_display.py` (WMI, debounced DDC/CI `VCP 0x10`, GDI/`Magnification.dll` + neutral `MagUninitialize()`, `type=15` HDR/ACM Auto-Pause, `S0ix` `WS_POPUP` sleep guard, EDID parser, MSIX startup/storage).
- **Auto-Pause & Desktop Shell:** `prototype/orchestrator/display/app_watcher.py` (foreground `.exe` + DWM fullscreen only), `prototype/orchestrator/tray_win32.py` (`Shell_NotifyIconW` + `Ctrl+Alt+P`/`M`), `prototype/orchestrator/web_ui.py` (`127.0.0.1:8765` Braun UI + CSRF API).
- **Daemon, Storage & Integrations:** `prototype/orchestrator/{daemon.py, config.py, telemetry.py, mqtt_ha.py, serial_reader.py}` and `prototype/orchestrator/lights/{hue_v2.py, wiz_udp.py, none_bulb.py, mock_bulb.py}`.
- **Packaging, CI & Landing:** `prototype/{desktop_entry.py, build_windows.py, packaging/msix/, packaging/winget/, scripts/capture_screenshots.py}`, `.github/workflows/{release.yml, pages.yml}`, `landing/{index.html, styles.css, app.js}`.
- **Tests:** `prototype/tests/test_pipeline.py`.

## 5. Fast Verification Commands
```powershell
# 1. Full deterministic Python suite (never touches live hardware)
.\prototype\.venv\Scripts\pytest.exe -v prototype\tests\test_pipeline.py

# 2. JS syntax checks (landing + web_ui inline <script> — see docs/TESTING.md)
node --check landing\app.js

# 3. Refresh 2x HiDPI showcase PNGs after any web_ui.py visual edit
.\prototype\.venv\Scripts\python.exe prototype\scripts\capture_screenshots.py

# 4. Local MSIX staging & non-display dry run (never publish local builds!)
.\prototype\.venv\Scripts\python.exe prototype\build_windows.py --mode onedir --msix-stage
```

## 6. High-Risk Windows & Packaging Pitfalls (Already Solved — Do Not Regress)
- **`GET_ADVANCED_COLOR_INFO_2`:** Must query `type = 15, size = 36` (`0 = SDR, 1 = WCG/ACM, 2 = HDR`), never `type = 16` (`SET_HDR_STATE`). See `ADR-003`.
- **Modern Standby (`S0ix`):** `SleepHandoffGuard` must use hidden `WS_POPUP` (never `HWND_MESSAGE`) + `GUID_CONSOLE_DISPLAY_STATE` + `PowerRegisterSuspendResumeNotification`. See `ADR-004`.
- **MSIX Storage & Startup:** All writable files stay under `%LOCALAPPDATA%\CircadianDesk\` (Policy `10.2.7`); under `is_packaged_msix()`, never write `HKCU\Run` — use `windows.startupTask` (`--background`) + `ms-settings:startupapps`. See `ADR-008`.
- **Web UI Polling vs. Open Popovers:** Never overwrite schedule inputs or close active time popovers during 2-second `/api/state` polls (`!formDirty && !activePicker`). See `ADR-009`.
- **Dev PC Onboarding Caveat:** Existing host `%LOCALAPPDATA%\CircadianDesk\config.json` skips first-run onboarding under MSIX due to Windows VFS read-through; clean machines show onboarding normally.

## 7. Session Start & End Protocol
### Start of Every Session
1. Inspect `git status` and `git log --oneline -n 10`.
2. If `docs/internal/HANDOFF.md` exists locally, read it first for live URLs, founder standing preferences, and active next steps.
3. Consult `docs/ARCHITECTURE.md` and `docs/DECISIONS.md` before changing photobiology, display APIs, UI, or packaging.

### End of Every Session (Before Reporting Done)
1. Run `pytest` and `node --check` (both `landing/app.js` and `web_ui.py` inline JS); confirm 100% pass.
2. Refresh `docs/screenshots/*.png` via `prototype/scripts/capture_screenshots.py` if any UI visuals changed.
3. Update `CHANGELOG.md` (user-facing changes), `docs/DECISIONS.md` (new ADRs/fixes), and — if present locally — `docs/internal/HANDOFF.md` & `docs/internal/PROGRESS.md`.
4. Confirm via `git status` and `git check-ignore` that zero `docs/internal/` or `*_TR.md` files are staged or untracked.
