# Security Policy

## Reporting a Vulnerability

If you discover a security issue in **Circadian Desk**, its local HTTP server, packaging pipeline, or open-hardware firmware, please report it responsibly through either channel:

1. **Private GitHub Security Advisory (preferred for vulnerabilities):**
   <https://github.com/cagriaksoy191-oss/circadian-desk/security/advisories/new>
2. **Direct Maintainer Form (no GitHub account required):**
   <https://cagriaksoy191-oss.github.io/circadian-desk/feedback.html>

Please include the affected version, Windows build (or OS), reproduction steps, and expected vs. observed behavior. You can expect an initial acknowledgment within **72 hours**.

---

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.0.x` (latest release) | Yes |
| `< 1.0.0` (early dev snapshots) | No — upgrade to latest release |

---

## Canonical Distribution & Verification Sources

Only install **Circadian Desk** from these two official sources:

1. **Microsoft Store (`9NM27LBC38HN`):**
   - URL: <https://apps.microsoft.com/detail/9NM27LBC38HN>
   - WinGet: `winget install 9NM27LBC38HN --source msstore`
   - Automatically signed by Microsoft (`CodeIntegrity.cat`). Publisher: `Çağrı Aksoy` (`arAksoy.CircadianDesk`).
2. **Official GitHub Releases:**
   - URL: <https://github.com/cagriaksoy191-oss/circadian-desk/releases>
   - Every portable ZIP is built reproducibly on public GitHub Actions using official PSF-signed x64 CPython (`--onedir --noupx`) and ships with:
     - **`SHA256SUMS.txt`** checksum verification
     - **SLSA / GitHub Artifact Build Provenance** (`gh attestation verify <zip> -R cagriaksoy191-oss/circadian-desk`)
     - Verified **`VirusTotal 0/68`** clean scan baseline on published portable builds

> **Fake Store Clone Warning:** Do **not** install lookalike apps claiming to be "Circadian Desk" from third-party download mirrors or unverified Microsoft Store publishers. Always verify the exact Store Product ID **`9NM27LBC38HN`** and GitHub repository **`cagriaksoy191-oss/circadian-desk`**.

---

## Local-First Security Guarantees

- **Zero External URLs in Local Control Panel (`web_ui.py`):** The embedded dashboard binds strictly to loopback **`127.0.0.1`** with Host/Origin CSRF guards (`403`) on all `POST` routes and contains **`0`** external `http://` or `https://` URLs (verified automatically in CI/pytest).
- **Zero Telemetry & Zero Outbound Internet:** No analytics, crash reporting, cloud accounts, IP/GPS lookups, or background network requests. Optional smart-light integrations (`Philips Hue CLIP v2`, `WiZ LAN UDP`, `Home Assistant MQTT`) are disabled by default and communicate strictly with user-specified local LAN hosts.
- **Standard-User Execution (`asInvoker`):** Requires zero admin rights, zero global keyboard/mouse hooks (`WH_MOUSE_LL` / `WH_KEYBOARD_LL`), zero screen pixel capture (`DXGI` / `BitBlt`), and zero Registry color-range hacks.
- **Sanitized Local Diagnostics:** The 1-click **Copy Diagnostic Info** button (`GET /api/diagnostics`) operates 100% locally via clipboard and excludes IP addresses, MAC addresses, serial numbers, usernames, hostnames, file paths, Hue keys, and MQTT credentials.
