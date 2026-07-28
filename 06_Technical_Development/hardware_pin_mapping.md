# Hardware Pin Mapping — WaterGuard Smart Leak Protection System

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Canonical — Single Source of Truth
**Classification:** Internal — Technical
**TASK_ID:** SMART_HOME_DOC_007A
**Parent Document:** [SMART_HOME_DOC_007 — Hardware Prototype Specification](hardware_prototype_specification.md)

---

## Purpose

This document is the **single source of truth** for all GPIO, bus, and peripheral pin assignments across the platform. Any change to a pin assignment MUST begin with this document. All other documents (DOC_007, DOC_008, ESPHome YAML configs, wiring diagrams, schematics) MUST derive their pin assignments from this document.

**Scope:** ESP32 DevKit — WaterGuard Leak Controller (all prototype versions V0 → V1 → V2).

---

## Table of Contents

1. [ESP32 Pin Constraints](#1-esp32-pin-constraints)
2. [Canonical Pin Assignment Table](#2-canonical-pin-assignment-table)
3. [Pin Assignment Rationale](#3-pin-assignment-rationale)
4. [V0 → V1 → V2 Evolution](#4-v0--v1--v2-evolution)
5. [Reserved & Forbidden Pins](#5-reserved--forbidden-pins)
6. [Bus Assignments (I²C, UART, SPI)](#6-bus-assignments-i²c-uart-spi)
7. [Future Expansion Slots](#7-future-expansion-slots)
8. [Cross-Reference Matrix](#8-cross-reference-matrix)
9. [Change Control](#9-change-control)

---

## 1. ESP32 Pin Constraints

### 1.1 Input-Only Pins (No Internal Pull-Up/Pull-Down)

These pins CANNOT use `INPUT_PULLUP` or `INPUT_PULLDOWN`. External resistors are required.

| GPIO | Notes |
|---|---|
| **GPIO34** | ADC1_CH6. Input-only. |
| **GPIO35** | ADC1_CH7. Input-only. |
| **GPIO36** | ADC1_CH0 (SENSOR_VP). Input-only. |
| **GPIO39** | ADC1_CH3 (SENSOR_VN). Input-only. |

> ⚠️ **Rule:** All sensors on GPIO34–39 MUST use `mode: INPUT` in ESPHome YAML with an external pull-up resistor (typically 10kΩ to 3.3V).

### 1.2 Strapping Pins (Must Be Stable at Boot)

These pins control ESP32 boot mode. Do NOT use them in ways that would hold them at the wrong level during reset.

| GPIO | Function | Boot Requirement |
|---|---|---|
| **GPIO0** | Boot mode select | HIGH (pull-up) for normal boot. LOW = download/flash mode. Often connected to a button. |
| **GPIO2** | Boot mode + built-in LED | HIGH on boot. Built-in LED is active-LOW on many DevKit boards. Safe for status LED. |
| **GPIO5** | SDIO slave timing | HIGH on boot (internal pull-up). Safe for output. |
| **GPIO12** | MTDI — flash voltage | Must be LOW on boot for 3.3V flash. Internal pull-down. Avoid using if flash issues occur. |
| **GPIO15** | MTDO — JTAG debug | Must be LOW on boot (internal pull-down). Safe for output. |

### 1.3 ADC2 Pins — Wi-Fi Coexistence

ADC2 cannot be used when Wi-Fi is active (which is always, for this platform).

| GPIO | ADC Channel | Usable? |
|---|---|---|
| **GPIO0** | ADC2_CH1 | ❌ Strapping pin + ADC2 |
| **GPIO2** | ADC2_CH2 | ❌ Strapping pin + ADC2 |
| **GPIO4** | ADC2_CH0 | ❌ ADC2 |
| **GPIO12** | ADC2_CH5 | ❌ Strapping pin + ADC2 |
| **GPIO13** | ADC2_CH4 | ❌ ADC2 |
| **GPIO14** | ADC2_CH6 | ❌ ADC2 |
| **GPIO15** | ADC2_CH3 | ❌ Strapping pin + ADC2 |
| **GPIO25** | ADC2_CH8 | ❌ ADC2 |
| **GPIO26** | ADC2_CH9 | ❌ ADC2 |
| **GPIO27** | ADC2_CH7 | ❌ ADC2 |

> **Rule:** All analog sensors MUST use ADC1 pins: GPIO32, GPIO33, GPIO34, GPIO35, GPIO36, GPIO39. (GPIO34–39 are input-only; GPIO32–33 have internal pull-up/down.)

### 1.4 JTAG / Debug Pins

| GPIO | JTAG Function |
|---|---|
| **GPIO12** | TDI |
| **GPIO13** | TCK |
| **GPIO14** | TMS |
| **GPIO15** | TDO |

These can be used as regular GPIO if JTAG debugging is not required (true for production).

---

## 2. Canonical Pin Assignment Table

### 2.1 WaterGuard V2 — Primary Pin Map

| GPIO | Direction | Function | ESPHome Mode | Pull Resistor | Notes |
|---|---|---|---|---|---|
| **GPIO34** | INPUT | Leak Sensor 1 (Kitchen) | `INPUT` | External 10kΩ ↑ to 3.3V | Input-only. No internal pull-up. |
| **GPIO35** | INPUT | Leak Sensor 2 (Boiler) | `INPUT` | External 10kΩ ↑ to 3.3V | Input-only. No internal pull-up. |
| **GPIO36** | INPUT | Leak Sensor 3 (Washing Machine) | `INPUT` | External 10kΩ ↑ to 3.3V | Input-only. No internal pull-up. |
| **GPIO33** | INPUT | Manual Override Button | `INPUT_PULLUP` | Internal (10kΩ ↑ to 3.3V) | Momentary button to GND. Press = LOW. |
| **GPIO25** | OUTPUT | Valve Close Relay (IN1) | — | — | Active-HIGH via relay module optocoupler. `inverted: true` in ESPHome (active-LOW relay). |
| **GPIO26** | OUTPUT | Spare Relay (IN2) | — | — | Reserved for future use (second valve, pump, siren). |
| **GPIO2** | OUTPUT | Status LED (RGB or single) | — | Onboard LED (DevKit) | Active-LOW on most DevKit boards. Use `status_led` component. |

### 2.2 WaterGuard V2 — Complete GPIO Inventory

```
ESP32 DevKit (30-pin or 38-pin)

                    ┌──────────────────────┐
                    │       ESP32          │
                    │                      │
    Leak S1 ◄───────┤ GPIO34  (ADC1_CH6)   │
    Leak S2 ◄───────┤ GPIO35  (ADC1_CH7)   │
    Leak S3 ◄───────┤ GPIO36  (ADC1_CH0)   │
    Button  ◄───────┤ GPIO33               │
                    │                      │
    Relay 1 ───────►│ GPIO25               │
    Relay 2 ───────►│ GPIO26  (spare)      │
    LED     ───────►│ GPIO2   (onboard)    │
                    │                      │
    SDA     ◄──────►│ GPIO21  (I²C)        │
    SCL     ───────►│ GPIO22  (I²C)        │
                    │                      │
    Free            │ GPIO16, GPIO17 (UART2)│
    Free            │ GPIO18, GPIO19 (SPI)  │
    Free            │ GPIO32, GPIO39        │
    Free            │ GPIO4, GPIO5, GPIO13  │
    Free            │ GPIO14, GPIO27        │
                    │                      │
    USB  ───────────┤ USB-UART (flash/OTA) │
    5V   ───────────┤ VIN (from step-down) │
    GND  ───────────┤ GND                  │
                    └──────────────────────┘
```

---

## 3. Pin Assignment Rationale

| GPIO | Why This Pin? |
|---|---|
| **GPIO34/35/36** | Input-only pins are ideal for leak sensors: no risk of accidental output driving. ADC1 capability reserved for future analog sensor upgrade (water level, not just binary). External pull-up gives deterministic HIGH when dry. |
| **GPIO33** | ADC1-capable input with internal pull-up. Good for button — no external resistor needed. Not a strapping pin. |
| **GPIO25** | Standard GPIO. ADC2 (unusable with Wi-Fi) — moot since this is a digital output. Not a strapping pin. |
| **GPIO26** | Standard GPIO. Placed adjacent to GPIO25 for clean relay module wiring (IN1/IN2 side by side on most 2-ch relay modules). Not a strapping pin. |
| **GPIO2** | Built-in LED on most ESP32 DevKit boards. HIGH on boot (safe). Used as status indicator. |
| **GPIO21/GPIO22** | ESP32 default I²C pins. Supported by all ESPHome I²C components. |

---

## 4. V0 → V1 → V2 Evolution

| GPIO | V0 (Lab) | V1 (Functional) | V2 (Installation) |
|---|---|---|---|
| **GPIO34** | Leak Sensor 1 (breadboard) | Leak Sensor 1 (terminal block) | Leak Sensor 1 (cable gland) |
| **GPIO35** | — | Leak Sensor 2 | Leak Sensor 2 |
| **GPIO36** | — | Leak Sensor 3 | Leak Sensor 3 |
| **GPIO33** | — | Manual Override Button | Manual Override Button |
| **GPIO25** | Relay (LED indicator — no valve) | Valve Relay | Valve Relay |
| **GPIO26** | — | Spare Relay | Spare Relay (or 2nd valve for Plus/Total) |
| **GPIO2** | Built-in LED | Status LED (onboard) | External Status LED |

---

## 5. Reserved & Forbidden Pins

### 5.1 DO NOT USE

| GPIO | Reason |
|---|---|
| **GPIO0** | Boot strapping pin. Must be HIGH on boot. Connected to BOOT button on DevKit. Using it may prevent normal boot. |
| **GPIO12** | MTDI strapping. Must be LOW on boot for 3.3V flash. Many DevKit boards have it tied LOW. Using as output may cause flash voltage instability. |
| **GPIO6–GPIO11** | Connected to internal SPI flash on most ESP32 modules. NOT exposed on DevKit boards. |

### 5.2 USE WITH CAUTION

| GPIO | Caution |
|---|---|
| **GPIO15** | MTDO strapping. Must be LOW on boot (internal pull-down). OK for output if the connected load doesn't pull it HIGH during boot. |
| **GPIO1, GPIO3** | UART0 TX/RX. Used for serial programming/debug. Can be repurposed AFTER flashing if `baud_rate: 0` is set in logger. NOT recommended for safety-critical functions. |

---

## 6. Bus Assignments (I²C, UART, SPI)

### 6.1 I²C Bus (Standard)

| Signal | GPIO | Notes |
|---|---|---|
| **SDA** | GPIO21 | ESP32 hardware I²C (I2C_NUM_0). 4.7kΩ pull-up to 3.3V required. |
| **SCL** | GPIO22 | ESP32 hardware I²C. 4.7kΩ pull-up to 3.3V required. |

Devices on I²C bus (future expansion):
- BME280 (temp/humidity/pressure) — 0x76 or 0x77
- BH1750 (light) — 0x23 or 0x5C
- INA219 (DC power monitor) — 0x40

### 6.2 UART (Optional Peripherals)

| Peripheral | RX | TX | Baud | Notes |
|---|---|---|---|---|
| **PZEM-004T** (AC energy) | GPIO16 | GPIO17 | 9600 | Optional. Only for Power Guard variant. |
| **MH-Z19** (CO₂ sensor) | GPIO16 | GPIO17 | 9600 | Optional. Only for Climate Sense variant. |

### 6.3 SPI (Not Used in MVP)

Reserved for future use. Recommended pins: GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI), GPIO5 (CS).

---

## 7. Future Expansion Slots

| Slot | GPIO Options | Potential Use |
|---|---|---|
| **Sensor 4** | GPIO32 or GPIO39 | Additional leak sensor (Premium/Total packages) |
| **Sensor 5** | GPIO32 or GPIO39 | Additional leak sensor (Premium/Total packages) |
| **Relay 3** | GPIO4 or GPIO27 | 2nd valve, pump control, siren |
| **Relay 4** | GPIO13 or GPIO14 | HVAC control, boiler relay |
| **1-Wire Bus** | GPIO4 or GPIO5 | DS18B20 temperature sensors (4.7kΩ pull-up to 3.3V required) |
| **Pulse Counter** | GPIO27 or GPIO32 | Water flow meter |
| **Buzzer** | GPIO13 | Local audible alarm |

---

## 8. Cross-Reference Matrix

Where each GPIO assignment is referenced across the documentation set:

| GPIO | DOC_007 (Hardware) | DOC_008 (ESPHome) | DOC_006 (Architecture) | This Doc |
|---|---|---|---|---|
| GPIO34 | §2.2, §2.3, §4.2 | §9.4, §12.1 | §5.3 | §2.1 |
| GPIO35 | §2.3 | §12.1 | — | §2.1 |
| GPIO36 | §2.3 | — | — | §2.1 |
| GPIO33 | §2.3 | — | — | §2.1 |
| GPIO25 | §2.2, §2.3 | §9.4, §12.1 | §5.3 | §2.1 |
| GPIO26 | §2.3 | — | — | §2.1 |
| GPIO2 | — | §4.3, App B | — | §2.1 |
| GPIO21/GPIO22 | — | App B | — | §6.1 |

---

## 9. Change Control

### 9.1 Process

Any pin assignment change MUST follow this sequence:

1. **Propose** — Issue raised in this document with rationale
2. **Assess** — Impact on DOC_007, DOC_008, wiring diagrams, ESPHome YAML, physical enclosures
3. **Approve** — Architecture review sign-off
4. **Propagate** — Update all dependent documents synchronously
5. **Verify** — Cross-reference audit (like SMART_HOME_AUDIT_001)

### 9.2 Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-07-28 | Product Team | Initial canonical pin map. Resolved GPIO25/GPIO26 conflict. Codified input-only pin rules. |

---

## Document Governance

| Field | Value |
|---|---|
| **TASK_ID** | SMART_HOME_DOC_007A |
| **Version** | 1.0 |
| **Date** | 2026-07-28 |
| **Status** | Canonical — Single Source of Truth |
| **Classification** | Internal — Technical |
| **Supersedes** | Pin assignments in DOC_007 §2.2–2.3, DOC_008 §9.4 & §12.1 |
| **Referenced By** | DOC_007, DOC_008, future wiring diagrams, future schematics |

---

*This document is the single source of truth for all GPIO pin assignments. Any document that references a GPIO pin without citing this document is potentially out of date. If you find a pin assignment that contradicts this document, this document wins — and the other document must be updated.*
