**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Draft — Implementation Specification
**Classification:** Internal — Technical
**TASK_ID:** SMART_HOME_DOC_008

---

# ESPHome Implementation Specification

### SMART_HOME_DOC_008

**Scope:** ESP32 Hardware → ESPHome Firmware → MQTT Communication → Home Assistant → Automation Runtime

---

## Table of Contents

1. [Introduction & Document Positioning](#1-introduction--document-positioning)
2. [ESPHome Platform Overview](#2-esphome-platform-overview)
3. [Firmware Strategy](#3-firmware-strategy)
   - 3.1 [Design Principles](#31-design-principles)
   - 3.2 [Firmware Architecture Layers](#32-firmware-architecture-layers)
   - 3.3 [Component Selection Matrix](#33-component-selection-matrix)
   - 3.4 [Firmware Build Pipeline](#34-firmware-build-pipeline)
4. [YAML Configuration Architecture](#4-yaml-configuration-architecture)
   - 4.1 [Configuration Hierarchy](#41-configuration-hierarchy)
   - 4.2 [Base Device Template](#42-base-device-template)
   - 4.3 [Common Package Structure](#43-common-package-structure)
   - 4.4 [Device-Specific Overrides](#44-device-specific-overrides)
   - 4.5 [Secret Management](#45-secret-management)
5. [MQTT Communication Model](#5-mqtt-communication-model)
   - 5.1 [Topic Architecture](#51-topic-architecture)
   - 5.2 [QoS and Retention Policies](#52-qos-and-retention-policies)
   - 5.3 [Payload Formats](#53-payload-formats)
   - 5.4 [Discovery Protocol](#54-discovery-protocol)
6. [Device Lifecycle Management](#6-device-lifecycle-management)
   - 6.1 [Lifecycle States](#61-lifecycle-states)
   - 6.2 [State Transition Diagram](#62-state-transition-diagram)
   - 6.3 [Provisioning Workflow](#63-provisioning-workflow)
   - 6.4 [Decommissioning Procedure](#64-decommissioning-procedure)
7. [OTA Update Mechanism](#7-ota-update-mechanism)
   - 7.1 [Update Architecture](#71-update-architecture)
   - 7.2 [Update Lifecycle](#72-update-lifecycle)
   - 7.3 [Rollback Strategy](#73-rollback-strategy)
   - 7.4 [Update Policy per Device Class](#74-update-policy-per-device-class)
8. [Diagnostics & Monitoring](#8-diagnostics--monitoring)
   - 8.1 [Health Metrics](#81-health-metrics)
   - 8.2 [Diagnostic Sensors](#82-diagnostic-sensors)
   - 8.3 [Logging Strategy](#83-logging-strategy)
   - 8.4 [Alerting Rules](#84-alerting-rules)
9. [Recovery & Fault Tolerance](#9-recovery--fault-tolerance)
   - 9.1 [Failure Classification](#91-failure-classification)
   - 9.2 [Watchdog Architecture](#92-watchdog-architecture)
   - 9.3 [Graceful Degradation](#93-graceful-degradation)
   - 9.4 [Fail-Safe Hierarchy Integration](#94-fail-safe-hierarchy-integration)
10. [Security Architecture — Device Layer](#10-security-architecture--device-layer)
    - 10.1 [Threat Surface](#101-threat-surface)
    - 10.2 [API Encryption & Authentication](#102-api-encryption--authentication)
    - 10.3 [Network Segmentation Enforcement](#103-network-segmentation-enforcement)
11. [Home Assistant Integration](#11-home-assistant-integration)
    - 11.1 [Auto-Discovery Flow](#111-auto-discovery-flow)
    - 11.2 [Entity Mapping](#112-entity-mapping)
    - 11.3 [Dashboard & Card Templates](#113-dashboard--card-templates)
12. [Device Configuration Examples](#12-device-configuration-examples)
    - 12.1 [WaterGuard V2 — Leak Controller](#121-waterguard-v2--leak-controller)
    - 12.2 [Climate Sense — Environmental Monitor](#122-climate-sense--environmental-monitor)
    - 12.3 [Power Guard — Energy Monitor](#123-power-guard--energy-monitor)
13. [Verification Checklist](#13-verification-checklist)
14. [Appendices](#appendices)
    - [Appendix A: Document Governance](#appendix-a-document-governance)
    - [Appendix B: ESPHome Component Reference](#appendix-b-esphome-component-reference)
    - [Appendix C: MQTT Topic Reference Card](#appendix-c-mqtt-topic-reference-card)
    - [Appendix D: Provisioning Script Specification](#appendix-d-provisioning-script-specification)

---

## 1. Introduction & Document Positioning

### 1.1 Purpose

This document defines the **ESPHome implementation architecture** for the AI Smart Home Automation Platform. It sits at the boundary between hardware engineering and software platform, specifying how ESP32-based devices are configured, deployed, operated, and maintained throughout their lifecycle.

### 1.2 Document Chain Position

```
WHY:   DOC_001 — Product Vision / DOC_002 — Market Analysis
       DOC_003 — Competitor Analysis / DOC_004 — Business Plan

WHAT:  DOC_005 — Product Requirements Document (PRD)

HOW:   DOC_006 — System Architecture Document
       DOC_007 — Hardware Prototype Specification
  →    DOC_008 — ESPHome Implementation Specification  ← YOU ARE HERE
       DOC_009 — TBD (Automation & AI Runtime)
```

This document assumes the reader is familiar with:
- **DOC_006** — system-level MQTT topology, IoT VLAN design, fail-safe hierarchy, security domains
- **DOC_007** — ESP32 DevKit pin assignments, sensor/actuator electrical interfaces, enclosure design, BOM

### 1.3 What This Document Is

- An **architectural specification** for firmware configuration, not production firmware source code
- A **contract** between hardware engineering and software/platform teams
- A **reference** for device provisioning, OTA strategy, and diagnostics design
- A **template library** from which concrete device YAML configurations are derived

### 1.4 What This Document Is Not

- Production-ready YAML files (those live in the firmware repository)
- A step-by-step ESPHome tutorial
- A replacement for the [ESPHome official documentation](https://esphome.io)
- Platform-level MQTT broker or Home Assistant configuration (covered in DOC_006)

---

## 2. ESPHome Platform Overview

### 2.1 Why ESPHome

ESPHome is selected as the **exclusive firmware framework** for all platform edge devices. Rationale:

| Factor | Justification |
|---|---|
| **Native HA Integration** | Zero-glue auto-discovery via MQTT; entities appear in Home Assistant without manual YAML |
| **Declarative Configuration** | YAML-based; device behavior is version-controlled, reviewable, and reproducible |
| **OTA Native** | Built-in OTA update mechanism over Wi-Fi; no custom bootloader required |
| **Mature Ecosystem** | 200+ platform components; active community; commercial backing (Nabu Casa) |
| **Security Model** | API encryption, secret management, network isolation primitives |
| **Operational Simplicity** | Single binary per device; no OS to patch; no container runtime |
| **Fail-Safe Compatibility** | On-device automations survive network/HA outages (Level 1 fail-safe) |

### 2.2 Platform Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESPHome Platform Role                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────┐           │
│  │ ESP32    │    │   ESPHome    │    │    MQTT      │           │
│  │ Hardware ├───►│   Firmware   ├───►│   Broker     ├──────┐    │
│  │ (DOC_007)│    │ (THIS DOC)   │    │ (DOC_006)    │      │    │
│  └──────────┘    └──────┬───────┘    └──────────────┘      │    │
│                         │                                    │    │
│                         │ Native API                         │    │
│                         ▼                                    ▼    │
│                  ┌──────────────┐    ┌──────────────┐           │
│                  │  Home        │    │ Automation   │           │
│                  │  Assistant   │◄───│ Runtime      │           │
│                  │  (DOC_006)   │    │ (DOC_009)    │           │
│                  └──────────────┘    └──────────────┘           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Version Policy

| Component | Version | Upgrade Cadence |
|---|---|---|
| **ESPHome** | 2025.12.x (stable track) | Quarterly evaluation; critical CVE patches within 48 hours |
| **ESP32 Framework** | arduino (recommended) | Tied to ESPHome release; manual override only for hardware bugs |
| **MQTT Client** | Built-in (ESPHome native) | Upgraded with ESPHome |
| **Dashboard** | ESPHome Dashboard (optional) | Developer tooling only; not deployed in production |

**Key Decision:** All production devices run the **same ESPHome minor version**. Mixed-version fleets are prohibited without explicit architecture review. This constraint eliminates interop bugs at the cost of coupling all devices to a single upgrade cycle.

---

## 3. Firmware Strategy

### 3.1 Design Principles

| # | Principle | Description |
|---|---|---|
| **P1** | **Declarative Over Imperative** | Device behavior defined in YAML, not C++. No custom C++ components unless ESPHome native components are provably insufficient. |
| **P2** | **Local Autonomy** | Every device MUST operate its safety-critical functions without network connectivity. Network is for coordination, not control. |
| **P3** | **Fail-Safe by Default** | Devices default to safe state on any fault: valves close, relays open, alerts fire. |
| **P4** | **Observable** | Every device exposes health telemetry: RSSI, uptime, free heap, last OTA status, sensor health. |
| **P5** | **Reproducible** | Device configuration is built from version-controlled YAML. No device is configured via interactive dashboard in production. |
| **P6** | **Minimal Attack Surface** | Disable unused ESPHome components. No debug interfaces in production firmware. API encryption enabled by default. |
| **P7** | **Single Binary** | One firmware binary per device class. No runtime plugin loading. No interpreted scripts on-device. |

### 3.2 Firmware Architecture Layers

```
┌──────────────────────────────────────────────────────────┐
│                  ESPHome Firmware Stack                    │
├──────────────────────────────────────────────────────────┤
│                                                            │
│  ┌────────────────────────────────────────────────────┐  │
│  │              APPLICATION LAYER                      │  │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────────┐  │  │
│  │  │ On-Device│ │  Sensor  │ │ Diagnostic Sensors │  │  │
│  │  │Automation│ │  Filters │ │ (WiFi, Heap, etc.) │  │  │
│  │  └──────────┘ └──────────┘ └────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                         │                                  │
│  ┌────────────────────────────────────────────────────┐  │
│  │              COMMUNICATION LAYER                    │  │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────────┐  │  │
│  │  │   MQTT   │ │ Native   │ │   Web Server        │  │  │
│  │  │  Client  │ │   API    │ │  (Diagnostics only) │  │  │
│  │  └──────────┘ └──────────┘ └────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                         │                                  │
│  ┌────────────────────────────────────────────────────┐  │
│  │              HARDWARE ABSTRACTION LAYER             │  │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────────┐  │  │
│  │  │  GPIO    │ │    I²C   │ │   ADC / UART / PWM  │  │  │
│  │  │  (Pins)  │ │  (Bus)   │ │   (Peripherals)     │  │  │
│  │  └──────────┘ └──────────┘ └────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                         │                                  │
│  ┌────────────────────────────────────────────────────┐  │
│  │              PLATFORM LAYER                         │  │
│  │  ┌──────────┐ ┌──────────┐ ┌────────────────────┐  │  │
│  │  │ FreeRTOS │ │  Wi-Fi   │ │   OTA / Watchdog    │  │  │
│  │  │  Tasks   │ │  Stack   │ │   / Bootloader      │  │  │
│  │  └──────────┘ └──────────┘ └────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                                                            │
└──────────────────────────────────────────────────────────┘
```

### 3.3 Component Selection Matrix

For each platform component, we select the ESPHome native component. Custom components are evaluated only when no native equivalent exists.

| Functional Domain | ESPHome Native Component | Custom Needed? | Notes |
|---|---|---|---|
| **Wi-Fi** | `wifi` | No | Static IP via DHCP reservation on router |
| **MQTT** | `mqtt` | No | TLS optional (IoT VLAN is isolated) |
| **OTA** | `ota` | No | Password-protected |
| **GPIO Binary Sensor** | `gpio.binary_sensor` | No | Water leak, door contact, button |
| **GPIO Switch/Relay** | `gpio.switch` | No | Valve control, pump relay |
| **ADC Sensor** | `adc` | No | Analog water level, voltage monitor |
| **I²C Bus** | `i2c` | No | BME280, BH1750, INA219 |
| **1-Wire** | `dallas` | No | DS18B20 temperature sensors |
| **UART** | `uart` | No | PZEM-004T energy meter, MH-Z19 CO₂ |
| **Pulse Counter** | `pulse_counter` | No | Water flow meter |
| **On-Device Automation** | `script` / `interval` / `on_...` | No | Level 1 fail-safe logic |
| **Web Server** | `web_server` | No | Local diagnostics page (dev/staging only) |
| **Deep Sleep** | `deep_sleep` | No | Battery-powered sensors |
| **Status LED** | `status_led` | No | Visual device state indicator |
| **Restart Switch** | `restart` | No | Safe reboot via MQTT or physical button |

**Custom Component Gate:** A custom C++ component MAY be developed only when ALL of the following are true:
1. No ESPHome native component exists for the peripheral
2. The peripheral is on the approved hardware BOM (DOC_007)
3. A written rationale is approved in the Architecture Review
4. The custom component passes the platform security review

### 3.4 Firmware Build Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                     Firmware Build Pipeline                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐   │
│  │  Common  │    │  Device  │    │  Device  │    │  Device  │   │
│  │ Packages ├───►│ Template ├───►│ YAML  ───►│ Binary   │   │
│  │  (YAML)  │    │  (YAML)  │    │ Compiled │    │  (.bin)  │   │
│  └──────────┘    └──────────┘    └──────────┘    └────┬─────┘   │
│                                                       │          │
│  ┌────────────────────────────────────────────────────┘          │
│  │                                                                │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐                │
│  │  │  Version │    │   CI/CD  │    │   OTA    │                │
│  │  │  Tagged  ├───►│  Build   ├───►│ Manifest │                │
│  │  │  (Git)   │    │  & Test  │    │ Published│                │
│  │  └──────────┘    └──────────┘    └──────────┘                │
│  │                                                                │
│  └────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Repository Structure (conceptual):                                │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ firmware/                                                    │ │
│  │   common/          # Shared YAML packages                    │ │
│  │     base.yaml      #   Wi-Fi, MQTT, OTA, API, logger         │ │
│  │     diagnostics.yaml  #   Heap, RSSI, uptime, watchdog       │ │
│  │     security.yaml  #   API encryption, secrets include       │ │
│  │   devices/         # Per-device-class configurations         │ │
│  │     water-guard/                                             │ │
│  │       water-guard-v2.yaml   # Leak controller                │ │
│  │     climate-sense/                                           │ │
│  │       climate-sense-v1.yaml # Environmental monitor          │ │
│  │     power-guard/                                              │ │
│  │       power-guard-v1.yaml    # Energy monitor                │ │
│  │   secrets.yaml.example     # Template for secrets            │ │
│  │   provisioning/            # Provisioning tooling            │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Build triggers:**
- **Git tag** matching `firmware/*` → build all device classes, publish OTA manifest
- **PR to `firmware/**` → build changed device classes only, run config validation
- **Manual trigger** → build specific device class (for development)

---

## 4. YAML Configuration Architecture

### 4.1 Configuration Hierarchy

ESPHome configurations use a **package-based inheritance model** via `!include` and `packages`. This avoids copy-paste drift across the device fleet.

```
┌─────────────────────────────────────────────────────────────────┐
│                  Configuration Inheritance Model                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│                        ┌─────────────────┐                       │
│                        │   secrets.yaml  │                       │
│                        │ (out of git —   │                       │
│                        │  per-install)   │                       │
│                        └────────┬────────┘                       │
│                                 │ !include                        │
│              ┌──────────────────┼──────────────────┐             │
│              │                  │                  │             │
│     ┌────────┴────────┐ ┌──────┴──────┐ ┌────────┴────────┐    │
│     │  common/        │ │ common/     │ │ common/         │    │
│     │  base.yaml      │ │ diagnostics │ │ security.yaml   │    │
│     │  Wi-Fi + MQTT   │ │ .yaml       │ │ API + secrets   │    │
│     │  + OTA + logger │ │ Health      │ │                 │    │
│     └────────┬────────┘ └──────┬──────┘ └────────┬────────┘    │
│              │                 │                  │              │
│              └─────────────────┼──────────────────┘              │
│                                │ packages:                       │
│                     ┌──────────┴──────────┐                      │
│                     │  Device Template    │                      │
│                     │  (per device class) │                      │
│                     └──────────┬──────────┘                      │
│                                │ substitutions:                  │
│                     ┌──────────┴──────────┐                      │
│                     │  Instance Config    │                      │
│                     │  (per physical      │                      │
│                     │   device deployed)  │                      │
│                     └─────────────────────┘                      │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Four tiers of configuration:**

| Tier | Scope | What It Contains | Versioning |
|---|---|---|---|
| **Tier 1: Common Packages** | All devices | Wi-Fi credentials, MQTT broker, OTA password, logger config, diagnostic sensors, API encryption | Git versioned |
| **Tier 2: Device Templates** | Per device class | Pin assignments, sensor/actuator definitions, on-device automations, device-class-specific filters | Git versioned |
| **Tier 3: Instance Configs** | Per physical device | `substitutions:` block — device name, location, unique ID, calibration offsets | Git versioned |
| **Tier 4: Secrets** | Per installation | Wi-Fi password, MQTT credentials, OTA password, API encryption key | **Never** in git |

### 4.2 Base Device Template

```yaml
# common/base.yaml
# Applied to ALL platform devices.

# --- Substitutions expected from instance config ---
substitutions:
  device_name: "unknown"
  device_location: "unknown"
  device_room: "unknown"
  friendly_name: "Unknown Device"
  mqtt_topic_prefix: "smarthome"

# --- Platform ---
esp32:
  board: esp32dev
  framework:
    type: arduino

# --- Wi-Fi ---
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  domain: .iot.local
  fast_connect: true
  reboot_timeout: 5min
  ap:
    ssid: "${device_name} Fallback"
    password: !secret fallback_ap_password
    ap_timeout: 3min

# --- MQTT ---
mqtt:
  broker: !secret mqtt_broker
  port: !secret mqtt_port
  username: !secret mqtt_username
  password: !secret mqtt_password
  topic_prefix: ${mqtt_topic_prefix}/${device_name}
  discovery: true
  discovery_prefix: homeassistant
  birth_message:
    topic: ${mqtt_topic_prefix}/${device_name}/status
    payload: "online"
  will_message:
    topic: ${mqtt_topic_prefix}/${device_name}/status
    payload: "offline"
  keepalive: 30s
  reboot_timeout: 5min

# --- OTA ---
ota:
  - platform: esphome
    password: !secret ota_password
  - platform: http_request
    id: ota_http

# --- API ---
api:
  encryption:
    key: !secret api_encryption_key

# --- Logger ---
logger:
  level: INFO
  baud_rate: 0  # Disable UART logging in production
  logs:
    mqtt.component: WARN
    wifi.component: WARN
    sensor: WARN
    switch: WARN

# --- Web Server (development builds only) ---
# web_server: disabled by default; enabled per-instance for dev

# --- Default restart switch ---
switch:
  - platform: restart
    name: "${friendly_name} Restart"
    id: restart_switch
```

### 4.3 Common Package Structure

```
common/
├── base.yaml              # Wi-Fi, MQTT, OTA, API, logger (as above)
├── diagnostics.yaml       # Standard diagnostic sensors applied to every device
├── security.yaml          # API encryption, web_server disabled by default
├── i2c_bus.yaml           # Standard I²C configuration (shared bus pins)
├── onewire_bus.yaml       # Standard 1-Wire pin configuration
├── status_led.yaml        # Standard status LED on GPIO2 (ESP32 built-in or external)
└── fail_safe_common.yaml  # Common fail-safe patterns
```

**Diagnostics package:**

```yaml
# common/diagnostics.yaml
# Applied to ALL platform devices.

sensor:
  # --- Wi-Fi diagnostics ---
  - platform: wifi_signal
    name: "${friendly_name} WiFi RSSI"
    id: wifi_rssi
    update_interval: 60s
    entity_category: "diagnostic"
    filters:
      - throttle: 300s

  # --- System health ---
  - platform: uptime
    name: "${friendly_name} Uptime"
    id: device_uptime
    update_interval: 60s
    entity_category: "diagnostic"

  - platform: internal_temperature
    name: "${friendly_name} ESP32 Temp"
    id: esp32_temp
    entity_category: "diagnostic"

  # --- Memory ---
  - platform: template
    name: "${friendly_name} Free Heap"
    id: free_heap
    entity_category: "diagnostic"
    unit_of_measurement: "bytes"
    lambda: "return heap_caps_get_free_size(MALLOC_CAP_8BIT);"
    update_interval: 120s

  # --- OTA status ---
  - platform: template
    name: "${friendly_name} OTA Status"
    id: ota_status
    entity_category: "diagnostic"
    lambda: |-
      return 0;  // Placeholder — set by OTA scripts
    update_interval: never

text_sensor:
  # --- ESPHome version ---
  - platform: version
    name: "${friendly_name} ESPHome Version"
    entity_category: "diagnostic"

  # --- MAC / IP ---
  - platform: wifi_info
    ip_address:
      name: "${friendly_name} IP Address"
      entity_category: "diagnostic"
    mac_address:
      name: "${friendly_name} MAC"
      entity_category: "diagnostic"
```

### 4.4 Device-Specific Overrides

Each device class inherits from common packages and adds its specific configuration:

```yaml
# devices/water-guard/water-guard-v2.yaml
# WaterGuard V2 — Leak Detection & Automatic Valve Controller

substitutions:
  device_name: "water-guard-v2"
  friendly_name: "WaterGuard V2"

packages:
  common.base:              !include ../../common/base.yaml
  common.diagnostics:       !include ../../common/diagnostics.yaml
  common.security:          !include ../../common/security.yaml
  common.status_led:        !include ../../common/status_led.yaml
  common.fail_safe_common:  !include ../../common/fail_safe_common.yaml

# --- Device-specific configuration follows ---
# (See Section 12 for complete device examples)
```

### 4.5 Secret Management

All credentials are stored in `secrets.yaml` at the root of the firmware repository. This file is **never committed to git**.

```yaml
# secrets.yaml.example — TEMPLATE ONLY
# Copy to secrets.yaml and fill in per-installation values.

# Wi-Fi
wifi_ssid: "IoT_Network"
wifi_password: "CHANGE_ME"
fallback_ap_password: "CHANGE_ME"

# MQTT Broker
mqtt_broker: "10.0.10.2"       # IoT VLAN broker IP
mqtt_port: "1883"
mqtt_username: "esphome"
mqtt_password: "CHANGE_ME"

# OTA
ota_password: "CHANGE_ME"

# API Encryption
api_encryption_key: "CHANGE_ME_GENERATE_VIA_esphome_generate_key"

# Device-specific secrets (if any)
# water_guard_calibration_offset: "0.0"
```

**Key generation:** API encryption keys are generated via `esphome generate-key` and stored in `secrets.yaml`. Each installation has its own key namespace.

---

## 5. MQTT Communication Model

### 5.1 Topic Architecture

```
MQTT Topic Namespace: smarthome/<device_id>/...

┌─────────────────────────────────────────────────────────────────┐
│                     MQTT Topic Architecture                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  smarthome/                                                       │
│  ├── <device_id>/                                                 │
│  │   ├── status              ← Birth/Will (online/offline)        │
│  │   ├── sensor/<sensor_id>/state    ← Sensor readings            │
│  │   ├── switch/<switch_id>/state    ← Actuator state             │
│  │   ├── switch/<switch_id>/command  ← Actuator commands          │
│  │   ├── button/<button_id>/state    ← Button events              │
│  │   ├── number/<number_id>/state    ← Numeric values             │
│  │   ├── select/<select_id>/state    ← Enum values                │
│  │   ├── diagnostics/...            ← Diagnostic telemetry        │
│  │   ├── ota/status                  ← OTA progress               │
│  │   └── debug/log                   ← Debug log stream           │
│  │                                                               │
│  ├── homeassistant/status           ← HA online/offline           │
│  │                                                               │
│  └── homeassistant/                  ← HA auto-discovery          │
│      ├── binary_sensor/<device_id>/<sensor_id>/config             │
│      ├── sensor/<device_id>/<sensor_id>/config                    │
│      ├── switch/<device_id>/<switch_id>/config                    │
│      └── ...                                                      │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Device ID convention:** `<device_class>-<instance_number>` (e.g., `water-guard-v2-01`, `climate-sense-v1-03`).

### 5.2 QoS and Retention Policies

| Topic Pattern | QoS | Retain | Rationale |
|---|---|---|---|
| `.../status` | 1 | Yes | LWT; subscribers must know current state on connect |
| `.../sensor/.../state` | 0 | No | High-frequency telemetry; latest-value-only consumers use HA |
| `.../switch/.../state` | 1 | Yes | Actuator state MUST be durable across broker restart |
| `.../switch/.../command` | 1 | No | Commands are ephemeral; re-delivery after disconnect is harmful |
| `.../diagnostics/...` | 0 | No | Diagnostics are periodic snapshots; retention wastes disk |
| `.../ota/status` | 1 | No | OTA progress is an event stream |
| `homeassistant/.../config` | 1 | Yes | Discovery payloads MUST survive broker restart |

**QoS rationale summary:**
- **QoS 0 (at most once):** Sensor data where occasional loss is tolerable (RSSI, temperature)
- **QoS 1 (at least once):** State changes, commands, discovery — must be delivered
- **QoS 2 (exactly once):** Not used. MQTT broker (Mosquitto) handles deduplication at QoS 1 adequately for this scale.

### 5.3 Payload Formats

All MQTT payloads follow these conventions:

| Data Type | Format | Example |
|---|---|---|
| **Boolean state** | `"ON"` / `"OFF"` | `"ON"` |
| **Numeric state** | String-encoded float, 2 decimal places | `"23.45"` |
| **JSON telemetry** | JSON object, minified | `{"rssi":-52,"heap":184320,"uptime":86400}` |
| **Status** | `"online"` / `"offline"` | `"online"` |
| **OTA status** | JSON object | `{"progress":87,"stage":"downloading"}` |
| **Discovery config** | JSON object per HA MQTT Discovery spec | `{"name":"Temp","state_topic":"...","unit":"°C"}` |

**JSON telemetry envelope (batch diagnostics):**

```json
{
  "ts": 1751569200,
  "device": "water-guard-v2-01",
  "fw": "2025.12.4",
  "rssi": -52,
  "uptime": 86400,
  "heap_free": 184320,
  "heap_frag": 12,
  "wifi_reconnects": 0,
  "mqtt_reconnects": 1,
  "loop_time_avg_us": 1450,
  "sensor_errors": {
    "leak_sensor_1": 0,
    "leak_sensor_2": 0
  }
}
```

### 5.4 Discovery Protocol

ESPHome uses **Home Assistant MQTT Discovery** natively. The flow:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MQTT Discovery Sequence                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ESPHome Device                    MQTT Broker       Home Assistant│
│  ─────────────                     ───────────       ──────────────│
│       │                                │                    │     │
│       │  CONNECT + birth_message       │                    │     │
│       │  ("online")                    │                    │     │
│       │ ──────────────────────────────►│                    │     │
│       │                                │                    │     │
│       │  PUBLISH discovery/config      │                    │     │
│       │  (per entity)                  │                    │     │
│       │ ──────────────────────────────►│  SUBSCRIBE         │     │
│       │                                │  homeassistant/#   │     │
│       │                                │ ──────────────────►│     │
│       │                                │                    │     │
│       │                                │  Entity appears    │     │
│       │                                │  in HA UI          │     │
│       │                                │                    │     │
│       │  PUBLISH sensor/.../state      │                    │     │
│       │  (initial reading)             │                    │     │
│       │ ──────────────────────────────►│  State update      │     │
│       │                                │ ──────────────────►│     │
│                                                                   │
│  DISCONNECT (clean or dirty):                                     │
│       │                                │                    │     │
│       │  will_message ("offline")      │                    │     │
│       │  (broker publishes on          │  Entity goes       │     │
│       │   our behalf)                  │  "unavailable"     │     │
│       │                                │ ──────────────────►│     │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Discovery payload lifetime:** Discovery configs are published with `retain: true`. Home Assistant caches them. On device decommissioning, the discovery topics MUST be explicitly cleared (see Section 6.4).

---

## 6. Device Lifecycle Management

### 6.1 Lifecycle States

A device in the platform exists in exactly one of the following states:

| State | Description | MQTT Status | Automation Impact |
|---|---|---|---|
| **FACTORY** | Fresh ESP32; no firmware flashed; blank flash | N/A | N/A |
| **PROVISIONED** | Firmware flashed; Wi-Fi and MQTT configured; device identity assigned | `offline` (not yet connected) | N/A |
| **ONLINE** | Connected to MQTT; publishing telemetry; responding to commands | `online` | Full participation in automations |
| **DEGRADED** | Online but with reduced capability (sensor failure, peripheral error) | `online` + diagnostic warnings | Automations aware of degraded sensors; fallback behavior engaged |
| **MAINTENANCE** | Online but excluded from automations (firmware update in progress, testing) | `online` + maintenance flag | Excluded from all automations |
| **OFFLINE** | Not connected to MQTT; last will has fired | `offline` | Automations use `offline` as trigger for escalation |
| **DECOMMISSIONED** | Permanently removed from platform; discovery configs purged | N/A (no connection) | Removed from all automation configurations |

### 6.2 State Transition Diagram

```
                        ┌──────────┐
                        │  FACTORY │
                        └────┬─────┘
                             │ Flash firmware + assign identity
                             ▼
                      ┌──────────────┐
                      │ PROVISIONED   │
                      └──────┬───────┘
                             │ Power on + Wi-Fi connect + MQTT connect
                             ▼
             ┌───────────────────────────────┐
             │           ONLINE              │
             └──┬──────────┬──────────┬─────┘
                │          │          │
   sensor error │   maint. │   network│
                │   mode   │   loss   │
                ▼          ▼          ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ DEGRADED │ │MAINTENANCE│ │ OFFLINE  │
        └────┬─────┘ └────┬─────┘ └────┬─────┘
             │ sensor      │ maint.     │ reconnect
             │ restored    │ exit       │
             ▼             ▼            ▼
        ┌───────────────────────────────┐
        │           ONLINE              │
        └───────────────────────────────┘

        Any state except FACTORY ──────► DECOMMISSIONED
          (explicit decommission command)
```

### 6.3 Provisioning Workflow

The provisioning workflow is designed for **technician-led setup** at the installation site.

```
┌─────────────────────────────────────────────────────────────────┐
│                     Provisioning Workflow                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  STEP 1: Physical Installation                                    │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ • Device mounted in DIN enclosure (per DOC_007)            │  │
│  │ • Power applied; ESP32 boots into factory state            │  │
│  │ • Status LED: fast blink (FACTORY)                         │  │
│  │ • Fallback AP active: "water-guard-v2-01 Fallback"         │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                      │
│                           ▼                                      │
│  STEP 2: Initial Connection                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ • Technician connects to fallback AP from provisioning     │  │
│  │   tablet/laptop                                            │  │
│  │ • Captive portal or direct connection to 192.168.4.1       │  │
│  │ • Enters: Wi-Fi SSID + password for IoT VLAN               │  │
│  │ • Device connects to IoT network; fallback AP closes       │  │
│  │ • Status LED: slow blink (PROVISIONED — waiting for MQTT)  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                      │
│                           ▼                                      │
│  STEP 3: MQTT Registration                                        │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ • Device connects to MQTT broker with provisioned creds    │  │
│  │ • Publishes birth_message: {"state":"provisioned",         │  │
│  │     "device":"water-guard-v2-01","fw":"2025.12.4",         │  │
│  │     "mac":"AA:BB:CC:DD:EE:01"}                             │  │
│  │ • Publishes discovery configs for all entities              │  │
│  │ • Status LED: solid (ONLINE)                               │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                      │
│                           ▼                                      │
│  STEP 4: Home Assistant Registration                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ • HA discovers device + entities via MQTT discovery        │  │
│  │ • Device appears in HA "Devices" panel                     │  │
│  │ • Technician assigns Area (room) in HA                     │  │
│  │ • Technician verifies sensor readings via HA UI            │  │
│  │ • Technician triggers test automation (valve cycle, etc.)  │  │
│  │ • Device transitions to ONLINE                             │  │
│  │ • Birth message updated: {"state":"online"}                │  │
│  └───────────────────────────────────────────────────────────┘  │
│                           │                                      │
│                           ▼                                      │
│  STEP 5: Acceptance                                               │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ • All test cases from DOC_007 Section 17 executed          │  │
│  │ • Acceptance checklist signed (digital or paper)           │  │
│  │ • Device registered in platform inventory DB                │  │
│  │ • Provisioning complete                                     │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  Provisioning Script CLI (see Appendix D):                        │
│  $ provision --device-class water-guard-v2 \                     │
│              --instance 01 \                                      │
│              --location "Apt 12 — Utility Closet" \              │
│              --wifi-ssid "IoT_Network" \                          │
│              --wifi-password "..." \                              │
│              --mqtt-broker "10.0.10.2"                            │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 6.4 Decommissioning Procedure

When a device is permanently removed from the platform:

| Step | Action | Responsibility |
|---|---|---|
| 1 | Set device to MAINTENANCE mode in HA | Technician |
| 2 | Verify no automations reference device | Platform admin |
| 3 | Send `DECOMMISSION` command via MQTT: `smarthome/<device_id>/command` payload `{"action":"decommission"}` | Provisioning tool |
| 4 | Device publishes empty retained message to all discovery topics → clears HA entities | ESPHome device |
| 5 | Device publishes `offline` to status topic (final will) | ESPHome device |
| 6 | Device erases Wi-Fi credentials, reboots into FACTORY state | ESPHome device |
| 7 | Remove device from platform inventory | Platform admin |
| 8 | Physically disconnect and remove hardware | Technician |

**Decommission MQTT sequence (automated within device):**

```
PUBLISH homeassistant/binary_sensor/<device_id>/.../config  (empty, retained)
PUBLISH homeassistant/sensor/<device_id>/.../config         (empty, retained)
PUBLISH homeassistant/switch/<device_id>/.../config          (empty, retained)
... (all entities)
PUBLISH smarthome/<device_id>/status  "offline" (retained)
DISCONNECT
```

---

## 7. OTA Update Mechanism

### 7.1 Update Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                       OTA Update Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     │
│  │  CI/CD       │     │  OTA         │     │  ESP32       │     │
│  │  Pipeline    │────►│  Manifest    │────►│  Device      │     │
│  │  (Git Tag)   │     │  Server      │     │  Fleet       │     │
│  └──────────────┘     └──────┬───────┘     └──────────────┘     │
│                              │                                    │
│                    ┌─────────┴─────────┐                         │
│                    │                   │                          │
│               ┌────┴────┐       ┌─────┴────┐                     │
│               │  HTTP   │       │   MQTT   │                     │
│               │  Server │       │  Channel │                     │
│               │ (primary)│      │ (trigger)│                     │
│               └─────────┘       └──────────┘                     │
│                                                                   │
│  Update flow:                                                     │
│  1. CI publishes new .bin to OTA HTTP server                      │
│  2. CI updates OTA manifest (JSON) with version + URL + SHA256    │
│  3. HA automation (or manual) sends MQTT trigger to devices       │
│  4. Device fetches manifest, verifies SHA256, downloads .bin      │
│  5. Device verifies .bin against manifest SHA256                  │
│  6. Device reboots into new firmware                              │
│  7. Device reports new version via birth_message                  │
│  8. On boot failure: device auto-rolls-back to previous firmware  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Update Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                       OTA Update Sequence                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  STAGE: IDLE                                                      │
│  │  Device: ONLINE, current_version = "2025.12.4"                │
│  │  MQTT: ota/status = {"state":"idle","current":"2025.12.4"}   │
│  ▼                                                                │
│  STAGE: NOTIFIED                                                   │
│  │  MQTT trigger received: smarthome/+/ota/trigger               │
│  │  payload: {"version":"2025.12.5","manifest_url":"http://..."} │
│  │  Device enters MAINTENANCE mode                                │
│  │  MQTT: ota/status = {"state":"fetching_manifest"}             │
│  ▼                                                                │
│  STAGE: DOWNLOADING                                                │
│  │  Device fetches manifest, validates schema                     │
│  │  Device downloads .bin via HTTP (range-request capable)        │
│  │  MQTT: ota/status = {"state":"downloading","progress":45}     │
│  │  LED: double-blink                                             │
│  ▼                                                                │
│  STAGE: VERIFYING                                                  │
│  │  SHA256 checksum verified against manifest                     │
│  │  Partition table validated                                     │
│  │  MQTT: ota/status = {"state":"verifying"}                     │
│  ▼                                                                │
│  STAGE: INSTALLING                                                 │
│  │  Firmware written to inactive OTA partition                    │
│  │  Boot flag set                                                 │
│  │  MQTT: ota/status = {"state":"installing"}                    │
│  ▼                                                                │
│  STAGE: REBOOTING                                                  │
│  │  Device saves state, flushes MQTT, reboots                    │
│  │  Bootloader loads new partition                                │
│  │  MQTT: (device offline briefly)                               │
│  ▼                                                                │
│  STAGE: VERIFY_BOOT                                                │
│  │  Device boots, connects Wi-Fi, connects MQTT                   │
│  │  Birth message: {"state":"online","fw":"2025.12.5"}           │
│  │  Device self-tests: all configured sensors respond             │
│  │  MQTT: ota/status = {"state":"success","new":"2025.12.5"}    │
│  │  Device exits MAINTENANCE → ONLINE (if self-test passes)      │
│  │  LED: solid                                                   │
│  │                                                                │
│  │  ON SELF-TEST FAILURE:                                        │
│  │  Device rolls back to previous partition                       │
│  │  Birth message: {"state":"online","fw":"2025.12.4",            │
│  │                  "ota_error":"self_test_failed"}              │
│  │  MQTT: ota/status = {"state":"rolled_back",                   │
│  │                       "error":"self_test_failed",              │
│  │                       "current":"2025.12.4"}                  │
│  ▼                                                                │
│  STAGE: IDLE (completed)                                          │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 7.3 Rollback Strategy

ESP32 OTA uses a dual-partition scheme. The bootloader tracks which partition to load. Our strategy:

| Scenario | Behavior | Trigger |
|---|---|---|
| **SHA256 mismatch on download** | Abort; stay on current firmware | Pre-install verification |
| **Boot failure (watchdog reset loop)** | Bootloader auto-switches to previous partition after N failed boots | Hardware-level (ESP32 bootloader) |
| **Post-boot self-test failure** | Device explicitly sets boot flag to previous partition and reboots | Application-level (`ota_http` component + script) |
| **Wi-Fi connect failure after OTA** | Fallback AP activates; technician can manually rollback via web UI | Application-level |
| **Three consecutive OTA failures** | Device locks OTA; requires physical USB reflash | Policy (enforced by OTA server, not device) |

**Boot validation script (runs on every boot):**

```yaml
# Part of common/diagnostics.yaml — runs on every boot
esphome:
  on_boot:
    priority: -100  # Late boot — after Wi-Fi and MQTT are up
    then:
      - delay: 30s
      - lambda: |-
          // Check that all configured sensors return valid readings
          // If any critical sensor is dead → rollback
      - if:
          condition:
            lambda: "return id(boot_healthy) == false;"
          then:
            - logger.log: "Boot self-test FAILED — rolling back"
            - switch.turn_on: rollback_trigger
```

### 7.4 Update Policy per Device Class

| Device Class | Update Window | Approval Required | Rollback Threshold |
|---|---|---|---|
| **Safety-critical** (WaterGuard) | Business hours only (Mon–Fri 9:00–17:00) | Yes (two-person approval) | Immediate on any sensor failure |
| **Comfort** (Climate Sense) | Any time | No (automated) | 3 attempts, then lock |
| **Monitoring** (Power Guard) | Any time | No (automated) | 3 attempts, then lock |
| **Actuator** (Relay Controller) | Business hours only | Yes (one-person approval) | Immediate on relay test failure |

**OTA manifest format (published by CI/CD to HTTP server):**

```json
{
  "device_class": "water-guard-v2",
  "version": "2025.12.5",
  "release_date": "2026-01-15",
  "changelog": "Fix: ADC sampling interval for leak sensors; Add: heap fragmentation metric",
  "binary": {
    "url": "http://ota.iot.local/firmware/water-guard-v2/2025.12.5/water-guard-v2.bin",
    "sha256": "a1b2c3d4e5f6...",
    "size_bytes": 1048576
  },
  "min_previous_version": "2025.12.0",
  "requires_physical_access": false,
  "critical_security_update": false
}
```

---

## 8. Diagnostics & Monitoring

### 8.1 Health Metrics

Every device publishes the following telemetry as a JSON payload to `smarthome/<device_id>/diagnostics` at a configurable interval (default: 300 seconds).

| Metric | Source | Normal Range | Warning Threshold | Critical Threshold |
|---|---|---|---|---|
| **Wi-Fi RSSI** (dBm) | `wifi_signal` sensor | −30 to −67 | −68 to −79 | −80 or below |
| **Free Heap** (bytes) | `heap_caps_get_free_size(MALLOC_CAP_8BIT)` | >100,000 | 50,000–100,000 | <50,000 |
| **Heap Fragmentation** (%) | Calculated | <30% | 30–50% | >50% |
| **Uptime** (seconds) | `uptime` sensor | Any | <300 (reboot loop) | <60 (crash loop) |
| **Wi-Fi Reconnects** (count) | Custom counter | 0 | 1–5/day | >5/day |
| **MQTT Reconnects** (count) | Custom counter | 0 | 1–10/day | >10/day |
| **Main Loop Duration** (µs avg) | ESPHome internal | <5,000 | 5,000–20,000 | >20,000 |
| **ESP32 Temperature** (°C) | Internal sensor | 30–60 | 60–75 | >75 |
| **Sensor Error Rate** (%) | Per-sensor error counter | 0% | 1–5% | >5% |
| **OTA Partition** | ESP32 partition table | Any | N/A | N/A (informational) |

### 8.2 Diagnostic Sensors

In addition to the common diagnostics package (Section 4.3), each device class adds class-specific diagnostic sensors:

```yaml
# Example: WaterGuard-specific diagnostics
sensor:
  - platform: template
    name: "${friendly_name} ADC Noise Floor"
    id: adc_noise_floor
    entity_category: "diagnostic"
    unit_of_measurement: "mV"
    # Sampled with no sensor connected — detects electrical noise issues
    update_interval: 3600s

  - platform: template
    name: "${friendly_name} Valve Cycle Count"
    id: valve_cycle_count
    entity_category: "diagnostic"
    # Lifetime counter for predictive maintenance
    # Trigger maintenance alert at 100,000 cycles

binary_sensor:
  - platform: template
    name: "${friendly_name} Sensor Health"
    id: sensor_health
    entity_category: "diagnostic"
    device_class: problem
    # True = all sensors operational
    # False = one or more sensors returning invalid readings
```

### 8.3 Logging Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│                      Logging Architecture                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ESP32 Device                        Log Destination              │
│  ────────────                        ───────────────              │
│                                                                   │
│  ┌──────────────┐                                                │
│  │  ESPHome     │── DEBUG ────►  UART0 (dev only, baud_rate=0   │
│  │  Logger      │                in production)                  │
│  │  Component   │                                                │
│  │              │── INFO ─────►  MQTT smarthome/<id>/debug/log   │
│  │              │                (throttled: 1 msg/sec max)       │
│  │              │                                                │
│  │              │── WARN/ERROR ► MQTT smarthome/<id>/debug/log   │
│  │              │                (immediate, not throttled)       │
│  │              │                                                │
│  │              │── CRITICAL ──► MQTT smarthome/<id>/debug/log   │
│  │              │                + HA persistent notification     │
│  └──────────────┘                                                │
│                                                                   │
│  Log format (JSON Lines via MQTT):                                │
│  {"ts":1751569200,"lvl":"WARN","cmp":"sensor","msg":"ADC read    │
│   timeout on leak_sensor_1","val":-1,"retry":3}                   │
│                                                                   │
│  Log retention:                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ • MQTT broker: no log retention (pass-through only)       │   │
│  │ • HA: log entries as HA events (retention: 7 days)        │   │
│  │ • Long-term: log subscriber on platform server writes to   │  │
│  │   time-series DB (retention: 90 days for diagnostics,      │  │
│  │   365 days for errors)                                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 8.4 Alerting Rules

Alerting is implemented in Home Assistant, not on-device. The device provides raw telemetry; HA interprets it.

| Alert ID | Condition | Severity | Automation Action |
|---|---|---|---|
| **DEV_WIFI_LOW** | RSSI < −80 dBm for 5+ minutes | WARNING | Notify: "Device {name} has poor Wi-Fi signal" |
| **DEV_WIFI_LOST** | Device offline > 2 minutes | CRITICAL | Notify: "Device {name} is offline"; escalate if safety-critical |
| **DEV_HEAP_LOW** | Free heap < 50,000 bytes | WARNING | Notify: "Device {name} memory low"; schedule restart |
| **DEV_REBOOT_LOOP** | Uptime resets 3+ times in 10 minutes | CRITICAL | Notify: "Device {name} in reboot loop"; dispatch technician |
| **DEV_SENSOR_FAULT** | Sensor error rate > 5% | WARNING | Notify: "Sensor fault on {name}"; device enters DEGRADED |
| **DEV_OTA_FAILED** | OTA status = `rolled_back` | WARNING | Notify: "OTA failed for {name}"; schedule investigation |
| **DEV_TEMP_HIGH** | ESP32 temp > 75°C | WARNING | Notify: "Device {name} overheating"; check enclosure ventilation |
| **DEV_MQTT_FLOOD** | MQTT reconnect > 10/day | WARNING | Notify: "MQTT instability on {name}"; check broker/network |
| **DEV_HEARTBEAT_MISS** | No diagnostic payload for 2× send interval | WARNING | Notify: "Heartbeat missed from {name}" |

---

## 9. Recovery & Fault Tolerance

### 9.1 Failure Classification

| Class | Description | Examples | Recovery Strategy |
|---|---|---|---|
| **F1: Transient** | Resolves without intervention | Wi-Fi interference, momentary sensor glitch | Automatic retry with backoff |
| **F2: Persistent Peripheral** | Specific sensor/actuator failed; rest of device OK | Dead DS18B20, stuck relay | DEGRADED state; affected entities marked unavailable |
| **F3: Network Loss** | Wi-Fi or MQTT disconnected | Router reboot, broker restart | Automatic reconnect with exponential backoff (1s → 2s → 4s → ... → 60s max) |
| **F4: Software Fault** | Firmware bug causing instability | Memory leak, task deadlock | Watchdog reset → reboot → if loop: safe mode (minimal config) |
| **F5: Hardware Failure** | Physical damage; device unrecoverable | Water ingress, PSU failure | Alert → dispatch technician → replace device |
| **F6: Boot Failure** | Device cannot complete boot sequence | Corrupted flash, incompatible OTA | Automatic OTA rollback → if still failing: fallback AP for manual recovery |

### 9.2 Watchdog Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Watchdog Architecture                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    ESP32 Hardware                          │    │
│  │  ┌────────────────┐     ┌──────────────────────────┐     │    │
│  │  │  HW Watchdog   │     │  SW Watchdog              │     │    │
│  │  │  (Timer Group) │     │  (ESPHome Component)      │     │    │
│  │  │                │     │                           │     │    │
│  │  │  Timeout: 60s  │     │  Timeout: 30s             │     │    │
│  │  │  Action: Reset  │     │  Action: Safe Mode Boot   │     │    │
│  │  │  EN: ALWAYS     │     │  EN: Production           │     │    │
│  │  └────────────────┘     └──────────────────────────┘     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                   │
│  HW Watchdog:                                                     │
│  • Hardware-level; cannot be disabled by software fault           │
│  • Fed by IDF task watchdog; if any FreeRTOS task hangs >60s      │
│    → full SoC reset                                               │
│  • Last resort; no graceful shutdown possible                      │
│                                                                   │
│  SW Watchdog (ESPHome):                                           │
│  • Application-level; monitors main loop execution                │
│  • If main loop blocked >30s → safe mode boot                    │
│  • Safe mode: loads only base.yaml; skips device-specific config   │
│  • Device in safe mode: publishes "safe_mode" status;              │
│    technician can OTA fix without physical access                  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

```yaml
# ESPHome SW watchdog configuration
esphome:
  name: ${device_name}
  platform: ESP32
  board: esp32dev

  # Safe mode: if 5 boot attempts within 60s, load minimal config
  on_safe_mode:
    then:
      - logger.log: "SAFE MODE — device-specific config skipped"
      - mqtt.publish:
          topic: ${mqtt_topic_prefix}/${device_name}/status
          payload: "safe_mode"

# HW watchdog: ESP-IDF task watchdog enabled by default
# Timeout: 60s; feeds automatically in main loop iteration
```

### 9.3 Graceful Degradation

When a device enters DEGRADED state, it does NOT simply go offline. Instead:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Graceful Degradation Behavior                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  WaterGuard Example:                                              │
│                                                                   │
│  NORMAL (both leak sensors, valve operational):                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  leak_sensor_1 ✓  leak_sensor_2 ✓  valve ✓               │   │
│  │  Status: ONLINE                                           │   │
│  │  Automation: full leak detection + auto-shutoff           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  DEGRADED (leak_sensor_2 failed):                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  leak_sensor_1 ✓  leak_sensor_2 ✗ (unavailable)  valve ✓ │   │
│  │  Status: DEGRADED                                         │   │
│  │  Automation: single-sensor detection (higher latency)      │  │
│  │  Alert: "WaterGuard V2 sensor 2 fault — reduced coverage"  │  │
│  │  Floor coverage: 50% (only sensor 1 active)                │  │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
│  CRITICAL DEGRADED (both sensors failed):                         │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  leak_sensor_1 ✗  leak_sensor_2 ✗  valve ✓               │   │
│  │  Status: DEGRADED (CRITICAL)                               │   │
│  │  Automation: NO leak detection; valve held OPEN (manual)   │  │
│  │  Alert: "WaterGuard V2 ALL sensors failed — NO PROTECTION" │   │
│  │  Valve: defaults to current position (fail-last)           │   │
│  │  Escalation: CRITICAL notification to property manager     │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**Degradation state MQTT payload:**

```json
{
  "state": "degraded",
  "severity": "warning",
  "failed_components": ["leak_sensor_2"],
  "operational_components": ["leak_sensor_1", "valve"],
  "capability_loss": "50% floor coverage",
  "remaining_protection": true,
  "requires_attention": true
}
```

### 9.4 Fail-Safe Hierarchy Integration

This section maps ESPHome behavior to the three-level fail-safe hierarchy defined in DOC_006:

```
┌─────────────────────────────────────────────────────────────────┐
│              Fail-Safe Hierarchy — ESPHome Role                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  LEVEL 1: ESP32 On-Device (<10ms)                                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Implementation: ESPHome on_... automation triggers         │  │
│  │                                                            │  │
│  │ Example: WaterGuard leak detection                          │  │
│  │   on_press:  # GPIO interrupt → immediate action           │  │
│  │     - switch.turn_on: valve_close_relay                    │  │
│  │     - logger.log: "LEAK DETECTED — valve closing NOW"      │  │
│  │     - mqtt.publish: ...  # Also notify HA (best effort)    │  │
│  │                                                            │  │
│  │ • Does NOT require Wi-Fi, MQTT, or HA to function          │  │
│  │ • Hardwired safety: valve relay is NC (normally closed)    │  │
│  │   — power loss = valve closes                              │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  LEVEL 2: Home Assistant Local (<500ms)                           │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Implementation: HA automation listening to MQTT topics      │  │
│  │                                                            │  │
│  │ Example: Multi-sensor correlation                           │  │
│  │   trigger: mqtt topic smarthome/+/sensor/leak_+/state      │  │
│  │   condition: 2+ devices report leak in same zone           │  │
│  │   action: close main zone valve, notify all devices         │  │
│  │                                                            │  │
│  │ • Requires: MQTT broker on local network                   │  │
│  │ • Latency: MQTT pub → HA event bus → automation → MQTT cmd │  │
│  │ • ~100-500ms end-to-end                                     │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  LEVEL 3: Cloud Notification (2-10s)                              │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Implementation: HA notification → Telegram/email            │  │
│  │                                                            │  │
│  │ • ESPHome has NO direct cloud integration                   │  │
│  │ • All cloud communication flows through HA → platform       │  │
│  │ • Device-to-cloud is explicitly prohibited in architecture  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

**On-device fail-safe automation (YAML pattern):**

```yaml
# Level 1 fail-safe: leaks close the valve immediately, no network required
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO34
      mode: INPUT  # External 10kΩ pull-up per DOC_007; GPIO34 is input-only (no internal pull-up)
    name: "Leak Sensor 1"
    id: leak_sensor_1
    device_class: moisture
    filters:
      - delayed_on: 200ms     # Debounce — avoid false triggers
      - delayed_off: 2000ms   # Hold for 2s before clearing
    on_press:                 # LEVEL 1: Immediate, no network
      - switch.turn_on: valve_close_relay
      - logger.log: "LEVEL1: Leak on sensor 1 — closing valve"
    on_release:
      - logger.log: "Leak sensor 1 dry — manual reset required to reopen valve"

switch:
  - platform: gpio
    pin: GPIO25  # Valve relay per DOC_007 canonical pin map
    name: "Valve Close Relay"
    id: valve_close_relay
    restore_mode: ALWAYS_OFF  # Power-on = valve open (fail-safe: NC valve)
    inverted: true            # Relay is active-LOW; NC valve = relay OFF

# Valve reopen requires explicit MQTT command — never automatic
# This prevents oscillation: leak → close → dry → open → leak → close...
```

---

## 10. Security Architecture — Device Layer

### 10.1 Threat Surface

Extending DOC_006's security architecture to the device level:

| Threat | Vector | Mitigation |
|---|---|---|
| **T1: Physical flash read** | Attacker reads ESP32 flash via UART | Flash encryption (ESP32 eFuse); disable UART in production |
| **T2: Firmware tampering** | Attacker OTA-flashes malicious binary | OTA password; SHA256 verification; signed OTA manifests (future) |
| **T3: MQTT injection** | Attacker publishes to device command topics | IoT VLAN isolation; MQTT ACLs on broker; username/password auth |
| **T4: Wi-Fi deauth / evil twin** | Attacker forces device onto rogue AP | `fast_connect: false` in high-security deployments; certificate pinning (future) |
| **T5: API endpoint abuse** | Attacker calls ESPHome Native API on device | API encryption; VLAN isolation prevents access from user network |
| **T6: Fallback AP exploit** | Attacker connects to fallback AP during provisioning | Fallback AP auto-disables after 3 minutes; strong password; provisioning completed before leaving site |
| **T7: Replay attack** | Attacker replays captured MQTT messages | TLS on MQTT (optional; IoT VLAN isolation is primary defense) |
| **T8: Debug interface exposure** | UART/serial left enabled in production | `baud_rate: 0` in logger config; physical UART pins disabled via eFuse |

### 10.2 API Encryption & Authentication

```yaml
# common/security.yaml
# Applied to ALL platform devices in production

api:
  encryption:
    key: !secret api_encryption_key
  # No reboot_timeout on API — not used in production
  # API only used during development; production uses MQTT exclusively

web_server:
  # DISABLED in production. Enabled only for dev/staging via instance config.
  # When enabled: local network only, password-protected.
  port: 80
  auth:
    username: !secret web_server_username
    password: !secret web_server_password
  local: true  # Never expose via mDNS outside local subnet
```

**Production vs Development configuration switching:**

```yaml
# Instance config controls this via substitutions
substitutions:
  env: "production"  # or "development"

# In device YAML:
web_server:
  # ...
  # Conditionally disabled — ESPHome doesn't support conditional includes,
  # so we maintain separate build targets: prod.yaml vs dev.yaml
```

### 10.3 Network Segmentation Enforcement

The ESPHome device enforces its IoT VLAN placement through configuration, not through network policy alone:

```yaml
wifi:
  ssid: !secret wifi_ssid          # IoT VLAN SSID
  domain: .iot.local               # Only resolves on IoT VLAN
  use_address: ${device_name}.iot.local  # Static DNS on IoT VLAN

  # Device does NOT know user-network SSID.
  # Cross-VLAN communication blocked by router firewall rules (DOC_006).
  # Device can only reach:
  #   - MQTT broker (10.0.10.2)
  #   - OTA server (10.0.10.3)
  #   - NTP server (10.0.10.1)
  #   - DNS server (10.0.10.1)
```

**Network reachability matrix (enforced by router, validated by device config):**

| Destination | Permitted | Reason |
|---|---|---|
| MQTT Broker (IoT VLAN) | Yes | Core communication |
| OTA HTTP Server (IoT VLAN) | Yes | Firmware updates |
| NTP Server (IoT VLAN) | Yes | Time synchronization |
| DNS Server (IoT VLAN) | Yes | Name resolution |
| Home Assistant (Mgmt VLAN) | Yes (via MQTT broker bridging) | Entity state updates |
| User Network (LAN VLAN) | **No** | Isolation boundary |
| Internet | **No** | Explicitly blocked; no cloud dependency |
| Other IoT Devices | **No** | Device-to-device communication prohibited; all coordination via MQTT |

---

## 11. Home Assistant Integration

### 11.1 Auto-Discovery Flow

ESPHome publishes MQTT Discovery configs. Home Assistant discovers them automatically:

```
┌─────────────────────────────────────────────────────────────────┐
│                  Home Assistant Auto-Discovery                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ESPHome publishes:                                               │
│  homeassistant/binary_sensor/water-guard-v2-01/leak_sensor_1/config│
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ {                                                          │  │
│  │   "name": "Leak Sensor 1",                                │  │
│  │   "device_class": "moisture",                             │  │
│  │   "state_topic": "smarthome/water-guard-v2-01/            │  │
│  │                    binary_sensor/leak_sensor_1/state",    │  │
│  │   "payload_on": "ON",                                    │  │
│  │   "payload_off": "OFF",                                  │  │
│  │   "unique_id": "water-guard-v2-01-leak-sensor-1",        │  │
│  │   "device": {                                            │  │
│  │     "identifiers": ["water-guard-v2-01"],                │  │
│  │     "name": "WaterGuard V2",                             │  │
│  │     "model": "WaterGuard V2",                            │  │
│  │     "manufacturer": "AI Smart Home Platform",            │  │
│  │     "sw_version": "2025.12.4",                          │  │
│  │     "hw_version": "2.0",                                │  │
│  │     "suggested_area": "Utility Closet"                   │  │
│  │   }                                                      │  │
│  │ }                                                        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                   │
│  Home Assistant:                                                  │
│  1. Receives discovery config                                     │
│  2. Creates entity: binary_sensor.leak_sensor_1                   │
│  3. Associates with device: water-guard-v2-01                     │
│  4. Places in suggested area (or "Unassigned")                    │
│  5. Entity appears in UI, available for dashboards & automations  │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 11.2 Entity Mapping

| ESPHome Component | HA Platform | HA Entity ID Pattern | Example |
|---|---|---|---|
| `binary_sensor` (GPIO) | `binary_sensor` | `binary_sensor.<name>` | `binary_sensor.leak_sensor_1` |
| `sensor` (ADC, I²C, 1-Wire) | `sensor` | `sensor.<name>` | `sensor.water_level_percent` |
| `switch` (GPIO relay) | `switch` | `switch.<name>` | `switch.valve_close_relay` |
| `text_sensor` (WiFi Info) | `sensor` | `sensor.<name>` | `sensor.water_guard_v2_ip_address` |
| `number` (template) | `number` | `number.<name>` | `number.valve_position` |
| `select` (template) | `select` | `select.<name>` | `select.operating_mode` |
| `button` (restart) | `button` | `button.<name>` | `button.water_guard_v2_restart` |

**Entity naming convention:**
```
<device_class>_<instance>_<sensor_id>
Example: water_guard_v2_01_leak_sensor_1
```

### 11.3 Dashboard & Card Templates

Each device class ships with a recommended Lovelace card configuration for Home Assistant dashboards. These are maintained alongside the firmware YAML in the repository.

**WaterGuard V2 dashboard card:**

```yaml
# dashboards/water-guard-v2/card.yaml
type: custom:auto-entities
card:
  type: entities
  title: WaterGuard V2 — ${location}
  show_header_toggle: false
filter:
  include:
    - entity_id: "binary_sensor.water_guard_v2_*_leak_*"
    - entity_id: "switch.water_guard_v2_*_valve_*"
    - entity_id: "sensor.water_guard_v2_*_rssi"
    - entity_id: "sensor.water_guard_v2_*_uptime"
```

**Dashboard organization principle:** One card per device instance. Cards grouped by Area in HA. Automation status and health indicators visible at a glance.

---

## 12. Device Configuration Examples

This section provides **reference configurations** for the three primary device classes defined in the PRD (DOC_005) and architected in DOC_006 and DOC_007.

### 12.1 WaterGuard V2 — Leak Controller

**Hardware:** ESP32 DevKit, 2× water leak conductivity sensors (GPIO), 1× NC valve relay (GPIO), status LED (GPIO2).

> **Pin assignments are derived from the canonical source:** [SMART_HOME_DOC_007A — Hardware Pin Mapping](../06_Technical_Development/hardware_pin_mapping.md). Any discrepancy → pin mapping document wins.

```yaml
# devices/water-guard/water-guard-v2.yaml
# WaterGuard V2 — Leak Detection & Automatic Valve Controller
# DOC_007 Hardware: ESP32 DevKit + 2x leak sensor + 1x NC valve relay

substitutions:
  device_name: "water-guard-v2"
  friendly_name: "WaterGuard V2"
  mqtt_topic_prefix: "smarthome"

packages:
  common.base:              !include ../../common/base.yaml
  common.diagnostics:       !include ../../common/diagnostics.yaml
  common.security:          !include ../../common/security.yaml
  common.status_led:        !include ../../common/status_led.yaml
  common.fail_safe_common:  !include ../../common/fail_safe_common.yaml

# --- Leak Sensors ---
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO34
      mode: INPUT  # External 10kΩ pull-up per DOC_007; GPIO34 is input-only (no internal pull-up)
    name: "Leak Sensor 1"
    id: leak_sensor_1
    device_class: moisture
    filters:
      - delayed_on: 200ms
      - delayed_off: 2000ms
    on_press:
      then:
        - switch.turn_on: valve_close_relay
        - logger.log: "LEVEL1: Leak detected on sensor 1 — valve closing"
        - text_sensor.template.publish:
            id: last_event
            state: "LEAK_S1 at ${uptime}s"
    on_release:
      then:
        - logger.log: "Leak sensor 1 dry — manual reset required"

  - platform: gpio
    pin:
      number: GPIO35
      mode: INPUT  # External 10kΩ pull-up per DOC_007; GPIO35 is input-only (no internal pull-up)
    name: "Leak Sensor 2"
    id: leak_sensor_2
    device_class: moisture
    filters:
      - delayed_on: 200ms
      - delayed_off: 2000ms
    on_press:
      then:
        - switch.turn_on: valve_close_relay
        - logger.log: "LEVEL1: Leak detected on sensor 2 — valve closing"
        - text_sensor.template.publish:
            id: last_event
            state: "LEAK_S2 at ${uptime}s"
    on_release:
      then:
        - logger.log: "Leak sensor 2 dry — manual reset required"

# --- Valve Relay ---
switch:
  - platform: gpio
    pin: GPIO25  # Valve relay per DOC_007 canonical pin map (GPIO26 = spare)
    name: "Valve Close"
    id: valve_close_relay
    icon: "mdi:valve"
    restore_mode: ALWAYS_OFF
    inverted: true  # Active-LOW: relay OFF = NC valve open (normal operation)

# --- Manual Reset ---
button:
  - platform: template
    name: "Reset Valve (Reopen)"
    id: reset_valve_button
    icon: "mdi:valve-open"
    on_press:
      then:
        - if:
            condition:
              and:
                - binary_sensor.is_off: leak_sensor_1
                - binary_sensor.is_off: leak_sensor_2
            then:
              - switch.turn_off: valve_close_relay
              - logger.log: "Valve manually reopened — all sensors dry"
              - text_sensor.template.publish:
                  id: last_event
                  state: "VALVE_OPEN_MANUAL at ${uptime}s"
            else:
              - logger.log: "Cannot reopen — one or more sensors still wet"

# --- Event Log ---
text_sensor:
  - platform: template
    name: "Last Event"
    id: last_event
    entity_category: "diagnostic"
    update_interval: never
```

### 12.2 Climate Sense — Environmental Monitor

**Hardware:** ESP32 DevKit, BME280 (I²C: temp/humidity/pressure), BH1750 (I²C: light), optional MH-Z19 (UART: CO₂).

```yaml
# devices/climate-sense/climate-sense-v1.yaml
# Climate Sense V1 — Environmental Monitor
# I²C: BME280 + BH1750  |  UART: MH-Z19 (optional)

substitutions:
  device_name: "climate-sense-v1"
  friendly_name: "Climate Sense V1"
  mqtt_topic_prefix: "smarthome"

packages:
  common.base:          !include ../../common/base.yaml
  common.diagnostics:   !include ../../common/diagnostics.yaml
  common.security:      !include ../../common/security.yaml
  common.i2c_bus:       !include ../../common/i2c_bus.yaml

# --- I²C Sensors ---
sensor:
  - platform: bme280
    temperature:
      name: "Temperature"
      id: temp
      filters:
        - offset: 0.0     # Calibration offset from instance config
        - sliding_window_moving_average:
            window_size: 5
            send_every: 1
    humidity:
      name: "Humidity"
      id: humidity
    pressure:
      name: "Pressure"
      id: pressure
    address: 0x76
    update_interval: 60s

  - platform: bh1750
    name: "Illuminance"
    id: illuminance
    address: 0x23
    update_interval: 30s

  # --- Optional CO₂ (MH-Z19 via UART) ---
  # Uncomment if CO₂ sensor is installed (BOM variant)
  # - platform: mhz19
  #   co2:
  #     name: "CO2"
  #     id: co2
  #   temperature:
  #     name: "CO2 Sensor Temperature"
  #     id: co2_temp
  #   update_interval: 60s
  #   automatic_baseline_calibration: true

  # --- Comfort Index (derived) ---
  - platform: template
    name: "Heat Index"
    id: heat_index
    unit_of_measurement: "°C"
    icon: "mdi:thermometer-alert"
    lambda: |-
      // Simplified heat index calculation (Rothfusz)
      float t = id(temp).state;
      float rh = id(humidity).state;
      float hi = -42.379 + 2.04901523 * t + 10.14333127 * rh
                 - 0.22475541 * t * rh - 0.00683783 * t * t
                 - 0.05481717 * rh * rh + 0.00122874 * t * t * rh
                 + 0.00085282 * t * rh * rh - 0.00000199 * t * t * rh * rh;
      if (hi < t) hi = t;  // Heat index cannot be below actual temp
      return hi;
    update_interval: 60s
```

### 12.3 Power Guard — Energy Monitor

**Hardware:** ESP32 DevKit, INA219 (I²C: DC voltage/current), PZEM-004T (UART: AC energy meter, optional).

```yaml
# devices/power-guard/power-guard-v1.yaml
# Power Guard V1 — DC Power Monitor (INA219)
# Variant: PZEM-004T for AC monitoring (optional)

substitutions:
  device_name: "power-guard-v1"
  friendly_name: "Power Guard V1"
  mqtt_topic_prefix: "smarthome"

packages:
  common.base:          !include ../../common/base.yaml
  common.diagnostics:   !include ../../common/diagnostics.yaml
  common.security:      !include ../../common/security.yaml
  common.i2c_bus:       !include ../../common/i2c_bus.yaml

sensor:
  # --- INA219 DC Power Monitor ---
  - platform: ina219
    address: 0x40
    shunt_resistance: 0.1 ohm
    current:
      name: "DC Current"
      id: dc_current
      filters:
        - sliding_window_moving_average:
            window_size: 10
            send_every: 1
    power:
      name: "DC Power"
      id: dc_power
    bus_voltage:
      name: "DC Bus Voltage"
      id: dc_voltage
    shunt_voltage:
      name: "DC Shunt Voltage"
      id: dc_shunt_voltage
    max_voltage: 32.0V
    max_current: 3.2A
    update_interval: 10s

  # --- Energy Accumulator ---
  - platform: total_daily_energy
    name: "Daily Energy"
    id: daily_energy
    power_id: dc_power
    unit_of_measurement: "Wh"
    filters:
      - multiply: 0.001  # Convert to kWh if needed

  # --- Optional: PZEM-004T AC Energy Meter ---
  # Uncomment for AC monitoring variant
  # uart:
  #   rx_pin: GPIO16
  #   tx_pin: GPIO17
  #   baud_rate: 9600
  #
  # sensor:
  #   - platform: pzemac
  #     current:
  #       name: "AC Current"
  #     voltage:
  #       name: "AC Voltage"
  #     power:
  #       name: "AC Power"
  #     energy:
  #       name: "AC Energy"
  #     frequency:
  #       name: "AC Frequency"
  #     power_factor:
  #       name: "AC Power Factor"
  #     update_interval: 30s
```

---

## 13. Verification Checklist

Before any firmware configuration is deployed to a production device, the following checklist MUST be satisfied:

### 13.1 Build & Validation

- [ ] **CHK-001:** `esphome config <device>.yaml` passes without errors
- [ ] **CHK-002:** `esphome compile <device>.yaml` produces a valid .bin
- [ ] **CHK-003:** SHA256 of .bin matches CI build artifact
- [ ] **CHK-004:** All `!secret` references resolve (no unbound secrets)
- [ ] **CHK-005:** All `!include` paths resolve to existing files
- [ ] **CHK-006:** No `logger.baud_rate` set to non-zero (production only)

### 13.2 Security

- [ ] **CHK-007:** API encryption key is set and non-default
- [ ] **CHK-008:** OTA password is set and non-default
- [ ] **CHK-009:** MQTT credentials are set and non-default
- [ ] **CHK-010:** `web_server` is disabled in production config
- [ ] **CHK-011:** Fallback AP password is set and non-default
- [ ] **CHK-012:** Wi-Fi `fast_connect` is appropriate for deployment environment

### 13.3 Communication

- [ ] **CHK-013:** Birth message published on MQTT connect
- [ ] **CHK-014:** Will message configured (device goes offline detectably)
- [ ] **CHK-015:** All sensor `state_topic`s follow naming convention
- [ ] **CHK-016:** All switch `command_topic`s follow naming convention
- [ ] **CHK-017:** MQTT discovery enabled; discovery prefix is `homeassistant`
- [ ] **CHK-018:** QoS levels match Section 5.2 policy per topic type

### 13.4 Safety & Fail-Safe (Safety-Critical Devices)

- [ ] **CHK-019:** Level 1 fail-safe automation defined in YAML (on-device, no network)
- [ ] **CHK-020:** Actuator `restore_mode` appropriate for safety (ALWAYS_OFF for NC valves)
- [ ] **CHK-021:** Physical fail-safe: power loss → safe state (NC relay, spring-return)
- [ ] **CHK-022:** Watchdog enabled (HW watchdog: always; SW watchdog: production)
- [ ] **CHK-023:** Safe mode boot configuration defined

### 13.5 Diagnostics

- [ ] **CHK-024:** `common/diagnostics.yaml` included in device packages
- [ ] **CHK-025:** Wi-Fi RSSI sensor configured
- [ ] **CHK-026:** Uptime sensor configured
- [ ] **CHK-027:** Free heap sensor configured
- [ ] **CHK-028:** ESPHome version text sensor configured
- [ ] **CHK-029:** IP/MAC info sensors configured

### 13.6 Operational

- [ ] **CHK-030:** Device ID unique within installation
- [ ] **CHK-031:** `friendly_name` is human-readable and meaningful
- [ ] **CHK-032:** `device_class` and `icon` set for all sensors (improves HA UI)
- [ ] **CHK-033:** `entity_category: diagnostic` set for diagnostic entities
- [ ] **CHK-034:** `suggested_area` set in discovery config
- [ ] **CHK-035:** OTA HTTP platform configured (for fleet OTA)
- [ ] **CHK-036:** `restart` switch configured for remote reboot capability

---

## 14. Appendices

### Appendix A: Document Governance

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **TASK_ID** | SMART_HOME_DOC_008 |
| **Date** | 2026-07-28 |
| **Author** | Product Team |
| **Status** | Draft — Implementation Specification |
| **Classification** | Internal — Technical |
| **Previous Document** | [SMART_HOME_DOC_007 — Hardware Prototype Specification](../06_Technical_Development/hardware_prototype_specification.md) |
| **Referenced Documents** | DOC_001, DOC_005, DOC_006, DOC_007 |
| **Next Document** | SMART_HOME_DOC_009 — Automation & AI Runtime Specification |

**Revision History:**

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-07-28 | Product Team | Initial draft |

**Approval Status:** Pending Architecture Review

---

### Appendix B: ESPHome Component Reference

This appendix catalogs all ESPHome native components used across the platform, with configuration notes specific to our architecture.

| Component | Type | Platform Config | Critical Notes |
|---|---|---|---|
| `wifi` | Core | `ssid`, `password`, `ap`, `fast_connect`, `reboot_timeout` | Fallback AP auto-disables after 3 minutes |
| `mqtt` | Core | `broker`, `port`, `username`, `password`, `discovery`, `birth_message`, `will_message` | Keepalive 30s; reboot_timeout 5min |
| `ota` | Core | `esphome` + `http_request` platforms | Both enabled: password for local, HTTP for fleet |
| `api` | Core | `encryption.key` | API encryption mandatory in production |
| `logger` | Core | `level: INFO`, `baud_rate: 0` | UART disabled in production |
| `web_server` | Optional | `local: true`, `auth` | Disabled in production |
| `gpio.binary_sensor` | Sensor | `pin`, `filters.delayed_on/off` | Use INPUT_PULLUP (pins with internal pull-up) or INPUT + external pull-up (input-only pins: GPIO34–39); always debounce |
| `gpio.switch` | Actuator | `pin`, `restore_mode`, `inverted` | `restore_mode` must match safety requirements |
| `adc` | Sensor | `pin`, `attenuation`, `filters` | Calibrate per-instance; document noise floor |
| `i2c` | Bus | `sda`, `scl`, `frequency`, `scan` | Scan on boot to detect missing peripherals |
| `dallas` | Bus | `pin` | 4.7kΩ pull-up required (hardware) |
| `uart` | Bus | `tx_pin`, `rx_pin`, `baud_rate` | Only for PZEM-004T, MH-Z19 |
| `bme280` | Sensor | `address`, `update_interval` | I²C 0x76 or 0x77 |
| `bh1750` | Sensor | `address`, `update_interval` | I²C 0x23 or 0x5C |
| `ina219` | Sensor | `address`, `shunt_resistance`, `max_voltage`, `max_current` | Shunt value MUST match hardware |
| `pzemac` | Sensor | UART-based | AC monitoring variant only |
| `mhz19` | Sensor | UART-based | ABC calibration; CO₂ sensor variant only |
| `pulse_counter` | Sensor | `pin`, `rising_edge` / `falling_edge` | Water flow meter variant |
| `total_daily_energy` | Sensor | `power_id` | Energy accumulation for monitoring |
| `template.sensor` | Sensor | `lambda`, `update_interval` | Derived metrics (heat index, health, etc.) |
| `template.switch` | Actuator | `lambda`, `turn_on_action`, `turn_off_action` | Virtual switches for complex actions |
| `template.button` | Actuator | `on_press` | Manual reset, calibration trigger |
| `template.text_sensor` | Sensor | `lambda`, `update_interval` | Event log, status display |
| `script` | Automation | `id`, `mode`, `then` | Complex on-device automations |
| `interval` | Automation | `interval`, `then` | Periodic on-device checks |
| `deep_sleep` | Power | `run_duration`, `sleep_duration` | Battery-powered sensors only |
| `status_led` | Output | `pin` | GPIO2 (ESP32 built-in or external) |
| `restart` | Actuator | — | Switch platform; remote reboot capability |

---

### Appendix C: MQTT Topic Reference Card

**Complete topic namespace for all device classes.**

```
smarthome/                                           # Root namespace
│
├── <device_id>/                                     # Per-device namespace
│   ├── status                                       # online | offline | safe_mode | decommissioned
│   ├── diagnostics                                  # JSON: full health telemetry (5-min interval)
│   ├── ota/status                                   # JSON: OTA progress
│   ├── ota/trigger                                  # JSON: {"version":"...","manifest_url":"..."}
│   ├── command                                      # JSON: {"action":"decommission"|"restart"|...}
│   │
│   ├── binary_sensor/<sensor_id>/state              # ON | OFF
│   ├── sensor/<sensor_id>/state                     # "23.45" (string-encoded float)
│   ├── switch/<switch_id>/state                     # ON | OFF
│   ├── switch/<switch_id>/command                   # ON | OFF
│   ├── button/<button_id>/state                     # Press event
│   ├── number/<number_id>/state                     # Numeric value
│   ├── number/<number_id>/command                   # Set value
│   ├── select/<select_id>/state                     # Selected option
│   ├── select/<select_id>/command                   # Set option
│   ├── text_sensor/<text_sensor_id>/state           # Text value
│   └── debug/log                                    # JSON Lines: log stream (throttled)
│
├── homeassistant/status                             # HA online | offline
│
└── homeassistant/                                   # MQTT Discovery namespace
    ├── binary_sensor/<device_id>/<sensor_id>/config
    ├── sensor/<device_id>/<sensor_id>/config
    ├── switch/<device_id>/<switch_id>/config
    ├── button/<device_id>/<button_id>/config
    ├── number/<device_id>/<number_id>/config
    ├── select/<device_id>/<select_id>/config
    └── text_sensor/<device_id>/<text_sensor_id>/config
```

**Topic wildcard subscriptions used by Home Assistant automations:**

| Wildcard | Purpose |
|---|---|
| `smarthome/+/status` | Fleet online/offline monitoring |
| `smarthome/+/diagnostics` | Fleet health aggregation |
| `smarthome/+/binary_sensor/leak_+/state` | Any leak sensor event |
| `smarthome/+/ota/status` | Fleet OTA progress tracking |

---

### Appendix D: Provisioning Script Specification

The provisioning tool (`provision`) is a CLI utility that automates Steps 1–4 of the provisioning workflow (Section 6.3).

**D.1 CLI Interface**

```
provision --device-class <class> \
          --instance <nn> \
          --location "<description>" \
          --wifi-ssid <ssid> \
          --wifi-password <password> \
          --mqtt-broker <host> \
          [--mqtt-port <port>] \
          [--env production|development] \
          [--dry-run]
```

**D.2 Script Behavior**

1. Validate all inputs (device class exists, instance number not already in use)
2. Generate `substitutions:` block for the instance
3. Generate or assign API encryption key (via `esphome generate-key`)
4. Compile ESPHome YAML → .bin
5. Calculate and store SHA256
6. First-flash: connect via USB and run `esphome upload`
7. Wait for device to appear on MQTT (birth message)
8. Verify all entities appear in Home Assistant
9. Register device in inventory database:
   ```json
   {
     "device_id": "water-guard-v2-01",
     "device_class": "water-guard-v2",
     "mac": "AA:BB:CC:DD:EE:01",
     "location": "Apt 12 — Utility Closet",
     "fw_version": "2025.12.4",
     "provisioned_at": "2026-07-28T14:30:00Z",
     "provisioned_by": "technician_id",
     "status": "online"
   }
   ```
10. Print provisioning summary to technician

**D.3 Dry-Run Mode**

`--dry-run` performs all validation and YAML generation without flashing or connecting. Outputs the generated YAML for manual review. Used during development and for pre-deployment verification.

**D.4 Inventory Database Schema**

```sql
CREATE TABLE devices (
    device_id       TEXT PRIMARY KEY,       -- water-guard-v2-01
    device_class    TEXT NOT NULL,           -- water-guard-v2
    mac_address     TEXT NOT NULL UNIQUE,    -- AA:BB:CC:DD:EE:01
    location        TEXT NOT NULL,           -- Apt 12 — Utility Closet
    fw_version      TEXT NOT NULL,           -- 2025.12.4
    hw_version      TEXT NOT NULL,           -- 2.0
    status          TEXT NOT NULL,           -- online | offline | degraded | decommissioned
    provisioned_at  TIMESTAMP NOT NULL,
    provisioned_by  TEXT,
    last_seen_at    TIMESTAMP,
    last_ota_at     TIMESTAMP,
    metadata        JSONB                    -- calibration offsets, notes
);
```

---

## Document Closure

This document completes the **firmware layer specification** in the platform architecture chain. With DOC_006 (System Architecture), DOC_007 (Hardware Prototype), and DOC_008 (ESPHome Implementation), the **"How" layer** of the platform is now fully specified at the architectural level:

- **DOC_006** defines the system-level architecture: MQTT topology, VLAN design, security domains, deployment models, and 12 Architecture Decision Records.
- **DOC_007** defines the physical hardware: ESP32 DevKit pin assignments, sensor/actuator electrical interfaces, enclosure, installation sequence, and 23 test cases.
- **DOC_008** (this document) defines the firmware bridge: ESPHome YAML architecture, device lifecycle, OTA mechanism, MQTT topic scheme, diagnostics model, and recovery behavior.

Together, these three documents form a complete specification sufficient for:
1. A firmware engineer to implement production ESPHome device configurations
2. A platform engineer to set up the MQTT broker and Home Assistant integration
3. A field technician to provision, diagnose, and decommission devices
4. A QA engineer to verify device behavior against acceptance criteria

**What remains:** The next document in the chain — SMART_HOME_DOC_009 — will address the **Automation & AI Runtime**: Home Assistant automations, the AI recommendation engine, user preference learning, anomaly detection, and the platform-level intelligence layer that sits above the device fleet.

---

*Next document: [SMART_HOME_DOC_009 — Automation & AI Runtime Specification](../09_Project_Management/automation_ai_runtime_specification.md)*
