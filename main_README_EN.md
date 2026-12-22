<div align="center">

# TI-84 Plus x XIAO ESP32S3 Sense: Embedded Vision & Connectivity Mod

**System Architecture, Core Engineering Breakthroughs & End-to-End Implementation Roadmap**

[English](./README.md) | [简体中文](./README_CN.md)

![Host](https://img.shields.io/badge/Host-TI--84%20Plus-2C3E50)
![MCU](https://img.shields.io/badge/MCU-XIAO%20ESP32S3%20Sense-1A73E8)
![Camera](https://img.shields.io/badge/Camera-OV3660%20%2F%20OV5640-12B5CB)
![Power](https://img.shields.io/badge/Power-4x%20AAA%20NiMH%20%2F%20S9V11F5-0F9D58)
![Deep Sleep](https://img.shields.io/badge/Deep%20Sleep-~1.4%20mA%20(0x3008)-E37400)

</div>

The core objective of this modification project is to embed a **Seeed Studio XIAO ESP32S3 Sense** module inside a **TI-84 Plus** graphing calculator without altering its external appearance or breaking native calculator functionality. The system reuses the original **4x AAA series battery bay** for power and internally wires into the **2.5mm TRS communication port (TI DBus)** for bidirectional data exchange, forming a complete embedded closed loop: **on-demand deep-sleep wakeup -> multi-frame image capture (typically 3-shot burst) -> Wi-Fi/TLS cloud inference -> result transmission back to the calculator -> full-chain deep sleep**.[^1][^2][^3][^4]

The entire development trajectory is fundamentally a systematic engineering assault on four physical bottlenecks: **micro-enclosure constraints, high-current pulse loads, mixed voltage domains, and uncontrolled hardware leakage**. Ultimately, the design converges on four decisive engineering solutions:

1. **Power Delivery Finalization**: Abandoning series chains of `1N4007` silicon diodes on alkaline cells in favor of **4x low-internal-resistance NiMH rechargeable cells + a single `1N5819` Schottky diode + a 220 uF bulk capacitor** (or a **Pololu S9V11F5 buck-boost module** for alkaline compatibility), simultaneously eliminating static overvoltage and 500 mA peak brownout resets.[^13][^25][^28]
2. **Post-Capture Deep-Sleep Leakage Mitigation**: Addressing the Sense expansion board's always-on camera LDOs and missing hardware `PWDN` pin—which otherwise leave post-capture deep-sleep draw stuck at 50–90 mA—by writing a software standby command to register `0x3008` via SCCB prior to camera deinitialization. Community measurements confirm this drops whole-board OV5640 deep-sleep current to approximately **1.4 mA**, boosting theoretical standby runtime on 800 mAh NiMH cells from under 1 day to **23.8 days**.[^34][^35]
3. **Link Protocol & Offline Firmware Hardening**: Implementing bidirectional MOSFET level shifting, ESP32-S3 native `ESP_EXT1_WAKEUP_ANY_LOW` wakeup, `rtc_gpio_deinit()` pin release, and disabling `USB CDC On Boot` in production builds to completely eliminate 5 V GPIO destruction risks and unplugged hangs.[^5][^39][^41]
4. **Host Recovery SOP**: Standardizing a four-tier troubleshooting and recovery procedure for the TI-84 Plus host to guarantee recoverability throughout hardware modification.[^42]

---

## Table of Contents

- [1. Project Scope & System Architecture](#1-project-scope--system-architecture)
- [2. Four Core Engineering Bottlenecks & Final Solutions](#2-four-core-engineering-bottlenecks--final-solutions)
  - [2.1 Power Delivery Crisis: Static Overvoltage vs. Dynamic Collapse](#21-power-delivery-crisis-static-overvoltage-vs-dynamic-collapse)
  - [2.2 Vision Pipeline & Deep-Sleep Leakage Mitigation (90 mA to 1.4 mA)](#22-vision-pipeline--deep-sleep-leakage-mitigation-90-ma-to-14-ma)
  - [2.3 Link Protocol & Firmware Pitfalls: DBus Handshake, Wakeup Logic & Offline Hangs](#23-link-protocol--firmware-pitfalls-dbus-handshake-wakeup-logic--offline-hangs)
  - [2.4 TI-84 Plus Host Troubleshooting & Recovery SOP](#24-ti-84-plus-host-troubleshooting--recovery-sop)
- [3. End-to-End Implementation Roadmap](#3-end-to-end-implementation-roadmap)
  - [Phase 1: Power Path Finalization & Surge Protection](#phase-1-power-path-finalization--surge-protection)
  - [Phase 2: Signal Isolation & Mechanical Integration](#phase-2-signal-isolation--mechanical-integration)
  - [Phase 3: Low-Power Firmware State Machine](#phase-3-low-power-firmware-state-machine)
  - [Phase 4: Bench Validation Gate](#phase-4-bench-validation-gate)

---

## 1. Project Scope & System Architecture

Compared to the earlier open-source **TI-32** project—which used a XIAO ESP32-C3 exclusively for text-based internet access and ChatGPT interaction—this architecture upgrades to the **XIAO ESP32S3 Sense** equipped with **8 MB OPI PSRAM** and a detachable **OV3660 / OV5640** camera expansion board. While this turns the calculator into an edge-cloud visual terminal, it pushes power transients, thermal management, pin multiplexing, and standby leakage to the physical limits of miniature hardware.[^1][^5][^6][^8][^9]

The system must operate within four rigid hardware boundaries:

- **Supply Voltage & Transient Current**: The TI-84 Plus 4x AAA series battery pack spans **4.4 V (depleted) to 6.4 V (fresh alkaline open-circuit)**, whereas the XIAO ESP32S3's internal `SGM6029C` synchronous buck converter has a recommended maximum input of only **5.5 V** (absolute maximum **6.0 V**), and community schematic analysis warns that `VBUS`-side ceramic capacitors may only be rated for 6.3 V.[^2][^13][^14] Simultaneously, the ESP32-S3 single 3.3 V rail requires at least **500 mA** delivery capability (operating range 3.0–3.6 V) to survive image-capture bursts (Seeed specs record 347–366 mA board-level capture peaks, while OV3660/OV2640 640x480 active max peaks reach 0.60–0.65 A) and Wi-Fi TX/calibration spikes (project logs measure 355 mA RF transmit on ESP32-S3-MINI-1-N8, and engineering guides note microsecond RF calibration spikes exceeding 400 mA on ESP32-series devices). Any rail droop below the ESP-IDF default brownout detector (BOD) threshold of approximately **2.44 V** (configurable range 2.43–2.80 V) triggers an immediate reset.[^8][^17][^18][^19][^20][^21][^22]
- **Logic Voltage Domain**: The TI-84 internal 2.5mm TRS link is a **5 V pull-up bidirectional open-drain bus**, whereas all edge GPIOs on the XIAO ESP32S3 are strictly **3.3 V** (absolute max 3.6 V; not 5 V tolerant).[^1][^37][^38]
- **Expansion Board Hardware Leakage**: Despite its ultra-compact stacked footprint (21 x 17.8 x 15 mm), the Sense expansion board keeps its 1.8 V / 2.8 V camera LDOs continuously powered with no switching MOSFET, and its camera `PWDN` and `RESET` pins are hardwired to `VCC_3V3` rather than routed to GPIOs, meaning software deinitialization alone cannot cut standby current.[^1][^34]

### Hardware Architecture & Isolation Topology

```mermaid
flowchart LR
    subgraph TI84 ["TI-84 Plus Host"]
        BATT["4x AAA Series Pack<br/>4.4-5.6 V NiMH / 4.4-6.4 V Alk"]
        DBUS["2.5mm TRS Link (DBus)<br/>Tip=Red / Ring=White / Sleeve=GND<br/>5 V Open-Drain Pull-Up"]
    end

    subgraph PWR ["Power Conditioning & Protection"]
        STAGE["Option A: 1x 1N5819 Schottky<br/>Option B: Pololu S9V11F5 + 1N5819"]
        CAPS["Bulk + Decoupling Caps<br/>220 uF 10 V + 100 nF"]
    end

    subgraph LVL ["Signal Isolation"]
        SHIFT["Dual-Channel N-MOSFET<br/>5 V <-> 3.3 V Bidirectional Shifter"]
    end

    subgraph XIAO ["XIAO ESP32S3 Core"]
        VBUS["5V Pin (Raw VBUS)"]
        LMBR["LMBR4010 Schottky"]
        BUCK["SGM6029C Buck<br/>Rec <= 5.5 V / Abs <= 6.0 V -> 3.3 V"]
        MCU["ESP32-S3R8 (8 MB OPI PSRAM)<br/>RTC GPIOs D0-D5 (GPIO1-6)<br/>EXT1 ANY_LOW Wakeup"]
        RF["U.FL External 2.4 GHz Antenna"]
    end

    subgraph SENSE ["Sense Expansion Board (30-Pin B2B J3)"]
        LDO["Always-On 1.8 V / 2.8 V LDOs<br/>No MOSFET Switch"]
        CAM["OV3660 / OV5640 Sensor<br/>PWDN & RESET Hardwired to 3V3"]
        SD["microSD SPI (D8-D10)<br/>SD_CS + LED Shared (GPIO21)"]
    end

    BATT -->|"Direct Solder <= 0.15 Ohm"| STAGE
    STAGE --> CAPS --> VBUS
    VBUS --> LMBR --> BUCK --> MCU
    MCU <--> RF
    DBUS <-->|"5 V Side"| SHIFT
    SHIFT <-->|"3.3 V Side (D0-D5)"| MCU
    BUCK -->|"Always-On 3V3"| LDO --> CAM
    MCU -->|"14-Pin DVP + SCCB 0x3008 Standby"| CAM
    MCU <-->|"Shared Bus"| SD
```

<!-- Optional: Save the high-resolution hardware diagram to ./assets/hardware_architecture.png and uncomment below -->
<!-- ![TI-84 Plus x XIAO ESP32S3 Sense Hardware Architecture](./assets/hardware_architecture.png) -->

### Pin Allocation & Power Path Boundaries

Several subtle pin-sharing and power-path hazards exist between the XIAO ESP32S3 mainboard and the Sense expansion board. Lock down the following physical boundaries before soldering to prevent peripheral conflicts, backfeeding, or broken deep-sleep wakeups:[^1][^11][^12]

| Subsystem | Pin / Physical Interface | Voltage & Power Domain | Hard Constraints & Pitfall Avoidance |
| :--- | :--- | :--- | :--- |
| **Main Power Input** | Edge `5V` pin (raw `VBUS`) | Via `LMBR4010` to `SGM6029C` (Rec <= 5.5 V, Abs <= 6.0 V) | No built-in reverse-current protection; connecting USB while externally powered can backfeed the PC port. **Always add a series blocking diode** or disconnect batteries before flashing.[^1][^13][^14] |
| **Li-Ion Pads** | Back `BAT+` / `BAT-` pads | Via P-MOS `LP0404N3T5G` to `SGM6029C`; wired to `SGM40567-4.2` | Strictly for a single 3.7–4.2 V Li-ion/LiPo cell. **Never connect 4x AAA packs here**; plugging in USB causes `SGM40567` to charge at 100–110 mA, which is hazardous for non-rechargeable cells.[^1][^2] |
| **3.3 V Rail** | Edge `3V3` pin | `SGM6029C` buck output (IC rated 1 A @ VIN >= 2.3 V; board rated 600–700 mA) | Output only (or isolated bench injection). **Never backfeed external 3.3 V while USB is connected** to prevent rail contention and board lockups.[^1][^13][^15][^16] |
| **TI-Link & Wakeup** | `D0-D5` (GPIO1–6) | 3.3 V logic; all **RTC GPIOs** & ADC1 | Priority assignment for TI-Link (Tip/Ring) and physical trigger keys; supports deep-sleep wakeup without conflicting with Wi-Fi or the SD bus.[^1] |
| **UART / No-Wake** | `D6` (GPIO43), `D7` (GPIO44) | 3.3 V logic; default UART0 TX/RX | **Non-RTC GPIOs; cannot wake from deep sleep.** Never route wakeup triggers or link wakeup lines to `D6`/`D7`.[^1] |
| **Expansion-Occupied** | `D8-D10` (GPIO7–9), `GPIO21` | `D8-D10` = RTC + SPI; `GPIO21` = User LED + `SD_CS` | With the Sense board attached, `D8-D10` are occupied by the microSD SPI bus, and `GPIO21` drives both the onboard LED and `SD_CS` (via 0 Ohm resistor R12).[^12] |
| **Camera & Mic** | Rear 30-pin B2B header (`J3`) | Camera uses 14 dedicated GPIOs; always-on 1.8 V / 2.8 V LDOs | Camera `PWDN`/`RESET` are not routed to GPIOs; PDM mic uses `MTMS`/`MTDI` (cut jumpers `JP1`/`JP2` to reclaim).[^11][^12][^34] |

> [!CAUTION]
> **Hard Electrical Boundaries**: Never wire the 4x AAA battery pack to the rear `BAT+` pad (causes overvoltage and unsafe 100 mA charging on dry cells via `SGM40567`), and never connect the 5 V TI-84 DBus lines directly to XIAO GPIOs without bidirectional level shifting (ESP32-S3 IO absolute maximum is 3.6 V).[^1][^14]

---

## 2. Four Core Engineering Bottlenecks & Final Solutions

### 2.1 Power Delivery Crisis: Static Overvoltage vs. Dynamic Collapse

Power delivery is the single most unforgiving physical bottleneck in the entire build. An intuitive early approach—placing 2 to 3 series `1N4007` silicon diodes (Vishay datasheet max 1.1 V at 1 A; ~0.55–0.7 V at light load) after 4x AAA alkaline cells (~6.4 V fresh open-circuit) to drop idle voltage—traps the system in an unsolvable **"static overvoltage vs. dynamic undervoltage scissor gap"** under real circuit modeling.[^23][^24]

Under a 500 mA transient load, once input approaches output, `SGM6029C` enters 100% duty-cycle dropout operation. The resulting 3.3 V rail voltage is pulled down simultaneously by battery internal resistance, wiring/contact resistance, external diode drop, onboard `LMBR4010` Schottky drop, and `SGM6029C` typical high-side `RDS(ON)` (185 mOhm per datasheet) plus estimated 470 nH miniature inductor DCR (~120 mOhm, modeled collectively as 0.305 Ohm):[^1][^13]

$$V_{\text{3V3}} = \min\!\left(3.30,\; V_{\text{OCV}} - I_{\text{batt}}(R_{\text{batt}} + R_{\text{wire}}) - V_{F,\text{ext}}(I_{\text{batt}}) - V_{F,\text{LMBR}}(I_{\text{batt}}) - I_{\text{3V3}} \cdot 0.305\,\Omega\right)$$

**Root Cause of Historical Failures**: The Energizer E92 alkaline AAA datasheet specifies a fresh nominal internal resistance of **150–300 mOhm/cell** (modeled as 0.88 Ohm total for 4 fresh cells, rising to an estimated 1.80 Ohm at mid-life 1.3 V/cell). Combined with jumper-wire/contact resistance (estimated 0.50 Ohm) and 3x series `1N4007` diodes (~0.90 V typical each at 500 mA, totaling 2.70 V loss), circuit simulation confirms that although 3 mA idle `VBUS` sits safely at **4.75 V**, a **500 mA** camera/Wi-Fi burst collapses `VBUS` to **3.01 V**, leaving only **2.59 V** at `SGM6029C` VIN and driving the `3V3` rail straight down to **2.44 V**—directly tripping the default BOD reset.[^20][^23][^24] Even reducing to 2x `1N4007` with direct soldering (wire resistance 0.15 Ohm) still collapses `3V3` to **1.85 V** at alkaline mid-life (5.20 V) under a 500 mA pulse. Likewise, tapping only 3 alkaline cells directly avoids idle overvoltage (4.80 V) but still collapses to **2.58 V** (below the 3.0 V operating minimum) at mid-life (3.90 V) under 500 mA, while causing uneven cell drain and removing USB backfeed protection.[^1][^18]

#### Physics-Based Voltage Scissor-Gap Simulation Data

<!-- Optional: Save the interactive/rendered voltage chart to ./assets/power_scissor_gap.png and uncomment below -->
<!-- ![Power Topology Voltage Scissor-Gap Analysis](./assets/power_scissor_gap.png) -->

**Dynamic Stress Test: 3.3 V Rail Under 500 mA Peak Load (Safe Zone: 3.00–3.60 V; Default BOD Reset: 2.44 V)**[^18][^20]

| Power Topology (500 mA Peak Load) | VBUS Pin (V) | SGM6029C VIN (V) | 3.3 V Rail (V) | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| 4x Alkaline (Mid 5.2 V) + 2x `1N4007` (soldered) | 2.43 V | 2.01 V | **1.85 V** | Fail (BOD Reset) |
| 4x Alkaline (Fresh 6.4 V) + 3x `1N4007` (jumpers) | 3.01 V | 2.59 V | **2.44 V** | Fail (Hits 2.44 V BOD) |
| 3x Alkaline (Mid 3.9 V) Direct Tap (soldered) | 3.15 V | 2.73 V | **2.58 V** | Fail (< 3.00 V Spec) |
| 4x NiMH (Low 4.4 V) + 1x `1N4007` (soldered) | 3.31 V | 2.89 V | **2.73 V** | Fail (< 3.00 V Spec) |
| **4x NiMH (Low 4.4 V) + 1x `1N5819` (soldered)** | **3.79 V** | **3.37 V** | **3.21 V** | **Pass (>= 3.00 V)** |
| **4x NiMH (Plateau 5.0 V) + 1x `1N5819` (soldered)** | **4.42 V** | **4.00 V** | **3.30 V** | **Pass (>= 3.00 V)** |
| **4x Alkaline (Mid 5.2 V) + `S9V11F5` + `1N5819`** | **4.58 V** | **4.16 V** | **3.30 V** | **Pass (>= 3.00 V)** |
| **4x NiMH (Low 4.4 V) + `S9V11F5`** | **5.00 V** | **4.58 V** | **3.30 V** | **Pass (>= 3.00 V)** |

**Static Overvoltage Test: VBUS Input at 3 mA Deep-Sleep Idle (SGM6029C Rec Max: 5.50 V; Abs Max: 6.00 V)**[^13]

| Power Topology (3 mA Idle Load) | VBUS Pin (V) | SGM6029C VIN (V) | Verdict |
| :--- | :--- | :--- | :--- |
| 4x Alkaline (Fresh) Direct (No Drop) | **6.40 V** | **6.22 V** | Danger (> 6.00 V Abs Max) |
| **4x NiMH (Fresh) + 1x `1N5819` (soldered)** | **5.42 V** | **5.24 V** | **Recommended Pass** |
| 4x Alkaline (Fresh) + 2x `1N4007` (jumpers) | 5.30 V | 5.12 V | Context Only (Fails Peak) |
| 4x NiMH (Fresh) + 1x `1N4007` (soldered) | 5.05 V | 4.87 V | Context Only (Fails Low-Batt Peak) |
| **Pololu `S9V11F5` (5 V Regulated Output)** | **5.00 V** | **4.58 V** | **Recommended Pass** |
| 3x Alkaline (Fresh) Direct Tap | 4.80 V | 4.62 V | Context Only (Fails Mid-Life Peak) |
| 4x Alkaline (Fresh) + 3x `1N4007` (jumpers) | 4.75 V | 4.57 V | Context Only (Fails Peak) |

**Final Power Topology Selection**: Standard buck converters (Pololu `D36V6F5`/`D24V5F5` or `MP1584`) require input headroom of 0.1–1.0 V above 5 V (5.1–5.5 V minimum input), dropping out of regulation across the 4.4–5.0 V battery discharge band; linear regulators (`LM7805`, `AMS1117`) suffer 1.0–2.0 V dropout plus ~5–8 mA quiescent current, disqualifying them for battery use.[^22][^30] Viable production paths narrow to two topologies (NiMH simulation assumes 50–60 mOhm/cell DC internal resistance consistent with standard cylindrical AAA NiMH 1 kHz AC impedance of 30–40 mOhm; an official milliohm DC IR table for Panasonic Eneloop BK-4MCC was unavailable in retrieved sources, so bench verification is recommended):[^27]

| Candidate Topology | Input Voltage Window | Output & Current Rating | Extra Quiescent Current (IQ) | Physical Footprint | Engineering Verdict & Boundary Risks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Option A (Minimalist Primary): 4x NiMH + 1x `1N5819` + Bulk Cap** | 4.4–5.6 V (full NiMH discharge curve) | Modeled 3.21–3.30 V across full 500 mA peaks | **~0 mA** (series element; reverse leakage applies only on USB, 1 mA max @ 40 V / 25 °C) | Single DO-41 / SMA diode + 5 x 11 mm cap | **Most compact, zero switching noise, native USB backfeed blocking.** Low-IR NiMH (e.g., Eneloop 800 mAh) clears both static and dynamic limits without a regulator board.[^25][^26][^27][^31] |
| **Option B (Universal Primary): Pololu `S9V11F5` (#2836) Buck-Boost** | 3.0 V startup; runs down to **2.0–16 V** | Fixed 5.0 V; **1.5 A** cont. (~700 mA startup limit) | **< 0.2 mA** (~10 uA/V with EN low) | **7.6 x 11.4 x 3.8 mm** (0.5 g) | Regulates 5 V from both alkaline and NiMH. **No reverse-polarity or USB backfeed protection** (add series `1N5819` on VOUT). Note: heavily depleted high-IR alkaline packs (4.4 V, 2.2 Ohm) can pull ~1.48 A in boost mode and collapse VIN; pairing with NiMH eliminates this risk.[^28][^29] |
| **Alternate Buck-Boost: Pololu `S7V7F5` (#2119)** | 2.7–11.8 V | Fixed 5.0 V; 1 A buck / ~500 mA boost | **< 0.1 mA** | 9 x 12 x 3 mm (0.4 g) | Slightly lower IQ, but 500 mA boost headroom is tight and several distributors recommend `S9V11F5` or `S7V8F5` instead.[^30] |
| **Rejected: Pure Buck (`D36V6F5` / `MP1584`)** | >= 5.2 V (`D36V6F5`) or >= 5.5 V (`MP1584` @ 5 V) | 600 mA–3 A | 0.1–0.16 mA | 13 x 10 mm or larger | Cannot regulate across the 4x NiMH plateau (5.0 V) or mid-to-late alkaline voltages (4.4–5.2 V).[^30] |
| **Rejected: Linear LDO (`LM7805` / `AMS1117`)** | 1.0–2.0 V dropout | 0.8–1.5 A | **~5–8 mA** | Bulky & high heat | Excessive dropout and quiescent drain cause rapid battery depletion and brownouts.[^22][^30] |

Regardless of whether Option A or Option B is chosen, three hardware reinforcements are mandatory:
1. **Eliminate jumper wires**: Direct-solder short, low-resistance silicone leads to the battery bay terminals to keep wiring resistance <= 0.15 Ohm.
2. **Place local bulk + ceramic decoupling**: Solder a **220 uF / 10 V** radial electrolytic capacitor (5 x 11 mm package, far more compact than 25 V variants) in parallel with a **100 nF** ceramic capacitor directly across the XIAO `5V`/`GND` pads to absorb microsecond RF transients (for `S9V11F5` with long leads, Pololu also recommends >= 33 uF / 16 V across `VIN`/`GND` to damp LC turn-on spikes).[^22][^29][^31]
3. **Do not substitute `1N4007` on NiMH**: Modeling shows even a single `1N4007` on low-charge NiMH (4.4 V) drops `3V3` to **2.73 V** (< 3.0 V spec) at 500 mA; always use `1N5819` or SMD `SS14` (0.39–0.41 V typical forward drop at 0.5 A).[^18][^26]

---

### 2.2 Vision Pipeline & Deep-Sleep Leakage Mitigation (90 mA to 1.4 mA)

Once image capture works, the XIAO ESP32S3 Sense exposes three subtle pitfalls across memory allocation, thermals, and sleep leakage—with camera standby current directly determining whether battery operation is viable.

**1. OPI PSRAM & Stale / Greenish First Frames**: Arduino IDE leaves PSRAM disabled by default; **OPI PSRAM** must be enabled alongside `CAMERA_FB_IN_PSRAM`, otherwise high-resolution JPEG buffer allocation fails or `esp_camera_fb_get()` times out.[^1][^36] Using `CAMERA_GRAB_WHEN_EMPTY` returns FIFO-queued stale frames left over from earlier captures, while initial frames right after sensor initialization often look dark or greenish before AEC/AWB converges.[^36] Use `fb_count = 2` with `CAMERA_GRAB_LATEST` inside the 8 MB PSRAM pool, or in `fb_count = 1` mode **grab and immediately return (`esp_camera_fb_return()`) the first 2–3 warmup frames** before keeping the target frames.[^36]

**2. OV5640 Thermal Limit & Peak Current Time-Division**: XIAO Sense production has transitioned from OV2640 -> OV3660 -> OV5640.[^8][^9][^10] The OV5640 datasheet specifies **140 mA** active sensor current (20 uA typical standby), and Seeed forum users report XIAO ESP32S3 Sense temperatures approaching **100 °C** during continuous HD MJPEG streaming even with both supplied heatsinks attached.[^10][^32][^33] Continuous streaming must be avoided in favor of strict **capture -> soft-standby -> Wi-Fi time-division multiplexing**: capture the burst into PSRAM, **immediately place the camera into software standby and deinitialize it, and only then bring up Wi-Fi**, eliminating both thermal runaway and overlapping camera + RF current spikes.

**3. Post-Capture 50–90 mA Deep-Sleep Trap & `0x3008` Register Breakthrough**: While a bare XIAO ESP32S3 sleeps at **14 uA** (community bench tests via `BAT+` measure ~30 uA due to `LMBR4010` reverse leakage of 8 uA at 25 °C that doubles quickly with warmth), attaching the Sense expansion board uninitialized raises sleep current to **2.8–3.98 mA** (official specs list 3.00 mA with camera and 3.98 mA with camera + SD; community measures ~2.8 mA) because the 1.8 V / 2.8 V camera LDOs stay permanently powered.[^1][^8][^10][^16][^34] Worse still, because `PWDN` and `RESET` are tied to `VCC_3V3`, Seeed community testing on legacy OV2640 boards proved that **once a photo is taken, calling `esp_camera_deinit()` alone fails to power down the sensor**, leaving deep-sleep current trapped at **~90 mA** (typically 50–90 mA).[^34] Even at a conservative 50 mA floor, 4x 800 mAh NiMH cells drain completely in just **16 hours (0.7 days)**.

**Final Fix & Evidence Boundary**: While publicly available abridged copies of the OV5640 datasheet only list 20 uA typical standby and `0x3008[7]` soft reset (omitting the full Section 7.1 bit table for `0x3008`), `espressif/esp32-camera` Issue #672 and Seeed community tests confirm that writing Bit 6 of SCCB system control register **`0x3008`** (mask/value `0x40`; some implementations write `0x42`, active resume `0x02`, soft reset `0x82`) prior to `esp_camera_deinit()` forces both **OV3660 and OV5640** into hardware-level software standby:[^32][^35]

```cpp
sensor_t *s = esp_camera_sensor_get();
if (s) {
    // Assert 0x3008[6] to enter software standby on OV3660 / OV5640 (some firmware writes 0x42)
    s->set_reg(s, 0x3008, 0x40, 0x40);
}
esp_camera_deinit();
```

Community measurements demonstrate that this command cuts OV3660 board draw from ~135 mA to 50 mA and deep sleep to **< 1 mA**, while lowering whole-board OV5640 deep sleep to **1.4 mA** (verified across 100+ consecutive wake/capture cycles without faults).[^35] Note that **legacy OV2640 sensors do not support `0x3008` software standby** and should be swapped for a drop-in compatible OV3660 or OV5640 module.[^34][^35]

#### Power & Standby Battery Life Model

> [!TIP]
> **Key Power Metrics**: `1.4 mA` measured OV5640 deep sleep via `0x3008` (>97% cut vs. 50 mA leak) | `23.8 Days` theoretical standby on 800 mAh NiMH (34x gain over 0.7 days) | `1.64 mAh` per full 3-shot burst + TLS solve (~34 s active: 4 s @ 350 mA + 30 s @ 150 mA; theoretically ~488 solves per 800 mAh charge ignoring sleep).[^35]

<!-- Optional: Save the standby runtime chart to ./assets/sleep_standby_comparison.png and uncomment below -->
<!-- ![Deep-Sleep Standby Comparison With vs. Without 0x3008 Standby](./assets/sleep_standby_comparison.png) -->

| Deep-Sleep Control Regime | Modeled Sleep Current | 4x Eneloop AAA (800 mAh) | 4x Alkaline AAA (1000 mAh) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Without `0x3008` Standby (Post-Capture Leak) | ~50.0 mA | **0.7 days (16 h)** | **0.8 days (20 h)** | Critical drain trap; sensor stuck active |
| Sense Onboard LDO Baseline (Uninitialized) | ~3.0 mA | 11.1 days (267 h) | 13.9 days (333 h) | Always-on 1.8 V / 2.8 V LDO floor |
| **`0x3008` Soft Standby + `S9V11F5`** | **~1.6 mA** | **20.8 days (500 h)** | **26.0 days (625 h)** | Includes `S9V11F5` < 0.2 mA IQ |
| **`0x3008` Soft Standby + `1N5819` Direct** | **~1.4 mA** | **23.8 days (571 h)** | **29.8 days (714 h)** | Measured OV5640 optimum (34x gain)[^35] |

---

### 2.3 Link Protocol & Firmware Pitfalls: DBus Handshake, Wakeup Logic & Offline Hangs

Even after power and sleep currents are solved, three software/interface traps commonly cause "works on USB bench, freezes when unplugged inside the case."

**1. TI-84 2.5mm DBus Electrical Level & Bit-Order Trap**: The top 2.5mm TRS jack (Tip = Red, Ring = White, Sleeve = GND) is a **5 V pull-up bidirectional open-drain half-duplex bus**.[^37][^38] Because ESP32-S3 pins tolerate at most 3.6 V, both lines require a dual-channel **N-MOSFET bidirectional level shifter** (with separate pull-ups on the 5 V and 3.3 V sides) to avoid GPIO damage or signal integrity issues.[^1][^5][^7] At the protocol layer, DBus uses a four-step handshake: to transmit `0`, pull **Red (Tip)** low -> wait for receiver to pull White low -> release Red -> wait for White release; to transmit `1`, pull **White (Ring)** low and wait for Red ACK. Pulling both lines low simultaneously for **~250 us** signals an error/abort, and the maximum single-bit timeout is **2 seconds**.[^37][^38] Watch out for a common documentation conflict: some personal blogs erroneously describe TI-83/84 DBus as MSb-first, whereas the authoritative TI Link Protocol Guide and `libticables` confirm **LSb-first** byte order.[^37][^38] On the calculator side (Z80 assembly), Port `00` exhibits inverted read/write polarity (`0` reads low, writing `1` pulls low), and Port `03` link interrupts plus Port `08` hardware Link Assist must be managed to prevent TI-OS interference.[^38]

**2. ESP32-S3 Deep-Sleep Wakeup (`ext0` vs. `ext1`) & Pin Lockout**: Only `D0-D5` and `D8-D10` are RTC GPIOs; `D6`/`D7` cannot trigger deep-sleep wakeup.[^1] Crucially, unlike the original ESP32 (where `ext1` only offered `ALL_LOW` and `ANY_HIGH`, forcing mixed `ext0` + `ext1` workarounds), **ESP32-S3 (ESP-IDF v5.1+ / Arduino-ESP32 3.x)** natively supports **`ESP_EXT1_WAKEUP_ANY_LOW`** and **`ESP_EXT1_WAKEUP_ANY_HIGH`** in `esp_sleep_enable_ext1_wakeup()`.[^39] Although `ext0` and `ext1` use separate RTC trigger bits and can coexist, `ext0` forces the `RTC_PERIPH` domain to remain powered during sleep (raising standby draw and conflicting with touch/ULP on legacy ESP32); therefore, multi-line active-low triggers should be **consolidated into a single `ext1` (`ESP_EXT1_WAKEUP_ANY_LOW`) wakeup**.[^39] Enforce two strict ESP-IDF rules:
- When `RTC_PERIPH` is powered down, **internal pull-ups/pull-downs are disabled**—either rely on reliable external pull-ups (such as the 3.3 V side of the level shifter) or explicitly call `esp_sleep_pd_config(ESP_PD_DOMAIN_RTC_PERIPH, ESP_PD_OPTION_ON)` with `rtc_gpio_pullup_en()` to stop floating-pin false wakeups.[^39]
- Upon wakeup, every pin used by `ext0`/`ext1` remains locked in RTC IO mode; **explicitly call `rtc_gpio_deinit(gpio_num)`** before using it as a normal digital GPIO.[^39]

**3. `USB CDC On Boot` Unplugged Deadlock**: Confirmed `espressif/arduino-esp32` issues (#6089, #6983) show that when `USB CDC On Boot` is enabled, running on battery with USB unplugged causes `Serial.print()` to block once the `HWCDC` ring buffer fills, and `Serial.flush()` to hang indefinitely.[^41] **Always disable `USB CDC On Boot` in production builds** and guard debug serial statements behind compile-time macros.

> [!WARNING]
> **Production Build Checklist**: Enable **OPI PSRAM**, disable **USB CDC On Boot**, call **`rtc_gpio_deinit()`** on all wakeup GPIOs at boot, and always write **`0x3008`** standby **before** `esp_camera_deinit()`.[^1][^35][^39][^41]

---

### 2.4 TI-84 Plus Host Troubleshooting & Recovery SOP

After soldering battery tabs, reassembling the shell, or encountering a power transient, a TI-84 Plus often appears "completely dead" when pressing `[ON]`. Do not assume board failure—execute this four-tier recovery sequence in order:[^42]

1. **Rule Out Zero-Contrast Blank Screen**: Press `[ON]`, then repeatedly alternate `[2ND]` followed by `[UP]` arrow to raise contrast—unexpected RAM resets commonly drop LCD contrast to 0, making an active calculator look blank.[^42]
2. **Verify 4x AAA Series Chain & Contact Tension**: TI-84 Plus batteries alternate polarity in series; heat-deformed plastic, oxidized copper pads, or wires wedging springs can open the circuit. Verify polarity cell-by-cell, clean copper contacts, slightly lift bent spring tabs, and measure total battery bay output with a multimeter.[^42]
3. **Force RAM Clear & Full Charge Drain**: Remove 1 AAA cell -> hold `[CLEAR]` -> reinsert the cell and press `[ON]` (expect `RAM Cleared`). If still unresponsive, remove all 4 AAA cells **and** the lithium backup button cell, hold `[ON]` for 10–20 seconds, wait 5 minutes for complete discharge, reinstall all batteries, and raise contrast via Step 1.[^42]
4. **Bootloader OS Reinstallation**: If power loss corrupted the OS, remove 1 AAA cell -> hold `[DEL]` -> reinsert the cell and press `[ON]` until `Waiting... Please install calculator software now` appears, then reflash the OS via TI Connect (if Mini-USB fails to connect, repeat holding `[STAT]` instead of `[DEL]` to force USB OS transfer mode).[^42]

---

## 3. End-to-End Implementation Roadmap

Follow these four sequential engineering phases to move cleanly from bare parts to a field-ready build.

### Phase 1: Power Path Finalization & Surge Protection

1. **Select Power Topology (Option A Recommended)**: For **Option A (Minimalist High-Reliability)**, install 4x low-IR NiMH AAA cells (e.g., Panasonic Eneloop 800 mAh) and wire a **single `1N5819` (through-hole) or `SS14` (SMD) Schottky diode** in series between battery `+` and XIAO `5V` (anode to battery `+`, cathode to XIAO `5V`).[^1][^26][^27] If alkaline AAA support is mandatory, use **Option B (Universal Regulated)**: feed the 4-cell output into a **Pololu `S9V11F5` (#2836)** buck-boost (strictly verify `VIN`/`GND` polarity—reverse voltage destroys it) and place one `1N5819` between `VOUT` and XIAO `5V` to block 5 V backfeeding during USB flashing.[^28][^29]
2. **Solder Bulk & Decoupling Capacitors**: Parallel one **220 uF / 10 V** radial electrolytic capacitor (5 x 11 mm, verify polarity!) and one **100 nF** ceramic capacitor directly at XIAO `5V`/`GND`. When using `S9V11F5` with long leads, add >= 33 uF / 16 V electrolytic across `VIN`/`GND` to suppress LC ringing.[^22][^29][^31]
3. **Direct-Solder Low-Resistance Leads**: Replace all jumper wires and alligator clips with short stranded silicone wires soldered directly to the battery bay main pads (target wiring resistance <= 0.15 Ohm).

### Phase 2: Signal Isolation & Mechanical Integration

1. **Build Bidirectional Level Shifter**: Wire a dual-channel **N-MOSFET bidirectional level shifter** between the internal 2.5mm TRS jack pads (Tip = Red, Ring = White, Sleeve = GND) and the XIAO (5 V side to native calculator pull-ups; 3.3 V side to XIAO `3V3` pull-ups).[^5][^37][^38]
2. **Lock Safe RTC GPIOs**: Assign the 3.3 V shifted Red/White lines and any optional shutter button strictly within **`D0-D5` (GPIO1–6)**, avoiding non-wakeup `D6`/`D7` as well as Sense-occupied `D8-D10` and `GPIO21`.[^1][^12]
3. **RF & Thermal Placement**: Snap in the external U.FL antenna and route it along a plastic inner wall away from metal battery springs and the PCB; if using OV5640, mount the included heatsink and cut a clean lens aperture.[^1][^10][^11] Verify native TI-84 boot, contrast, and keypad travel per Section 2.4 before closing the shell.

### Phase 3: Low-Power Firmware State Machine

Enable **OPI PSRAM** and disable **`USB CDC On Boot`** for production builds.[^1][^41] Execute a strict 7-step unidirectional state machine on every wakeup to enforce thermal/current time-division and ~1.4 mA deep-sleep closure:

```mermaid
stateDiagram-v2
    [*] --> WakeupInit: "EXT1 ANY_LOW Wakeup (D0-D5)"
    WakeupInit --> CameraBurst: "1. esp_sleep_get_wakeup_cause()<br/>+ rtc_gpio_deinit() on Wake Pins"
    CameraBurst --> CameraStandby: "2. Init Cam (PSRAM / GRAB_LATEST)<br/>Flush 2-3 Warmup Frames + 3-Shot Burst"
    CameraStandby --> WifiSolve: "3. SCCB 0x3008[6]=1 Soft Standby<br/>+ esp_camera_deinit() BEFORE Wi-Fi"
    WifiSolve --> RfTeardown: "4. Fast Wi-Fi (RTC BSSID/Channel)<br/>+ HTTPS/TLS Cloud Inference"
    RfTeardown --> DbusReply: "5. WiFi.disconnect(true)<br/>+ WiFi.mode(WIFI_OFF)"
    DbusReply --> DeepSleep: "6. TI DBus LSb-First Reply<br/>(2 s Timeout / 250 us Abort Guard)"
    DeepSleep --> [*]: "7. esp_sleep_enable_ext1_wakeup(ANY_LOW)<br/>+ esp_deep_sleep_start() (~1.4 mA)"
```

1. **Wakeup Identification & Pin Release**: At the start of `setup()`, call `esp_sleep_get_wakeup_cause()` and immediately invoke **`rtc_gpio_deinit(gpio_num)`** on all wakeup RTC pins to restore digital GPIO control.[^39]
2. **Camera Init & Stale-Frame Purge**: Configure `fb_location = CAMERA_FB_IN_PSRAM`, `pixel_format = PIXFORMAT_JPEG`, and `fb_count = 2` with `CAMERA_GRAB_LATEST` (or capture and return 2–3 warmup frames with `fb_count = 1` for AEC/AWB settling), then capture the target burst (e.g., 3 frames) and store JPEGs in PSRAM.[^36]
3. **Immediate Software Standby & Deinit (Core Peak-Splitting Step)**: Immediately after capture—**before enabling Wi-Fi**—call `s->set_reg(s, 0x3008, 0x40, 0x40)` (or write `0x42`) via `esp_camera_sensor_get()`, followed immediately by `esp_camera_deinit()`. This drops OV3660/OV5640 into standby, stopping heat buildup and preventing camera + RF peak overlap.[^35]
4. **Fast Wi-Fi Reconnect & Cloud Solve**: Retrieve cached router BSSID and channel from `RTC_DATA_ATTR` and call `WiFi.begin(ssid, pass, channel, bssid)` to cut reconnect time from 2–3 s to under 1 s, then stream PSRAM images over HTTPS/TLS and receive the response.[^40]
5. **Graceful RF Stack Teardown**: Explicitly close radio stacks (`WiFi.disconnect(true)` / `WiFi.mode(WIFI_OFF)`) prior to sleep to prevent residual state and extra leakage.[^39]
6. **DBus Result Return**: Transmit results to the TI-84 Plus strictly **LSb-first** via the four-step handshake, enforcing a **2-second** per-bit timeout and **250 us** dual-line-low abort recovery.[^37]
7. **Multi-Pin Active-Low Wakeup & Deep Sleep**: Combine DBus and trigger pins into a bitmask, call `esp_sleep_enable_ext1_wakeup(pin_mask, ESP_EXT1_WAKEUP_ANY_LOW)` (verifying reliable external pull-ups or explicitly keeping `RTC_PERIPH` pull-ups enabled), and enter `esp_deep_sleep_start()` at ~1.4 mA.[^35][^39]

### Phase 4: Bench Validation Gate

Before final shell closure, verify all six bench acceptance criteria below:

| Validation Gate | Measurement Method | Pass Criterion | Failure Root-Cause Pointer |
| :--- | :--- | :--- | :--- |
| **1. Static Overvoltage Safety** | Fresh cells installed, device in sleep; measure XIAO `5V` pin with DMM | **<= 5.45 V** (<= 5.28 V after internal `LMBR4010`) | Check for raw alkaline hookup or missing/reversed `1N5819`/`S9V11F5`.[^13] |
| **2. Peak Rail Stability** | Trigger 3-shot burst + Wi-Fi upload; capture `3V3` rail with scope/min-max DMM | **>= 3.15 V** continuously; zero BOD resets | Eliminate `1N4007` and alkaline cells; shorten soldered leads; verify 220 uF cap.[^20][^22] |
| **3. Unplugged Cold Run** | Unplug USB-C; execute full cycle purely on battery | Zero hangs; completes capture -> cloud -> reply -> sleep | Confirm `USB CDC On Boot` is disabled and no blocking `Serial.flush()` remains.[^41] |
| **4. Image Freshness & Quality** | Trigger two consecutive captures of different pages; inspect uploaded JPEGs | Real-time target page; no green tint, dark exposure, or stale frames | Verify OPI PSRAM enabled, `CAMERA_GRAB_LATEST` set, or 2–3 warmup frames discarded.[^1][^36] |
| **5. Post-Capture Sleep Current** | After one full capture-and-sleep cycle, measure series battery current | **<= 1.6 mA** (~1.4 mA direct; ~1.6 mA via `S9V11F5`) | If 50–90 mA, verify `0x3008` is written **before** `esp_camera_deinit()` and sensor is not legacy OV2640.[^34][^35] |
| **6. Host & Link Integrity** | Run repeated sleep/wake TI-84 link transfers and verify native math functions | Reliable wakeup every time; zero corrupted bytes; no host blanking/resets | Check `rtc_gpio_deinit()`, external pull-ups, LSb-first order, and Section 2.4 battery contacts.[^37][^39][^42] |

---

[^1]: DeepBlueMbedded — [Seeed Studio XIAO ESP32S3 Pinout, Datasheet & Schematic](https://deepbluembedded.com/xiao-esp32s3-pinout-datasheet-schematic/)
[^2]: Texas Instruments — [TI-84 Plus Graphing Calculator Specifications](https://education.ti.com/en/products/calculators/graphing-calculators/ti-84-plus)
[^3]: ChromaLock — [TI-32 Wireless Mod for TI-84 (GitHub)](https://github.com/chromalock/TI-32)
[^4]: Hacker News — [TI-32 Architecture Summary (Internal TI-Link & ESP32-C3)](https://news.ycombinator.com/item?id=41550907)
[^5]: Reddit r/esp32 — [ChromaLock TI-32 Mod & MOSFET Level Shifting Discussion](https://www.reddit.com/r/esp32/comments/1gll4fo/chromalock_shares_a_mod_that_turns_ti84/)
[^6]: Log4Jake — [TI-32 Fork & Feature Roadmap (GitHub)](https://github.com/Log4Jake/TI-32)
[^7]: Windows Central — [TI-84 ChatGPT Mod (Voltage & Signal Integrity Constraints)](https://www.windowscentral.com/software-apps/tech-wizard-brings-chatgpt-and-internet-to-ti-84-calculator)
[^8]: Seeed Studio Wiki — [Getting Started with Seeed Studio XIAO ESP32S3](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)
[^9]: Seeed Studio — [XIAO ESP32-S3 Sense Industrial Product Datasheet (PDF)](https://arvidtek.com/wp-content/uploads/2026/09/Seeed-Studio-XIAO-ESP32-S3-Sense-Datasheet.pdf)
[^10]: The Pi Hut — [Seeed Studio XIAO ESP32S3 Sense Specifications](https://thepihut.com/products/seeed-studio-xiao-esp32s3-sense)
[^11]: Seeed Studio Wiki — [Camera Usage for XIAO ESP32S3 Sense](https://wiki.seeedstudio.com/xiao_esp32s3_camera_usage/)
[^12]: ESPBoards — [XIAO ESP32S3 Sense Pinout & Expansion Board Mapping](https://www.espboards.dev/esp32/xiao-esp32s3-sense/)
[^13]: SG Micro — [SGM6029C Buck Converter Datasheet (PDF)](https://www.sg-micro.com/rect/assets/3323f5dc-718f-4b81-b820-398ddb702989/SGM6029.pdf)
[^14]: Seeed Studio Forum — [XIAO ESP32S3 Sense Battery Charging & VBUS Precautions](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-battery-charging/272947)
[^15]: Seeed Studio Forum — [XIAO Freezing & Backfeeding via 5V/3V3 Pins](https://forum.seeedstudio.com/t/xiao-freezing-when-powered-through-5v-pin/295133)
[^16]: Seeed Studio Forum — [XIAO S3 Regulator & LMBR4010 Leakage Analysis](https://forum.seeedstudio.com/t/xiao-s3-low-performance-voltage-regulator/280201)
[^17]: HilPCB — [ESP32-S3 Power Integrity: 3.3V Rail & Decoupling](https://hilpcb.com/en/blog/esp32-s3-power-integrity-tinyml-motor-driver/)
[^18]: Espressif — [ESP32-S3-WROOM-1 / WROOM-1U Datasheet (PDF)](https://cdn-shop.adafruit.com/product-files/5310/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
[^19]: Flux.ai — [ESP32-S3-MINI-1-N8 RF Transmit Current Measurement](https://www.flux.ai/manudi469/esp32-s3-brushed-quadcopter-fc~e5/files/project-specification~73)
[^20]: STONE HMI — [How to Power ESP32 (Default Brownout Threshold)](https://stonehmi.com/hmi-guides/how-to-power-esp32/)
[^21]: Espressif — [ESP-FAQ (Brownout Threshold Range, PDF)](https://docs.espressif.com/projects/esp-faq/en/latest/esp-faq-en-master.pdf)
[^22]: BlueGrays — [ESP32 Brownout Fix](https://bluegrays.com/en/blog/esp32-brownout-detector-was-triggered-fix) & [Linear Regulator vs. Buck Converter](https://bluegrays.com/en/blog/linear-regulator-vs-buck-converter)
[^23]: Vishay — [1N4001–1N4007 Datasheet (PDF)](https://www.vishay.com/docs/88503/1n4001.pdf) & [Electro-Tech-Online 1N4007 VF Thread](https://www.electro-tech-online.com/threads/1n4007-diode.128377/)
[^24]: Energizer — [E92 AAA Alkaline Battery Datasheet (PDF)](https://data.energizer.com/pdfs/E92NA0425.pdf)
[^25]: Vishay — [1N5817–1N5819 Schottky Rectifier Datasheet (PDF)](https://www.vishay.com/docs/88525/1n5817.pdf)
[^26]: Taiwan Semiconductor — [SS14ALH Schottky Datasheet (PDF)](https://services.taiwansemi.com/storage/resources/datasheet/SS14ALH%20SERIES_B2103.pdf) & [Panjit SS14-AU Datasheet (PDF)](https://www.panjit.com.tw/upload/datasheet/SS14-AU.pdf)
[^27]: Cylindrical Ni-MH Specifications — [AAA Ni-MH AC Impedance Reference](https://www.scribd.com/document/398209396/Ni-MH-Cylindrical-Capincrease) & [Panasonic Eneloop 800 mAh AAA Spec](https://shop.baltrade.eu/en/ladowarka-everactive-nc-450-black-4-x-r03-aaa-everactive-800-p15328.html)
[^28]: Pololu — [5V Step-Up/Step-Down Voltage Regulator S9V11F5 (#2836)](https://www.pololu.com/product/2836)
[^29]: Tinkered.ai — [Pololu S9V11F5 Wiring Guide](https://www.tinkered.ai/components/s9v11f5) & [Pololu Forum Backfeeding Troubleshooting](https://forum.pololu.com/t/d24v5f5-and-s9v11f5-failure-troubleshooting/16204)
[^30]: Regulator References — [Pololu S7V7F5](https://www.pololu.com/product/2119/specs), [Pololu D36V6F5](https://www.pololu.com/product/3792), [Pololu D24V5F5](https://www.pololu.com/product/2843/specs), [MPS MP1584](https://www.monolithicpower.com/en/mp1584.html) & [LM7805 Specs](https://www.orwintech.com/TechnologyDetail/lm7805-voltage-regulator-pinout-application-and-alternative)
[^31]: Arduino Store — [Electrolytic Capacitor Radial Package Dimensions](https://store-usa.arduino.cc/products/box-500-electrolytic-capacitors)
[^32]: OmniVision — [OV5640 Product Specification Datasheet (PDF)](https://cdn.sparkfun.com/datasheets/Sensors/LightImaging/OV5640_datasheet.pdf)
[^33]: Seeed Studio Forum — [XIAO ESP32S3 Camera Overheating Measurements](https://forum.seeedstudio.com/t/my-xiao-esp32s3-with-camera-attached-is-overheating/276523?page=2)
[^34]: Seeed Studio Forum — [XIAO ESP32S3 Sense Camera Sleep Current (Page 1)](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-camera-sleep-current/271258)
[^35]: Seeed Studio Forum — [Camera Sleep Current & 0x3008 Standby (Page 2)](https://forum.seeedstudio.com/t/xiao-esp32s3-sense-camera-sleep-current/271258?page=2) & [espressif/esp32-camera Issue #672](https://github.com/espressif/esp32-camera/issues/672)
[^36]: ProjectsLearner — [ESP32-CAM Camera Settings & Warmup](https://projectslearner.com/esp32-cam/camera-settings-quality-framesize) & [espressif/esp32-camera Issue #357](https://github.com/espressif/esp32-camera/issues/357)
[^37]: TI Link Protocol Guide — [Hardware DBus Protocol Specification](https://merthsoft.com/linkguide/hardware.html)
[^38]: TI-83+ Linkport Breakdown — [Z80 Port 00/03/08 Control](https://keshavdeeljur.wordpress.com/2015/09/12/ti-83-linkport-breakdown/) & [Arduino Forum TI Link Handshake](https://forum.arduino.cc/t/diy-ti-89-silverlink-cable/993590)
[^39]: Espressif ESP-IDF — [ESP32-S3 Sleep Modes API Reference (Stable)](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/sleep_modes.html)
[^40]: Zbotic — [ESP32 Wakeup Sources & Fast Wi-Fi Reconnect via RTC Memory](https://zbotic.in/esp32-wakeup-sources-gpio-timer-and-touch-triggers-for-deep-sleep/)
[^41]: espressif/arduino-esp32 — [Issue #6089 (HWCDC Block When Unplugged)](https://github.com/espressif/arduino-esp32/issues/6089) & [Issue #6983 (Board Hang After Serial Monitor Closed)](https://github.com/espressif/arduino-esp32/issues/6983)
[^42]: Texas Instruments KB #37315 — [TI-84 Plus Won't Turn On Troubleshooting](https://education.ti.com/en/customer-support/knowledge-base/ti-83-84-plus-family/troubleshooting-messages-unexpected-results/37315), [iFixit Battery Contact Repair](https://www.ifixit.com/Answers/View/510126/Calculator+won%27t+turn+on) & [Reddit OS Recovery (`DEL`/`STAT`)](https://www.reddit.com/r/TI_Calculators/comments/ixt4cj/ti84_plus_os_wont_install_bricked/)
