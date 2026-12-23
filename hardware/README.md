# OLGA-8 (V1A-Dev) Open Hardware Reference Architecture

**OLGA-8 (V1A-Dev)** is a battery-free, radio-free, wired **5V USB-C** multi-spectral ambient light sensor designed to pair with **Circadian Desk** over a local USB-CDC NDJSON stream (`100%` local, zero cloud, zero camera/imaging capability).

![OLGA-8 System Block Diagram](olga8-block-diagram.svg)

---

## Core Bill of Materials & Electrical Architecture

| Subsystem | Component / Spec | Notes |
| :--- | :--- | :--- |
| **MCU** | `Raspberry Pi Pico 2` (`RP2350A`) | Dual-core, wired `5V USB-C`, zero Wi-Fi / BLE radio, zero battery |
| **Spectral Sensor (`I²C 0x39`)** | Pin-compatible `ams-OSRAM` OLGA-8 family:<br>• **`TCS3448`** (`14-ch`, 3-cycle `auto_smux`, `DS001121` — EVT/MP target)<br>• **`AS7343`** (`14-ch`, 3-cycle `auto_smux`, `DS001046` — PoC breakout)<br>• **`AS7341`** (`11-ch`, 2-pass manual SMUX — PoC breakout) | Auto-detected at boot on shared address `0x39` (Bank-1 ID `0x5A == 0x81` for `AS7343`/`TCS3448`; Bank-0 ID `0x92` `(val >> 2) == 0x09` for `AS7341`) |
| **Power Regulation (Bare IC PCB)** | `TLV75518PDBVR` external **`1.8V` LDO** | Required when mounting bare OLGA-8 silicon directly on a 4-layer EVT PCB (off-the-shelf Adafruit/SparkFun breakouts include onboard `1.8V` regulation) |
| **Logic Translation (Bare IC PCB)** | `PCA9306DCTR` **`1.8V ↔ 3.3V`** bidirectional I²C level shifter | Protects bare OLGA-8 `1.8V` I/O pins from `RP2350A` `3.3V` logic |
| **Optical Diffuser** | **`180°` PTFE cosine diffuser** | Wide-angle corneal plane cosine weighting; optical-only photodiode array (zero spatial resolution / no imaging) |
| **Power & Data Link** | Wired **`5V USB-C`** (USB-CDC serial NDJSON) | No wireless stack, no battery degradation, no cloud dependency |

### PoC Breakout Wiring (`Pico 2` → Breakout with Onboard `1.8V` LDO)

| Raspberry Pi Pico 2 Pin | Signal | Sensor Breakout |
| :--- | :--- | :--- |
| Pin `36` (`3V3 OUT`) | `3.3V` | `VIN` / `3V3` |
| Pin `38` (`GND`) | `GND` | `GND` |
| Pin `6` (`GP4`) | `I²C0 SDA` | `SDA` |
| Pin `7` (`GP5`) | `I²C0 SCL` | `SCL` |

---

## Metrology & Anti-Flicker Design

Every measurement parameter matches [`../prototype/firmware/pico_as7343.py`](../prototype/firmware/pico_as7343.py) directly:

- **`50/60 Hz` Mains-Null Integration Tiers** (`t_int = (ATIME + 1) × (ASTEP + 1) × 2.78 µs`):
  - **Default (`INT_100MS`):** `ATIME = 35`, `ASTEP = 999` → **`100.08 ms`** (exact integer multiple of both `50 Hz` [5 cycles] and `60 Hz` [6 cycles])
  - **Dim Evening (`INT_300MS`):** `ATIME = 107`, `ASTEP = 999` → **`300.24 ms`** (`<15 lx`)
  - **Night Low-Light (`INT_1000MS`):** `ATIME = 255`, `ASTEP = 1405` → **`1000.62 ms`** (`<1 lx`)
- **Acta IMEKO Constant Mid-Gain:** Fixed **`16×`** default mid-gain (`CONST_MID_GAIN_IDX = 5`) to eliminate multi-decade gain-switching variance jumps; `64×` only when `1000 ms` integration remains dim; `2×` fallback only if saturated at `100 ms`.
- **Hardware Flicker Engine (`FDEN`):** Decodes `FD_STATUS (0xDB)` directly to emit true **`100.0 Hz`**, **`120.0 Hz`**, or **`0.0 Hz`** in the `"FLICKER"` field (never raw ADC counts).
- **Startup Dark-Pedestal Tracking:** Capped low-light offset compensation prior to integration scaling.
- **Disconnect Resilience:** [`../prototype/orchestrator/serial_reader.py`](../prototype/orchestrator/serial_reader.py) handles USB-C disconnects with bounded exponential backoff (`0.5s → 1s → 2s → 4s → max 10s`) and never fabricates stale readings.

---

## Firmware & Host Integration

- **MicroPython Firmware:** [`../prototype/firmware/pico_as7343.py`](../prototype/firmware/pico_as7343.py) (streams NDJSON frames containing `chip`, `channels`, `FLICKER`, and `saturated` flags over USB-CDC)
- **Host Serial Reader:** [`../prototype/orchestrator/serial_reader.py`](../prototype/orchestrator/serial_reader.py) (lazy optional `pyserial`, accepts both nested and flat JSON frames, zero runtime pip dependency in display-only mode)
- **Photobiology Converter:** [`../prototype/spectral/photobiology.py`](../prototype/spectral/photobiology.py) (`AS7343Converter`, CIE S 026:2018 `m-EDI`, `k = 2` `±17%` expanded uncertainty, `<0.3 lx` night noise floor)

> **Status Note:** This directory currently tracks the verified reference architecture, electrical block diagram, and firmware interface. KiCad schematics, 4-layer Gerbers, and mechanical STEP/STL files will be published here upon hardware prototyping milestones.

---

## Licensing

- **Hardware Design & Documentation (`hardware/`):** **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (`CERN-OHL-S-2.0`)** — see [`LICENSE-CERN-OHL-S-2.0.txt`](LICENSE-CERN-OHL-S-2.0.txt).
- **Firmware & Desktop Software (`prototype/`):** **MIT License** — see [`../LICENSE`](../LICENSE).
