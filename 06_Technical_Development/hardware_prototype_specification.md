# Hardware Prototype Specification — WaterGuard Smart Leak Protection System

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Draft — Engineering Specification
**Classification:** Internal / Technical
**TASK_ID:** SMART_HOME_DOC_007

---

## Table of Contents

1. [Prototype Objective](#1-prototype-objective)
2. [Prototype Versions](#2-prototype-versions)
3. [Hardware Architecture](#3-hardware-architecture)
4. [Component Categories](#4-component-categories)
5. [Electrical Safety Concept](#5-electrical-safety-concept)
6. [Physical Design](#6-physical-design)
7. [Installation Concept](#7-installation-concept)
8. [Testing Plan](#8-testing-plan)
9. [Prototype Acceptance Criteria](#9-prototype-acceptance-criteria)
10. [Future Production Considerations](#10-future-production-considerations)

---

## 1. Prototype Objective

### 1.1 What the First Prototype Must Prove

The goal of the first physical prototype is **not** to create a commercial product. The goal is to **prove the complete cycle end-to-end** on real hardware, in a real environment, without any custom manufacturing.

> **The Core Hypothesis:**
> Off-the-shelf ESP32 development boards, commodity sensors, standard relay modules, and Home Assistant + ESPHome software can be assembled into a reliable, safety-critical water leak protection system that detects leaks, shuts off water, and notifies the user — without writing custom firmware or designing custom PCBs.

### 1.2 The Proof Chain

The prototype must demonstrate that each link in the following chain works reliably:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         THE PROOF CHAIN                                    │
│                                                                           │
│  STEP 1           STEP 2           STEP 3           STEP 4      STEP 5   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  ┌───────┐ │
│  │  LEAK    │    │  SIGNAL  │    │AUTOMATION│    │  VALVE   │  │ USER  │ │
│  │DETECTION │───▶│PROCESSING│───▶│ DECISION │───▶│ CONTROL  │─▶│NOTIFY │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘  └───────┘ │
│                                                                           │
│  Physical:        Digital:        Logical:         Physical:     Digital: │
│  Water touches    ESP32 reads     Automation       Relay         Telegram │
│  sensor           GPIO change     triggers         activates     message  │
│  electrodes       debounce        valve close      valve motor   to phone │
│                   MQTT publish    command          closes valve           │
│                                                                           │
│  LATENCY:         <100ms          <500ms           <8sec         <10sec   │
│  (cumulative: water contact → valve closure <1sec)                        │
│  (cumulative: water contact → notification <10sec with internet)          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Success Definition

| Question the Prototype Answers | Success Criteria |
|---|---|
| Can off-the-shelf components form a reliable leak detection system? | All sensors detect water within 2 seconds of contact |
| Can ESPHome handle the full sensor-to-actuator pipeline without custom C++ code? | Entire logic expressed in YAML; no C++ written |
| Does the system work without internet? | Valve closes when internet is disconnected |
| Does the system recover gracefully from failures? | Auto-reconnect after Wi-Fi loss; auto-reboot on hang |
| Is the system installable by someone other than the designer? | An electrician can install it following documentation |
| Can the system run continuously for weeks without intervention? | 30-day continuous operation with zero manual intervention |

### 1.4 What the Prototype Is NOT

| NOT This | Because |
|---|---|
| A commercial product | No certification. No production tooling. No warranty. |
| A final hardware design | Components will change. Custom PCB comes later. |
| A manufacturing blueprint | Designed for hand assembly, not factory production. |
| A certified safety device | Not UL/CE certified. Not for sale. Prototype use only. |
| A one-off lab curiosity | Must be installable and reliable enough for a real apartment test. |

---

## 2. Prototype Versions

Prototype development is split into three incremental versions. Each version builds on the previous one. Each version has a clear goal, a defined hardware set, and a go/no-go gate before proceeding to the next.

### 2.1 Version Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     PROTOTYPE EVOLUTION                                    │
│                                                                           │
│  V0: LABORATORY          V1: FUNCTIONAL         V2: INSTALLATION         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐       │
│  │                 │    │                 │    │                 │       │
│  │  Breadboard     │    │  DIN Enclosure  │    │  DIN Enclosure  │       │
│  │  Jumper wires   │───▶│  Terminal blocks│───▶│  Cable glands   │       │
│  │  USB power      │    │  DC power supply│    │  Labeled ports  │       │
│  │  No valve       │    │  Real valve     │    │  Cable mgmt     │       │
│  │  Desk test      │    │  Real sensors   │    │  Install docs   │       │
│  │                 │    │                 │    │                 │       │
│  │  Goal:          │    │  Goal:          │    │  Goal:          │       │
│  │  Prove logic    │    │  Prove function │    │  Prove install  │       │
│  │                 │    │                 │    │                 │       │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘       │
│                                                                           │
│  Week 1-2               Week 3-6               Week 7-10                 │
│  Cost: €30-50           Cost: €100-150          Cost: €150-200            │
└──────────────────────────────────────────────────────────────────────────┘
```

---

### 2.2 Prototype V0 — Laboratory Prototype

**Goal:** Prove the logic works. Validate the software stack. Understand sensor behavior.

#### Hardware Configuration

| Component | Specification | Purpose |
|---|---|---|
| **Microcontroller** | ESP32 DevKit (any variant with Wi-Fi) | Run ESPHome; read GPIO; publish MQTT |
| **Leak Sensor** | 1× conductivity sensor (PCB trace type or exposed-wire DIY) | Test water detection principle |
| **Relay Module** | 1-channel 5V relay module | Test GPIO → relay switching |
| **Indicator Load** | LED + resistor on relay output (NO valve yet) | Visual confirmation of relay state |
| **Power** | USB cable from laptop or USB charger (5V) | Power ESP32 and relay |
| **Breadboard** | Standard 830-point breadboard + jumper wires | Prototype wiring |
| **Test Container** | Small water container or wet paper towel | Controlled water contact testing |

#### Assembly

```
┌─────────────────────────────────────────────────────────────────┐
│                     V0 — LABORATORY ASSEMBLY                      │
│                                                                   │
│                        BREADBOARD                                 │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                                                              │ │
│  │  ┌──────────────┐          ┌──────────────┐                 │ │
│  │  │  ESP32       │          │  RELAY       │                 │ │
│  │  │  DevKit      │          │  MODULE      │                 │ │
│  │  │              │          │              │                 │ │
│  │  │  GPIO34 ◄────┼──────────┤  IN1         │                 │ │
│  │  │              │          │              │                 │ │
│  │  │  GPIO25 ─────┼─────────►│  (from ESP)  │                 │ │
│  │  │              │          │              │                 │ │
│  │  │  5V ◄────────┼──────────┤  VCC         │                 │ │
│  │  │  GND ◄───────┼──────────┤  GND         │                 │ │
│  │  │              │          │              │                 │ │
│  │  │  USB ────────┼──► PC   │  NO ─────────┼──► LED ──► GND  │ │
│  │  └──────────────┘          └──────────────┘                 │ │
│  │                                                              │ │
│  │  ┌──────────────┐                                           │ │
│  │  │ LEAK SENSOR  │                                           │ │
│  │  │              │                                           │ │
│  │  │  Electrode 1─┼──► GPIO34                                 │ │
│  │  │  Electrode 2─┼──► GND                                    │ │
│  │  │              │                                           │ │
│  │  │  (Pull-up resistor 10kΩ between GPIO34 and 3.3V)         │ │
│  │  └──────────────┘                                           │ │
│  │                                                              │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  SENSOR DETAIL:                                                   │
│  Two exposed conductors (stripped wires or PCB traces).           │
│  Dry: resistance ≈ ∞ (open circuit). GPIO reads HIGH (3.3V).     │
│  Wet: resistance ≈ 50-500kΩ. Current flows. GPIO reads LOW.      │
│                                                                   │
│  POWER: USB cable to laptop (5V). ESP32 onboard regulator.        │
└─────────────────────────────────────────────────────────────────┘
```

#### Software Stack (V0)

| Layer | Component | Configuration |
|---|---|---|
| **Firmware** | ESPHome | `binary_sensor` on GPIO34, `switch` on GPIO25, WiFi client, MQTT client, OTA enabled |
| **Broker** | Mosquitto MQTT | Local broker on developer laptop or HA server |
| **Automation** | Home Assistant | ESPHome native integration + MQTT discovery |
| **Notification** | Telegram Bot | HA Telegram integration — test notification on sensor trigger |

#### V0 Success Criteria

| # | Criterion | Measurement |
|---|---|---|
| V0-1 | Sensor detects water contact | GPIO state changes HIGH→LOW within 2 seconds of water contact |
| V0-2 | ESPHome correctly debounces | No false triggers from momentary contact <500ms |
| V0-3 | MQTT message published on state change | Verified via MQTT subscriber (`mosquitto_sub`) |
| V0-4 | Home Assistant sees the device | ESPHome device appears in HA; entities created |
| V0-5 | Automation triggers on leak | Relay LED toggles when sensor detects water |
| V0-6 | Telegram notification sent | Test message received on phone |
| V0-7 | OTA update works | Firmware updated wirelessly after initial USB flash |

#### V0 Go/No-Go Gate

| Condition | Go | No-Go |
|---|---|---|
| All V0 criteria passed | ✅ Proceed to V1 | ❌ Debug and retest V0 |
| ESPHome YAML is complete, version-controlled | ✅ | ❌ |
| Sensor response time understood | ✅ | ❌ |
| Debounce timing validated | ✅ | ❌ |

---

### 2.3 Prototype V1 — Functional Prototype

**Goal:** Create a self-contained, self-powered unit with a real valve and real sensors. Deploy on a test rig (simulated apartment plumbing).

#### Hardware Configuration — Additions Over V0

| Component | Specification | Purpose |
|---|---|---|
| **Enclosure** | 3D-printed PETG; approx. 160×120×80mm; DIN-rail clip | House all components safely |
| **Power Supply** | 12V DC DIN-rail power supply (30W) | Power ESP32, relay, and valve |
| **DC-DC Converter** | 12V → 5V step-down module (2A) | Power ESP32 from 12V rail |
| **Terminal Blocks** | DIN-rail screw terminals (3× 2-way, 1× 4-way) | Clean wire connections; no breadboard |
| **Fuse** | 1A glass fuse on 12V output | Overcurrent protection |
| **Leak Sensors** | 3× conductivity sensors with 2m cable | Kitchen, boiler, washing machine zones |
| **Electric Ball Valve** | 12V DC motorized ball valve; ½" or ¾"; normally open | Actual water shutoff |
| **Wiring** | 22AWG for signals; 18AWG for power; ferrules on stranded wire | Professional connections |
| **Manual Override** | Physical button on enclosure (GPIO input to ESP32) | Open/close valve without dashboard |

#### Assembly — V1 Internal Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                     V1 — ENCLOSURE LAYOUT                         │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    ENCLOSURE (TOP VIEW)                       │ │
│  │  External: 160×120×80mm (W×H×D)                              │ │
│  │  Internal: ~150×110×70mm                                     │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │  12V DC PSU        │  5V Step-Down    │  ESP32       │   │ │
│  │  │  (DIN rail mount)  │  Converter       │  DevKit      │   │ │
│  │  │                    │                  │              │   │ │
│  │  │  230V AC IN ───────┤  12V IN ─────────┤  5V OUT ────┤   │ │
│  │  │  12V DC OUT ───────┤  5V OUT ─────────┤  USB/5V PIN  │   │ │
│  │  │                    │                  │              │   │ │
│  │  └────────────────────┴──────────────────┴──────────────┘   │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │  RELAY MODULE        │  TERMINAL BLOCKS               │   │ │
│  │  │                      │                                │   │ │
│  │  │  VCC ← 5V            │  TB1: Sensor inputs (6-way)    │   │ │
│  │  │  GND ← GND           │    S1, S2, S3, GND, GND, GND  │   │ │
│  │  │  IN1 ← GPIO25        │                                │   │ │
│  │  │  IN2 ← GPIO26 (spare)│  TB2: Valve output (3-way)     │   │ │
│  │  │                      │    12V, GND, Relay-NO          │   │ │
│  │  │  COM ──► TB2         │                                │   │ │
│  │  │  NO  ──► TB2         │  TB3: Manual button (2-way)    │   │ │
│  │  │                      │    GPIO33, GND                 │   │ │
│  │  └──────────────────────┴────────────────────────────────┘   │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │  CABLE ENTRY (bottom of enclosure)                    │   │ │
│  │  │                                                      │   │ │
│  │  │  [230V AC IN]  [Sensor Wires]  [Valve Wires]         │   │ │
│  │  │  Cable gland    Cable gland      Cable gland          │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  │                                                              │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  INTERNAL WIRING:                                                 │
│                                                                   │
│  230V AC → [Fuse 1A] → 12V PSU → 12V DC Bus                      │
│  12V Bus → 5V Step-Down → 5V Bus (ESP32 + Relay)                 │
│  12V Bus → Terminal Block TB2 (Valve power)                      │
│                                                                   │
│  ESP32 GPIO:                                                      │
│    GPIO34 ← Sensor 1 (with 10kΩ pull-up to 3.3V)                 │
│    GPIO35 ← Sensor 2 (with 10kΩ pull-up to 3.3V)                 │
│    GPIO36 ← Sensor 3 (with 10kΩ pull-up to 3.3V)                 │
│    GPIO25 → Relay IN1 (valve control)                            │
│    GPIO26 → Relay IN2 (spare)                                    │
│    GPIO33 ← Manual override button (with 10kΩ pull-up)           │
│                                                                   │
│  ════════════════════════════════════════════════════════════    │
│  CANONICAL SOURCE: DOC_007A — Hardware Pin Mapping                │
│  (hardware_pin_mapping.md)                                        │
│  ════════════════════════════════════════════════════════════    │
│                                                                   │
│  All internal connections use screw terminals or soldered         │
│  connections with heat-shrink insulation.                         │
│  No breadboard. No jumper wires.                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Software Additions (V1)

| Addition | Purpose |
|---|---|
| **Multi-sensor configuration** | 3× `binary_sensor` with individual names and debounce filters |
| **Multi-relay support** | 2× `switch` for valve + spare output |
| **Manual override button** | `binary_sensor` on GPIO33 → `on_press` toggles valve |
| **Local fail-safe** | ESPHome `on_press` automation: if leak detected, close relay IMMEDIATELY (no HA/MQTT needed) |
| **Health telemetry** | Wi-Fi RSSI, uptime sensor, free heap memory |
| **Watchdog** | Hardware + software watchdog enabled in ESPHome |
| **Restore mode** | `restore_mode: ALWAYS_ON` — after power cycle, relay defaults to ON (valve open) |

#### V1 Success Criteria

| # | Criterion | Measurement |
|---|---|---|
| V1-1 | All 3 sensors detect water independently | Each sensor triggers within 2 seconds |
| V1-2 | Valve physically closes | Water flow stops when relay activates |
| V1-3 | Valve closes in <8 seconds | Timed from sensor wetting to flow stop |
| V1-4 | Notification sent with correct sensor name | Telegram message identifies which sensor triggered |
| V1-5 | Local fail-safe works without HA | Disconnect ESP32 from network → wet sensor → valve still closes (ESPHome `on_press`) |
| V1-6 | Manual override button works | Press button → valve toggles open/closed |
| V1-7 | Power cycle recovery | Unplug 230V → wait 10s → plug back → ESP32 boots, connects Wi-Fi, valve defaults to open |
| V1-8 | 48-hour continuous run | No crashes, no false triggers, no Wi-Fi disconnections |
| V1-9 | Enclosure temperature stays safe | Internal temp <45°C after 48 hours (measured with thermocouple) |

#### V1 Go/No-Go Gate

| Condition | Go | No-Go |
|---|---|---|
| All V1 criteria passed | ✅ Proceed to V2 | ❌ Debug and retest V1 |
| Enclosure fits all components without forcing | ✅ | ❌ Redesign enclosure |
| Wiring is secure (tug test passed) | ✅ | ❌ Rework connections |
| Local fail-safe validated | ✅ | ❌ Critical — must work |

---

### 2.4 Prototype V2 — Installation Prototype

**Goal:** Create a unit that an electrician can install in a real apartment following written documentation. Add professional finishing touches.

#### Hardware Configuration — Additions Over V1

| Component | Specification | Purpose |
|---|---|---|
| **Enclosure V2** | 3D-printed PETG; design improvements from V1 feedback; ventilation slots added | Professional appearance |
| **DIN-Rail Mounting Kit** | Integrated DIN clip on enclosure back; fits 35mm standard DIN rail | Standard electrical panel mounting |
| **Cable Glands** | PG9 or M12 cable glands (3× bottom, 1× side) | Professional cable entry; strain relief |
| **Labels** | Printed labels: "SENSOR 1", "SENSOR 2", "SENSOR 3", "VALVE", "POWER", "RESET" | Installer can identify every connection |
| **Cable Management** | Internal cable ties + mounting points; wire channels | Clean internal layout; no loose wires |
| **Status Indicator** | 1× RGB LED (external, visible on enclosure front) | Green = normal; Red = leak; Yellow = offline |
| **Reset Button** | External push button (momentary) | Reboot ESP32 without opening enclosure |
| **Sensor Mounts** | 3D-printed sensor housings with adhesive backing | Clean sensor installation on floor/wall |
| **Installation Kit** | Pre-cut wires, ferrules, screws, wall anchors, zip ties | Everything needed in one box |

#### Assembly — V2 Improvements

```
┌─────────────────────────────────────────────────────────────────┐
│                     V2 — FRONT PANEL                               │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │              WATERGUARD CONTROLLER                     │   │ │
│  │  │              Model: WG-CTRL-V2                        │   │ │
│  │  ├──────────────────────────────────────────────────────┤   │ │
│  │  │                                                      │   │ │
│  │  │  ● STATUS: NORMAL                       [ RESET ]    │   │ │
│  │  │    (Green LED)                          (Button)     │   │ │
│  │  │                                                      │   │ │
│  │  │  SENSORS:  1 ● OK   2 ● OK   3 ● OK                  │   │ │
│  │  │  VALVE:    ● OPEN                                    │   │ │
│  │  │  WI-FI:    ● CONNECTED                               │   │ │
│  │  │                                                      │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  │                                                              │ │
│  │  BOTTOM EDGE:                                                │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │ [POWER]   [S1] [S2] [S3]   [VALVE]   [ETHERNET]     │   │ │
│  │  │ 230V AC   Sensor inputs    12V DC     (future)       │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  │                                                              │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  BACK: DIN-rail clip (35mm standard). Snap-on installation.       │
│  TOP: Ventilation slots (passive cooling).                        │
│  LEFT/RIGHT: Solid walls.                                        │
└─────────────────────────────────────────────────────────────────┘
```

#### V2 Documentation Deliverables

| Document | Contents |
|---|---|
| **Installation Guide** | Step-by-step with photos: mount enclosure, connect power, wire sensors, install valve, power-on, test |
| **Wiring Diagram** | A4 printout: all connections with color codes and terminal labels |
| **Quick Reference Card** | Laminated card: LED codes, button functions, troubleshooting |
| **Commissioning Checklist** | 10-step test procedure: sensor test → valve test → notification test → sign-off |

#### V2 Success Criteria

| # | Criterion | Measurement |
|---|---|---|
| V2-1 | An electrician can install V2 following only the printed documentation | Observed test: electrician given box + docs; completes install without asking questions |
| V2-2 | Installation time <3 hours | Timed from unboxing to commissioning test passed |
| V2-3 | All labels are correct and readable | Visual inspection |
| V2-4 | Cable management passes "finger test" | No loose wires accessible; cables routed cleanly |
| V2-5 | Status LED correctly indicates all states | Green (normal), Red (leak), Yellow (offline), Flashing Red (valve failure) |
| V2-6 | Reset button reboots ESP32 cleanly | ESP32 reboots, reconnects Wi-Fi, reconnects MQTT within 30 seconds |
| V2-7 | Enclosure passes "drop test" (30cm onto desk) | No internal damage; system operational after drop |
| V2-8 | 7-day continuous run in test environment | Zero unplanned reboots; zero false alarms; zero missed detections |

---

## 3. Hardware Architecture

### 3.1 Conceptual Hardware Topology

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    HARDWARE ARCHITECTURE — SINGLE APARTMENT                │
│                                                                           │
│                          ┌──────────────────────┐                        │
│                          │    ELECTRICAL PANEL   │                        │
│                          │    (DIN-Rail)         │                        │
│                          │                      │                        │
│  230V AC Mains ─────────▶│  ┌────────────────┐  │                        │
│                          │  │ 1A Fuse        │  │                        │
│                          │  └───────┬────────┘  │                        │
│                          │          │           │                        │
│                          │  ┌───────▼────────┐  │                        │
│                          │  │ 12V DC PSU     │  │                        │
│                          │  │ (DIN-Rail)     │  │                        │
│                          │  │ 30W            │  │                        │
│                          │  └───────┬────────┘  │                        │
│                          │          │ 12V DC    │                        │
│                          │          │           │                        │
│                          │  ┌───────▼────────┐  │                        │
│                          │  │ 5V Step-Down   │  │                        │
│                          │  │ Converter      │  │                        │
│                          │  │ 12V→5V / 2A    │  │                        │
│                          │  └───────┬────────┘  │                        │
│                          │          │ 5V DC     │                        │
│                          │          │           │                        │
│                          │  ┌───────▼────────┐  │                        │
│                          │  │ ESP32          │  │                        │
│                          │  │ Controller     │  │                        │
│                          │  │ (ESPHome)      │  │                        │
│                          │  │                │  │                        │
│                          │  │ GPIO IN:       │  │                        │
│                          │  │  Sensor 1..3   │  │                        │
│                          │  │  Button        │  │                        │
│                          │  │                │  │                        │
│                          │  │ GPIO OUT:      │  │                        │
│                          │  │  Relay 1..2    │  │                        │
│                          │  │  Status LED    │  │                        │
│                          │  │                │  │                        │
│                          │  │ COMM:          │  │                        │
│                          │  │  Wi-Fi 2.4GHz  │  │                        │
│                          │  └──┬──┬──┬──┬───┘  │                        │
│                          │     │  │  │  │ GPIO  │                        │
│                          │     │  │  │  │       │                        │
│                          │  ┌──▼──▼──▼──▼───┐  │                        │
│                          │  │ Relay Module  │  │                        │
│                          │  │ 2-Channel     │  │                        │
│                          │  │ 5V coil       │  │                        │
│                          │  │ 10A/250V      │  │                        │
│                          │  └───────┬───────┘  │                        │
│                          │          │           │                        │
│                          └──────────┼───────────┘                        │
│                                     │                                    │
│                       ┌─────────────┴─────────────┐                      │
│                       │                           │                      │
│                 ┌─────▼─────┐               ┌─────▼─────┐               │
│                 │ 12V DC    │               │ SENSOR    │               │
│                 │ Motorized │               │ WIRES     │               │
│                 │ Ball Valve│               │ (to each  │               │
│                 │           │               │  sensor)  │               │
│                 │ ON MAIN   │               └─────┬─────┘               │
│                 │ WATER     │                     │                     │
│                 │ LINE      │         ┌───────────┼───────────┐         │
│                 └───────────┘         │           │           │         │
│                                  ┌────▼───┐  ┌────▼───┐  ┌───▼──┐      │
│                                  │ Leak   │  │ Leak   │  │ Leak │      │
│                                  │Sensor 1│  │Sensor 2│  │Sensor│      │
│                                  │Kitchen │  │Boiler  │  │Wash  │      │
│                                  └────────┘  └────────┘  └──────┘      │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════════│
│  ENCLOSURE: 3D-printed PETG, IP40, DIN-Rail mount, passive ventilation │
│  CONTAINS: ESP32, Relay, DC converters, terminal blocks, fuse          │
│  EXTERNAL: 230V AC in, sensor wires in, valve motor wires out          │
│  DIMENSIONS: ~160×120×80mm (4-6 DIN modules wide)                      │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Signal Chain — End-to-End

```
┌──────────────────────────────────────────────────────────────────────────┐
│  PHYSICAL         ELECTRICAL        DIGITAL         NETWORK      ACTION  │
│                                                                          │
│  Water touches    Resistance        GPIO reads      MQTT msg:   Valve   │
│  sensor PCB       changes           LOW (0V)        "leak=ON"   CLOSES  │
│  electrodes       ∞Ω → ~50kΩ                                        │
│      │                │                │               │           │    │
│      ▼                ▼                ▼               ▼           ▼    │
│  ┌────────┐     ┌──────────┐     ┌──────────┐    ┌──────────┐ ┌──────┐ │
│  │ Water  │     │ Voltage  │     │ ESP32    │    │ MQTT     │ │Valve │ │
│  │ on     │────▶│ divider  │────▶│ GPIO     │───▶│ Publish  │▶│Motor │ │
│  │ PCB    │     │ +pull-up │     │ interrupt│    │ QoS 1    │ │CLOSES│ │
│  └────────┘     └──────────┘     │ +debounce│    └──────────┘ └──────┘ │
│                                  └──────────┘               │           │
│                                       │                     ▼           │
│                                       │              ┌──────────┐       │
│                                       │              │Telegram  │       │
│                                       │              │NOTIFY    │       │
│                                       │              └──────────┘       │
│                                                                          │
│  TIMING:                                                                 │
│  Water contact → GPIO change:         <100ms                             │
│  GPIO change → MQTT publish:           <100ms (with debounce: +500ms)    │
│  MQTT → HA automation → relay:         <500ms                            │
│  Relay → valve fully closed:           5-8 seconds (motorized)           │
│  MQTT → HA → Telegram → phone:         <10 seconds (with internet)       │
│                                                                          │
│  TOTAL (water → valve movement start):  <1 second                        │
│  TOTAL (water → valve fully closed):    <8 seconds                       │
│  TOTAL (water → notification):          <10 seconds                      │
└──────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Safety Hierarchy — Defense in Depth

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    FAIL-SAFE HIERARCHY — THREE LEVELS                      │
│                                                                           │
│  LEVEL 1: ESPHome on_press Automation (ESP32 Local)                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  IF leak_sensor == ON → switch.turn_off: main_valve                 │ │
│  │  Runs on the ESP32 itself. No network needed. No HA needed.         │ │
│  │  Latency: <10ms from GPIO change to relay action.                   │ │
│  │  This is the LAST LINE OF DEFENSE. Must always work.                │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  LEVEL 2: Home Assistant Automation (Local Network)                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  IF MQTT message received (leak = ON) → close valve + notify        │ │
│  │  Runs on the building's HA server. Requires local network.          │ │
│  │  Latency: <500ms. Provides: logging, multi-sensor correlation,      │ │
│  │  notification routing, event history.                               │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  LEVEL 3: Cloud Notification (Internet)                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  HA → Cloud Relay → Telegram API → User's phone                     │ │
│  │  Notifies the human. Requires internet.                             │ │
│  │  Latency: 2-10 seconds. Gracefully degraded if offline.             │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ALL THREE LEVELS OPERATE INDEPENDENTLY.                                  │
│  Level 3 fails → Levels 1+2 still protect.                               │
│  Level 2 fails → Level 1 still protects.                                 │
│  Level 1 fails → Watchdog reboots ESP32.                                 │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Component Categories

*This section defines requirements by category, not by brand or model number. Any component meeting these requirements is acceptable for the prototype.*

### 4.1 Controller

#### Requirements

| Parameter | Requirement | Rationale |
|---|---|---|
| **MCU** | Dual-core, ≥160 MHz | Sufficient for ESPHome + concurrent Wi-Fi + GPIO polling |
| **Wi-Fi** | 802.11 b/g/n, 2.4 GHz | Standard building network compatibility |
| **Flash** | ≥4 MB | ESPHome firmware + OTA partition |
| **GPIO** | ≥8 digital I/O (3.3V logic) | 3 sensors + 2 relays + button + LED + spare |
| **ADC** | Not required for MVP | Leak sensors are binary (GPIO) |
| **USB** | USB-UART for initial flashing | ESPHome initial upload via USB |
| **OTA** | Supported by firmware | Wireless updates after initial flash |
| **Form Factor** | Development board (not bare chip) | No custom PCB in prototype; use off-the-shelf DevKit |
| **Operating Voltage** | 5V via USB or 5V pin | Powered from 12V→5V step-down converter |
| **3.3V Regulator** | Onboard (provides ≥500mA on 3.3V pin) | Power pull-up resistors for sensors |

#### Recommended Category

ESP32 DevKit or equivalent. The ESP32 family is chosen because:
- ESPHome has first-class ESP32 support
- Dual-core allows Wi-Fi stack + application logic on separate cores
- 4MB flash is standard, sufficient for ESPHome + OTA
- Massive community; every problem has been solved
- €3–7 unit cost

*Note: ESP8266 is NOT recommended. Single-core, less GPIO, less flash, and ESPHome is gradually deprecating ESP8266 support for new features.*

### 4.2 Sensors — Water Leak Detection

#### Requirements

| Parameter | Requirement | Rationale |
|---|---|---|
| **Detection Principle** | Conductivity (two exposed electrodes) | Simplest, most reliable, lowest cost |
| **Output Type** | Binary: DRY (open circuit) / WET (closed circuit) | GPIO-compatible; no ADC needed |
| **Detection Time** | <2 seconds from water contact to conductivity change | Rapid response for early shutoff |
| **Electrode Material** | Gold-plated or corrosion-resistant | Prevent oxidation from standing water |
| **Electrode Spacing** | 2–5mm between electrodes | Reliable detection of tap water |
| **Cable Length** | ≥2m (signal wire) | Reach from electrical panel to sensor location |
| **Cable Type** | 2-conductor, 22–24 AWG | Standard alarm/signal cable |
| **Mounting** | Surface-mount (floor or wall); adhesive or screw | Non-invasive installation |
| **Operating Environment** | 0–50°C, 0–95% RH (non-condensing when dry) | Indoor apartment conditions |
| **Serviceability** | Replaceable without soldering (screw terminals) | Field-replaceable by electrician |

#### Sensor Principle of Operation

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONDUCTIVITY SENSOR PRINCIPLE                   │
│                                                                   │
│  DRY STATE:                                                       │
│  ┌──────────────────────┐                                        │
│  │  Electrode A  ○      │  Air gap between electrodes            │
│  │                ↘      │  Resistance ≈ ∞ (open circuit)         │
│  │                  ○    │  GPIO reads HIGH (3.3V via pull-up)    │
│  │  Electrode B  ↗      │                                        │
│  └──────────────────────┘                                        │
│                                                                   │
│  WET STATE:                                                       │
│  ┌──────────────────────┐                                        │
│  │  Electrode A  ○      │  Water bridges electrodes              │
│  │                ═══╗   │  Resistance ≈ 50-500kΩ                 │
│  │                  ║───│  (depends on water mineral content)     │
│  │  Electrode B  ○══╝   │  GPIO reads LOW (<1.0V)                │
│  └──────────────────────┘                                        │
│                                                                   │
│  CIRCUIT:                                                         │
│  3.3V ──[10kΩ pull-up]──┬── GPIO34 (ESP32 input)                 │
│                          │                                        │
│                          ├── Electrode A                          │
│                          │                                        │
│                          └── Electrode B ── GND                   │
│                                                                   │
│  Dry:  GPIO sees 3.3V (pull-up unopposed)                        │
│  Wet:  GPIO sees ~0-1V (voltage divider with water resistance)   │
└─────────────────────────────────────────────────────────────────┘
```

#### Sensor Placement Logic

| Zone | Risk Level | Recommendation |
|---|---|---|
| Under washing machine | High | 1 sensor directly on floor behind/under machine |
| Under boiler / water heater | High | 1 sensor under safety valve discharge pipe |
| Under kitchen sink | High | 1 sensor on cabinet floor |
| Behind toilet | Medium | 1 sensor (Premium package) |
| Near dishwasher | Medium | 1 sensor (Plus package) |
| Bathroom floor (near shower) | Medium | 1 sensor at low point of floor |
| Main water inlet | Low | Monitoring via valve state, not sensor |

### 4.3 Actuator — Electric Ball Valve

#### Requirements

| Parameter | Requirement | Rationale |
|---|---|---|
| **Type** | Motorized ball valve (rotary) | Reliable, proven, available in standard plumbing sizes |
| **Operation** | 2-wire or 3-wire control via relay | Simple ON/OFF control |
| **Voltage** | 12V DC | Same power rail as controller; low-voltage safe |
| **Current Draw** | <2A during operation (5-8 seconds) | Within relay contact rating and PSU capacity |
| **Close Time** | 5-8 seconds (full 90° rotation) | Fast enough to prevent damage; slow enough to avoid water hammer |
| **Default State** | Normally Open (NO) — unpowered = valve open | Safety: power loss → water still flows. Residents need water. |
| **Manual Override** | Physical handle or hex key for manual operation | Must be operable without electricity |
| **Size** | ½" or ¾" (DN15 or DN20) | Standard apartment main water line sizes |
| **Connection** | Threaded (BSP/NPT) | Compatible with standard plumbing fittings |
| **Material** | Brass body, stainless steel ball, PTFE seals | Drinking water safe; corrosion resistant |
| **Operating Pressure** | 0–10 bar (0–145 psi) | Standard residential water pressure (typically 2–6 bar) |
| **Duty Cycle** | Rated for ≥1,000 cycles | Sufficient for years of occasional operation |
| **Position Feedback** | Not required for MVP (open-loop control) | Desirable for V2+ (limit switch feedback verifies closure) |

#### Valve Control Circuit

```
┌─────────────────────────────────────────────────────────────────┐
│                    VALVE CONTROL CIRCUIT                          │
│                                                                   │
│  12V DC Bus ─────┬──────────────────┐                            │
│                  │                  │                            │
│              ┌───▼───┐              │                            │
│              │ RELAY │              │                            │
│              │  NO   │              │                            │
│              │  COM  ├──► Valve Motor (+)                       │
│              └───┬───┘              │                            │
│                  │                  │                            │
│              ┌───▼───┐          ┌───▼───┐                        │
│              │ RELAY │          │ VALVE │                        │
│              │  NC   │          │ MOTOR │                        │
│              │  COM  ├──► Valve Motor (-)  (for reverse)        │
│              └───┬───┘          └───────┘                        │
│                  │                                               │
│  CONTROL LOGIC:                                                  │
│  Relay OFF (de-energized): NO=open, NC=closed                    │
│    → Valve motor unpowered → valve stays in position             │
│                                                                   │
│  Relay ON (energized): NO=closed, NC=open                        │
│    → 12V applied to valve motor → valve CLOSES (5-8 sec)         │
│                                                                   │
│  SIMPLIFIED (spring-return valve):                               │
│  Some valves are "energize to close, spring-return to open."     │
│  Relay ON → close valve. Relay OFF → spring opens valve.         │
│  This is preferred for safety: no power = valve open.            │
│                                                                   │
│  NOTE: For the prototype, use a 2-wire spring-return valve       │
│  if available. It simplifies wiring and improves fail-safe       │
│  behavior.                                                       │
└─────────────────────────────────────────────────────────────────┘
```

### 4.4 Power System

#### Requirements

| Parameter | Requirement | Rationale |
|---|---|---|
| **Input** | 230V AC ±10%, 50 Hz | Standard European mains |
| **Input Protection** | 1A fuse on mains input | Overcurrent/short-circuit protection |
| **Primary Output** | 12V DC, ≥2.5A (30W) | Powers valve motor (2A peak) + step-down converter |
| **Secondary Output** | 5V DC, ≥1A | Powers ESP32 + relay module |
| **PSU Type** | DIN-rail mount, enclosed | Standard electrical panel format |
| **Efficiency** | >80% at rated load | Low heat generation inside enclosure |
| **Protection** | Short-circuit, overcurrent, over-temperature | Safety; reliability |
| **Isolation** | Galvanic isolation between mains and DC output | Electrical safety |
| **Ripple** | <150mV peak-to-peak on DC outputs | Clean power for ESP32 |
| **Hold-up Time** | Not required for MVP | Brief power loss → ESP32 reboots; valve defaults open |

#### Power Budget

| Component | Voltage | Peak Current | Continuous | Power (Peak) |
|---|---|---|---|---|
| ESP32 DevKit | 5V | 0.5A | 0.15A | 2.5W |
| Relay Module (2-ch) | 5V | 0.2A | 0.1A | 1.0W |
| Valve Motor | 12V | 2.0A | 0A (intermittent) | 24W |
| Status LED | 3.3V | 0.02A | 0.02A | 0.07W |
| **Total** | — | — | — | **~28W peak** |

**Power Supply Sizing:** 30W (12V/2.5A) provides comfortable margin. Valve operates for 5-8 seconds per event — average power consumption is much lower.

#### Power Distribution

```
┌─────────────────────────────────────────────────────────────────┐
│                    POWER DISTRIBUTION                             │
│                                                                   │
│  230V AC ──[1A Fuse]──┬── 12V PSU ──┬── 12V Bus                 │
│                       │              │                            │
│                       │              ├── Valve Motor (via Relay) │
│                       │              │                            │
│                       │              └── 5V Step-Down ──┬── ESP32│
│                       │                                 │        │
│                       │                                 └── Relay│
│                       │                                          │
│                       └── (Future: additional PSUs)              │
│                                                                   │
│  PROTECTION:                                                      │
│  • Mains fuse: 1A glass fuse (fast-blow)                         │
│  • 12V output: PSU internal short-circuit protection             │
│  • 5V output: Step-down converter internal protection            │
│  • ESP32: Onboard 3.3V regulator with overcurrent protection     │
│                                                                   │
│  GROUNDING:                                                       │
│  • Mains earth connected to DIN rail and metal enclosure parts   │
│  • DC ground (12V/5V negative) is floating relative to earth     │
│  • All DC negatives tied to common ground bus                    │
└─────────────────────────────────────────────────────────────────┘
```

### 4.5 Connectivity & Communication

| Parameter | Requirement | Rationale |
|---|---|---|
| **Wi-Fi** | 802.11 b/g/n, 2.4 GHz | Standard in all buildings |
| **Wi-Fi Security** | WPA2-PSK minimum | Standard network security |
| **Protocol** | MQTT (primary), ESPHome Native API (secondary) | MQTT for sensor data; Native API for OTA/management |
| **MQTT QoS** | QoS 1 (at least once) for sensor events | Reliable delivery; no duplicates (broker dedup) |
| **MQTT Broker** | Mosquitto (local) | Lightweight, reliable, HA integration |
| **Static IP** | Recommended for controller (DHCP reservation) | Predictable address for monitoring |
| **Reconnect** | Auto-reconnect with exponential backoff | Handle Wi-Fi interruptions gracefully |
| **Last Will Testament** | MQTT LWT: `status` = "offline" on disconnect | Detect offline controllers immediately |

### 4.6 Wiring & Connectors

| Parameter | Specification |
|---|---|
| **Sensor Wire** | 2-conductor, 22 AWG stranded, shielded (optional) |
| **Valve Wire** | 2-conductor, 18 AWG stranded |
| **Internal Power Wiring** | 18 AWG stranded, ferrules on all stranded wire ends |
| **Signal Wiring** | 22 AWG stranded, ferrules |
| **Terminal Blocks** | Screw-type, DIN-rail mount, rated ≥10A |
| **Connector Type** | Screw terminals (no pluggable connectors for prototype) |
| **Cable Entry** | PG9/M12 cable glands (3-5 per enclosure) |

### 4.7 Bill of Materials — Prototype Estimate

*This is an indicative BOM for planning purposes. Actual components will vary based on local availability. Specific brands/models are not specified — any component meeting the category requirements is acceptable.*

| Category | Item | Qty | Est. Unit Cost (€) | Est. Total (€) |
|---|---|---|---|---|
| Controller | ESP32 DevKit (Wi-Fi, 4MB) | 1 | 5–7 | 6 |
| Sensor | Water leak sensor (conductivity PCB) | 3 | 1–3 | 6 |
| Actuator | 12V DC electric ball valve (½" or ¾") | 1 | 35–55 | 45 |
| Actuator Control | 2-channel 5V relay module | 1 | 2–4 | 3 |
| Power | 12V DC DIN-rail PSU (30W) | 1 | 10–15 | 12 |
| Power | 12V→5V DC-DC step-down converter | 1 | 2–4 | 3 |
| Protection | 1A glass fuse + holder | 1 | 1–2 | 1.50 |
| Enclosure | 3D-printed PETG (filament cost) | 1 | 3–5 | 4 |
| Enclosure | DIN-rail clip (3D-printed or metal) | 1 | 1–2 | 1.50 |
| Wiring | Terminal blocks, ferrules, cable glands | 1 set | 8–12 | 10 |
| Wiring | Sensor cables (3× 2m), valve cable (1× 1m) | 1 set | 5–8 | 6 |
| Hardware | Screws, standoffs, cable ties, heat-shrink | 1 set | 3–5 | 4 |
| Indicators | RGB LED + resistor + wiring | 1 | 1–2 | 1.50 |
| **TOTAL (V1 Prototype)** | | | | **~€103.50** |
| **TOTAL (V2 Prototype)** | (adds labels, better enclosure, sensor mounts, kit packaging) | | | **~€120–140** |

*Note: These are prototype quantities (1 unit). At production volumes (50+ units), BOM cost is projected at €55–70 per unit.*

---

## 5. Electrical Safety Concept

### 5.1 Voltage Domain Separation

The prototype must strictly separate dangerous voltages from low-voltage circuits.

```
┌─────────────────────────────────────────────────────────────────┐
│                    VOLTAGE DOMAINS                                 │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   MAINS VOLTAGE DOMAIN                        │ │
│  │                   (DANGEROUS — 230V AC)                       │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │  AREA: Left side of enclosure                         │   │ │
│  │  │                                                      │   │ │
│  │  │  230V AC IN (from electrical panel)                  │   │ │
│  │  │    │                                                 │   │ │
│  │  │    ├── [1A Fuse] ── [12V PSU] ── 12V DC OUT          │   │ │
│  │  │    │                                                 │   │ │
│  │  │    └── Earth (PE) → DIN rail                         │   │ │
│  │  │                                                      │   │ │
│  │  │  TERMINALS: Covered. Labeled "230V AC — DANGER"      │   │ │
│  │  │  WIRE COLOR: Brown (L), Blue (N), Green/Yellow (PE)  │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ═══════════════════════════════════════════════════════════════  │
│                    GALVANIC ISOLATION BARRIER                      │
│                    (Provided by 12V PSU)                           │
│  ═══════════════════════════════════════════════════════════════  │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   LOW VOLTAGE DOMAIN                          │ │
│  │                   (SAFE — ≤12V DC)                            │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │  AREA: Right side of enclosure                        │   │ │
│  │  │                                                      │   │ │
│  │  │  12V DC Bus ──┬── 5V Converter ── ESP32 + Relay      │   │ │
│  │  │               │                                      │   │ │
│  │  │               └── Valve Motor (via Relay contacts)    │   │ │
│  │  │                                                      │   │ │
│  │  │  GPIO signals: 3.3V logic level                      │   │ │
│  │  │  Sensor wires: 3.3V, <1mA (pull-up current)          │   │ │
│  │  │                                                      │   │ │
│  │  │  TERMINALS: Accessible. Color-coded.                 │   │ │
│  │  │  WIRE COLOR: Red (12V/5V+), Black (GND),            │   │ │
│  │  │              White/Yellow (signal)                   │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ENCLOSURE-LEVEL SAFETY:                                          │
│  • Mains terminals COVERED (not accessible without tool)          │
│  • Warning label on enclosure: "230V AC INSIDE — DISCONNECT      │
│    BEFORE OPENING"                                                │
│  • Earth wire connected to DIN rail (if metal) and any exposed    │
│    conductive parts                                               │
│  • Cable glands provide strain relief on all external cables      │
│  • No exposed mains conductors inside when cover is closed        │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Safety Design Principles

| Principle | Implementation | Verification |
|---|---|---|
| **No Direct Mains Switching** | The prototype does NOT switch 230V. It switches 12V DC to the valve motor via relay. | Visual inspection |
| **Galvanic Isolation** | 12V PSU provides isolation between mains and DC circuits. Relay provides optocoupler isolation between ESP32 GPIO and valve circuit. | PSU datasheet; relay module datasheet |
| **Fuse Protection** | 1A fuse on mains input, rated for 250V AC. PSU has internal short-circuit protection. | Verify fuse rating; test short-circuit behavior (on test bench, not in apartment) |
| **Earth Bonding** | Mains earth connected to DIN rail. Any exposed metal (if present) bonded to earth. | Continuity test: earth pin to DIN rail <0.1Ω |
| **Enclosure Integrity** | All mains-voltage connections inside closed enclosure. No live parts accessible without tool. | Visual inspection; "finger test" (IEC 60529 IP40 probe) |
| **Wire Strain Relief** | Cable glands on all external cable entries. Internal wires secured with cable ties. | Tug test: 10N pull on each external cable |
| **Clear Labeling** | Mains terminals marked "230V AC — DANGER". Low-voltage terminals marked with function and voltage. | Visual inspection |
| **Single Point of Disconnection** | Mains input can be disconnected at the electrical panel circuit breaker. | Documented in installation guide |

### 5.3 What the Prototype Does NOT Do

| NOT Done | Why |
|---|---|
| ❌ Switch 230V AC directly | No mains-rated relays. No mains traces on prototype board. |
| ❌ Generate high voltage | No boost converters. No inverters. Maximum voltage inside enclosure: 12V DC (safe). |
| ❌ Store dangerous energy | No large capacitors (>100µF) on mains side. 12V side capacitors discharge in <5 seconds. |
| ❌ Expose conductors | All connections inside enclosure. Cable glands prevent wire pull-out. |
| ❌ Bypass building electrical safety | Installation must comply with local electrical code. Prototype connects to mains ONLY via the electrical panel (protected by circuit breaker and RCD). |

> **Core Principle:** The first prototype must not directly work with dangerous voltage. The only mains-voltage connection is the 12V PSU input — a commercially certified, enclosed DIN-rail power supply. Everything downstream is low-voltage DC.

---

## 6. Physical Design

### 6.1 Enclosure Design Philosophy

The prototype enclosure serves three purposes:
1. **Safety:** Contain electrical connections. Separate mains from low-voltage. Prevent accidental contact.
2. **Function:** Hold all components securely. Allow cable entry. Provide ventilation.
3. **Professionalism:** Look like a real product, not a hobby project. Build confidence with installers and residents.

### 6.2 Enclosure Specifications

| Parameter | V1 (Functional) | V2 (Installation) |
|---|---|---|
| **Material** | 3D-printed PETG (translucent or white) | 3D-printed PETG (white or light grey, sanded finish) |
| **Dimensions (W×H×D)** | 160×120×80mm | 160×120×80mm (optimized from V1 feedback) |
| **Wall Thickness** | 2mm (base), 2.5mm (mounting points) | 2mm (base), 3mm (reinforced corners) |
| **Cover** | Snap-fit lid with 4× screws (M3) | Hinged or snap-fit lid with 2× thumbscrews (tool-less for low-voltage side) |
| **Mounting** | DIN-rail clip (35mm) — 3D-printed spring clip | DIN-rail clip (35mm) — metal spring clip inserted into 3D-printed housing |
| **Ventilation** | 4× 5mm holes (bottom edge) | Ventilation slots: 2× 30mm×3mm (bottom) + 2× 20mm×3mm (top) — convection airflow |
| **Cable Entry** | 3× holes with rubber grommets (bottom) | 4× PG9 cable glands (bottom) + 1× spare (left side, plugged) |
| **Internal Mounting** | 3mm standoffs for ESP32; DIN-rail for PSU; screw-mounted terminal blocks | Same as V1 + cable routing channels + tie-down points |
| **Internal Volume** | ~1,300 cm³ usable | ~1,200 cm³ usable (optimized from V1) |
| **Protection Class** | IP30 (indoor, electrical panel) | IP40 (indoor, electrical panel — protected from solid objects >1mm) |
| **Finish** | As-printed (layer lines visible) | Light sanding + matte clear coat (optional) |
| **Color** | White PETG (natural) | Light grey or white PETG |
| **Labeling** | Hand-written or printed paper labels under tape | Printed vinyl labels or embedded text in 3D print |

### 6.3 Internal Layout Principles

```
┌─────────────────────────────────────────────────────────────────┐
│                    LAYOUT PRINCIPLES                               │
│                                                                   │
│  PRINCIPLE 1: LEFT-TO-RIGHT POWER FLOW                            │
│  230V AC [LEFT] → PSU → 12V → 5V → ESP32 → GPIO → Terminals [RIGHT]
│  Power enters left. Data exits right. Never cross.                 │
│                                                                   │
│  PRINCIPLE 2: TOP-TO-BOTTOM HEAT FLOW                             │
│  PSU (heat source) at TOP. ESP32 at MIDDLE. Terminals at BOTTOM.  │
│  Ventilation: cool air IN at bottom, warm air OUT at top.         │
│                                                                   │
│  PRINCIPLE 3: HIGH VOLTAGE LEFT, LOW VOLTAGE RIGHT                │
│  Mains connections confined to LEFT QUADRANT.                     │
│  All user-accessible terminals on RIGHT / BOTTOM.                 │
│  Physical barrier (internal wall or gap) between domains.         │
│                                                                   │
│  PRINCIPLE 4: SERVICE ACCESS                                      │
│  Terminals face FORWARD or DOWNWARD (accessible when cover off).  │
│  ESP32 USB port accessible without removing ESP32 from mounts.    │
│  Reset button accessible through cover (pin hole or external btn).│
│                                                                   │
│  PRINCIPLE 5: CABLE MANAGEMENT                                    │
│  External cables enter at BOTTOM only.                            │
│  Internal cables routed along enclosure walls (cable channels).   │
│  Cable ties used at 50mm intervals.                               │
│  No wires crossing over the ESP32 (service access).               │
└─────────────────────────────────────────────────────────────────┘
```

### 6.4 External Features

```
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL FEATURES — V2                          │
│                                                                   │
│  FRONT VIEW:                                                      │
│  ┌──────────────────────────────────────┐                        │
│  │  ┌──────────────────────────────┐    │                        │
│  │  │        WATERGUARD            │    │  ← Product label       │
│  │  │        Controller V2         │    │                        │
│  │  └──────────────────────────────┘    │                        │
│  │                                      │                        │
│  │  ● STATUS LED (RGB)                  │  ← Visible through cover│
│  │                                      │                        │
│  │  ○ RESET (pin-hole button)           │  ← Tool-required reset │
│  │                                      │                        │
│  └──────────────────────────────────────┘                        │
│                                                                   │
│  BOTTOM VIEW:                                                     │
│  ┌──────────────────────────────────────┐                        │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ │                        │
│  │  │POWER │ │ S1   │ │ S2   │ │ S3   │ │  ← Cable glands       │
│  │  │230V  │ │Sensor│ │Sensor│ │Sensor│ │                        │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ │                        │
│  │  ┌──────┐                            │                        │
│  │  │VALVE │                            │  ← Valve motor         │
│  │  │12V DC│                            │                        │
│  │  └──────┘                            │                        │
│  └──────────────────────────────────────┘                        │
│                                                                   │
│  BACK VIEW:                                                       │
│  ┌──────────────────────────────────────┐                        │
│  │                                      │                        │
│  │  ══════════════ DIN RAIL CLIP ═══════│  ← 35mm DIN rail       │
│  │                                      │     spring clip        │
│  │  4× mounting holes (M4, for wall     │                        │
│  │  mounting if no DIN rail available)  │                        │
│  │                                      │                        │
│  │  Ventilation slots (top edge)        │                        │
│  └──────────────────────────────────────┘                        │
│                                                                   │
│  LEFT/RIGHT VIEW:                                                 │
│  Solid walls (no features).                                      │
│  V2 may add a spare cable gland plug on left side.               │
└─────────────────────────────────────────────────────────────────┘
```

### 6.5 Sensor Housing (V2)

Leak sensors need physical housings for clean installation:

| Parameter | Specification |
|---|---|
| **Material** | 3D-printed PETG or ABS |
| **Dimensions** | ~40×25×8mm |
| **Design** | Low-profile; sloped edges (not a trip hazard); openings on bottom for water contact |
| **Electrode Access** | Open slots in bottom face — water can flow in and contact electrodes |
| **Mounting** | Double-sided adhesive tape (pre-installed) or 2× screw holes (M3) |
| **Cable Exit** | Side or top exit; cable channel on underside |
| **Color** | White or light grey (matches floor/wall) |
| **Marking** | "WATER SENSOR" engraved or printed on top face |

---

## 7. Installation Concept

### 7.1 Target Installation Scenario

The prototype is designed for installation in a typical apartment with the following water-risk zones:

```
┌─────────────────────────────────────────────────────────────────┐
│                    APARTMENT WATER ZONES                           │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                                                              │ │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────────────────┐   │ │
│  │  │ BATHROOM │    │ KITCHEN  │    │ UTILITY / BALCONY    │   │ │
│  │  │          │    │          │    │                      │   │ │
│  │  │  Shower  │    │  Sink ●  │    │  ┌────────────────┐  │   │ │
│  │  │          │    │          │    │  │ WASHING MACHINE│  │   │ │
│  │  │  Toilet  │    │  Dish-   │    │  │       ●        │  │   │ │
│  │  │          │    │  washer  │    │  └────────────────┘  │   │ │
│  │  │          │    │          │    │                      │   │ │
│  │  │          │    │          │    │  ┌────────────────┐  │   │ │
│  │  └──────────┘    └──────────┘    │  │ BOILER / WATER │  │   │ │
│  │                                  │  │ HEATER         │  │   │ │
│  │  ┌────────────────────────────┐  │  │       ●        │  │   │ │
│  │  │  ENTRANCE / CORRIDOR       │  │  └────────────────┘  │   │ │
│  │  │                            │  │                      │   │ │
│  │  │  ┌──────────────────────┐  │  └──────────────────────┘   │ │
│  │  │  │ ELECTRICAL PANEL     │  │                              │ │
│  │  │  │                      │  │                              │ │
│  │  │  │  ┌────────────────┐  │  │                              │ │
│  │  │  │  │ CONTROLLER ██  │  │  │  ← DIN-rail mounted          │ │
│  │  │  │  └────────────────┘  │  │                              │ │
│  │  │  │                      │  │                              │ │
│  │  │  │  WATER MAIN ────────┼──┼──► Apartment water supply     │ │
│  │  │  │  + VALVE installed  │  │                              │ │
│  │  │  └──────────────────────┘  │                              │ │
│  │  └────────────────────────────┘                              │ │
│  │                                                              │ │
│  │  ● = Leak sensor location                                    │ │
│  │  ██ = Controller (in electrical panel)                       │ │
│  │  ── = Water pipe with valve                                  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  LEGEND:                                                          │
│  S1 = Kitchen sink                                                │
│  S2 = Boiler / water heater                                       │
│  S3 = Washing machine                                             │
│  (Additional sensors for Premium: bathroom, dishwasher, toilet)   │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Sensor Placement Guidelines

| # | Zone | Exact Placement | Rationale |
|---|---|---|---|
| **S1** | Kitchen sink | On cabinet floor, under the sink trap, against the back wall | Most common leak point: pipe fitting under sink |
| **S2** | Boiler / water heater | On floor directly under the safety valve discharge pipe | Boiler safety valve drips when overpressure; overflow tray fills |
| **S3** | Washing machine | On floor behind or directly under the machine; near water inlet hoses | Burst inlet hose = most common washing machine flood |
| **S4** (optional) | Dishwasher | On floor under/behind dishwasher | Inlet/drain hose failure |
| **S5** (optional) | Bathroom | On floor near shower drain or at room's lowest point | Overflow; drain backup |
| **S6** (optional) | Toilet | On floor behind toilet, near supply valve | Supply line failure; toilet overflow |

### 7.3 Controller Placement

| Decision | Choice | Rationale |
|---|---|---|
| **Location** | Inside electrical panel, on DIN rail | Central. Protected. Near power. Near water main (typical layout). |
| **Accessibility** | Electrical panel is typically in entrance/corridor | Accessible to electrician and resident |
| **Wi-Fi Signal** | Electrical panel may be a Faraday cage (metal door) | Test Wi-Fi RSSI at install time. If signal < -75dBm, consider external antenna or relocate. |
| **Alternative** | Wall-mounted enclosure next to electrical panel | If panel is full or signal is poor |

### 7.4 Valve Placement

| Decision | Choice | Rationale |
|---|---|---|
| **Location** | On main cold water inlet pipe, AFTER the water meter, BEFORE any branch to apartment fixtures | One valve controls all water entering the apartment |
| **Orientation** | Horizontal or vertical per manufacturer spec; motor housing accessible for manual override | Serviceability |
| **Bypass** | NOT included in prototype (simplicity) | Production version may include manual bypass valve |
| **Existing Valve** | Installed in series with existing manual shutoff valve. Manual valve upstream (always accessible). | Redundancy; manual override always available |
| **Plumbing** | Installed by a licensed plumber or under plumber supervision | Water damage liability; building code compliance |

### 7.5 Cabling

| Cable | From | To | Length (typical) | Routing |
|---|---|---|---|---|
| S1 (Kitchen) | Sensor under sink | Controller in panel | 3–8m | Along wall baseboard or through cabinets |
| S2 (Boiler) | Sensor under boiler | Controller in panel | 2–5m | Along wall or through utility room |
| S3 (Washing) | Sensor under machine | Controller in panel | 2–5m | Along wall baseboard or through utility room |
| Valve | Valve on water main | Controller in panel | 1–2m | Inside or near electrical panel |
| Power | Electrical panel bus | Controller PSU | 0.2m | Inside electrical panel |

**Cable Routing Rules:**
- Low-voltage signal cables (sensors) must NOT run parallel to mains cables within 150mm (interference)
- Cables run along walls, baseboards, or through existing cable channels — no surface cables across floors
- Cables secured with cable clips at ≤500mm intervals
- All cables labeled at both ends: "WG-S1", "WG-S2", "WG-S3", "WG-VALVE"
- Excess cable coiled neatly near controller (service loop: 200–300mm extra)

### 7.6 Installation Sequence

```
┌─────────────────────────────────────────────────────────────────┐
│                    INSTALLATION SEQUENCE                           │
│                                                                   │
│  STEP 1: PRE-INSTALLATION (15 min)                                │
│  □ Verify Wi-Fi signal at electrical panel location               │
│  □ Verify DIN rail space: at least 6 modules (108mm) wide         │
│  □ Verify water main accessibility for valve installation         │
│  □ Mark sensor locations on floor/wall                            │
│                                                                   │
│  STEP 2: VALVE INSTALLATION (30-60 min) [PLUMBER]                 │
│  □ Shut off water at building main valve                          │
│  □ Cut pipe, install valve, check for leaks                       │
│  □ Run valve cable to electrical panel                            │
│  □ Restore water; verify flow                                     │
│                                                                   │
│  STEP 3: CONTROLLER MOUNTING (15 min)                             │
│  □ Clip controller onto DIN rail in electrical panel              │
│  □ Connect 230V AC power (L, N, PE) to controller PSU input       │
│  □ DO NOT power on yet                                            │
│                                                                   │
│  STEP 4: SENSOR INSTALLATION (30 min)                             │
│  □ Place each sensor at marked location                           │
│  □ Secure with adhesive tape or screws                            │
│  □ Run sensor cables to electrical panel (along walls/baseboards) │
│  □ Connect sensor wires to controller terminals (S1, S2, S3)      │
│                                                                   │
│  STEP 5: VALVE WIRING (5 min)                                     │
│  □ Connect valve cable to controller terminal (VALVE +, VALVE -)  │
│                                                                   │
│  STEP 6: POWER-ON & VERIFICATION (10 min)                         │
│  □ Power on controller                                            │
│  □ Verify: STATUS LED = GREEN (normal)                            │
│  □ Verify: All sensors report DRY (in HA dashboard)               │
│  □ Verify: Valve reports OPEN (in HA dashboard)                   │
│                                                                   │
│  STEP 7: COMMISSIONING TEST (15 min)                              │
│  □ Wet Sensor 1 → verify valve closes → dry sensor → reopen valve │
│  □ Wet Sensor 2 → verify valve closes → dry sensor → reopen valve │
│  □ Wet Sensor 3 → verify valve closes → dry sensor → reopen valve │
│  □ Verify: Telegram notification received for each test            │
│  □ Verify: Local fail-safe (disconnect Wi-Fi → wet sensor →       │
│            valve closes without HA)                                │
│                                                                   │
│  STEP 8: HANDOVER (10 min)                                        │
│  □ Show resident: dashboard, how to check status                  │
│  □ Show resident: manual valve override (physical handle)          │
│  □ Configure Telegram notification for resident's phone            │
│  □ Explain: what to do if notification received                   │
│  □ Provide: Quick Reference Card                                  │
│                                                                   │
│  TOTAL ESTIMATED TIME: 2–3 hours                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Testing Plan

### 8.1 Testing Philosophy

The prototype must pass three categories of tests before it can be installed in a real apartment:

1. **Functional Tests** — Does the system do what it's supposed to do under normal conditions?
2. **Failure Tests** — Does the system handle failures gracefully?
3. **Recovery Tests** — Does the system return to normal operation after a failure?

Each test has a unique ID, clear preconditions, steps, and expected results.

---

### 8.2 Functional Tests (FT)

#### FT-01: Single Sensor Detection

| Field | Detail |
|---|---|
| **Test ID** | FT-01 |
| **Title** | Single Sensor Water Detection |
| **Preconditions** | System powered on; all sensors DRY; valve OPEN; Wi-Fi connected; MQTT connected; HA running |
| **Steps** | 1. Apply water to Sensor 1 (kitchen) electrodes using wet cloth or 5ml water<br>2. Observe system response<br>3. Dry sensor completely<br>4. Reopen valve via dashboard or manual button |
| **Expected Result** | Sensor state changes to WET within 2 seconds<br>Valve begins closing within 1 second<br>Valve fully closed within 8 seconds<br>Telegram notification received within 10 seconds<br>Notification identifies correct sensor ("Kitchen") |
| **Pass/Fail** | PASS if all expected results met. FAIL if any result not met. |

#### FT-02: Multi-Sensor Independent Detection

| Field | Detail |
|---|---|
| **Test ID** | FT-02 |
| **Title** | Each Sensor Independently Triggers |
| **Preconditions** | System armed; all sensors DRY; valve OPEN |
| **Steps** | 1. Test Sensor 1 (per FT-01). Dry. Reset.<br>2. Test Sensor 2 (boiler). Dry. Reset.<br>3. Test Sensor 3 (washing machine). Dry. Reset. |
| **Expected Result** | Each sensor independently triggers valve closure and correct notification. Sensor identification is correct in each notification. |
| **Pass/Fail** | PASS if all 3 sensors trigger correctly. FAIL if any sensor does not trigger or misidentifies. |

#### FT-03: Debounce Filter — False Trigger Prevention

| Field | Detail |
|---|---|
| **Test ID** | FT-03 |
| **Title** | Debounce: Momentary Contact Does NOT Trigger |
| **Preconditions** | System armed; Sensor 1 DRY |
| **Steps** | 1. Briefly touch sensor electrodes with wet finger (<300ms contact)<br>2. Repeat 5 times<br>3. Observe system response |
| **Expected Result** | System does NOT trigger (sensor state does not change to WET). Valve does NOT close. No notification sent. 500ms `delayed_on` filter rejects contacts <500ms. |
| **Pass/Fail** | PASS if no trigger on any of 5 attempts. FAIL if any brief contact triggers the system. |

#### FT-04: Debounce — Sustained Contact DOES Trigger

| Field | Detail |
|---|---|
| **Test ID** | FT-04 |
| **Title** | Debounce: Sustained Contact Triggers |
| **Preconditions** | System armed; Sensor 1 DRY |
| **Steps** | 1. Apply continuous water contact to sensor for >1 second<br>2. Observe |
| **Expected Result** | System triggers (sensor WET; valve closes; notification sent). Sustained contact passes the 500ms debounce filter. |
| **Pass/Fail** | PASS if system triggers. FAIL if sustained contact does not trigger. |

#### FT-05: Manual Valve Control — Dashboard

| Field | Detail |
|---|---|
| **Test ID** | FT-05 |
| **Title** | Manual Valve Control via Dashboard |
| **Preconditions** | System armed; valve OPEN |
| **Steps** | 1. In HA dashboard, click "Close Valve"<br>2. Observe valve<br>3. Click "Open Valve"<br>4. Observe valve |
| **Expected Result** | Valve closes within 8 seconds of dashboard command. Valve opens within 8 seconds of dashboard command. Dashboard reflects correct valve state. |
| **Pass/Fail** | PASS if valve opens and closes on command. FAIL if valve does not respond. |

#### FT-06: Manual Valve Control — Physical Button

| Field | Detail |
|---|---|
| **Test ID** | FT-06 |
| **Title** | Manual Valve Control via Physical Override Button |
| **Preconditions** | System armed; valve OPEN |
| **Steps** | 1. Press physical button on enclosure<br>2. Observe valve<br>3. Press button again<br>4. Observe valve |
| **Expected Result** | Valve toggles open/closed on each button press. Dashboard reflects correct state. |
| **Pass/Fail** | PASS if button toggles valve. FAIL if button does not control valve. |

#### FT-07: Status LED Indications

| Field | Detail |
|---|---|
| **Test ID** | FT-07 |
| **Title** | Status LED Correct Indications |
| **Preconditions** | System armed; all sensors DRY; valve OPEN; Wi-Fi connected |
| **Steps** | 1. Observe LED in normal state → expect GREEN<br>2. Wet a sensor → expect RED<br>3. Dry sensor; reopen valve → expect GREEN<br>4. Disconnect Wi-Fi (turn off AP) → expect YELLOW (offline)<br>5. Reconnect Wi-Fi → expect GREEN |
| **Expected Result** | LED colors: GREEN = normal, RED = leak active, YELLOW = connectivity issue, FLASHING RED = valve fault |
| **Pass/Fail** | PASS if all states correctly indicated. FAIL if any state shows wrong color. |

---

### 8.3 Failure Tests (FLT)

#### FLT-01: Internet Loss During Normal Operation

| Field | Detail |
|---|---|
| **Test ID** | FLT-01 |
| **Title** | Internet Loss — Leak Detection Still Works |
| **Preconditions** | System armed; all normal; internet connected |
| **Steps** | 1. Disconnect internet (unplug WAN cable from router; keep local network up)<br>2. Verify: HA dashboard still accessible locally<br>3. Wet Sensor 1<br>4. Observe<br>5. Restore internet<br>6. Observe |
| **Expected Result** | Valve closes (Level 1 + Level 2 both local). Dashboard updates locally. Telegram notification fails (no internet). When internet restored, queued notification sent (or manual check confirms event logged). |
| **Pass/Fail** | PASS if valve closes without internet. FAIL if valve does not close without internet. |

#### FLT-02: Wi-Fi Disconnection During Operation

| Field | Detail |
|---|---|
| **Test ID** | FLT-02 |
| **Title** | Wi-Fi Loss — Local Fail-Safe Activates |
| **Preconditions** | System armed; all normal; Wi-Fi connected |
| **Steps** | 1. Turn off Wi-Fi access point (or move ESP32 out of range)<br>2. Wait 30 seconds (ESP32 detects disconnection)<br>3. Wet Sensor 1<br>4. Observe valve<br>5. Restore Wi-Fi<br>6. Observe |
| **Expected Result** | ESP32 local fail-safe (Level 1) detects leak via GPIO and closes valve via relay WITHOUT Wi-Fi/HA/MQTT. Valve closes. When Wi-Fi restores, ESP32 reconnects, publishes current state to MQTT, HA updates. |
| **Pass/Fail** | PASS if valve closes with Wi-Fi disconnected (Level 1 fail-safe works). FAIL if valve does not close. |

#### FLT-03: Sensor Disconnected (Open Circuit)

| Field | Detail |
|---|---|
| **Test ID** | FLT-03 |
| **Title** | Sensor Wire Disconnection |
| **Preconditions** | System armed; all sensors DRY |
| **Steps** | 1. Disconnect Sensor 1 wire at terminal block<br>2. Observe system state<br>3. Reconnect sensor<br>4. Observe |
| **Expected Result** | Disconnected sensor: GPIO reads HIGH (pull-up unopposed) = DRY state. System does NOT trigger false alarm. HA entity shows sensor as "unavailable" or "unknown" after timeout. When reconnected, sensor returns to normal DRY state. |
| **Pass/Fail** | PASS if no false trigger on disconnect. FAIL if disconnect triggers false alarm. |

#### FLT-04: Sensor Shorted (Closed Circuit)

| Field | Detail |
|---|---|
| **Test ID** | FLT-04 |
| **Title** | Sensor Wire Short Circuit |
| **Preconditions** | System armed; all sensors DRY |
| **Steps** | 1. Short Sensor 1 wires together at terminal block (simulates permanent WET)<br>2. Observe system response<br>3. Remove short<br>4. Observe |
| **Expected Result** | System detects "WET" (shorted = closed circuit = leak). Valve closes. Notification sent. When short removed, sensor returns to DRY. Valve can be reopened. |
| **Pass/Fail** | PASS if system correctly interprets short as leak and responds. FAIL if short does not trigger or causes damage. |

#### FLT-05: Power Loss

| Field | Detail |
|---|---|
| **Test ID** | FLT-05 |
| **Title** | Power Loss — Valve Fails Safe |
| **Preconditions** | System armed; valve OPEN |
| **Steps** | 1. Cut 230V AC power to controller (flip circuit breaker)<br>2. Observe valve position<br>3. Verify: water still flows (valve is normally open; unpowered = open)<br>4. Restore power<br>5. Observe system recovery |
| **Expected Result** | Power loss: valve stays OPEN (water flows). Controller reboots when power restored. ESP32 connects Wi-Fi, connects MQTT. Valve state: OPEN (restore_mode: ALWAYS_ON). System returns to normal monitoring within 30 seconds. |
| **Pass/Fail** | PASS if valve stays open during power loss AND system recovers correctly. FAIL if valve closes on power loss (unacceptable fail-safe behavior for residential use). |

#### FLT-06: Power Loss During Leak Event

| Field | Detail |
|---|---|
| **Test ID** | FLT-06 |
| **Title** | Power Loss While Valve Is Closing |
| **Preconditions** | System armed; valve OPEN |
| **Steps** | 1. Wet sensor (valve begins closing)<br>2. Cut power 2 seconds into valve movement<br>3. Observe valve position<br>4. Restore power<br>5. Observe |
| **Expected Result** | Power loss mid-close: valve stops moving. Spring-return valve: returns to OPEN. Non-spring-return: stays in partial position. When power restored: ESP32 reboots. If sensor still WET, automation triggers again → closes valve. If sensor DRY (leak was momentary), valve stays OPEN. |
| **Pass/Fail** | PASS if system reaches a safe state (valve either fully closed by re-trigger or fully open by default). FAIL if valve stuck in unknown partial position without recovery. |

#### FLT-07: Home Assistant Server Down

| Field | Detail |
|---|---|
| **Test ID** | FLT-07 |
| **Title** | HA Unavailable — Local Fail-Safe Protects |
| **Preconditions** | System armed; HA running |
| **Steps** | 1. Shut down Home Assistant server<br>2. Verify: ESP32 MQTT broker also down (if co-located) or still up (if separate)<br>3. Wet Sensor 1<br>4. Observe valve<br>5. Restart HA<br>6. Observe |
| **Expected Result** | ESP32 local fail-safe (Level 1) closes valve without HA. Valve closes. No notification (HA is notification router). No event logged. When HA restarts, ESP32 reconnects. HA discovers current state. Event gap is noted. |
| **Pass/Fail** | PASS if valve closes without HA (Level 1 works). FAIL if valve does not close. |

#### FLT-08: MQTT Broker Down

| Field | Detail |
|---|---|
| **Test ID** | FLT-08 |
| **Title** | MQTT Broker Unavailable |
| **Preconditions** | System armed; MQTT broker running |
| **Steps** | 1. Stop MQTT broker<br>2. Verify: ESP32 detects broker disconnect<br>3. Wet Sensor 1<br>4. Observe<br>5. Restart broker<br>6. Observe |
| **Expected Result** | ESP32 local fail-safe closes valve (Level 1 — does not need MQTT). ESP32 queues MQTT messages or re-publishes on reconnect. When broker restarts, ESP32 reconnects, publishes current state. HA receives state update. |
| **Pass/Fail** | PASS if valve closes without MQTT broker. FAIL if valve does not close. |

---

### 8.4 Recovery Tests (RT)

#### RT-01: Automatic Wi-Fi Reconnection

| Field | Detail |
|---|---|
| **Test ID** | RT-01 |
| **Title** | Wi-Fi Auto-Reconnect After Outage |
| **Preconditions** | System armed; Wi-Fi connected |
| **Steps** | 1. Disable Wi-Fi AP for 2 minutes<br>2. Re-enable Wi-Fi AP<br>3. Observe ESP32 reconnection time |
| **Expected Result** | ESP32 detects Wi-Fi loss within 30 seconds. ESP32 reconnects within 30 seconds of AP coming back. MQTT reconnects. System returns to normal monitoring. Status LED transitions: GREEN → YELLOW → GREEN. |
| **Pass/Fail** | PASS if reconnection <60 seconds. FAIL if manual intervention needed. |

#### RT-02: Automatic MQTT Reconnection

| Field | Detail |
|---|---|
| **Test ID** | RT-02 |
| **Title** | MQTT Auto-Reconnect After Broker Restart |
| **Preconditions** | System armed; MQTT connected |
| **Steps** | 1. Restart MQTT broker (typical restart time: 5-10 seconds)<br>2. Observe ESP32 reconnection |
| **Expected Result** | ESP32 detects broker disconnect. ESP32 reconnects within 15 seconds of broker availability. Publishes current state. HA registers the reconnection. No user intervention needed. |
| **Pass/Fail** | PASS if auto-reconnect <30 seconds. FAIL if manual intervention needed. |

#### RT-03: Controller Reboot — Full Recovery

| Field | Detail |
|---|---|
| **Test ID** | RT-03 |
| **Title** | Full Recovery After Controller Reboot |
| **Preconditions** | System armed; all normal |
| **Steps** | 1. Press RESET button (or power-cycle controller)<br>2. Measure time from reboot to fully operational<br>3. Verify: all sensors read correctly; valve state correct; dashboard shows all entities |
| **Expected Result** | ESP32 boots <15 seconds. Wi-Fi connects <15 seconds. MQTT connects <10 seconds. All entities report correct state. Valve defaults to OPEN (restore_mode: ALWAYS_ON). Total recovery time <45 seconds. |
| **Pass/Fail** | PASS if full recovery <60 seconds. FAIL if recovery >60 seconds or state incorrect. |

#### RT-04: State Restoration After HA Restart

| Field | Detail |
|---|---|
| **Test ID** | RT-04 |
| **Title** | Home Assistant State Restoration |
| **Preconditions** | System armed; all normal; HA running; leak event just occurred (sensor WET, valve CLOSED) |
| **Steps** | 1. Restart Home Assistant (while sensor still WET, valve CLOSED)<br>2. Wait for HA to fully restart<br>3. Observe entity states in HA dashboard |
| **Expected Result** | HA restarts. ESPHome reconnects. All entities appear with current (correct) state: sensor = WET, valve = CLOSED. Event log shows restart. No duplicate automation triggers. |
| **Pass/Fail** | PASS if HA shows correct states after restart. FAIL if states are incorrect or duplicate actions triggered. |

#### RT-05: Watchdog Recovery from Firmware Hang

| Field | Detail |
|---|---|
| **Test ID** | RT-05 |
| **Title** | Watchdog Auto-Reboot on Firmware Hang |
| **Preconditions** | System armed; ESPHome watchdog enabled |
| **Steps** | 1. (Simulated/observed) Wait for any watchdog-triggered reboot — monitor uptime sensor<br>2. Observe system behavior after watchdog reboot |
| **Expected Result** | If firmware hangs, watchdog reboots ESP32 within timeout period (typically 60 seconds). After reboot, system recovers per RT-03. Uptime sensor resets. |
| **Pass/Fail** | PASS if watchdog is configured and system recovers after reboot. FAIL if watchdog not enabled. |

---

### 8.5 Endurance Tests (ET)

#### ET-01: 48-Hour Continuous Operation

| Field | Detail |
|---|---|
| **Test ID** | ET-01 |
| **Title** | 48-Hour Continuous Run — No Intervention |
| **Preconditions** | V1 prototype assembled; all tests FT-01 through FT-07 passed |
| **Steps** | 1. Power on system<br>2. Leave running for 48 hours continuously<br>3. Monitor: uptime, Wi-Fi RSSI, free heap, MQTT connection status<br>4. Log any anomalies: reboots, disconnections, state errors |
| **Expected Result** | Zero unplanned reboots. Zero Wi-Fi disconnections >10 seconds. Zero MQTT disconnections >10 seconds. Free heap stable (no memory leak). All sensors maintain DRY state continuously. |
| **Pass/Fail** | PASS if 48 hours with zero anomalies. FAIL if any unplanned reboot or persistent disconnection. |

#### ET-02: 7-Day Continuous Operation (V2 Gate)

| Field | Detail |
|---|---|
| **Test ID** | ET-02 |
| **Title** | 7-Day Continuous Run — Pre-Installation Gate |
| **Preconditions** | V2 prototype assembled; all V2 tests passed |
| **Steps** | 1. Power on system<br>2. Leave running for 7 days (168 hours) continuously<br>3. Weekly: perform FT-01 (wet sensor test) to verify functionality maintained<br>4. Monitor health metrics daily |
| **Expected Result** | Zero unplanned reboots. All weekly FT-01 tests pass. Wi-Fi RSSI stable (variation <10dBm). Free heap stable (no downward trend). |
| **Pass/Fail** | PASS if 7 days with zero anomalies and all functional tests pass. FAIL if any anomaly or test failure. |

#### ET-03: Repeated Cycle Test

| Field | Detail |
|---|---|
| **Test ID** | ET-03 |
| **Title** | Valve Cycle Endurance (100 Cycles) |
| **Preconditions** | V1 prototype; valve installed on test plumbing rig with water flow |
| **Steps** | 1. Automate: wet sensor → valve closes → dry sensor → reopen valve → repeat<br>2. Execute 100 cycles<br>3. After 100 cycles, verify: valve still closes completely (no leak-by); close time within spec (5-8 sec); motor current draw similar to initial |
| **Expected Result** | Valve completes 100 open/close cycles. No degradation in performance. No water leaking past closed valve. Close time stays within 5-8 seconds. |
| **Pass/Fail** | PASS if 100 cycles with no degradation. FAIL if valve performance degrades or fails. |

---

### 8.6 Test Summary Matrix

| Category | Count | Gate |
|---|---|---|
| **Functional Tests (FT)** | 7 | ALL must PASS before V1 is considered functional |
| **Failure Tests (FLT)** | 8 | ALL must PASS before real apartment installation |
| **Recovery Tests (RT)** | 5 | ALL must PASS before real apartment installation |
| **Endurance Tests (ET)** | 3 | ET-01 for V1; ET-02 + ET-03 for V2 installation gate |

**Total: 23 tests across 4 categories.**

---

## 9. Prototype Acceptance Criteria

### 9.1 Acceptance Criteria Format

All acceptance criteria follow a standard format:

```
AC-HW-XXX
Given:    [precondition state]
When:     [event or action]
Then:     [expected outcome]
```

### 9.2 Functional Acceptance Criteria

#### AC-HW-001: Water Detection

```
Given:  Sensor is installed, dry, and connected to ESP32 GPIO
        ESPHome is running with binary_sensor configured
When:   Water makes continuous contact with sensor electrodes for >500ms
Then:   Sensor state changes from "DRY" to "WET"
        State change occurs within 2 seconds of water contact
        MQTT message published with state: "ON"
        Home Assistant entity shows state "on"
```

#### AC-HW-002: Automated Valve Closure

```
Given:  Leak sensor has triggered (state = WET)
        Automation is active in Home Assistant
        AND/OR ESPHome on_press local automation is configured
When:   The system processes the sensor state change
Then:   Valve relay is activated within 1 second
        Electric ball valve begins closing
        Valve completes closure within 8 seconds
        Water flow physically stops (verified by flow test)
```

#### AC-HW-003: User Notification

```
Given:  A leak has been detected and the valve has closed
        Telegram integration is configured in Home Assistant
        Internet connectivity is available
When:   The notification automation executes
Then:   Telegram message delivered to configured chat ID within 10 seconds
        Message includes: apartment identifier, sensor name, timestamp, action taken
        Message is in plain language (not technical codes)
```

#### AC-HW-004: Local Operation — No Internet

```
Given:  Building internet connection is DOWN
        Local network (Wi-Fi, MQTT broker, Home Assistant) is operational
When:   A leak is detected
Then:   Valve closes automatically (AC-HW-002 satisfied)
        Event is logged locally in Home Assistant
        Dashboard updates to show current state
        Notification is queued (or fails gracefully without system impact)
```

#### AC-HW-005: Local Operation — No Home Assistant

```
Given:  Home Assistant server is DOWN or unreachable
        ESP32 is powered and running ESPHome
        ESPHome on_press local automation is configured
When:   A leak is detected (GPIO state change)
Then:   ESP32 closes valve directly via GPIO → relay (no HA involved)
        Valve closes within 8 seconds
        This is the Level 1 fail-safe — it MUST work
```

#### AC-HW-006: Multi-Sensor Operation

```
Given:  3 leak sensors are installed and connected
        Each sensor is assigned to a distinct GPIO pin
When:   Any single sensor detects water
Then:   Valve closes
        Notification identifies the correct sensor by name/location
        Other sensors are not affected (continue monitoring)
```

#### AC-HW-007: Manual Override

```
Given:  System is powered and operational
When:   User presses the physical override button on the enclosure
Then:   Valve toggles state (OPEN → CLOSED or CLOSED → OPEN)
        Dashboard reflects the new valve state
        Button press does NOT trigger a leak notification
```

### 9.3 Failure Handling Acceptance Criteria

#### AC-HW-008: Power Loss — Safe Default

```
Given:  Valve is OPEN (normal operation)
        Water is flowing to apartment
When:   230V AC power to the controller is cut
Then:   Valve remains OPEN (normally open = unpowered = open)
        Water continues to flow (residents need water during power outage)
        When power is restored, controller boots and restores valve to OPEN
```

#### AC-HW-009: Wi-Fi Disconnection Recovery

```
Given:  ESP32 is connected to Wi-Fi and MQTT broker
When:   Wi-Fi access point becomes unavailable
Then:   ESP32 detects disconnection within 30 seconds
        Local fail-safe (Level 1) remains operational
        Status LED changes to YELLOW (offline indication)
        When Wi-Fi is restored, ESP32 reconnects within 30 seconds
        All states are re-published to MQTT
```

#### AC-HW-010: Sensor Fault — Open Circuit

```
Given:  Sensor is connected and reporting DRY
When:   Sensor wire is disconnected (open circuit at terminal block)
Then:   System reports sensor as "unavailable" or "unknown" (NOT as WET)
        No false alarm is triggered
        No valve closure is triggered
        System continues monitoring other sensors
```

#### AC-HW-011: Debounce — False Trigger Prevention

```
Given:  System is armed and monitoring
When:   Water contacts sensor for less than 500ms (momentary touch)
Then:   System does NOT report sensor as WET
        Valve does NOT close
        No notification is sent
```

### 9.4 Recovery Acceptance Criteria

#### AC-HW-012: Controller Reboot Recovery

```
Given:  Controller is operational
When:   Controller is rebooted (reset button or power cycle)
Then:   ESP32 boots within 15 seconds
        Wi-Fi connects within 15 seconds
        MQTT connects within 10 seconds
        All entities report correct current state
        Total recovery time <45 seconds from power-on to fully operational
```

#### AC-HW-013: Watchdog Protection

```
Given:  ESPHome is configured with watchdog enabled
When:   Firmware hangs (simulated or actual)
Then:   Watchdog reboots ESP32 within 60 seconds
        After reboot, system recovers per AC-HW-012
        Uptime sensor resets to 0
```

### 9.5 Installation Acceptance Criteria

#### AC-HW-014: Installability

```
Given:  A qualified electrician with no prior WaterGuard experience
        Complete installation kit (enclosure, sensors, valve, cables, hardware)
        Printed Installation Guide and Wiring Diagram
When:   Electrician performs installation following only the printed documentation
Then:   Physical installation completed within 3 hours
        All connections are correct (verified by commissioning test)
        Commissioning test passes on all 3 sensors
        Electrician reports no ambiguity in documentation
```

#### AC-HW-015: Commissioning Test

```
Given:  System is physically installed and powered on
        All sensors are in place
When:   Installer performs the commissioning checklist
Then:   Each sensor detects water within 2 seconds
        Each sensor triggers valve closure
        Each sensor triggers correct notification
        Valve reopens after each test
        All sensor states return to DRY after drying
        Installation report is completed and submitted
```

### 9.6 Safety Acceptance Criteria

#### AC-HW-016: Electrical Safety

```
Given:  Controller is fully assembled and powered
When:   Visual inspection and basic electrical safety checks are performed
Then:   No mains voltage is accessible without a tool
        Mains terminals are covered/labeled
        Earth continuity verified (if metal parts present)
        All internal wiring is secured (no loose wires)
        Cable glands provide strain relief
        Fuse is present and correctly rated
```

#### AC-HW-017: Thermal Safety

```
Given:  Controller has been running continuously for 48 hours
When:   Internal enclosure temperature is measured
Then:   Maximum internal temperature <45°C
        No component exceeds its rated operating temperature
        No deformation or discoloration of 3D-printed enclosure
```

### 9.7 Acceptance Criteria Summary

| ID | Category | Description | Priority |
|---|---|---|---|
| AC-HW-001 | Functional | Water detection within 2 seconds | MUST |
| AC-HW-002 | Functional | Automated valve closure within 8 seconds | MUST |
| AC-HW-003 | Functional | User notification within 10 seconds | MUST |
| AC-HW-004 | Local Ops | Valve closes without internet | MUST |
| AC-HW-005 | Local Ops | Valve closes without Home Assistant (Level 1) | MUST |
| AC-HW-006 | Functional | Multi-sensor independent operation | MUST |
| AC-HW-007 | Functional | Physical override button works | MUST |
| AC-HW-008 | Failure | Power loss → valve fails open (safe) | MUST |
| AC-HW-009 | Recovery | Wi-Fi auto-reconnect | MUST |
| AC-HW-010 | Failure | Sensor disconnect → no false alarm | MUST |
| AC-HW-011 | Functional | Debounce prevents false triggers | MUST |
| AC-HW-012 | Recovery | Controller reboot → full recovery <45s | MUST |
| AC-HW-013 | Recovery | Watchdog auto-reboot on hang | SHOULD |
| AC-HW-014 | Installation | Electrician can install from docs | MUST (V2) |
| AC-HW-015 | Installation | Commissioning test passes | MUST (V2) |
| AC-HW-016 | Safety | No accessible mains voltage | MUST |
| AC-HW-017 | Safety | Internal temperature <45°C | SHOULD |

**MUST: 15 criteria. SHOULD: 2 criteria.**
**All MUST criteria must pass before real apartment installation.**

---

## 10. Future Production Considerations

*This section is an overview only. It identifies the path from prototype to production but does NOT specify designs, suppliers, or certification processes. This is a signpost, not a blueprint.*

### 10.1 From Prototype to Production — The Gap

| Aspect | Prototype (V2) | Production (V3+) | Gap |
|---|---|---|---|
| **Enclosure** | 3D-printed PETG | Injection-molded ABS or polycarbonate | Tooling: €3,000–8,000 per mold. Design for injection molding (draft angles, uniform wall thickness). |
| **PCB** | ESP32 DevKit (off-the-shelf) | Custom PCB with ESP32 module soldered directly | PCB design + fab: €2,000–5,000 for design + prototypes. Eliminates jumper wires, terminal blocks, separate modules. |
| **Assembly** | Hand-assembled with screw terminals | PCB with pluggable connectors; factory assembly | DFM (Design for Manufacturing) review. Assembly time: 2-3 hours → 15-30 minutes. |
| **Wiring** | Individual wires with ferrules | Wiring harness with pre-crimped connectors | Harness design + supplier setup: €500–1,000. |
| **Certification** | None | CE marking (EU), possibly UL (if US market) | EMC testing: €2,000–5,000. Safety testing: €3,000–8,000. Radio (RED): €3,000–5,000. Total: €8,000–18,000. |
| **IP Rating** | IP40 (indoor, electrical panel) | IP44 or IP54 (splash-resistant) | Gaskets, sealed connectors, conformal coating on PCB. |
| **Quality Control** | Manual test per unit | Automated test jig + burn-in | Test jig design: €1,000–3,000. QC procedure documentation. |
| **Documentation** | Markdown files + printed sheets | Professional installation manual, data sheet, declaration of conformity | Technical writer; graphic designer; translator (multiple languages). |

### 10.2 Production PCB — Conceptual Evolution

*This is a conceptual description only. No schematic is provided. This section exists to frame the future work, not to specify it.*

```
┌─────────────────────────────────────────────────────────────────┐
│              PROTOTYPE vs. PRODUCTION PCB (CONCEPTUAL)             │
│                                                                   │
│  PROTOTYPE PCB (V2):              PRODUCTION PCB (V3+):           │
│  ┌─────────────────────┐         ┌─────────────────────────┐    │
│  │ Off-the-shelf       │         │ Single PCB with:         │    │
│  │ ESP32 DevKit board  │         │ • ESP32-WROOM module     │    │
│  │                     │         │   (soldered directly)    │    │
│  │ Off-the-shelf       │         │ • 5V regulator           │    │
│  │ 2-ch relay module   │         │ • 2× relays (PCB-mount)  │    │
│  │                     │         │ • Optocouplers           │    │
│  │ Off-the-shelf       │         │ • GPIO terminal blocks   │    │
│  │ 12V→5V converter    │         │   (pluggable)            │    │
│  │                     │         │ • Fuse holder (PCB-mount)│    │
│  │ DIN-rail terminal   │         │ • Status LEDs            │    │
│  │ blocks (separate)   │         │ • Button (tactile)       │    │
│  │                     │         │ • Programming header     │    │
│  │ Connected by wires  │         │ • Wi-Fi antenna (PCB     │    │
│  │                     │         │   trace or U.FL)         │    │
│  │                     │         │                           │    │
│  │ ~15 wire connections│         │ ~3 wire connections       │    │
│  │ inside enclosure    │         │ (mains, valve, sensors)   │    │
│  └─────────────────────┘         └─────────────────────────┘    │
│                                                                   │
│  BENEFITS OF PRODUCTION PCB:                                      │
│  • Assembly time: 2-3 hours → 30 minutes                          │
│  • Fewer failure points (soldered vs. screw connections)          │
│  • Smaller enclosure (more compact PCB)                           │
│  • Lower unit cost at volume (100+ units)                         │
│  • Consistent quality (no wiring variability)                     │
│  • Easier certification (known PCB, known layout)                 │
│                                                                   │
│  WHEN TO INVEST IN CUSTOM PCB:                                    │
│  • Volume >100 units/year                                         │
│  • Prototype design is stable (no hardware changes for 6 months)  │
│  • Certification is required (CE marking)                         │
│  • Assembly labor cost exceeds PCB fabrication cost               │
└─────────────────────────────────────────────────────────────────┘
```

### 10.3 Production Enclosure — Conceptual Evolution

| Aspect | Prototype (V2) | Production (V3+) |
|---|---|---|
| **Manufacturing** | 3D printing (FDM) | Injection molding |
| **Material** | PETG filament | ABS or polycarbonate (UL94 V-0 flame retardant) |
| **Finish** | Sanded, layer lines visible | Smooth, textured mold finish |
| **Color** | White/natural | Custom color (brand); UV-stable |
| **Quantity** | 1–10 units | 100–10,000+ units |
| **Unit Cost** | €4–6 (filament + print time) | €1–3 (at 1,000+ units, amortizing mold) |
| **Mold Cost** | €0 | €3,000–8,000 (single-cavity) |
| **IP Rating** | IP40 | IP44 (splash-proof) or IP54 (dust + splash) |
| **Ventilation** | 3D-printed slots | Molded louvers or vents |
| **Mounting** | 3D-printed spring clip | Metal spring clip (off-the-shelf) inserted into molded slot |
| **Labeling** | Vinyl stickers | Pad-printed or laser-etched on enclosure |
| **Customization** | Easy (edit 3D model) | Expensive (new mold or mold insert) |

### 10.4 Certification Pathway (Overview)

*This is an informational overview. Certification is NOT required for the prototype. This section serves as a reference for future planning.*

| Certification | Region | Scope | Est. Cost (€) | Est. Timeline |
|---|---|---|---|---|
| **CE Marking** | EU / EEA | Mandatory: EMC Directive (2014/30/EU), Low Voltage Directive (2014/35/EU), Radio Equipment Directive (2014/53/EU) | 8,000–18,000 | 3–6 months |
| **RoHS** | EU | Restriction of Hazardous Substances — material compliance | 500–2,000 | 1–2 months (documentation) |
| **WEEE** | EU | Waste Electrical and Electronic Equipment — recycling registration | 200–500/year | Ongoing |
| **UL Listing** | US / Canada | Optional: safety certification for North American market | 10,000–25,000 | 4–8 months |
| **FCC** | US | Mandatory for US market: radio frequency emissions | 3,000–8,000 | 2–4 months |
| **IP Rating** | Global | Ingress Protection — IP44 or IP54 | Part of enclosure testing | Part of CE/UL |

**Note:** Certification costs are ballpark estimates for a simple single-board device with Wi-Fi. Actual costs depend on design complexity, test failures, and chosen test laboratory.

### 10.5 Manufacturing Scale-Up Pathway

```
┌─────────────────────────────────────────────────────────────────┐
│                    MANUFACTURING SCALE-UP                           │
│                                                                   │
│  STAGE 1: HAND-BUILT (1–10 units)                                 │
│  • In-house assembly                                               │
│  • 3D-printed enclosures                                          │
│  • Off-the-shelf modules                                          │
│  • Manual testing per unit                                        │
│  • Cost per unit: €100–140 (BOM + labor)                          │
│  • Used for: Lab testing, pilot installations                     │
│                                                                   │
│  STAGE 2: SEMI-AUTOMATED (10–100 units)                           │
│  • In-house assembly with jigs                                    │
│  • 3D-printed enclosures (batch printing)                         │
│  • Pre-cut wiring harnesses                                       │
│  • Semi-automated test harness                                    │
│  • Cost per unit: €70–90                                          │
│  • Used for: Developer pilot, first commercial installations      │
│                                                                   │
│  STAGE 3: CONTRACT MANUFACTURING (100–500 units)                  │
│  • Custom PCB (assembled by PCB fab)                              │
│  • Injection-molded enclosures (first mold)                       │
│  • Wiring harnesses from supplier                                 │
│  • Final assembly + test by contract manufacturer or in-house     │
│  • Cost per unit: €55–70                                          │
│  • Used for: Commercial deployment                                │
│                                                                   │
│  STAGE 4: VOLUME MANUFACTURING (500+ units)                       │
│  • Full turnkey manufacturing (electronics + enclosure + test)    │
│  • CE-certified product                                           │
│  • Automated testing at factory                                   │
│  • Cost per unit: €40–55                                          │
│  • Used for: Scaled commercial operations                         │
└─────────────────────────────────────────────────────────────────┘
```

### 10.6 Strategic Production Decisions (To Be Made in Phase 2)

| Decision | Options | Factors |
|---|---|---|
| **Custom PCB vs. Continue with Modules** | Design PCB; stay with DevKit modules | Volume threshold; certification needs; assembly labor cost |
| **Enclosure Manufacturing** | Continue 3D printing; vacuum forming; injection molding | Volume; quality expectations; unit cost; mold amortization |
| **Assembly Location** | In-house; local contract manufacturer; overseas (China) | Labor cost; quality control; lead time; IP protection |
| **Certification Priority** | CE first; CE + FCC simultaneously; delay certification | Target market; regulatory risk; partner requirements |
| **Make vs. Buy — Sensors** | Design own sensor PCB; buy commodity sensors | Differentiation potential; reliability; cost; volume |

**For the prototype phase (V0–V2), all of these decisions are DEFERRED. The prototype uses the simplest possible approach: off-the-shelf everything, 3D-printed enclosure, hand assembly.**

---

## Appendix A: Document Governance

| Field | Value |
|---|---|
| **Document ID** | SMART_HOME_DOC_007 |
| **Version** | 1.0 |
| **Date** | 2026-07-28 |
| **Author** | Product Team |
| **Status** | Draft — Engineering Specification |
| **Classification** | Internal / Technical |
| **Next Review** | After Prototype V1 completion |

## Appendix B: Glossary

| Term | Definition |
|---|---|
| **BOM** | Bill of Materials — complete list of components and their costs |
| **DIN Rail** | Standard 35mm metal mounting rail for electrical enclosures (IEC 60715) |
| **ESPHome** | Open-source firmware for ESP32/ESP8266, configured via YAML |
| **ESP32** | Low-cost, low-power microcontroller with integrated Wi-Fi and Bluetooth |
| **Fail-Safe** | System design that defaults to the safest state when a component fails |
| **GPIO** | General Purpose Input/Output — configurable pins on a microcontroller |
| **HA** | Home Assistant — open-source home automation platform |
| **IP Rating** | Ingress Protection rating — defines enclosure protection against solids and liquids (IEC 60529) |
| **MQTT** | Message Queuing Telemetry Transport — lightweight IoT publish/subscribe messaging protocol |
| **Normally Open (NO)** | Valve or relay contact that is open (no flow) when de-energized. For valve: water flows when unpowered. |
| **OTA** | Over-the-Air — firmware updates sent wirelessly |
| **PETG** | Polyethylene Terephthalate Glycol — 3D printing filament; durable, easy to print, temperature-resistant |
| **PSU** | Power Supply Unit |
| **RCD** | Residual Current Device — safety device that disconnects circuit when current leakage detected |
| **Step-Down Converter** | DC-DC voltage converter that reduces voltage (e.g., 12V → 5V) |

## Appendix C: References

- **System Architecture Document:** [../04_Product_Architecture/system_architecture.md](../04_Product_Architecture/system_architecture.md)
- **Product Requirements Document:** [../05_MVP_Definition/prd.md](../05_MVP_Definition/prd.md)
- **Product Vision:** [../01_Product_Vision/product_vision.md](../01_Product_Vision/product_vision.md)
- ESPHome Documentation: https://esphome.io/
- Home Assistant Documentation: https://www.home-assistant.io/
- ESP32 Technical Reference: https://docs.espressif.com/projects/esp-idf/en/latest/
- MQTT Specification: https://mqtt.org/
- IEC 60529 (IP Ratings): https://www.iec.ch/

---

*This document defines the hardware prototype specification for the WaterGuard Smart Leak Protection System. It is the engineering bridge between system architecture and physical implementation. The next logical document is SMART_HOME_DOC_008 — ESPHome Implementation Specification, covering firmware strategy, device configuration, OTA, MQTT/API, device lifecycle, and provisioning.*

*Next document: [SMART_HOME_DOC_008 — ESPHome Implementation Specification](../07_AI_Automation/esphome_implementation_specification.md) (to be created)*
