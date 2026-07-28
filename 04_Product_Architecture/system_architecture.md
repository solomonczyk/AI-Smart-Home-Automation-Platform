# System Architecture Document — AI Smart Home Automation Platform

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Draft — Technical Architecture
**Classification:** Internal / Technical
**TASK_ID:** SMART_HOME_DOC_006

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Architecture Principles](#2-architecture-principles)
3. [Five-Layer Architecture](#3-five-layer-architecture)
4. [Hardware Architecture Overview](#4-hardware-architecture-overview)
5. [IoT Communication Architecture](#5-iot-communication-architecture)
6. [Home Assistant Role](#6-home-assistant-role)
7. [Platform Architecture](#7-platform-architecture)
8. [AI Architecture](#8-ai-architecture)
9. [Deployment Architecture](#9-deployment-architecture)
10. [Security Architecture](#10-security-architecture)
11. [Scalability Model](#11-scalability-model)
12. [Reliability Design](#12-reliability-design)
13. [Architecture Decisions Record](#13-architecture-decisions-record)
14. [Future Architecture Evolution](#14-future-architecture-evolution)
15. [Verification Checklist](#15-verification-checklist)

---

## 1. Architecture Overview

### 1.1 The Seven-Layer Model

The AI Smart Home Automation Platform is organized as a **seven-layer architecture**. Each layer has a distinct responsibility, well-defined interfaces to adjacent layers, and can be developed, tested, and scaled independently.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     SYSTEM ARCHITECTURE — SEVEN LAYERS                     │
│                                                                           │
│                                                                           │
│  LAYER 7: USER APPLICATIONS                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  Resident Dashboard  │  Building Manager  │  Platform Admin         │  │
│  │  (Lovelace / App)    │  Console           │  Dashboard              │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 6: AI INTELLIGENCE LAYER                                           │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  Anomaly Detection  │  Predictive Maintenance  │  NLP Interface     │  │
│  │  Pattern Analysis   │  Energy Optimization     │  Fleet Learning    │  │
│  │  False Alarm Reduction │  Recommendation Engine │  Cross-Building AI│  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 5: PLATFORM LAYER                                                  │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  Multi-Tenant Management │  Device Registry  │  Subscription Engine │  │
│  │  User & Role Management  │  Building/Apt     │  Event Aggregation   │  │
│  │  Configuration Management│  Model            │  Analytics Pipeline  │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 4: AUTOMATION ENGINE                                              │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  Home Assistant Core  │  Rule Engine   │  Scene Manager             │  │
│  │  Script Engine        │  Notification  │  State Machine             │  │
│  │  Integration Hub      │  MQTT Broker   │  Event Bus                 │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 3: EDGE CONTROL LAYER                                              │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  ESP32 Controllers    │  ESPHome Firmware  │  Local Logic           │  │
│  │  GPIO Management      │  OTA Updates       │  Watchdog Timer        │  │
│  │  Sensor Polling       │  Actuator Control  │  Health Telemetry      │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 2: SENSOR & ACTUATOR LAYER                                         │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  Water Leak Sensors   │  Temperature/Humidity │  Relay Modules       │  │
│  │  Electric Ball Valves │  Motion/Occupancy     │  Energy Meters       │  │
│  │  Door/Window Contacts │  Air Quality (CO2/VOC)│  Sirens/Alarms      │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│  LAYER 1: PHYSICAL ENVIRONMENT                                            │
│  ┌──────────────────────────────┼──────────────────────────────────────┐  │
│  │  Water      │  Temperature  │  Humidity    │  Air Quality           │  │
│  │  Motion     │  Energy Flow  │  Sound       │  Light                 │  │
│  │  Vibration  │  Pressure     │  Smoke/CO    │  Occupancy             │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ═══════════════════════════════════════════════════════════════════════  │
│  CROSS-CUTTING CONCERNS: Security · Monitoring · Logging · Configuration  │
│  ═══════════════════════════════════════════════════════════════════════  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Layer Responsibilities

| Layer | Name | Responsibility | Key Question It Answers |
|---|---|---|---|
| **Layer 1** | Physical Environment | The real world. Water, temperature, motion, energy — the physical phenomena we measure and control. | What is happening in the physical world? |
| **Layer 2** | Sensor & Actuator | Transducers that convert physical phenomena into electrical signals (sensors) and electrical signals into physical action (actuators). | How do we sense and affect the physical world? |
| **Layer 3** | Edge Control | Microcontrollers that read sensors, control actuators, run local logic, and communicate with the automation engine. ESP32 + ESPHome. | How do we process signals at the edge, near the devices? |
| **Layer 4** | Automation Engine | The brain. Home Assistant — rules, scenes, scripts, state machine, integration hub. Makes decisions based on sensor data. | How are decisions made and actions coordinated? |
| **Layer 5** | Platform | Multi-tenant management. Buildings, apartments, users, roles, devices, subscriptions. The B2B layer that makes 1,000 apartments manageable. | How do we manage thousands of objects across hundreds of buildings? |
| **Layer 6** | AI Intelligence | Machine learning, anomaly detection, predictive maintenance, NLP. Transforms data into insights and predictions. | How does the system become intelligent over time? |
| **Layer 7** | User Applications | Dashboards, notifications, mobile apps, voice interfaces. How humans interact with the system. | How do users see, understand, and control the system? |

### 1.3 Data Flow — Vertical and Horizontal

Data flows in two dimensions:

**Vertical Flow (Bottom-Up):**
```
Physical World → Sensor → Edge Controller → Automation Engine → Platform → AI → User
```
Sensor data rises from the physical world through each layer, gaining context and intelligence at each step.

**Vertical Flow (Top-Down):**
```
User → AI → Platform → Automation Engine → Edge Controller → Actuator → Physical World
```
Commands and configurations flow down from users and AI through the automation engine to actuators.

**Horizontal Flow (Cross-Apartment):**
```
Apartment 1 ← → Apartment 2 ← → ... ← → Apartment N
                          ↕
                   Building Manager
                          ↕
                   AI Fleet Learning
```
Data from multiple apartments is aggregated at the Platform and AI layers for cross-apartment intelligence (benchmarking, anomaly detection, fleet learning).

### 1.4 The Critical Path — MVP

The MVP implements a subset of the full architecture focused on **one complete vertical path**:

```
Physical World (Water)
        ↓
Layer 2: Leak Sensor (binary conductivity sensor)
        ↓
Layer 3: ESP32 + ESPHome (GPIO read → MQTT publish)
        ↓
Layer 4: Home Assistant (automation: IF leak → close valve + notify)
        ↓
Layer 5: Platform (apartment model, device registry, event log)
        ↓
Layer 7: Telegram Notification (user alert)
```

This single vertical path proves the architecture end-to-end. Every subsequent feature adds new horizontal breadth (more sensor types) or vertical depth (AI in Layer 6) — but the architectural skeleton remains the same.

---

## 2. Architecture Principles

These principles govern every architectural decision. When a design choice is ambiguous, these principles provide the tiebreaker.

### Principle 1: Local First

> **Safety-critical functions MUST operate without internet connectivity. The cloud adds convenience; the edge guarantees safety.**

**Rule:** If a function prevents physical damage (leak → close valve, smoke → cut power, overcurrent → disconnect), it MUST execute entirely on the local network. Cloud round-trips are unacceptable for safety-critical paths.

**Implementation:**
```
SAFETY-CRITICAL PATH (Local Only):
  Sensor → ESP32 GPIO → MQTT (local broker) → Home Assistant (local) → Relay → Actuator
  Maximum latency: <1 second. Internet: not involved.

CONVENIENCE PATH (Cloud-Enabled):
  Home Assistant (local) → Cloud Relay → Telegram API → User's Phone
  Internet required. Degrades gracefully: notification queued if offline.
```

**What this means for architecture:**
- ESP32 must be able to actuate relays directly (ESPHome `on_press` automation) as a fallback if the local MQTT broker or HA is unavailable
- Home Assistant server is deployed on-premise (in the building), not in the cloud
- Cloud services are used for: remote dashboard access, cross-building analytics, AI model training, notification delivery
- Cloud unavailability degrades to local-only mode — all safety functions continue

### Principle 2: Open Ecosystem

> **We build on open standards and open-source foundations. No proprietary protocols. No vendor lock-in. Every component is replaceable.**

**Rule:** Every interface between layers uses an open, documented protocol. Any component can be replaced with an alternative that speaks the same protocol.

**Implementation:**
```
Open Protocols at Every Interface:

  Sensor ← → ESP32:         GPIO, I2C, SPI, UART (standard electrical interfaces)
  ESP32 ← → Automation:     MQTT (OASIS standard), ESPHome Native API (open-source)
  Automation ← → Platform:  REST API, WebSocket (HTTP standard)
  Platform ← → AI:          REST API, Message Queue (AMQP/MQTT)
  Platform ← → Users:       HTTPS, WebSocket
  Device ← → Device:        Matter (CSA standard), Zigbee (IEEE 802.15.4), Thread
```

**What this means for architecture:**
- ESP32 firmware is ESPHome (open-source, Apache 2.0 / GPLv3)
- Automation engine is Home Assistant (open-source, Apache 2.0)
- MQTT broker is Mosquitto (open-source, EPL/EDL)
- No proprietary cloud-only devices (Tuya-style cloud dependency is disqualified)
- Any sensor, actuator, or controller can be replaced with an alternative that speaks the same protocol
- Customers own their data and configuration — exportable, portable, not locked to our platform

### Principle 3: Security by Design

> **Security is not a feature added at the end. It is designed into every layer from the start. A compromised smart building is a safety hazard, not just a data breach.**

**Rule:** Every layer implements security appropriate to its threat model. Defense in depth — no single security control is the sole protection.

**Implementation:**
```
Security at Every Layer:

  Layer 2 (Sensors):        Physical access control (sensors inside apartment)
  Layer 3 (Edge):           Encrypted ESPHome API, signed OTA firmware
  Layer 4 (Automation):     HA authentication, RBAC, encrypted MQTT (TLS)
  Layer 5 (Platform):       OAuth2/OIDC, API keys, audit logging
  Layer 6 (AI):             Data anonymization, edge-first (raw data stays local)
  Layer 7 (Users):          HTTPS, multi-factor auth, session management

  Network:                   IoT VLAN isolation, firewall rules, no direct
                             internet access for edge devices
```

**What this means for architecture:**
- ESP32 devices are on an isolated IoT VLAN — they cannot initiate internet connections
- MQTT uses TLS where network topology permits, username/password at minimum
- All user-facing interfaces require authentication
- Role-based access: Resident sees own apartment; Building Manager sees assigned buildings; Admin sees all
- OTA firmware updates are signed and verified before flashing
- Physical safety overrides: valves can always be operated manually, regardless of system state

### Principle 4: AI as Intelligence Layer

> **AI does not replace the automation engine. It augments it. Deterministic rules handle safety. AI handles optimization, prediction, and adaptation.**

**Rule:** The automation engine (Home Assistant) is the authoritative decision-maker for all actions. The AI layer provides recommendations, predictions, and insights — but the automation engine validates and executes.

**Implementation:**
```
Decision Architecture:

  ┌─────────────────────────────────────────────────────────┐
  │                     AUTOMATION ENGINE                     │
  │                    (Authoritative)                        │
  │                                                          │
  │  RULES (Deterministic)          AI (Probabilistic)       │
  │  ┌──────────────────┐          ┌──────────────────┐     │
  │  │ IF leak = ON     │          │ "Pattern suggests │     │
  │  │ THEN close valve │          │  73% probability  │     │
  │  │                  │          │  of pipe failure  │     │
  │  │ Always executes. │          │  in next 7 days." │     │
  │  │ No exceptions.   │          │                   │     │
  │  │                  │          │  Suggestion only. │     │
  │  └──────────────────┘          └──────────────────┘     │
  │                                                          │
  │  RULES = Action (automatic)                              │
  │  AI    = Recommendation (requires validation)            │
  │                                                          │
  │  Combined:                                               │
  │  "AI detected unusual humidity pattern + Rule says       │
  │   humidity > threshold for 30min → inspect pipe."        │
  └─────────────────────────────────────────────────────────┘
```

**What this means for architecture:**
- Safety-critical actions (close valve on leak) are ALWAYS rule-based, not AI-dependent
- AI provides: anomaly scores, predictions, optimization suggestions, pattern explanations
- Automation engine consumes AI output as an input — like any other sensor — and applies rules
- AI models can be updated without affecting safety-critical rule execution
- AI is async — it analyzes historical data, not real-time safety decisions

### Principle 5: Scale Through Hierarchy

> **What works for one apartment must work for 1,000. The architecture uses hierarchical grouping — not flat lists — to manage scale.**

**Rule:** Every entity (device, apartment, building) belongs to exactly one parent in a hierarchical tree. Operations (monitoring, updates, configuration) target a level in the hierarchy and cascade down.

**Implementation:**
```
Hierarchy:

  Company / Organization
  └── Building 1
  │   ├── Apartment 101
  │   │   ├── Controller (ESP32)
  │   │   │   ├── Sensor: Leak 1 (Kitchen)
  │   │   │   ├── Sensor: Leak 2 (Boiler)
  │   │   │   ├── Sensor: Leak 3 (Washing Machine)
  │   │   │   └── Actuator: Main Valve
  │   │   └── Controller 2 (optional — climate)
  │   ├── Apartment 102
  │   │   └── ...
  │   └── Apartment 1NN
  └── Building 2
      └── ...
```

### Principle 6: Configuration as Code

> **Every configuration — ESPHome YAML, HA automations, platform settings — is version-controlled, human-readable, and reproducible. No configuration exists only in a database or only in someone's head.**

**Rule:** All system configuration is stored as text files (YAML, JSON, TOML) in version control (git). The running system is a deployment of configuration, not a unique snowflake.

### Principle 7: Graceful Degradation

> **When a component fails, the system degrades to the safest possible state and continues operating at reduced capability — it does not stop.**

**Rule:** Every component has a defined failure mode, a detection mechanism, and a fallback behavior. No single component failure should cause total system failure.

### Architecture Principles Summary

| # | Principle | Key Rule | MVP Impact |
|---|---|---|---|
| **P1** | Local First | Safety-critical path: no internet dependency | Leak → valve closure works entirely offline |
| **P2** | Open Ecosystem | Open protocols at every interface | ESPHome + MQTT + HA = fully open stack |
| **P3** | Security by Design | Defense in depth at every layer | IoT VLAN, encrypted API, RBAC from day one |
| **P4** | AI as Intelligence Layer | Rules execute; AI recommends | MVP uses rules only; AI added in Phase 2 |
| **P5** | Scale Through Hierarchy | Tree structure: Company → Building → Apartment → Device | Apartment model in platform from day one |
| **P6** | Configuration as Code | All config in git; nothing is click-only | ESPHome YAML + HA YAML in version control |
| **P7** | Graceful Degradation | Fail safe; continue at reduced capability | Valve fails open; controller has watchdog; HA outage → ESP32 fallback |

---

## 3. Five-Layer Architecture

*Note: This section focuses on the five core technical layers (Layers 1–5 of the seven-layer model). The AI Layer and User Applications Layer are covered in detail in Sections 8 and 9 respectively.*

### 3.1 Layer 1 — Physical Layer

#### What It Is

The physical environment — the real world of water, temperature, humidity, motion, energy, and air. This layer consists of the physical phenomena we measure (sensor inputs) and the physical actions we take (actuator outputs).

#### What Happens Here

```
┌─────────────────────────────────────────────────────────────────┐
│                     PHYSICAL LAYER                                │
│                                                                   │
│  ┌─────────────────────┐          ┌─────────────────────────────┐│
│  │   SENSED PHENOMENA  │          │    CONTROLLED PHENOMENA     ││
│  │                     │          │                             ││
│  │  • Water presence   │          │  • Water flow (valve)       ││
│  │    (conductivity)   │          │  • Electrical power (relay) ││
│  │  • Temperature      │          │  • HVAC (thermostat)        ││
│  │    (thermistor)     │          │  • Lighting (dimmer)        ││
│  │  • Humidity         │          │  • Blinds/shutters (motor)  ││
│  │    (capacitive)     │          │  • Alarm (siren)            ││
│  │  • Motion/occupancy │          │                             ││
│  │    (PIR/mmWave)     │          │                             ││
│  │  • Air quality      │          │                             ││
│  │    (MOX sensor)     │          │                             ││
│  │  • Energy flow      │          │                             ││
│  │    (CT clamp)       │          │                             ││
│  │  • Door/window state│          │                             ││
│  │    (reed switch)    │          │                             ││
│  └──────────┬──────────┘          └──────────────┬──────────────┘│
│             │                                    │               │
│             ▼                                    ▲               │
│        Analog/                                   │               │
│        Digital                                   │               │
│        Signal                                    │               │
│             │                                    │               │
│             └────────────┬───────────────────────┘               │
│                          │                                       │
│                ┌─────────▼─────────┐                             │
│                │  SIGNAL CHAIN     │                             │
│                │                   │                             │
│                │  Physical         │                             │
│                │  Phenomenon       │                             │
│                │     ↓             │                             │
│                │  Transducer       │                             │
│                │  (Sensor/         │                             │
│                │   Actuator)       │                             │
│                │     ↓             │                             │
│                │  Electrical       │                             │
│                │  Signal           │                             │
│                │  (Voltage/        │                             │
│                │   Current/        │                             │
│                │   Digital)        │                             │
│                └───────────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

#### MVP Scope — Physical Layer

| Phenomenon | Sensor Type | Output | Purpose |
|---|---|---|---|
| **Water presence** | Conductivity sensor (2-electrode PCB) | Binary: DRY (open) / WET (closed) | Leak detection |
| **Water flow** | Electric ball valve (12V DC motor) | Binary: OPEN / CLOSED (limit switch feedback optional) | Automated shutoff |

#### Key Design Decisions

- **Binary sensors for MVP:** The simplest, most reliable sensor type. No calibration needed. No analog interpretation. Water = circuit closed = leak. Unambiguous.
- **Normally-open valve:** Power loss → valve stays open → water flows. This is the safe default for residential use (people need water). For critical infrastructure, the opposite may apply.
- **Gold-plated sensor contacts:** Prevent corrosion from standing water. Essential for long-term reliability.

---

### 3.2 Layer 2 — Edge Control Layer

#### What It Is

Microcontrollers (ESP32) located in each apartment, running ESPHome firmware. This layer is the bridge between the physical world (analog/digital signals) and the digital world (IP network, MQTT messages). It is the **last line of defense** — if everything above this layer fails, the edge controller can still execute safety-critical actions.

#### What Happens Here

```
┌─────────────────────────────────────────────────────────────────┐
│                     EDGE CONTROL LAYER                            │
│                     (Per Apartment)                               │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    ESP32 CONTROLLER                          │ │
│  │                    (ESPHome Firmware)                        │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │ GPIO INPUTS  │  │ GPIO OUTPUTS │  │ COMMUNICATION│      │ │
│  │  │              │  │              │  │              │      │ │
│  │  │ • Leak 1     │  │ • Relay 1    │  │ • Wi-Fi      │      │ │
│  │  │ • Leak 2     │  │   (Valve)    │  │   802.11 b/g/n│     │ │
│  │  │ • Leak 3     │  │ • Relay 2    │  │ • MQTT Client│      │ │
│  │  │ • Leak N     │  │   (Spare)    │  │ • ESPHome    │      │ │
│  │  │              │  │              │  │   Native API │      │ │
│  │  │ Up to 8      │  │ Up to 4      │  │ • OTA Server │      │ │
│  │  │ sensors      │  │ relays       │  │              │      │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │ │
│  │         │                 │                  │               │ │
│  │  ┌──────┴─────────────────┴──────────────────┴───────┐      │ │
│  │  │                 FIRMWARE FUNCTIONS                 │      │ │
│  │  │                                                   │      │ │
│  │  │  • Sensor polling (continuous, 10Hz)              │      │ │
│  │  │  • Debounce filtering (500ms for leak sensors)    │      │ │
│  │  │  • State change detection                         │      │ │
│  │  │  • MQTT publish on state change                   │      │ │
│  │  │  • MQTT subscribe for commands                    │      │ │
│  │  │  • Local automation (ESPHome on_press)            │      │ │
│  │  │  • Watchdog timer (auto-reboot on hang)           │      │ │
│  │  │  • Wi-Fi auto-reconnect                           │      │ │
│  │  │  • Health telemetry (RSSI, uptime, free heap)     │      │ │
│  │  │  • OTA firmware update                            │      │ │
│  │  └───────────────────────────────────────────────────┘      │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    POWER SUPPLY                              │ │
│  │                                                              │ │
│  │  Electrical Panel 230V AC                                    │ │
│  │       ↓                                                      │ │
│  │  12V DC DIN-Rail Power Supply (15-30W)                       │ │
│  │       ↓                                                      │ │
│  │  ├──→ 12V: Valve Motor, Relay Coil                          │ │
│  │  └──→ 5V Step-Down Converter → ESP32 USB/5V pin             │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### ESPHome Configuration Model

The edge controller's behavior is defined declaratively in a YAML file — no procedural code for standard functionality:

```yaml
# Conceptual ESPHome configuration (not literal firmware)
esphome:
  name: apt_12_controller
  platform: ESP32

# Inputs: Binary sensors (leak detection)
binary_sensor:
  - platform: gpio
    pin: GPIO34
    name: "Leak Sensor 1 - Kitchen"
    device_class: moisture
    filters:
      - delayed_on: 500ms     # Debounce
      - delayed_off: 2s       # Prevent rapid toggling

# Outputs: Relays (valve control)
switch:
  - platform: gpio
    pin: GPIO25
    name: "Main Water Valve"
    id: main_valve
    restore_mode: ALWAYS_ON   # Power-on → valve open

# Local fail-safe: if sensor triggers, close valve IMMEDIATELY
# (runs on ESP32 itself — no HA/MQTT needed)
  - platform: template
    name: "Local Override - Force Close"
    turn_on_action:
      - switch.turn_off: main_valve
    # Triggered by binary_sensor on_press automation

# Communication
mqtt:
  broker: 192.168.10.5       # Local MQTT broker
  discovery: true             # Auto-discover in Home Assistant

# Health monitoring
sensor:
  - platform: wifi_signal
    name: "WiFi Signal"
    update_interval: 60s
  - platform: uptime
    name: "Uptime"
```

#### Local Fail-Safe Architecture

The edge layer implements a **defense-in-depth** approach to safety:

```
FAIL-SAFE HIERARCHY:

Level 1: ESPHome on_press automation (ESP32 local)
  IF leak_sensor == ON → close relay IMMEDIATELY
  Runs on the ESP32 itself. No network needed.
  Latency: <10ms from GPIO change to relay action.

Level 2: Home Assistant automation (local network)
  IF MQTT message received (leak = ON) → close valve + notify
  Runs on the building's HA server.
  Latency: <500ms.

Level 3: Cloud notification (internet)
  HA → Cloud Relay → Telegram API → User's phone
  Notifies the human.
  Latency: 2-10 seconds.

All three levels operate independently. If Level 3 fails (no internet),
Levels 1 and 2 still protect. If Level 2 fails (HA down), Level 1
still protects. If Level 1 fails (ESP32 crash), watchdog reboots it.
```

#### MVP Scope — Edge Control Layer

| Component | Specification | Purpose |
|---|---|---|
| **ESP32 Dev Board** | Dual-core, Wi-Fi, 4MB flash | Microcontroller — reads GPIO, runs ESPHome, communicates via MQTT |
| **ESPHome Firmware** | YAML-configured, compiled to binary | Sensor integration, debounce, MQTT client, OTA, local automations |
| **GPIO Inputs** | Up to 8 digital inputs (3.3V logic) | Connect leak sensors (binary — dry/wet) |
| **GPIO Outputs** | Up to 4 digital outputs → relay modules | Control valve motors, spare actuators |
| **Wi-Fi** | 2.4 GHz 802.11 b/g/n | Connect to building's IoT network |
| **Watchdog** | Hardware + software watchdog | Auto-reboot on firmware hang |
| **OTA** | ESPHome OTA component | Wireless firmware updates after initial USB flash |

---

### 3.3 Layer 3 — Automation Engine Layer

#### What It Is

Home Assistant — the central nervous system of the platform. This layer receives sensor data from all edge controllers, maintains a unified state machine, executes automation rules, triggers notifications, and provides the integration hub for all devices and services.

#### What Happens Here

```
┌─────────────────────────────────────────────────────────────────┐
│                     AUTOMATION ENGINE LAYER                       │
│                     (Per Building Instance)                       │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   HOME ASSISTANT CORE                        │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │ STATE MACHINE│  │ AUTOMATION   │  │ INTEGRATION  │      │ │
│  │  │              │  │ ENGINE       │  │ HUB          │      │ │
│  │  │ • Entities   │  │ • Triggers   │  │ • ESPHome    │      │ │
│  │  │ • States     │  │ • Conditions │  │ • MQTT       │      │ │
│  │  │ • Attributes │  │ • Actions    │  │ • REST       │      │ │
│  │  │ • History    │  │ • Scripts    │  │ • Telegram   │      │ │
│  │  │              │  │ • Scenes     │  │ • Zigbee2MQTT│      │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │ │
│  │         │                 │                  │               │ │
│  │  ┌──────┴─────────┬───────┴──────────────────┴───────┐      │ │
│  │  │              EVENT BUS (Internal)                  │      │ │
│  │  │  state_changed  ·  service_call  ·  automation    │      │ │
│  │  │  triggered  ·  mqtt_message  ·  telegram_sent     │      │ │
│  │  └────────────────────────────────────────────────────┘      │ │
│  │                                                              │ │
│  │  ┌──────────────────────────────────────────────────────┐   │ │
│  │  │                 CORE SERVICES                        │   │ │
│  │  │                                                      │   │ │
│  │  │  • MQTT Broker (Mosquitto) — message routing         │   │ │
│  │  │  • Database (SQLite → PostgreSQL) — state history    │   │ │
│  │  │  • Web Server — Lovelace UI, API                     │   │ │
│  │  │  • Notification Service — Telegram, Email            │   │ │
│  │  │  • Logging — Logbook, system logs                    │   │ │
│  │  │  • Authentication — Users, roles, access tokens      │   │ │
│  │  └──────────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   AUTOMATION WORKFLOW                        │ │
│  │                                                              │ │
│  │  TRIGGER                     CONDITION         ACTION       │ │
│  │  ┌──────────┐               ┌──────────┐     ┌──────────┐  │ │
│  │  │ Leak     │──────────────▶│ Always   │────▶│ Close    │  │ │
│  │  │ Sensor   │               │ (no       │     │ Valve    │  │ │
│  │  │ = ON     │               │  condition│     │          │  │ │
│  │  └──────────┘               │  for      │     └──────────┘  │ │
│  │                             │  safety)  │     ┌──────────┐  │ │
│  │                             └──────────┘     │ Notify   │  │ │
│  │                                              │ Telegram │  │ │
│  │                                              └──────────┘  │ │
│  │                                              ┌──────────┐  │ │
│  │                                              │ Log      │  │ │
│  │                                              │ Event    │  │ │
│  │                                              └──────────┘  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### Automation Architecture

The automation engine operates on a **trigger → condition → action** model:

| Component | Role | Example |
|---|---|---|
| **Trigger** | What starts the automation | `binary_sensor.leak_kitchen` changes from `off` to `on` |
| **Condition** | Optional — must be true for action to execute | Time is between 00:00 and 06:00 (nighttime → escalate to building manager) |
| **Action** | What the automation does | Call `switch.turn_on` on `valve_main`; call `notify.telegram` |
| **Script** | Reusable sequence of actions | "Emergency Shutoff Sequence": close valve → notify resident → notify manager → log → set alarm mode |
| **Scene** | Pre-defined state for multiple entities | "Vacation Mode": all valves closed, notifications escalated, daily health check |

#### Multi-Apartment Automation Architecture

Home Assistant is **single-home by design**. Our platform extends it to multi-apartment through organizational patterns:

```
BUILDING-LEVEL HOME ASSISTANT INSTANCE:

  Building: Vracar Residences (24 apartments)

  Entities (namespaced by apartment):
    binary_sensor.apt_101_leak_kitchen
    binary_sensor.apt_101_leak_boiler
    binary_sensor.apt_102_leak_kitchen
    ...
    switch.apt_101_valve_main
    switch.apt_102_valve_main
    ...

  Automations (per apartment — templated):
    automation.leak_response_apt_101
    automation.leak_response_apt_102
    ...

  User Views (Lovelace dashboards — filtered by apartment):
    dashboard_apt_101:   shows only apt_101 entities
    dashboard_apt_102:   shows only apt_102 entities
    dashboard_building:  shows all apartments (building manager)
```

**Key architectural constraint:** Home Assistant entities are flat (no built-in hierarchy). Apartment isolation is achieved through:
1. **Naming convention:** `{domain}.apt_{id}_{device}_{location}` — parseable, predictable
2. **Lovelace dashboard filtering:** Each resident's dashboard is filtered to their apartment prefix
3. **Automation templating:** One automation blueprint per use case; instantiated per apartment with apartment ID as parameter

#### MVP Scope — Automation Layer

| Component | Specification | Purpose |
|---|---|---|
| **Home Assistant** | HA OS or Docker deployment on building server | Automation engine, state machine, integration hub |
| **MQTT Broker** | Mosquitto (bundled or standalone) | Message routing between ESP32 controllers and HA |
| **Automations** | YAML-based or UI-created | Leak detection → valve closure → notification flow |
| **Telegram Integration** | HA Telegram bot component | Send notifications to residents and managers |
| **Lovelace Dashboard** | Per-apartment filtered views | Resident status dashboard; building manager overview |
| **SQLite Database** | HA default (built-in) | State history, event log, configuration storage |

---

### 3.4 Layer 4 — Platform Layer

#### What It Is

The multi-tenant management layer. While the Automation Engine handles real-time device control, the Platform Layer handles the **business and operational model**: buildings, apartments, users, roles, devices, subscriptions, and aggregated analytics. This is the layer that makes 1,000 apartments manageable by a small team.

#### What Happens Here

```
┌─────────────────────────────────────────────────────────────────┐
│                      PLATFORM LAYER                               │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   DATA MODEL                                 │ │
│  │                                                              │ │
│  │  Organization (Company / Property Management Firm)           │ │
│  │  ├── Building 1 (Vracar Residences)                          │ │
│  │  │   ├── Apartment 101                                       │ │
│  │  │   │   ├── Controller 1 (ESP32 — Leak Protection)         │ │
│  │  │   │   │   ├── Sensor: Leak — Kitchen                     │ │
│  │  │   │   │   ├── Sensor: Leak — Boiler                      │ │
│  │  │   │   │   ├── Sensor: Leak — Washing Machine             │ │
│  │  │   │   │   └── Actuator: Main Water Valve                 │ │
│  │  │   │   ├── Controller 2 (ESP32 — Climate) [Phase 2]       │ │
│  │  │   │   ├── Resident: nikola@email.com                      │ │
│  │  │   │   └── Subscription: AI Protect (Tier 2)              │ │
│  │  │   ├── Apartment 102                                       │ │
│  │  │   │   └── ...                                             │ │
│  │  │   └── Apartment 1NN                                       │ │
│  │  ├── Building 2                                              │ │
│  │  └── ...                                                     │ │
│  │                                                              │ │
│  │  Cross-Cutting:                                              │ │
│  │  • Users (with roles: Admin, Manager, Resident, Installer)   │ │
│  │  • Subscriptions (tiers, billing, feature gates)             │ │
│  │  • Events (aggregated across all buildings)                  │ │
│  │  • Analytics (fleet-wide metrics, trends, benchmarks)        │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   PLATFORM SERVICES                          │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │ DEVICE       │  │ USER & ROLE  │  │ SUBSCRIPTION │      │ │
│  │  │ REGISTRY     │  │ MANAGEMENT   │  │ ENGINE       │      │ │
│  │  │              │  │              │  │              │      │ │
│  │  │ • Provision  │  │ • OAuth2/OIDC│  │ • Tiers      │      │ │
│  │  │ • Discover   │  │ • RBAC       │  │ • Billing    │      │ │
│  │  │ • Assign     │  │ • API Keys   │  │ • Feature    │      │ │
│  │  │ • Configure  │  │ • Audit Log  │  │   Flags      │      │ │
│  │  │ • Monitor    │  │              │  │ • Renewal    │      │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │ │
│  │                                                              │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │ │
│  │  │ CONFIG       │  │ EVENT        │  │ ANALYTICS    │      │ │
│  │  │ MANAGEMENT   │  │ AGGREGATION  │  │ PIPELINE     │      │ │
│  │  │              │  │              │  │              │      │ │
│  │  │ • Templates  │  │ • Collect    │  │ • Dashboards │      │ │
│  │  │ • Versioning │  │ • Normalize  │  │ • Reports    │      │ │
│  │  │ • Deployment │  │ • Store      │  │ • Trends     │      │ │
│  │  │ • Rollback   │  │ • Query      │  │ • Alerts     │      │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘      │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │              INTEGRATION INTERFACES                          │ │
│  │                                                              │ │
│  │  Northbound (to AI Layer):                                   │ │
│  │    • Event stream (all sensor events, normalized)            │ │
│  │    • Device metadata (type, location, apartment context)     │ │
│  │    • Historical data (time-series sensor readings)           │ │
│  │                                                              │ │
│  │  Southbound (to Automation Layer):                           │ │
│  │    • Configuration push (automation blueprints, YAML)        │ │
│  │    • Health check polling (controller status, RSSI)          │ │
│  │    • OTA command (trigger firmware update)                   │ │
│  │                                                              │ │
│  │  East/West (to External Systems):                            │ │
│  │    • Payment gateway (subscription billing)                  │ │
│  │    • Email/SMS gateway (notification fallback)               │ │
│  │    • Insurance API (automated claims) [Phase 3]              │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### Platform vs. Automation Engine — Critical Distinction

| Concern | Automation Engine (HA) | Platform Layer |
|---|---|---|
| **Real-time control** | Yes — sub-second state changes and actions | No — operates on aggregated, near-real-time data |
| **Device integration** | Yes — 2,000+ integrations, protocol translation | No — consumes normalized data from HA |
| **Multi-tenancy** | Limited — flat entity namespace | Yes — hierarchical model, RBAC, isolation |
| **User management** | Basic — local users only | Full — OAuth2, RBAC, organizations, audit |
| **Subscription management** | None | Tier definitions, billing, feature flags |
| **Fleet management** | None | Cross-building aggregation, bulk operations |
| **Analytics** | Basic history (SQLite) | Time-series pipeline, dashboards, reports |
| **Configuration management** | Manual per-instance | Templated, version-controlled, bulk-deployable |

#### MVP Scope — Platform Layer

| Component | Specification | Purpose |
|---|---|---|
| **Apartment Model** | Building → Apartment → Controller → Devices | Organizational hierarchy |
| **Device Registry** | Provision, discover, assign, configure ESP32 controllers | Standardized device onboarding |
| **User Management** | Basic RBAC: Admin, Manager, Resident, Installer | Access control |
| **Event Log Aggregation** | Collect events from all HA instances; centralized query | Audit trail, analytics foundation |
| **Health Dashboard** | Controller online/offline, sensor status, RSSI per apartment | Fleet visibility |
| **Configuration Templates** | Pre-built ESPHome YAML and HA automation blueprints per package | Repeatable deployment |

---

### 3.5 Layer 5 — AI Intelligence Layer

#### What It Is

The AI layer transforms raw sensor data and events into **insights, predictions, and recommendations**. It is the primary differentiator between our platform and traditional building automation (KNX, Loxone) or consumer IoT (Aqara, Shelly).

#### What Happens Here

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI INTELLIGENCE LAYER                           │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   AI DATA PIPELINE                            │ │
│  │                                                              │ │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐ │ │
│  │  │ COLLECT  │───▶│ PROCESS  │───▶│ ANALYZE  │───▶│ ACT    │ │ │
│  │  │          │    │          │    │          │    │        │ │ │
│  │  │ Sensor   │    │ Normalize│    │ Pattern  │    │ Recom- │ │ │
│  │  │ Events   │    │ Clean    │    │ Detection│    │ mend   │ │ │
│  │  │ States   │    │ Enrich   │    │ Anomaly  │    │ Predict │ │ │
│  │  │ Actions  │    │ Label    │    │ Scoring  │    │ Alert   │ │ │
│  │  │ Metadata │    │ Window   │    │ Classify │    │ Auto-   │ │ │
│  │  │          │    │          │    │          │    │ mate    │ │ │
│  │  └──────────┘    └──────────┘    └──────────┘    └────────┘ │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                   AI CAPABILITIES                             │ │
│  │                                                              │ │
│  │  ┌───────────────────────────────────────────────────────┐  │ │
│  │  │  ANOMALY DETECTION                                     │  │ │
│  │  │                                                        │  │ │
│  │  │  Input:  Time-series sensor data (humidity, temp,      │  │ │
│  │  │           valve state, event frequency)                 │  │ │
│  │  │  Output:  Anomaly score (0-100), anomaly type,         │  │ │
│  │  │           recommended action                           │  │ │
│  │  │                                                        │  │ │
│  │  │  Example: "Apartment 23 humidity rose 18% in 2 hours   │  │ │
│  │  │           with no valve open event. Pattern matches     │  │ │
│  │  │           slow pipe leak (confidence: 82%).             │  │ │
│  │  │           Recommend: inspect boiler area."              │  │ │
│  │  └───────────────────────────────────────────────────────┘  │ │
│  │                                                              │ │
│  │  ┌───────────────────────────────────────────────────────┐  │ │
│  │  │  PREDICTIVE MAINTENANCE                                 │  │ │
│  │  │                                                        │  │ │
│  │  │  Input:  Valve cycle count, operation duration,        │  │ │
│  │  │           current draw pattern                         │  │ │
│  │  │  Output:  Failure probability, remaining useful life   │  │ │
│  │  │                                                        │  │ │
│  │  │  Example: "Valve in Apt 56 has 1,243 cycles. Average   │  │ │
│  │  │           valve lifespan: 1,500 cycles. Motor current   │  │ │
│  │  │           draw 18% above baseline. Recommend: replace   │  │ │
│  │  │           valve within 60 days."                       │  │ │
│  │  └───────────────────────────────────────────────────────┘  │ │
│  │                                                              │ │
│  │  ┌───────────────────────────────────────────────────────┐  │ │
│  │  │  FALSE ALARM REDUCTION                                  │  │ │
│  │  │                                                        │  │ │
│  │  │  Input:  Leak event (sensor, timestamp, duration,      │  │ │
│  │  │           surrounding sensor context)                   │  │ │
│  │  │  Output:  Real alarm / False alarm classification      │  │ │
│  │  │                                                        │  │ │
│  │  │  Logic:  "Leak sensor triggered for 3 seconds at       │  │ │
│  │  │           14:00 on a Saturday. Duration <30s. No        │  │ │
│  │  │           other sensors triggered. Humidity normal.     │  │ │
│  │  │           Pattern matches: mopping/cleaning (92%).      │  │ │
│  │  │           → Low-priority notification."                │  │ │
│  │  └───────────────────────────────────────────────────────┘  │ │
│  │                                                              │ │
│  │  ┌───────────────────────────────────────────────────────┐  │ │
│  │  │  ENERGY OPTIMIZATION [Phase 2+]                         │  │ │
│  │  │                                                        │  │ │
│  │  │  Input:  Temperature, occupancy, weather forecast,     │  │ │
│  │  │           energy prices, historical patterns            │  │ │
│  │  │  Output:  Optimized heating/cooling schedule           │  │ │
│  │  │                                                        │  │ │
│  │  │  Example: "Apartment 23 uses 40% more heating than     │  │ │
│  │  │           the building average. Occupancy data shows    │  │ │
│  │  │           apartment empty 10 hours/day. Recommend:      │  │ │
│  │  │           setback thermostat 3°C during vacancy.        │  │ │
│  │  │           Estimated savings: €180/year."               │  │ │
│  │  └───────────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### AI Architecture — Current vs. Future

| AI Capability | MVP (Phase 1) | Phase 2 (Year 2) | Phase 3+ (Year 3-5) |
|---|---|---|---|
| **Leak Detection** | Rule-based (deterministic) | AI-enhanced (false alarm reduction) | Fleet-learned patterns |
| **Anomaly Detection** | Not present | Statistical (moving average, std dev) | ML models (LSTM, isolation forest) |
| **Predictive Maintenance** | Not present | Rule-based thresholds (cycle count) | ML-based remaining useful life |
| **Energy Optimization** | Not present | Basic scheduling recommendations | ML-based predictive optimization |
| **Natural Language** | Not present | Not present | LLM-based building queries |
| **Cross-Building Learning** | Not present | Not present | Federated learning across fleet |
| **Automation Suggestions** | Not present | Rule-based ("You might want to add a sensor here") | AI-generated automation proposals |

#### AI Integration Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI INTEGRATION PATTERN                          │
│                                                                   │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐│
│  │ SENSORS  │     │ AUTOMATION│    │    AI    │     │  HUMAN   ││
│  │          │────▶│ ENGINE   │────▶│  ENGINE  │────▶│ OPERATOR ││
│  └──────────┘     └──────────┘     └──────────┘     └──────────┘│
│       │                │                 │                │      │
│       │                │                 │                │      │
│       ▼                ▼                 ▼                ▼      │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  DATA FLOW:                                                  │ │
│  │                                                              │ │
│  │  1. Sensors generate raw data                                │ │
│  │  2. Automation Engine processes real-time (rules)            │ │
│  │  3. AI Engine analyzes historical data (async)               │ │
│  │  4. AI output flows BACK to Automation Engine as sensor      │ │
│  │     entities:                                                │ │
│  │       sensor.ai_anomaly_score_apt_23 (0-100)                 │ │
│  │       sensor.ai_leak_probability_kitchen (0-1)               │ │
│  │       binary_sensor.ai_maintenance_alert_valve_apt_56        │ │
│  │  5. Automation Engine applies rules to AI output:            │ │
│  │       IF ai_leak_probability > 0.8 → notify resident        │ │
│  │       IF ai_maintenance_alert == ON → create work order     │ │
│  │  6. Human operator validates and acts                        │ │
│  │                                                              │ │
│  │  CRITICAL RULE: AI output is ALWAYS treated as a sensor      │ │
│  │  input — it NEVER directly controls actuators.               │ │
│  │  The Automation Engine is the sole actuator controller.      │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Hardware Architecture Overview

### 4.1 Conceptual Hardware Topology

```
┌─────────────────────────────────────────────────────────────────┐
│                   HARDWARE ARCHITECTURE                           │
│                   (Single Apartment)                              │
│                                                                   │
│                        ┌──────────────────────┐                  │
│                        │    ELECTRICAL PANEL   │                  │
│                        │    (DIN-Rail)         │                  │
│                        │                      │                  │
│  230V AC Mains ───────▶│  ┌────────────────┐  │                  │
│                        │  │ 12V DC PSU     │  │                  │
│                        │  │ (DIN-Rail)     │  │                  │
│                        │  └───────┬────────┘  │                  │
│                        │          │ 12V DC    │                  │
│                        │          │           │                  │
│                        │  ┌───────▼────────┐  │                  │
│                        │  │ 5V Step-Down   │  │                  │
│                        │  │ Converter      │  │                  │
│                        │  └───────┬────────┘  │                  │
│                        │          │ 5V DC     │                  │
│                        │          │           │                  │
│                        │  ┌───────▼────────┐  │                  │
│                        │  │ ESP32          │  │                  │
│                        │  │ Controller     │  │                  │
│                        │  │ (ESPHome)      │  │                  │
│                        │  └──┬──┬──┬──┬───┘  │                  │
│                        │     │  │  │  │ GPIO  │                  │
│                        │     │  │  │  │       │                  │
│                        │  ┌──▼──▼──▼──▼───┐  │                  │
│                        │  │ Relay Module  │  │                  │
│                        │  │ (2-4 channel) │  │                  │
│                        │  └───────┬───────┘  │                  │
│                        │          │           │                  │
│                        └──────────┼───────────┘                  │
│                                   │                              │
│                     ┌─────────────┴─────────────┐                │
│                     │                           │                │
│               ┌─────▼─────┐               ┌─────▼─────┐         │
│               │ 12V DC    │               │ SENSOR    │         │
│               │ Motorized │               │ WIRES     │         │
│               │ Ball Valve│               │ (to each  │         │
│               │           │               │  sensor)  │         │
│               │ ON MAIN   │               │           │         │
│               │ WATER     │               └─────┬─────┘         │
│               │ LINE      │                     │               │
│               └───────────┘         ┌───────────┼───────────┐   │
│                                     │           │           │   │
│                                ┌────▼───┐  ┌────▼───┐  ┌───▼──┐│   │
│                                │ Leak   │  │ Leak   │  │ Leak ││   │
│                                │Sensor 1│  │Sensor 2│  │Sensor││   │
│                                │Kitchen │  │Boiler  │  │Wash  ││   │
│                                └────────┘  └────────┘  └──────┘│   │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  ENCLOSURE: 3D-printed PETG or ABS, IP40, DIN-Rail mount    │ │
│  │  Dimensions: ~160×120×80mm (fits standard electrical panel) │ │
│  │  Contains: ESP32, Relay, DC converters, terminal blocks     │ │
│  │  External connections: 230V AC in, sensor wires in,         │ │
│  │                        valve motor wires out                │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Hardware Component Categories

#### Sensors (Inputs)

| Sensor Type | Principle | Output | Interface to ESP32 | MVP? |
|---|---|---|---|---|
| **Water Leak** | Conductivity (two exposed electrodes) | Binary: DRY (open circuit) / WET (closed circuit) | GPIO (pull-up, reads LOW when wet) | ✅ |
| **Temperature** | Digital: BME280, DHT22, DS18B20 | Numeric: °C (0.1°C resolution) | I²C (BME280), 1-Wire (DS18B20) | Phase 2 |
| **Humidity** | Capacitive polymer (BME280, DHT22) | Numeric: %RH | I²C | Phase 2 |
| **Motion/Occupancy** | PIR (passive infrared), mmWave radar | Binary: motion / no motion | GPIO | Phase 3 |
| **Door/Window** | Reed switch (magnetic) | Binary: open / closed | GPIO | Phase 3 |
| **Air Quality** | MOX gas sensor (VOC, CO₂ eq) | Numeric: IAQ index, CO₂ ppm | I²C | Phase 3 |
| **Energy (CT clamp)** | Current transformer + ADC | Numeric: Amps, Watts, kWh | I²C (ADS1115 ADC) or UART (modbus) | Phase 2 |

#### Actuators (Outputs)

| Actuator Type | Principle | Control | Interface from ESP32 | MVP? |
|---|---|---|---|---|
| **Electric Ball Valve** | 12V DC motor; 5-8s open/close time | ON/OFF (polarity determines direction) | Relay (2-channel for open/close) or single relay (spring-return) | ✅ |
| **Relay Module** | 5V coil, optocoupler isolated, 10A/250V contacts | GPIO HIGH → relay ON | GPIO (3.3V logic → 5V via driver) | ✅ |
| **Solenoid Valve** | 12V DC solenoid; instant open/close | ON/OFF (spring-return) | Relay | Phase 2 (backup valve) |

#### Edge Controller

| Component | Role | Key Properties |
|---|---|---|
| **ESP32 Dev Board** | Microcontroller — reads sensors, controls relays, communicates via Wi-Fi/MQTT | Dual-core 240 MHz, 4MB flash, Wi-Fi 802.11 b/g/n, 3.3V GPIO, USB programming |
| **Firmware** | ESPHome — declarative YAML configuration compiled to binary | No C++ for standard use cases, OTA updates, native HA integration, 200+ component library |

#### Power Supply

| Component | Role | Specification |
|---|---|---|
| **AC-DC Power Supply** | Convert 230V AC mains to 12V DC | DIN-rail mount, 15-30W, short-circuit protection |
| **DC-DC Step-Down** | Convert 12V DC to 5V DC for ESP32 | 5V/2A output, >85% efficiency |
| **Fuse** | Overcurrent protection on all circuits | 1A fuse on 230V input; 2A fuse on 12V output |

#### Physical Enclosure

| Property | Specification |
|---|---|
| **Material** | PETG (3D-printed) or ABS (off-the-shelf) |
| **Mounting** | DIN-rail clip (35mm standard European rail) |
| **Protection Class** | IP40 (indoor, electrical panel — protected from solid objects >1mm) |
| **Ventilation** | Passive ventilation slots (ESP32 generates minimal heat) |
| **Connections** | Cable glands for sensor wires; terminal blocks inside; 230V via standard panel wiring |
| **Dimensions** | Approximately 160×120×80mm (4-6 DIN modules wide) |

### 4.3 Signal Chain — Leak Detection (MVP)

```
PHYSICAL         ELECTRICAL        DIGITAL           NETWORK           AUTOMATION
─────────────────────────────────────────────────────────────────────────────────

Water touches    Resistance         GPIO34 reads     MQTT message:     Home Assistant
sensor PCB      changes from       LOW (0V)          "leak_kitchen    entity state
electrodes      ∞Ω → ~50kΩ                            = ON"             changes to "on"
    │                │                 │                 │                 │
    │                │                 │                 │                 │
    ▼                ▼                 ▼                 ▼                 ▼
┌────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Water │     │ Voltage  │     │ ESP32    │     │ MQTT     │     │ Automation
│  on     │────▶│ divider  │────▶│ GPIO     │────▶│ Publish  │────▶│ Trigger  │
│  PCB    │     │ with     │     │ interrupt│     │ QoS 1    │     │ fires    │
│         │     │ pull-up  │     │ + debounce│    │          │     │          │
└────────┘     └──────────┘     └──────────┘     └──────────┘     └──────────┘
                    │                                                  │
                    │                                                  ▼
                    │                                           ┌──────────┐
                    │                                           │ Action:  │
                    │                                           │ Relay ON │
                    │                                           └────┬─────┘
                    │                                                │
                    │                                                ▼
                    │                                           ┌──────────┐
                    │                                           │ Valve    │
                    │                                           │ Motor    │
                    │                                           │ CLOSES   │
                    │                                           └──────────┘

Total latency (water contact → relay activation): <500ms (target)
Total latency (water contact → valve closed):     <8 seconds (target)
Total latency (water contact → notification):      <10 seconds (with internet)
```

### 4.4 Hardware Scalability — From Prototype to Production

| Scale | Enclosure | Assembly | Testing | Cost per Unit |
|---|---|---|---|---|
| **1-10 units (Lab/Pilot)** | 3D-printed PETG, hand-finished | Manual soldering, hand wiring | Individual manual test | €90-110 (BOM + labor) |
| **10-100 units (MVP)** | 3D-printed PETG, batch production | Jig-assisted assembly, pre-cut wires | Semi-automated test harness | €70-90 |
| **100-500 units (Phase 2)** | 3D-printed or vacuum-formed | Pre-assembled wiring harnesses | Automated test station | €55-70 |
| **500+ units (Phase 3)** | Injection-molded enclosure (cost amortized) | PCB assembly (pick-and-place) + final assembly | Factory test firmware | €40-55 |

---

*This concludes Part 1 of the System Architecture Document (Sections 1–4). Part 2 continues with IoT Communication Architecture, Home Assistant Role, Platform Architecture, and AI Architecture.*

## 5. IoT Communication Architecture

### 5.1 Communication Protocol Stack

The platform uses a layered communication architecture. Each layer addresses different requirements for range, bandwidth, power, and reliability.

```
┌─────────────────────────────────────────────────────────────────┐
│                   COMMUNICATION PROTOCOL STACK                    │
│                                                                   │
│  APPLICATION LAYER                                                │
│  • MQTT (Message Queuing Telemetry Transport)                    │
│  • ESPHome Native API                                            │
│  • HTTP/HTTPS (REST API)                                         │
│  • WebSocket (real-time dashboard)                               │
│                                                                   │
│  TRANSPORT LAYER                                                  │
│  • TCP/IP (Wi-Fi, Ethernet)                                      │
│  • UDP (Thread, service discovery)                               │
│  • TLS 1.3 (encryption)                                          │
│                                                                   │
│  NETWORK LAYER                                                    │
│  • IPv4 / IPv6                                                   │
│  • 6LoWPAN (Thread)                                              │
│                                                                   │
│  LINK / PHYSICAL LAYER                                            │
│  • Wi-Fi 2.4 GHz (802.11 b/g/n)                                  │
│  • Ethernet (802.3)                                              │
│  • Thread (802.15.4)                                             │
│  • Zigbee (802.15.4)                                             │
│  • Bluetooth LE (for device provisioning)                        │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 Protocol Analysis

#### MQTT — Primary Device Communication Protocol

**Role:** The backbone of device-to-server communication. Every ESP32 controller publishes sensor data and subscribes to commands via MQTT.

| Property | Detail |
|---|---|
| **Standard** | OASIS Standard (ISO/IEC 20922:2016) |
| **Pattern** | Publish/Subscribe (brokered) |
| **Transport** | TCP/IP |
| **QoS Levels** | 0 (at most once), 1 (at least once), 2 (exactly once) |
| **Default Port** | 1883 (plain), 8883 (TLS) |
| **Broker** | Mosquitto (open-source, lightweight, C implementation) |
| **Security** | Username/password authentication; TLS encryption; ACL-based topic authorization |
| **Topic Structure** | `home/{building_id}/{apartment_id}/{domain}/{device_id}/{state_or_command}` |

**Advantages:**
- **Lightweight** — Minimal protocol overhead (2-byte fixed header). Ideal for microcontrollers.
- **Reliable** — QoS 1 guarantees delivery. TCP ensures in-order delivery.
- **Decoupled** — Publishers and subscribers don't need to know about each other. Add/remove devices without reconfiguration.
- **Battle-tested** — Used in Facebook Messenger, AWS IoT, industrial SCADA. Mature, stable, well-understood.
- **Open standard** — Not vendor-controlled. Multiple broker implementations. No licensing fees.
- **Home Assistant native** — HA has built-in MQTT integration with auto-discovery.

**Limitations:**
- **Requires broker** — Single point of failure (mitigated: Mosquitto is extremely stable; HA can embed it)
- **No built-in encryption** — TLS adds overhead. For local network (trusted), plain MQTT is acceptable.
- **Not suitable for streaming data** — MQTT is message-based, not stream-based. For high-frequency sensor data (100Hz+), consider alternatives.

**Our Use Cases:**
| Use Case | QoS | Topic Pattern |
|---|---|---|
| Sensor state report (leak = ON) | 1 | `home/b1/apt12/binary_sensor/leak_kitchen/state` |
| Valve command (close valve) | 1 | `home/b1/apt12/switch/main_valve/set` |
| Health telemetry (RSSI, uptime) | 0 | `home/b1/apt12/sensor/wifi_rssi/state` |
| Controller availability (LWT) | 1 | `home/b1/apt12/status` |

**Topic Namespace Design:**
```
home/
  {building_id}/
    {apartment_id}/
      status                        # "online" / "offline" (LWT)
      binary_sensor/
        {device_id}/
          state                     # "ON" / "OFF"
          config                    # Home Assistant auto-discovery
      sensor/
        {device_id}/
          state                     # Numeric value
          config
      switch/
        {device_id}/
          state                     # "ON" / "OFF"
          set                       # Command topic
          config
```

#### ESPHome Native API — Direct HA Integration

**Role:** ESPHome's native TCP-based API for direct communication between ESP32 and Home Assistant. Used alongside MQTT for device discovery, OTA updates, and encrypted device-HA channel.

| Property | Detail |
|---|---|
| **Protocol** | ESPHome Native API (protobuf-based, TCP) |
| **Port** | 6053 (default) |
| **Encryption** | Pre-shared key (32-byte) |
| **Features** | Entity registration, state reporting, OTA updates, device info, logs |
| **Auto-Discovery** | ESPHome devices appear in HA automatically — no manual entity configuration |

**Advantages:**
- Zero-config device discovery in Home Assistant
- Encrypted device-to-HA channel (separate from MQTT)
- OTA firmware update orchestration
- Device information (ESP32 model, flash size, ESPHome version)

**Limitations:**
- Home Assistant-specific (not an open IoT standard like MQTT)
- Requires HA to be reachable (no standalone operation)

**Our Usage:** ESPHome Native API + MQTT in parallel. Native API for discovery, OTA, and device management. MQTT for sensor data — enables non-HA consumers to subscribe (AI pipeline, analytics).

#### Matter — Future Interoperability (Phase 3+)

**Role:** The emerging industry standard for smart home device interoperability. Ensures our devices work with Apple Home, Google Home, Amazon Alexa, and Samsung SmartThings — alongside our platform.

| Property | Detail |
|---|---|
| **Standard** | Connectivity Standards Alliance (CSA) — Apple, Google, Amazon, Samsung +340 members |
| **Version** | Matter 1.4.2 (2025) |
| **Transport** | Thread (802.15.4), Wi-Fi, Ethernet |
| **Topology** | IP-based; no proprietary hub required; Thread border router for Thread devices |
| **Security** | Mandatory: device attestation, certificate-based auth, encrypted communication |
| **Device Types** | 30+ supported: sensors (contact, motion, temperature, humidity, leak), switches, valves, thermostats, locks, lights |

**Advantages:**
- **Universal compatibility** — One Matter certification works with all major ecosystems
- **Multi-Admin** — A device can be controlled by multiple controllers simultaneously
- **Thread mesh** — Designed for dense IoT deployments; self-healing; low power
- **Mandatory security** — Higher baseline security than typical Wi-Fi IoT devices
- **IP-native** — Devices have IPv6 addresses; no protocol translation gateways

**Limitations:**
- **Relatively new** — Matter 1.0 launched 2022. Ecosystem still maturing.
- **Limited device types** — No cameras, no white goods, no energy storage (yet). New types added slowly.
- **Complexity** — Commissioning, multi-admin setup, and Thread border router configuration are non-trivial.
- **ESP32 support** — ESP32-C6 supports Matter over Thread. ESP32 (classic) does not. Hardware migration required.

**Our Strategy:**
- **MVP (Phase 1):** Wi-Fi + MQTT. Proven, simple, works with existing ESP32 hardware.
- **Phase 2:** Add Zigbee2MQTT for compatibility with Aqara/Shelly/Hue sensors.
- **Phase 3:** ESP32-C6 controllers with Thread + Matter support. Matter becomes the primary device protocol for new installations.

#### Wi-Fi, Thread, Zigbee — Summary

| Protocol | MVP | Phase 2 | Phase 3+ | Primary Use |
|---|---|---|---|---|
| **MQTT** | ✅ Core | ✅ Core | ✅ Core | Device-to-server messaging |
| **ESPHome Native API** | ✅ Core | ✅ Core | ✅ Core | Device discovery, OTA, management |
| **Wi-Fi** | ✅ Core | ✅ Core | ✅ Core | Network layer for controllers |
| **GPIO (wired)** | ✅ Core | ✅ Core | ✅ Core | Direct sensor/actuator connection to ESP32 |
| **Zigbee** | — | ✅ via Zigbee2MQTT | ✅ Legacy support | Third-party sensor compatibility |
| **Thread** | — | — | ✅ Core | Wireless mesh for battery sensors |
| **Matter** | — | — | ✅ Core | Cross-ecosystem interoperability |
| **Bluetooth LE** | ✅ Provisioning | ✅ Provisioning | ✅ Provisioning | Device setup, initial Wi-Fi config |
| **REST/HTTPS** | ✅ Platform API | ✅ Platform API | ✅ Public API | Platform-to-external integrations |
| **WebSocket** | — | ✅ Dashboard | ✅ Dashboard + App | Real-time UI updates |

### 5.3 Protocol Decision Matrix

| Criterion | MQTT | ESPHome API | Matter | Zigbee | Wi-Fi |
|---|---|---|---|---|---|
| **Open Standard** | ✅ ISO | ❌ HA-specific | ✅ CSA | ✅ IEEE | ✅ IEEE |
| **ESP32 Support** | ✅ Excellent | ✅ Native | ✅ C6 only | ❌ (needs radio) | ✅ Native |
| **Latency** | <10ms | <10ms | <50ms | <50ms | <5ms |
| **Power Efficiency** | Good | Good | Excellent | Excellent | Poor |
| **Range (indoor)** | =Wi-Fi range | =Wi-Fi range | Mesh | Mesh | 30-50m |
| **Security** | TLS optional | Encrypted | Mandatory | Optional | WPA2/WPA3 |
| **Scalability** | Broker-limited | HA-limited | 250+/mesh | 250+/mesh | 30-50/AP |
| **Ecosystem Maturity** | Very High | High | Medium | High | Very High |
| **MVP Recommendation** | **Primary** | **Secondary** | Not yet | Not yet | **Transport** |

---

## 6. Home Assistant Role

### 6.1 What Home Assistant Is — In Our Architecture

Home Assistant is the **automation runtime** and **integration hub** — the layer where devices are unified, state is managed, and automations execute. It is the most important architectural component in the stack.

```
┌─────────────────────────────────────────────────────────────────┐
│            HOME ASSISTANT — ROLE IN OUR ARCHITECTURE              │
│                                                                   │
│   HOME ASSISTANT IS:                                              │
│                                                                   │
│   ✅ Automation Runtime                                           │
│      The engine that executes rules, triggers, and actions.       │
│      This is the core function — the reason we use HA.            │
│                                                                   │
│   ✅ Integration Hub                                              │
│      2,000+ integrations. Any device, any protocol.               │
│      Unified entity model. Saves 60-80% of engineering effort     │
│      vs. building from scratch.                                   │
│                                                                   │
│   ✅ Local Control Layer                                          │
│      Everything runs on-premise. No cloud dependency for          │
│      core functions. Aligns with Architecture Principle #1.       │
│                                                                   │
│   ✅ State Machine                                                │
│      Every device = an entity. Every entity has a state.          │
│      State changes trigger automations. Reliable, proven.         │
│                                                                   │
│   ✅ User Interface Framework                                     │
│      Lovelace dashboards — responsive, card-based,                │
│      YAML-configurable. Sufficient for MVP.                       │
│                                                                   │
│   ✅ Community & Ecosystem                                        │
│      1M+ active installs. 3,500+ contributors. Every              │
│      problem has been solved. Extensive documentation.            │
│                                                                   │
│   ─────────────────────────────────────────────────────────       │
│                                                                   │
│   HOME ASSISTANT IS NOT:                                          │
│                                                                   │
│   ❌ The End Product                                              │
│      HA is the engine, not the car. Residents don't use           │
│      HA directly — they use our dashboard, our notifications.     │
│      We productize HA.                                            │
│                                                                   │
│   ❌ A Multi-Tenant Platform                                      │
│      HA is single-home by design. No built-in apartments,         │
│      buildings, roles, or subscription management.                │
│      We build this layer on top.                                  │
│                                                                   │
│   ❌ An AI Engine                                                 │
│      HA automation is deterministic (rules). No ML, no            │
│      anomaly detection, no predictions. We add AI as a            │
│      separate layer that feeds insights INTO HA.                  │
│                                                                   │
│   ❌ A B2B Product                                                │
│      HA has no developer sales channel, no building               │
│      management dashboard, no installer certification.            │
│      We build the B2B layer.                                      │
│                                                                   │
│   ❌ Plug-and-Play for Consumers                                  │
│      HA requires technical expertise to set up and                │
│      configure. Our product is pre-configured, pre-tested,        │
│      and installed by professionals.                              │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Home Assistant Deployment — Per Building

```
┌─────────────────────────────────────────────────────────────────┐
│              HOME ASSISTANT DEPLOYMENT MODEL                      │
│                                                                   │
│  Building 1                     Building 2                       │
│  ┌──────────────────────┐      ┌──────────────────────┐         │
│  │  HA Instance #1      │      │  HA Instance #2      │         │
│  │                      │      │                      │         │
│  │  • 24 Apartments     │      │  • 36 Apartments     │         │
│  │  • 24 Controllers    │      │  • 36 Controllers    │         │
│  │  • 72 Sensors        │      │  • 108 Sensors       │         │
│  │  • 24 Valves         │      │  • 36 Valves         │         │
│  │  • MQTT Broker       │      │  • MQTT Broker       │         │
│  │  • SQLite DB         │      │  • SQLite DB         │         │
│  │                      │      │                      │         │
│  │  Hardware: Mini PC   │      │  Hardware: Mini PC   │         │
│  └──────────┬───────────┘      └──────────┬───────────┘         │
│             │                             │                      │
│             └──────────┬──────────────────┘                      │
│                        │                                         │
│               ┌────────▼────────┐                                │
│               │  PLATFORM LAYER │                                │
│               │  (Cloud/Server) │                                │
│               │                 │                                │
│               │  • Aggregates   │                                │
│               │    all buildings│                                │
│               │  • Multi-tenant │                                │
│               │    management   │                                │
│               │  • AI pipeline  │                                │
│               └─────────────────┘                                │
└─────────────────────────────────────────────────────────────────┘
```

**Design Decision:** One Home Assistant instance per building, not per apartment. Why:
- **Cost efficiency** — One server per building, not per apartment
- **Centralized management** — Single point of configuration, backup, and monitoring
- **Cross-apartment features** — Building-level analytics require a single data store
- **Apartment isolation** — Achieved through naming conventions, Lovelace filtering, and RBAC
- **Scalability** — A single HA instance comfortably handles 50+ apartments with 500+ entities

### 6.3 What We Add on Top of Home Assistant

| HA Provides (We Use) | We Build on Top |
|---|---|
| Device integration (2,000+) | Multi-tenant data model (building → apartment → device) |
| Automation engine (rules, scripts, scenes) | Template engine (one automation blueprint → instantiated per apartment) |
| Entity state machine | Configuration management (version-controlled YAML, bulk deploy) |
| MQTT broker integration | Fleet health monitoring (controller online/offline, RSSI, sensor health) |
| Lovelace dashboard framework | Role-based dashboard views (resident vs. manager vs. admin) |
| User authentication (local) | OAuth2/OIDC integration, organizational RBAC |
| SQLite state history | PostgreSQL time-series pipeline + analytics |
| Event log (logbook) | Cross-building event aggregation + AI analysis |
| Notification services (Telegram, email) | Multi-channel notification routing + escalation policies |
| OTA update mechanism (ESPHome) | Bulk OTA orchestration + staged rollout + rollback |

### 6.4 Home Assistant Versioning & Stability Strategy

| Concern | Strategy |
|---|---|
| **Breaking changes** | Stay on stable releases (not beta). Test upgrades in staging before production. |
| **Integration deprecation** | Monitor HA release notes. Maintain abstraction layer. |
| **HA outage impact** | Safety functions run on ESP32 (Level 1 fail-safe). HA outage = no dashboard, no notifications, no logging — but valves still close on leak. |
| **Data backup** | Daily automated HA config backup to cloud. Database backup weekly. |
| **Recovery** | Pre-built HA OS image with all integrations and automations pre-installed. Restore from backup + reflash = recovery in <1 hour. |

---

## 7. Platform Architecture

### 7.1 Platform Layer — Detailed Component View

```
┌─────────────────────────────────────────────────────────────────┐
│                      PLATFORM ARCHITECTURE                        │
│                                                                   │
│  ORGANIZATION MODEL                                               │
│  Organization (Company / Property Manager)                        │
│  │                                                               │
│  ├── Building 1                                                  │
│  │   ├── Apartment 101                                           │
│  │   │   ├── Home Assistant Instance (link to building HA)       │
│  │   │   ├── Devices (ESP32, sensors, actuators)                 │
│  │   │   ├── Residents (users with role=resident)                │
│  │   │   └── Subscription (tier, status, billing)                │
│  │   ├── Apartment 102                                           │
│  │   └── ...                                                     │
│  ├── Building 2                                                  │
│  └── ...                                                         │
│                                                                   │
│  Cross-Cutting Entities:                                          │
│  • Users (global — assigned to orgs, buildings, apts)            │
│  • Roles (Admin, Manager, Installer, Resident, Viewer)           │
│  • Subscriptions (Tier definitions, pricing, feature flags)      │
│  • Events (aggregated across all buildings)                      │
│                                                                   │
│  SERVICE ARCHITECTURE                                             │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ API GATEWAY  │  │ AUTH SERVICE │  │ CONFIG MGMT  │           │
│  │              │  │              │  │              │           │
│  │ • REST API   │  │ • OAuth2     │  │ • Templates  │           │
│  │ • Rate Limit │  │ • JWT        │  │ • Versioning │           │
│  │ • API Keys   │  │ • RBAC       │  │ • Deployment │           │
│  │ • WebSocket  │  │ • Audit Log  │  │ • Rollback   │           │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │
│         │                 │                  │                    │
│  ┌──────┴─────────────────┴──────────────────┴───────────────┐   │
│  │              MESSAGE BUS (Internal)                        │   │
│  │  Events, commands, notifications between services          │   │
│  └────────────────────────────────────────────────────────────┘   │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ DEVICE       │  │ EVENT        │  │ ANALYTICS    │           │
│  │ REGISTRY     │  │ AGGREGATION  │  │ PIPELINE     │           │
│  │              │  │              │  │              │           │
│  │ • Provision  │  │ • Collect    │  │ • Time-Series│           │
│  │ • Discover   │  │ • Normalize  │  │ • Dashboards │           │
│  │ • Assign     │  │ • Enrich     │  │ • Reports    │           │
│  │ • Health     │  │ • Store      │  │ • Alerts     │           │
│  │ • OTA Mgmt   │  │ • Query API  │  │              │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                   │
│  DATA STORES                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ PostgreSQL   │  │ Time-Series  │  │ Object Store  │           │
│  │              │  │ DB           │  │              │           │
│  │ • Users      │  │ • Sensor     │  │ • Backups    │           │
│  │ • Buildings  │  │   readings   │  │ • Firmware   │           │
│  │ • Apartments │  │ • Events     │  │ • Logs       │           │
│  │ • Devices    │  │ • Metrics    │  │              │           │
│  │ • Subscriptions│              │  │              │           │
│  │ • Audit Logs │  │              │  │              │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Platform API Domains (Conceptual)

```
/api/v1/buildings              Building CRUD, list, status
/api/v1/buildings/{id}/apts    Apartment CRUD, list
/api/v1/apartments/{id}/devices Device registry, health
/api/v1/apartments/{id}/events  Event history, query
/api/v1/users                   User management
/api/v1/organizations           Organization CRUD
/api/v1/subscriptions           Subscription management
/api/v1/fleet/health            Fleet-wide health overview
/api/v1/fleet/ota               Bulk OTA management
/api/v1/analytics/buildings/{id} Building-level analytics
/api/v1/analytics/fleet         Cross-building analytics

Authentication: Bearer token (JWT)
Authorization:  RBAC — role determines accessible endpoints
Format:         JSON
Versioning:     URL path versioning (/v1/, /v2/)
```

### 7.3 Multi-Tenant Data Isolation

| Isolation Level | Mechanism | Applies To |
|---|---|---|
| **Organization** | Separate database schema or organization_id filter | Property management company |
| **Building** | building_id filter; separate HA instance physically | Physical building |
| **Apartment** | Entity namespace prefix (apt_{id}_); Lovelace dashboard filter; RBAC | Individual apartment |
| **User** | Role-based access: Resident sees own apartment; Manager sees assigned buildings; Admin sees all | All users |

---

## 8. AI Architecture

### 8.1 AI Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      AI PIPELINE ARCHITECTURE                      │
│                                                                   │
│  STAGE 1: DATA COLLECTION                                         │
│  Sources:                                                         │
│  • Sensor readings (temperature, humidity, leak state)           │
│  • Actuator events (valve open/close, relay on/off)              │
│  • System events (controller boot, OTA update, Wi-Fi reconnect)  │
│  • User actions (manual valve control, dashboard login)          │
│  • External data (weather API, energy prices) [Phase 2]          │
│                                                                   │
│  STAGE 2: EVENT PROCESSING                                        │
│  • Normalize: Standardize event format across device types       │
│  • Enrich: Add context (apartment metadata, building, user)      │
│  • Validate: Range checks, sanity checks, duplicate removal      │
│  • Label: Human-labeled events for supervised learning           │
│                                                                   │
│  STAGE 3: PATTERN ANALYSIS                                        │
│  MVP (Phase 1):                                                   │
│  • Statistical thresholds (moving average, std deviation)        │
│  • Rule-based anomaly flags                                      │
│  Phase 2:                                                         │
│  • Unsupervised anomaly detection (Isolation Forest, LOF)        │
│  • Time-series forecasting (ARIMA, Prophet)                      │
│  • Classification models (XGBoost — real vs. false alarm)        │
│  Phase 3+:                                                        │
│  • Deep learning (LSTM autoencoders for anomaly detection)       │
│  • Federated learning (models improve across buildings)          │
│  • LLM-based reasoning (natural language queries over data)      │
│                                                                   │
│  STAGE 4: PREDICTION & RECOMMENDATION                             │
│  Output Types:                                                    │
│  • Anomaly Score (0-100): "How unusual is this behavior?"        │
│  • Failure Probability (0-1): "Will this valve fail soon?"       │
│  • Optimization Suggestion: "Reduce heating setpoint 3°C"        │
│  • Pattern Explanation: "Humidity rising → slow pipe leak"       │
│                                                                   │
│  STAGE 5: FEEDBACK LOOP                                           │
│  • User labels AI prediction as "correct" / "incorrect"          │
│  • Feedback stored with event                                    │
│  • Models retrained periodically with new labeled data            │
│  • Fleet learning: model improvements from Building A            │
│    benefit Buildings B, C, D (without sharing raw data)          │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 MVP AI — What Exists in Phase 1

The MVP AI layer is **intentionally minimal**. The goal is to collect data and validate the pipeline, not to deliver AI features.

| Component | MVP Implementation | Purpose |
|---|---|---|
| **Event logging** | Every leak event, valve operation, sensor state change logged | Training data foundation |
| **Basic statistics** | Count events per apartment per month; calculate uptime % | Operational visibility |
| **Rule-based false alarm hints** | If sensor ON duration < 10 seconds, flag as "possible test" | False alarm awareness |
| **Health scoring** | Controller uptime %, RSSI trend, sensor responsiveness | Proactive maintenance |
| **Data export** | Raw event data exportable for analysis | Future AI training |

**What MVP does NOT do:** Train ML models, make automated AI decisions, perform real-time anomaly detection, predict failures, optimize energy.

**Why:** AI requires data. The MVP generates that data. Premature AI without training data produces unreliable results. We collect data for 6-12 months, then train models on real patterns in Phase 2.

### 8.3 Future AI — Phase 2 & Beyond

| AI Capability | Phase | Input Data | Technique | Output |
|---|---|---|---|---|
| **False Alarm Reduction** | 2 | Sensor trigger duration, time/day, surrounding sensor states, historical labels | XGBoost classifier | Real vs. false alarm probability |
| **Leak Pattern Recognition** | 2 | Multi-sensor humidity/temperature correlation, valve state history | Isolation Forest + rules | Anomaly type: slow leak, burst, condensation |
| **Predictive Valve Maintenance** | 2 | Valve cycle count, operation duration trend, motor current draw | Statistical process control + regression | Remaining useful life; maintenance recommendation |
| **Energy Optimization** | 3 | Temperature, occupancy, weather forecast, energy prices, consumption history | LSTM forecasting + optimization | Optimized heating/cooling schedule; expected savings |
| **Cross-Building Benchmarking** | 3 | Aggregated metrics across buildings (anonymized) | Statistical comparison | "Apartment 23 uses 40% more energy than building average" |
| **Natural Language Queries** | 3 | Sensor data + LLM | RAG (Retrieval Augmented Generation) | "Show me all apartments where humidity >70%" |
| **Federated Fleet Learning** | 4 | Model gradients (not raw data) from each building | Federated averaging | Improved models without sharing sensitive data |
| **Autonomous Optimization** | 4 | All sensor data + building physics model + occupant preferences | Reinforcement learning | Self-optimizing building |

### 8.4 AI Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI DEPLOYMENT ARCHITECTURE                      │
│                                                                   │
│  EDGE AI (ESP32) [Phase 3+]    LOCAL AI (HA Server) [Phase 2+]   │
│  • TinyML models               • Anomaly detection               │
│  • Keyword spotting            • False alarm filter              │
│  • Sensor fusion               • Basic prediction                │
│  • Latency: <10ms              • Latency: <100ms                 │
│  • Power: <50mW                • Runs on building HW             │
│                                                                   │
│  CLOUD AI (Platform) [Phase 2+]                                   │
│  • Model training (GPU)                                          │
│  • Fleet learning                                                │
│  • Cross-building analytics                                      │
│  • LLM-based queries                                             │
│  • Latency: 1-10 seconds                                         │
│                                                                   │
│  DESIGN PRINCIPLE:                                                │
│  • Safety-critical AI (false alarm filter) → Local or Edge        │
│  • Analytics AI (fleet benchmarking) → Cloud                      │
│  • Training → Cloud (needs GPU, large dataset)                    │
│  • Inference → Edge/Local where latency matters; Cloud where not  │
└─────────────────────────────────────────────────────────────────┘
```

### 8.5 AI Integration Pattern

The critical architectural rule: **AI output is ALWAYS treated as a sensor input — it NEVER directly controls actuators.**

```
SENSORS → AUTOMATION ENGINE → AI ENGINE → HUMAN OPERATOR
    │            │                │              │
    │            │                │              │
    ▼            ▼                ▼              ▼
  Raw data   Real-time       Historical     Validation
             rules           analysis       & action

  AI output flows BACK to Automation Engine as sensor entities:
    sensor.ai_anomaly_score_apt_23 (0-100)
    sensor.ai_leak_probability_kitchen (0-1)
    binary_sensor.ai_maintenance_alert_valve_apt_56

  Automation Engine applies rules to AI output:
    IF ai_leak_probability > 0.8 → notify resident
    IF ai_maintenance_alert == ON → create work order

  AI can recommend but NEVER command.
  The Automation Engine is the sole actuator controller.
```

---

## 9. Deployment Architecture

### 9.1 Three Deployment Models

#### Model A — Single Home

**Target:** Individual apartment or house. B2C direct sale.

```
APARTMENT
  ESP32 Controller (+Sensors, +Valve)
      │ MQTT
      ▼
  HOME ASSISTANT SERVER (Mini PC or Docker on NAS)
      │
      ├──→ Resident Dashboard (Lovelace)
      └──→ Telegram Notification
      │
      ▼
  CLOUD RELAY (Optional — Remote Access, Backups)
```

| Aspect | Detail |
|---|---|
| **Hardware** | Mini PC (€200-400) or Docker on existing NAS/home server |
| **HA Install** | Home Assistant OS or Docker container |
| **Network** | Single Wi-Fi network (no VLAN needed) |
| **Internet** | Optional (only for remote access + notifications) |
| **Management** | Self-managed by resident OR managed by our platform |
| **Cost** | €200-400 (server) + €299-999 (HW package) |

#### Model B — Building

**Target:** Multi-apartment building. B2B2C via developer or building manager.

```
BUILDING — 24 Apartments

Apartment 101      Apartment 102      ...    Apartment 124
  ESP32 #1           ESP32 #2                  ESP32 #24
  +Sensors           +Sensors                  +Sensors
  +Valve             +Valve                    +Valve
      │                  │                        │
      └──────────────────┼────────────────────────┘
                         │ MQTT
                ┌────────▼────────┐
                │  IoT VLAN       │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │  BUILDING SERVER│
                │  • HA + MQTT    │
                │  • Local DB     │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │  PLATFORM CLOUD │
                │  • Multi-tenant │
                │  • AI + Analytics│
                └─────────────────┘
```

| Aspect | Detail |
|---|---|
| **Hardware** | Dedicated Mini PC or small server in building comm room |
| **HA Install** | Home Assistant OS (bare metal) or Docker |
| **Network** | IoT VLAN (ESP32) + Management VLAN (server) |
| **Internet** | Required for: remote access, notifications, cloud backup, platform integration |
| **Management** | Managed by our platform (remote) + building manager (local dashboard) |
| **Cost** | €500-800 (server) + €199-699/apt (HW package) |

#### Model C — Enterprise (Multi-Building)

**Target:** Property management company with 5-50+ buildings. B2B platform license.

```
Building 1         Building 2         Building N
(Model B)          (Model B)          (Model B)
 24 Apartments      36 Apartments      18 Apartments
 HA Instance #1     HA Instance #2     HA Instance #N
      │                  │                   │
      └──────────────────┼───────────────────┘
                         │
                ┌────────▼────────┐
                │  PLATFORM CLOUD │
                │  • Multi-Tenant │
                │  • AI Pipeline  │
                │  • Fleet Health │
                │  • Enterprise   │
                │    Dashboard    │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │  BUILDING       │
                │  MANAGER VIEW   │
                │  • All buildings│
                │    on one screen│
                │  • Cross-building│
                │    analytics    │
                │  • Fleet AI     │
                └─────────────────┘
```

### 9.2 Deployment Model Comparison

| Dimension | Model A (Single Home) | Model B (Building) | Model C (Enterprise) |
|---|---|---|---|
| **Scale** | 1 apartment | 10-100 apartments | 100-10,000+ apartments |
| **HA Instance** | 1 per apartment | 1 per building | 1 per building |
| **Server Hardware** | Mini PC (~€300) | Mini PC/server (~€500-800) | Per building + cloud platform |
| **Network** | Single Wi-Fi | IoT VLAN + Mgmt VLAN | Enterprise network with VPN |
| **Platform** | Optional cloud relay | Cloud for multi-tenant mgmt | Full cloud/on-premise platform |
| **AI** | None (MVP) | Building-level stats | Fleet AI + cross-building analytics |
| **Target Customer** | Individual homeowner | Developer, Building Manager | Property Management Company |
| **Revenue** | HW + Install + Sub | HW + Install + Platform + Sub | HW + Install + Enterprise Platform |

---

## 10. Security Architecture

### 10.1 Security Domains

```
┌─────────────────────────────────────────────────────────────────┐
│                     SECURITY ARCHITECTURE                          │
│                                                                   │
│  DOMAIN 1: DEVICE SECURITY                                        │
│  Controls:                                                        │
│  • ESPHome API encryption (pre-shared 32-byte key)               │
│  • Signed OTA firmware (ESPHome built-in verification)           │
│  • Secure boot (ESP32 flash encryption — Phase 2)                │
│  • Physical: controller in locked electrical panel               │
│  • Device identity: unique ESP32 MAC + certificate               │
│  • No open ports on ESP32 (only outbound MQTT + API)             │
│                                                                   │
│  DOMAIN 2: NETWORK SECURITY                                       │
│  Controls:                                                        │
│  • IoT VLAN — ESP32 devices isolated from resident network       │
│  • MQTT TLS (optional for local, mandatory for cloud)            │
│  • MQTT authentication — username + password per device          │
│  • MQTT ACL — devices only publish/subscribe to own topics       │
│  • Firewall — deny all inbound to IoT VLAN                       │
│  • Wi-Fi WPA2/WPA3 — minimum WPA2-Enterprise for buildings       │
│  • Separate SSID for IoT devices with unique PSK per building    │
│  • VPN for remote platform access to building HA instances       │
│                                                                   │
│  DOMAIN 3: USER SECURITY                                          │
│  Controls:                                                        │
│  • Authentication: OAuth2/OIDC (platform); HA local auth         │
│  • MFA — TOTP or WebAuthn for platform admin (Phase 2)           │
│  • RBAC: Admin, Manager, Installer, Resident, Viewer             │
│  • Session: JWT with short expiry (15 min) + refresh tokens      │
│  • Audit logging: All user actions logged                        │
│  • Rate limiting: API rate limits per user/API key               │
│                                                                   │
│  DOMAIN 4: DATA SECURITY                                          │
│  Controls:                                                        │
│  • Data Minimization: Only essential data leaves apartment       │
│  • Encryption at Rest: DB encryption; AES-256 backups            │
│  • Encryption in Transit: TLS 1.3; MQTT TLS for IoT             │
│  • Data Ownership: Customer owns data. Exportable. Deletable.    │
│  • Data Residency: All data stored in EU/EEA (GDPR)              │
│  • Privacy by Design: Raw sensor data stays local                │
│  • Data Retention: Events 12 months; Analytics indefinite        │
│  • Backup & DR: Daily encrypted backups; off-site; quarterly tests│
└─────────────────────────────────────────────────────────────────┘
```

### 10.2 Security Threat Model — Top 10 Threats

| # | Threat | Impact | Likelihood | Primary Mitigation |
|---|---|---|---|---|
| **T1** | Compromised ESP32 executes unauthorized actions | Critical — safety | Low | Encrypted API; no open inbound ports; IoT VLAN isolation; device certificates |
| **T2** | Man-in-the-middle intercepts MQTT traffic | High — privacy + safety | Medium | MQTT TLS; network segmentation; physical access control |
| **T3** | Cloud platform breach exposes all building data | High — privacy + trust | Medium | Encryption at rest; data minimization; regular security audits |
| **T4** | Unauthorized user accesses another apartment's dashboard | High — privacy | Low | RBAC; apartment-scoped API; Lovelace view filtering |
| **T5** | Ransomware encrypts HA server | High — operations | Low | Air-gapped backups; HA server on isolated VLAN |
| **T6** | Physical tampering with sensors or controller | Medium — safety | Low | Locked electrical panel; tamper detection (Phase 2); manual valve override |
| **T7** | OTA firmware update delivers malicious firmware | Critical — safety | Low | Signed firmware verification; staged OTA rollout; emergency rollback |
| **T8** | Denial of Service on MQTT broker | Medium — operations | Low | Rate limiting per device; Level 1 fail-safe (ESP32 local) |
| **T9** | Insider threat — employee accesses resident data | Medium — privacy | Low | Audit logging; RBAC; least privilege |
| **T10** | Wi-Fi password compromise | Medium — network | Medium | WPA2-Enterprise; unique PSK per building; MAC filtering |

### 10.3 Security Principles Applied

| Principle | Implementation |
|---|---|
| **Defense in Depth** | Multiple independent security controls at each layer |
| **Least Privilege** | Every user, device, and service has minimum required access |
| **Secure by Default** | All security features enabled by default |
| **Fail Safe** | Authentication failure → deny access. Network failure → local operation. |
| **Open Design** | Security does not rely on obscurity. Open-source components benefit from community review. |
| **Privacy by Architecture** | Edge-first design. Raw sensor data never leaves the apartment unless explicitly opted in. GDPR built into architecture. |

---

## 11. Scalability Model

### 11.1 Scaling Dimensions

The platform scales across four dimensions:

```
DIMENSION 1: APARTMENTS PER BUILDING
  1 apt → 10 apts → 50 apts → 100+ apts
  Challenge: HA entity count, MQTT topic count, dashboard performance

DIMENSION 2: DEVICES PER APARTMENT
  3 sensors → 10 sensors → 20 sensors → 50+ sensors
  Challenge: Wi-Fi client density, MQTT message rate, data volume

DIMENSION 3: BUILDINGS PER PLATFORM
  1 building → 10 buildings → 100 buildings → 1,000+
  Challenge: Platform API load, analytics pipeline volume, operational management

DIMENSION 4: GEOGRAPHIC SPREAD
  1 city → 3 cities → 5 countries → 10+ countries
  Challenge: Latency, data residency, localization, support
```

### 11.2 Scaling Stages

#### Stage 1: 1 Apartment (Lab / First Installation)

```
Configuration:   1 ESP32, 3 sensors, 1 valve, HA on RPi/Mini PC
MQTT Topics:     ~20
HA Entities:     ~10
Data Volume:     Negligible
Management:      Manual (SSH, direct dashboard access)
Bottleneck:      None
```

#### Stage 2: 10 Apartments (1 Building — Pilot)

```
Configuration:   10 ESP32, 30 sensors, 10 valves, 1 HA instance
MQTT Topics:     ~200
HA Entities:     ~100
Data Volume:     ~10 MB/month
Management:      Semi-automated (device registry, templates)
Changes:         Naming conventions; automation templating; IoT VLAN recommended
Bottleneck:      None — HA handles 100 entities easily
```

#### Stage 3: 50 Apartments (1 Building — Full Building)

```
Configuration:   50 ESP32, 150 sensors, 50 valves, 1 HA instance
MQTT Topics:     ~1,000
HA Entities:     ~500
Data Volume:     ~50 MB/month
Management:      Platform dashboard required
Changes:         HA performance monitoring; enterprise AP for Wi-Fi; PostgreSQL migration consideration
Bottleneck:      Wi-Fi client count (if using consumer AP)
```

#### Stage 4: 200 Apartments (4 Buildings × 50 Apartments)

```
Configuration:   4 HA instances, platform cloud
MQTT Topics:     ~4,000
HA Entities:     ~2,000
Data Volume:     ~200 MB/month per building; ~1 GB/month platform
Management:      Platform cloud with fleet management
Changes:         Platform layer essential; cross-HA aggregation; time-series DB; AI training data sufficient
Bottleneck:      Platform API design
```

#### Stage 5: 1,000 Apartments (20 Buildings)

```
Configuration:   20 HA instances, platform cloud/DC
MQTT Topics:     ~20,000
HA Entities:     ~10,000
Data Volume:     ~10 GB/month
Management:      Enterprise platform with automated operations
Changes:         CI/CD for config; AI pipeline at scale; tiered support; multi-region consideration
Bottleneck:      Operational complexity
```

#### Stage 6: 10,000+ Apartments (200+ Buildings — Regional Platform)

```
Configuration:   200+ HA instances, multi-region platform
MQTT Topics:     ~200,000+
HA Entities:     ~100,000+
Data Volume:     ~100+ GB/month
Management:      Fully automated platform with self-service
Changes:         HA orchestration (Kubernetes); federated learning; partner network; marketplace
Bottleneck:      Organizational scalability — not technical
```

### 11.3 Scalability Summary

| Scale | Apartments | HA Instances | Key Change | Primary Bottleneck |
|---|---|---|---|---|
| **Stage 1** | 1 | 1 | None | None |
| **Stage 2** | 10 | 1 | Naming conventions, templates | None |
| **Stage 3** | 50 | 1 | Platform dashboard needed | Wi-Fi client count |
| **Stage 4** | 200 | 4 | Platform layer essential; fleet mgmt | Platform API design |
| **Stage 5** | 1,000 | 20 | CI/CD for config; AI at scale | Operational complexity |
| **Stage 6** | 10,000+ | 200+ | HA orchestration; federated learning | Organizational scalability |

---

## 12. Reliability Design

### 12.1 Failure Mode Analysis

#### F1: Internet Unavailable

```
Impact:          Cannot send Telegram notifications. Cannot access dashboard remotely.
Safety Impact:   NONE — all safety-critical functions operate locally.
Detection:       HA ping monitor to external host.
Fallback:        Local operation. Notifications queued locally.
Recovery:        Automatic on internet restore. Notifications sent with original timestamp.
Resident Impact: No phone alert during outage. Leak still stopped. Local dashboard works.
```

#### F2: Home Assistant Server Failure

```
Impact:          No automations at HA level. No dashboard. No logging during outage.
Safety Impact:   MITIGATED — ESP32 Level 1 fail-safe still operates.
Detection:       Platform health ping every 60s. Alert if unreachable >2 min.
Fallback:        ESP32 local automation. Notifications NOT sent.
Recovery:        HA auto-restart (systemd/Docker). If HW failure: replace + restore from backup.
                 Recovery: <5 min (SW), <2 hours (HW replacement).
Resident Impact: Leak still stopped. No notification. Acceptable for HA outage (rare).
```

#### F3: ESP32 Controller Failure

```
Impact:          All sensors and actuators on that controller offline.
Safety Impact:   HIGH — loss of leak protection for that apartment.
Detection:       Watchdog timer auto-reboot. MQTT LWT. Platform health check.
Fallback:        Watchdog reboot for SW hangs. If HW dead: manual replacement.
Recovery:        SW hang: <30s (watchdog). HW dead: <1 hr (replace with pre-configured spare).
Resident Impact: Unprotected during outage. Alert sent if HA + internet working.
```

#### F4: Sensor Failure

```
Impact:          That zone no longer monitored.
Safety Impact:   MEDIUM — partial loss of coverage. Other zones still protected.
Detection:       Sensor "stuck" detection (no state change in N days). Manual test.
Fallback:        Other sensors continue monitoring. Critical zones: redundant sensors (Phase 2).
Recovery:        Replace sensor. <30 min. No reconfiguration needed (same GPIO pin).
Resident Impact: Partial loss of protection. Annual health check catches degradation.
```

#### F5: Valve Failure

```
Impact:          Cannot automatically shut off water.
Safety Impact:   HIGH — automated shutoff unavailable.
Detection:       Monthly cycle test (Phase 2). Current sensing (Phase 3). Annual health check.
Fallback:        Manual override (every electric valve has a handle). Secondary valve (Phase 2).
Recovery:        Replace valve. 1-2 hours (plumber visit).
Resident Impact: No automatic shutoff. Manual shutoff still possible. Alert sent.
```

#### F6: Power Outage

```
Impact:          ESP32 off. Valve de-energized. HA server off (unless UPS).
Safety Impact:   MITIGATED — Valve is NORMALLY OPEN. Water flows. Safe default.
Detection:       MQTT LWT (if network still up).
Fallback:        Valve: OPEN (safe default). No protection during outage. UPS for controller (Phase 3).
Recovery:        Auto-recovery on power restore: <30 seconds.
Resident Impact: No protection during outage. Water continues flowing. System auto-recovers.
```

#### F7: MQTT Broker Failure

```
Impact:          ESP32 cannot report state to HA. HA cannot send commands.
Safety Impact:   MITIGATED — Level 1 (ESP32 local automation) still operates.
Detection:       ESP32 detects disconnection. HA detects broker unavailable.
Fallback:        ESP32 local operation. Sensor polling and local automations still work.
Recovery:        Mosquitto auto-restart (systemd). <10 seconds.
Resident Impact: Leak still stopped locally. No notification during outage. Auto-recovers.
```

### 12.2 Reliability Summary Matrix

| Failure Mode | Safety Impact | Detection | Fallback | Recovery Time | Resident Impact |
|---|---|---|---|---|---|
| **F1: Internet Down** | None | Ping monitor | Local operation; queue notifications | Auto on restore | No phone alert; leak still stopped |
| **F2: HA Server Down** | Mitigated | Health ping | ESP32 local automation | <5 min SW / <2 hr HW | No notification; leak still stopped |
| **F3: ESP32 Dead** | High | Watchdog + LWT | Watchdog reboot; replace HW | <30s SW / <1 hr HW | Unprotected until replaced |
| **F4: Sensor Failed** | Medium | Stuck detection; manual test | Other sensors still work | <30 min | Partial loss of coverage |
| **F5: Valve Failed** | High | Cycle test; current sense | Manual override | 1-2 hr | Manual shutoff only |
| **F6: Power Outage** | Mitigated | LWT (if network up) | Valve: open (safe default) | <30s | No protection during outage |
| **F7: MQTT Broker Down** | Mitigated | Client disconnect | ESP32 local | <10s | Stale dashboard; leak still stopped |

---

## 13. Architecture Decisions Record (ADR)

### ADR-001: Local-First Automation for Safety-Critical Functions

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | All safety-critical automation (leak → close valve) MUST execute locally without internet dependency. Three independent execution levels: ESP32 local (Level 1), HA local network (Level 2), cloud notification (Level 3). |
| **Rationale** | Internet is not reliable enough for safety. Cloud round-trip adds 200-2,000ms latency and single point of failure. A leak must be stopped in <1 second. |
| **Alternatives** | **(a) Cloud-only:** Rejected — unacceptable latency and reliability. **(b) Cloud-primary with local fallback:** Rejected — adds fallback orchestration complexity. |
| **Consequences** | ESP32 must run local automations. HA server deployed on-premise. Cloud is convenience-only. Higher per-building hardware cost. Accepted trade-off for safety. |

### ADR-002: Home Assistant as Automation Engine

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Use Home Assistant as the automation engine. Do NOT build a custom automation engine. |
| **Rationale** | Custom engine would require: 2,000+ integrations, state machine, rule engine, UI framework, community — years of work. HA provides all of this, is battle-tested (1M+ installs), and open-source. Estimated savings: 60-80% engineering effort. |
| **Alternatives** | **(a) Custom engine:** Rejected — massive effort, 2-3 years to HA parity. **(b) OpenHAB:** Rejected — smaller community, fewer integrations. **(c) Node-RED:** Rejected — not a full platform, complements HA but doesn't replace it. |
| **Consequences** | Dependence on HA roadmap. HA single-home by design — we build multi-tenancy on top. SQLite → PostgreSQL migration for scale. |

### ADR-003: ESPHome Over Custom Firmware

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Use ESPHome for ESP32 firmware. Do NOT write custom C/C++ firmware for standard use cases. |
| **Rationale** | ESPHome provides: 200+ components, no-code YAML, HA auto-discovery, OTA, MQTT, massive community. Custom firmware reimplements all of this — months of work for no value. ESPHome is production-proven on millions of devices. |
| **Alternatives** | **(a) Custom C++ (Arduino/ESP-IDF):** Rejected — massive effort, higher bug risk. Reserved for TinyML (Phase 3+). **(b) Tasmota:** Rejected — weaker HA integration. **(c) MicroPython:** Rejected — higher resource usage, smaller ecosystem. |
| **Consequences** | Device behavior in YAML — version-controlled, auditable. OTA built-in. Custom firmware reserved for edge AI. |

### ADR-004: MQTT as Primary Device Protocol

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Use MQTT (Mosquitto broker) as primary communication between ESP32 and HA. |
| **Rationale** | OASIS standard, lightweight (2-byte header), reliable (QoS 1), decoupled (pub/sub), battle-tested, native HA support. HTTP too heavy for microcontrollers. |
| **Alternatives** | **(a) HTTP/REST:** Rejected — 10× overhead, request/response doesn't fit sensor push. **(b) ESPHome API only:** Rejected — HA-specific, no non-HA consumers. **(c) AMQP:** Rejected — too heavy for ESP32. |
| **Consequences** | Mosquitto broker is required infrastructure. Topic namespace design is critical. MQTT TLS for cloud-connected deployments. |

### ADR-005: One HA Instance Per Building

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Deploy one HA instance per building. Do NOT deploy one per apartment. |
| **Rationale** | Per-apartment: 24× hardware cost, 24× management overhead, prevents cross-apartment features. One per building is cost-efficient, manageable, and enables building-wide intelligence. |
| **Alternatives** | **(a) One HA per apartment:** Rejected — cost + management overhead. **(b) One HA for all buildings:** Rejected — single point of failure, latency, data residency, HA scalability limits. |
| **Consequences** | Building-level server required. HA is single point of failure for building (mitigated: ESP32 Level 1). Apartment isolation is logical — requires rigorous enforcement. |

### ADR-006: Wired Sensors Over Wireless for Critical Functions

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Leak sensors MUST be wired directly to ESP32 via GPIO. No wireless sensors for safety-critical detection in MVP. |
| **Rationale** | Wired: deterministic latency, no battery, no pairing, no RF interference, lower cost (€1.50 vs. €15-35). A wireless leak sensor failing due to dead battery or mesh partition is unacceptable. |
| **Alternatives** | **(a) Zigbee leak sensors:** Rejected for MVP safety path. Acceptable for non-critical sensors (Phase 2+). **(b) Wi-Fi leak sensors:** Rejected — power consumption, client density issues. |
| **Consequences** | Requires running signal wire during construction/renovation. Adds installation labor. Accepted trade-off for reliability. |

### ADR-007: Telegram for MVP Notifications

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Use Telegram Bot API as primary notification channel for MVP. |
| **Rationale** | Free, instant, cross-platform, rich formatting, well-documented API, high penetration in Serbia/Balkans. HA has mature Telegram integration. Custom push notifications require mobile app — months of work for no MVP value. |
| **Alternatives** | **(a) Custom app:** Rejected — 6+ months, Phase 3. **(b) Email only:** Rejected — too slow for emergencies. **(c) SMS:** Rejected — cost, latency, complexity. **(d) Signal/WhatsApp:** Rejected — API restrictions for automated messaging. |
| **Consequences** | Resident must have Telegram. Dependency on Telegram infrastructure — acceptable for MVP. Email/SMS fallback in Phase 2. Native app in Phase 3. |

### ADR-008: 3D-Printed Enclosures for MVP

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Use 3D-printed PETG enclosures for MVP (up to 100 units). |
| **Rationale** | Zero tooling cost (vs. €5,000-15,000 for injection mold). Design iteration in hours. Suitable for pilot volumes. PETG is strong, temperature-resistant, IP40-capable. |
| **Alternatives** | **(a) Off-the-shelf:** Rejected — don't fit our layout, unprofessional look. **(b) Injection molding from day one:** Rejected — too expensive for unproven design. **(c) Sheet metal:** Rejected — higher cost for small volumes. |
| **Consequences** | Per-unit cost €8-12 vs. €2-4 at scale. Acceptable for MVP. Rapid iteration based on field feedback. |

### ADR-009: Separate IoT VLAN for Edge Devices

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | ESP32 controllers MUST be on dedicated IoT VLAN, isolated from resident devices and internet. |
| **Rationale** | Security (compromised ESP32 can't reach resident devices), reliability (IoT traffic doesn't compete with streaming), and principle of least privilege (ESP32 has no legitimate internet need). |
| **Alternatives** | **(a) Flat network:** Rejected — security risk, traffic competition. **(b) Cloud-connected ESP32:** Rejected — violates Local First principle. |
| **Consequences** | Requires managed switch with VLAN support. +€100-200 to building network cost. Documented in installation guide. Optional for single-apartment (Model A). |

### ADR-010: Graceful Degradation Over Perfect Uptime

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | Design for graceful degradation — components fail individually, system continues at reduced capability. Safety function is the last thing to fail. |
| **Rationale** | In a distributed system, some component is always failing. Designing for perfect uptime is unrealistic and leads to brittle, catastrophic-failure systems. |
| **Alternatives** | **(a) Full redundancy:** Rejected — 2-3× hardware cost, overengineered for residential. **(b) Fail-stop:** Rejected — unacceptable for safety. |
| **Consequences** | Every component needs defined failure mode, fallback, and recovery (see Section 12). Monitoring must detect degraded states. Users understand progressive feature degradation. |

### ADR-011: Configuration as Code — Git as Source of Truth

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | All system configuration stored as version-controlled text files in git. Running system is a deployment of configuration — not the source of truth. |
| **Rationale** | Audit trail, rollback capability, reproducibility, review process, disaster recovery. Manual click-ops doesn't scale beyond 5 apartments. |
| **Alternatives** | **(a) DB-only click-ops:** Rejected — cannot audit, rollback, or reproduce. **(b) UI with auto-versioning:** Rejected as primary — UI must write to git underneath. |
| **Consequences** | Every config change is a git commit. Platform UI writes to git, not directly to HA. CI/CD pipeline: git → validate → deploy. |

### ADR-012: AI as Sensor Input, Not Actuator Controller

| Field | Value |
|---|---|
| **Status** | Accepted |
| **Decision** | AI output MUST be treated as sensor input to automation engine — NEVER as direct actuator controller. HA is the sole authority for all actuator commands. |
| **Rationale** | AI models are probabilistic — they can be wrong. Safety actions must be deterministic and independently verifiable. AI enhances intelligence; it does not replace deterministic safety logic. |
| **Alternatives** | **(a) AI direct control:** Rejected — unsafe. **(b) AI analytics only:** Rejected — too conservative. AI should provide actionable inputs with appropriate thresholds. |
| **Consequences** | AI output = sensor entities in HA. Automation rules decide what to do with AI output. AI recommends but never commands. Safety preserved while enabling increasingly sophisticated AI. |

---

## 14. Future Architecture Evolution

### 14.1 Architecture Evolution Roadmap

```
STAGE 1: SMART PROTECTION (Year 1 — MVP)
  • 7-layer architecture with MVP scope at each layer
  • Wi-Fi + MQTT communication
  • Rule-based automation (no AI)
  • One building, one HA instance, manual management
  • Wired sensors only
  • Telegram notifications
  • 3D-printed enclosures
  KEY VALIDATIONS: Local-first works. ESPHome+HA is stable. MQTT handles scale. Wired sensors reliable.

STAGE 2: SMART COMFORT (Year 2)
  • Add: Temperature, humidity, energy sensors
  • Add: Zigbee2MQTT for wireless sensor compatibility
  • Platform layer: multi-building aggregation
  • AI Phase 1: statistical anomaly detection
  • PostgreSQL migration for analytics
  • CI/CD for configuration management
  • Email notification fallback

STAGE 3: BUILDING OPTIMIZATION (Year 3)
  • ESP32-C6 with Thread + Matter support
  • AI Phase 2: ML models (anomaly detection, prediction)
  • Native mobile app (iOS/Android)
  • Voice assistant integration
  • Custom PCB (cost reduction at scale)
  • Multi-region platform deployment
  • Certified partner network

STAGE 4: AUTONOMOUS AI BUILDING (Year 4-5)
  • Federated learning across buildings
  • Edge AI: TinyML on ESP32
  • LLM-based natural language building queries
  • Autonomous building optimization (RL-based)
  • Cross-building anomaly detection and benchmarking
  • Marketplace for third-party integrations
  • 200+ buildings, regional platform instances
```

### 14.2 Technology Evolution — Key Transitions

| Technology | MVP (Year 1) | Stage 2 (Year 2) | Stage 3 (Year 3) | Stage 4 (Year 4-5) |
|---|---|---|---|---|
| **Edge Controller** | ESP32 DevKit | ESP32 + Zigbee coordinator | ESP32-C6 (Thread/Matter) + custom PCB | ESP32-C6 + Edge AI accelerator |
| **Wireless Protocol** | Wi-Fi only | Wi-Fi + Zigbee (Z2M) | Wi-Fi + Thread + Matter | Multi-protocol mesh |
| **Database** | SQLite (HA default) | PostgreSQL + TimescaleDB | Distributed time-series | Multi-region data mesh |
| **AI** | None (rules only) | Statistical + basic ML | ML (LSTM, XGBoost) + LLM | Federated learning + RL |
| **Enclosure** | 3D-printed PETG | 3D-printed (batch) | Injection-molded + custom PCB | Modular DIN-rail system |
| **Deployment** | Manual per building | CI/CD config + Ansible | Kubernetes (HA containers) | Full GitOps + auto-scaling |
| **User Interface** | HA Lovelace + Telegram | + Platform dashboard | + Native mobile app | + Voice + LLM interface |
| **Partner Model** | None (founder-only) | Electrician partners | Certified partner network | Self-service partner platform |

---

## 15. Verification Checklist

| # | Requirement | Status |
|---|---|---|
| 1 | **Architecture Overview defined** — 7-layer model with responsibilities | ✅ Section 1 |
| 2 | **Architecture Principles defined** — 7 principles with rules and MVP impact | ✅ Section 2 |
| 3 | **Five-Layer Architecture detailed** — Physical, Edge, Automation, Platform, AI | ✅ Section 3 |
| 4 | **Hardware Architecture described** — topology, signal chain, scaling stages | ✅ Section 4 |
| 5 | **IoT Communication Architecture analyzed** — MQTT, ESPHome API, Matter, Wi-Fi, Thread, Zigbee | ✅ Section 5 |
| 6 | **Home Assistant Role defined** — what HA is, what HA is not, what we add | ✅ Section 6 |
| 7 | **Platform Architecture detailed** — org model, service architecture, API, multi-tenant isolation | ✅ Section 7 |
| 8 | **AI Architecture defined** — pipeline, MVP vs. future, deployment, integration pattern | ✅ Section 8 |
| 9 | **Deployment Architecture included** — 3 models with comparison | ✅ Section 9 |
| 10 | **Security Architecture included** — 4 domains, threat model, principles | ✅ Section 10 |
| 11 | **Scalability Model included** — 4 dimensions, 6 stages | ✅ Section 11 |
| 12 | **Reliability Design included** — 7 failure scenarios with detection/fallback/recovery matrix | ✅ Section 12 |
| 13 | **Architecture Decisions Record created** — 12 ADRs | ✅ Section 13 |
| 14 | **Future Architecture Evolution included** — 4 stages, technology transitions | ✅ Section 14 |
| 15 | **No code written** | ✅ |
| 16 | **No specific ESP32 model selection** | ✅ |
| 17 | **No PCB design** | ✅ |
| 18 | **No Docker configuration** | ✅ |
| 19 | **No database schema design** | ✅ |
| 20 | **No API specification (endpoint list only)** | ✅ |

---

## Appendices

### A. Document Governance

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **TASK_ID** | SMART_HOME_DOC_006 |
| **Date** | 2026-07-28 |
| **Author** | Product Team |
| **Status** | Draft — Technical Architecture |
| **Classification** | Internal / Technical |
| **Next Document** | SMART_HOME_DOC_007 — Hardware Prototype Specification |

### B. ADR Index

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Local-first automation for safety-critical functions | Accepted |
| ADR-002 | Home Assistant as automation engine (not custom-built) | Accepted |
| ADR-003 | ESPHome over custom firmware | Accepted |
| ADR-004 | MQTT as primary device protocol | Accepted |
| ADR-005 | One HA instance per building (not per apartment) | Accepted |
| ADR-006 | Wired sensors over wireless for critical functions | Accepted |
| ADR-007 | Telegram for MVP notifications | Accepted |
| ADR-008 | 3D-printed enclosures for MVP | Accepted |
| ADR-009 | Separate IoT VLAN for edge devices | Accepted |
| ADR-010 | Graceful degradation over perfect uptime | Accepted |
| ADR-011 | Configuration as code — git as source of truth | Accepted |
| ADR-012 | AI as sensor input, not actuator controller | Accepted |

### C. Document Traceability

| Architecture Section | Derives From |
|---|---|
| Local First principle | PRD NFR-R5 — local operation guarantee |
| MQTT as primary protocol | PRD FR-002 through FR-004 — sensor → valve path |
| HA per building decision | PRD FR-010 — multi-apartment isolation |
| Wired sensor decision | PRD NFR-R2 — 100% detection rate |
| AI as sensor input | PRD Architecture Overview — AI integration pattern |
| Telegram notifications | PRD FR-005 — notification delivery |
| IoT VLAN requirement | PRD NFR-S3 — network segmentation |
| 3D-printed enclosures | PRD MVP Scope — Hardware |

### D. References

- Product Vision: [01_Product_Vision/product_vision.md](../01_Product_Vision/product_vision.md)
- Market Analysis: [02_Business_Analysis/market_analysis.md](../02_Business_Analysis/market_analysis.md)
- Competitor Analysis: [03_Competitor_Analysis/competitor_analysis.md](../03_Competitor_Analysis/competitor_analysis.md)
- Business Plan: [08_Business_Plan/business_plan.md](../08_Business_Plan/business_plan.md)
- Product Requirements: [05_MVP_Definition/prd.md](../05_MVP_Definition/prd.md)
- Home Assistant Architecture: https://developers.home-assistant.io/docs/architecture/
- ESPHome: https://esphome.io/
- MQTT Specification: https://mqtt.org/
- Matter Specification: https://csa-iot.org/all-solutions/matter/

---

*This document defines HOW the AI Smart Home Automation Platform is architected — the layers, principles, protocols, decisions, and evolution path. It is the technical foundation upon which all subsequent implementation documents are built.*

*With this document, the first complete cycle is closed:*

```
WHY:   ✅ DOC_001 — Product Vision
       ✅ DOC_002 — Market Analysis
       ✅ DOC_003 — Competitor Analysis
       ✅ DOC_004 — Business Plan

WHAT:  ✅ DOC_005 — Product Requirements Document (PRD)

HOW:   ✅ DOC_006 — System Architecture Document
```

*Next document: SMART_HOME_DOC_007 — Hardware Prototype Specification.*
