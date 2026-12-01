# Testing & Verification Guide (`docs/TESTING.md`)

All verification commands run from the repository root unless noted otherwise.

---

## 1. Local Development Environment
- **Python Virtual Environment (Required):** `prototype\.venv\Scripts\python.exe` (Python 3.11+, zero runtime third-party packages; dev tools include `pytest` and `pyinstaller`).
- **Node.js (Required for JS syntax validation):** Used for `node --check` on `landing/app.js` and the inline `<script>` inside `prototype/orchestrator/web_ui.py`.
- **Microsoft Edge or Google Chrome (Optional, for showcase screenshots):** Used headlessly by `prototype/scripts/capture_screenshots.py` to regenerate 2× HiDPI PNGs in `docs/screenshots/`.
- **Windows SDK (`makepri.exe`, `makeappx.exe`, Optional locally):** Automatically installed on GitHub Actions `windows-latest` runners for production `.msix` packaging.

---

## 2. Hard Test Safety Rules
1. **NEVER pass `--monitor` in automated tests or CI.** Live hardware backlight/color-matrix writes must only occur during intentional interactive human checks.
2. **NEVER mutate real host `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` or `%LOCALAPPDATA%\CircadianDesk\config.json` in tests.** Use `tmp_path` and injected fake/mock providers.
3. **NEVER publish locally built `.exe` or `.msix` artifacts.** Local `.venv` may use `uv`/non-PSF Python; public releases MUST be built on `.github/workflows/release.yml` using official PSF-signed CPython (`actions/setup-python@v5`).

---

## 3. Core Verification Commands

### 3.1 Full Automated Python Test Suite (`pytest`)
```powershell
.\prototype\.venv\Scripts\pytest.exe -v prototype\tests\test_pipeline.py
```
Covers: CIE S 026 photobiology, MIRED/von Kries kinetics, `Y_lut` compensation, QD-OLED/WOLED `>= 42 nit` floor, EDID $\Omega_{\text{proj}}$ & gamut parsing, closed-loop stability & anti-windup, `k=2` 3-state & occlusion logic, `type=15` HDR Auto-Pause, Modern Standby `S0ix` wake handling, neutral `MagUninitialize()`, DDC/CI EEPROM debounce & defensive restore, zero-pixel Auto-Pause, Win32 tray controller, offline HTTP/CSRF API, `--background`/`--version`, `%LOCALAPPDATA%` migration, and MSIX startup branching.

### 3.2 Python Bytecode Syntax Verification (`py_compile`)
```powershell
.\prototype\.venv\Scripts\python.exe -m py_compile `
  prototype\spectral\photobiology.py `
  prototype\orchestrator\config.py `
  prototype\orchestrator\daemon.py `
  prototype\orchestrator\web_ui.py `
  prototype\orchestrator\tray_win32.py `
  prototype\orchestrator\display\windows_display.py `
  prototype\orchestrator\display\app_watcher.py `
  prototype\desktop_entry.py `
  prototype\build_windows.py
```

### 3.3 JavaScript Syntax & Offline UI Invariants (`node --check`)
Verify `landing/app.js` and the inline `<script>` inside `prototype/orchestrator/web_ui.py` (plus zero external URLs, zero `<input type="time">`, and zero `<select>`):
```powershell
node --check landing\app.js

@'
import pathlib, re, subprocess, sys, tempfile
sys.path.insert(0, "prototype")
from orchestrator.web_ui import _DASHBOARD_HTML as html
assert "http://" not in html and "https://" not in html, "external URL leak"
assert 'type="time"' not in html and "<select" not in html, "banned input/select"
scripts = re.findall(r"<script>(.*?)</script>", html, re.S)
assert scripts, "no script block"
tf = pathlib.Path(tempfile.gettempdir()) / "circadian_webui_check.js"
tf.write_text("\n;\n".join(scripts), encoding="utf-8")
subprocess.run(["node", "--check", str(tf)], check=True)
print("WEB_UI JS + INVARIANTS PASS")
'@ | .\prototype\.venv\Scripts\python.exe -
```

### 3.4 Non-Display Simulation Smoke Check
```powershell
.\prototype\.venv\Scripts\python.exe -m orchestrator.daemon --simulate day_to_evening_demo --light none --ticks 4 --interval 0.05
```
*(Run from `prototype\` or with `PYTHONPATH=prototype`.)*

### 3.5 Refresh 2× HiDPI Showcase Screenshots (After Any `web_ui.py` UI Change)
```powershell
.\prototype\.venv\Scripts\python.exe prototype\scripts\capture_screenshots.py
```
Starts a temporary isolated local HTTP server with deterministic mock states (zero display mutation) and writes crisp 2× HiDPI PNGs to `docs/screenshots/{cockpit-evening,onboarding-setup,cockpit-hdr-pause,report-7day}.png`.

### 3.6 Local PyInstaller `--onedir` + MSIX Staging Dry Run
```powershell
.\prototype\.venv\Scripts\python.exe prototype\build_windows.py --mode onedir --msix-stage
```
Verifies:
- `prototype/dist/CircadianDesk/CircadianDesk.exe --version` exits `0` cleanly (even if another instance is running).
- All staged MSIX PNG icons in `prototype/dist/msix_stage/Assets/` are valid PNGs strictly `< 204,800` bytes.
- Never upload locally built binaries to public GitHub Releases or Partner Center — tag and use GitHub Actions CI instead.

### 3.7 WinGet Manifest Validation (When Bumping Version)
```powershell
winget validate --manifest prototype\packaging\winget
```

---

## 4. CI Verification Gates (`.github/workflows/release.yml`)
Every tagged release (`v*`) automatically enforces:
1. Official PSF-signed x64 CPython (`Get-AuthenticodeSignature` on `python3*.dll` must be `Valid` and signed by `Python Software Foundation`).
2. Full `pytest` pass prior to packaging.
3. `--onedir --noupx` PyInstaller build + PE metadata (`1.0.1.0`) + `asInvoker` / `PerMonitorV2` Win32 manifest.
4. GUI executable non-display smoke check (`--version` and `--simulate --light none --ticks 2` piped cleanly).
5. `makepri.exe` + `makeappx.exe` Store `.msix` creation (without `/nv`).
6. `SHA256SUMS.txt` generation + `actions/attest-build-provenance@v2` SLSA attestation (plus conditional `signpath/github-action-submit-signing-request@v3` when `HAS_SIGNPATH == 'true'`).
