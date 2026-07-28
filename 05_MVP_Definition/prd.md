# Product Requirements Document (PRD) — AI Smart Home Automation Platform MVP

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Draft — Product Definition
**Classification:** Internal / Product Team
**TASK_ID:** SMART_HOME_DOC_005

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Product Goals](#2-product-goals)
3. [Non-Goals](#3-non-goals)
4. [User Personas](#4-user-personas)
5. [User Journeys](#5-user-journeys)
6. [MVP Scope](#6-mvp-scope)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [MVP Architecture Overview](#9-mvp-architecture-overview)
10. [Acceptance Criteria](#10-acceptance-criteria)
11. [MVP Success Metrics](#11-mvp-success-metrics)
12. [Product Roadmap](#12-product-roadmap)
13. [Backlog Foundation](#13-backlog-foundation)
14. [Verification Checklist](#14-verification-checklist)

---

## 1. Product Overview

### 1.1 Product Identity

| Attribute | Value |
|---|---|
| **Product Name** | AI Smart Home Automation Platform |
| **MVP Codename** | WaterGuard |
| **MVP Version** | v1.0 — Smart Leak Protection System |
| **Product Category** | B2B/B2C IoT Automation Platform — System Integration + AI Automation Layer |
| **Target Release** | Q1 2027 (first commercial installation) |

### 1.2 Elevator Pitch

> We do not sell smart light bulbs. We sell **intelligent building infrastructure** — a unified platform where sensors, edge controllers, and AI agents work together to prevent accidents, reduce operating costs, and keep building owners connected to their properties 24/7.

### 1.3 One-Sentence Description

An open, AI-driven platform that unifies IoT sensors, ESP32 edge controllers, Home Assistant automation, and AI agents into a single intelligent infrastructure layer for apartments, homes, and small commercial buildings.

### 1.4 MVP Concept

The MVP delivers **one complete, end-to-end use case**: intelligent water leak protection.

> **The Promise:** If water appears near your washing machine, boiler, or under the sink — the system detects it within seconds, shuts off the water supply automatically, and notifies you immediately.

This single use case was chosen because it:

| Factor | Rationale |
|---|---|
| **Universally understood problem** | Everyone fears water damage. No education needed. |
| **High perceived value** | €90 in hardware prevents €3,000–15,000 in damage. ROI is immediate and obvious. |
| **Simple to demonstrate** | Pour water on sensor → valve closes → phone buzzes. 10-second demo. |
| **Expands naturally** | Add climate sensors. Add more valves. Add more apartments. Same architecture scales. |
| **Low technical risk** | ESPHome has native `binary_sensor` and `switch` components. No custom firmware required for core functionality. |
| **Recurring revenue path** | "Leak monitoring + AI prediction" = €4.99–14.99/month subscription after install. |

### 1.5 Strategic Goal

Establish the AI Smart Home Automation Platform as the **leading open-platform integrator of AI-powered building automation in Eastern Europe and the Balkans** — starting with a single sensor and scaling to entire buildings.

**MVP Strategic Objectives:**

1. Prove the technology works end-to-end in real apartments (not just lab)
2. Demonstrate clear, quantifiable value to customers (prevented damage, peace of mind)
3. Validate the B2B2C developer channel (one developer pilot with 10–30 units)
4. Generate reference installations, reliability data, and customer testimonials
5. Establish the reusable platform architecture that scales from 1 to 1,000+ apartments

---

## 2. Product Goals

### 2.1 Business Goals

| # | Goal | Measurement | Target |
|---|---|---|---|
| **BG-1** | Achieve first pilot installations | Number of apartments with working system | 20–30 apartments (Year 1) |
| **BG-2** | Prove developer channel value | Developer partnerships signed | 1 pilot developer (5–15 units) |
| **BG-3** | Demonstrate recurring revenue model | Monthly subscription attach rate | >60% of installed apartments |
| **BG-4** | Create reusable platform architecture | New sensor type added without architectural changes | <1 week to integrate a new sensor type |
| **BG-5** | Generate reference data for investors | Months of operational data collected | 6+ months of uptime, event, and reliability data |
| **BG-6** | Achieve first revenue | Paid installations + subscription | €10,000–20,000 (Year 1) |

### 2.2 User Goals

| # | Goal | User | Measurement |
|---|---|---|---|
| **UG-1** | Prevent water damage accidents | Resident | Leak detected and valve closed before damage exceeds 0.5L of water |
| **UG-2** | Receive immediate alerts | Resident | Notification delivered within 5 seconds of leak detection |
| **UG-3** | Reduce insurance/warranty costs | Resident / Developer | Documented leak prevention events for claims reduction |
| **UG-4** | Differentiate apartment offering | Developer | "Smart Apartment" designation in sales materials |
| **UG-5** | Reduce post-sale warranty claims | Developer | 90%+ reduction in water damage warranty claims in equipped apartments |
| **UG-6** | Monitor building health centrally | Building Manager | Single dashboard showing status of all apartments |
| **UG-7** | Deploy systems quickly and reliably | Installer | <3 hours per apartment from arrival to commissioned system |
| **UG-8** | Manage multiple installations efficiently | Platform Admin | Single-pane-of-glass for all apartments, buildings, and devices |

### 2.3 Technical Goals

| # | Goal | Measurement | Target |
|---|---|---|---|
| **TG-1** | Edge-first reliability | System operates without internet | 100% of safety-critical functions work offline |
| **TG-2** | Local automation latency | Sensor event → valve actuation | <500ms (local ESP32 → relay) |
| **TG-3** | System uptime | Percentage of time all components operational | >99.5% (measured monthly) |
| **TG-4** | False positive rate | Incorrect leak detections | <1% of all events |
| **TG-5** | False negative rate | Missed leak events | 0% (safety-critical — must never miss a real leak) |
| **TG-6** | Platform extensibility | Adding a new apartment to the platform | <15 minutes (provisioning + configuration) |

---

## 3. Non-Goals

*This section is critically important. It defines what we explicitly choose NOT to build in the MVP — preventing scope creep, conserving resources, and maintaining focus on the single beachhead use case.*

### 3.1 MVP Does NOT Include

#### ❌ Voice Assistant & Natural Language Control

- No "Hey Google/Alexa/Siri" integration in MVP
- No custom voice interface
- No NLP-based building control ("Computer, close all valves")
- **Why:** Voice is a convenience feature, not a safety feature. The MVP proves the core value proposition (automated protection). Voice adds complexity without adding protection.
- **When:** Phase 3 (Year 2–3) — after core automation is proven.

#### ❌ Custom AI/ML Model Training

- No custom-trained anomaly detection models in MVP
- No federated learning across buildings
- No predictive maintenance algorithms (beyond basic rules)
- **Why:** AI/ML requires training data. The MVP generates that data. We start with deterministic rules (IF leak → close valve) and heuristics. AI models are trained on real data collected during MVP operation.
- **When:** Phase 2+ (Year 2) — after 6+ months of operational data from 30+ apartments.

#### ❌ Proprietary PCB Design

- No custom printed circuit board in MVP
- All electronics use off-the-shelf development boards (ESP32 DevKit) and modules
- **Why:** PCB design adds 3–6 months of development, €5,000–15,000 in tooling, and certification complexity. Off-the-shelf modules are production-capable for pilot scale (up to 100 units).
- **When:** Phase 3 (Year 3) — when volume justifies the investment (>200 units/year).

#### ❌ Mobile Application (Native)

- No iOS/Android app developed from scratch in MVP
- **Why:** Home Assistant's mobile app and responsive dashboard provide sufficient mobile access for MVP. Telegram delivers notifications. A custom mobile app is a major engineering investment that doesn't improve the core protection functionality.
- **When:** Phase 3 (Year 3) — when B2C scale (>500 users) justifies the investment.

#### ❌ Full Building Management System (BMS)

- No Siemens/Honeywell-grade BMS with industrial protocols (BACnet, Modbus)
- No integration with existing commercial building automation
- **Why:** The MVP targets residential apartments. Commercial BMS integration is a different product category with different sales cycles, certification requirements, and complexity.
- **When:** Phase 3+ (Year 3–4) — as we expand into commercial buildings.

#### ❌ Own Sensor Manufacturing

- No designing or manufacturing our own leak sensors, temperature sensors, or actuators
- **Why:** We are a **systems integrator**, not a component manufacturer. Commodity sensors from established manufacturers (Aqara, Shelly, generic ESP32-compatible) are inexpensive, reliable, and certified. Our value is in integration, intelligence, and platform — not in making a cheaper thermistor.
- **Ever:** This is a strategic non-goal. We integrate the best available components; we do not reinvent them.

#### ❌ Smart Lighting Control

- No light bulb, LED strip, or lighting scene control in MVP
- **Why:** Lighting is the most commoditized smart home category. It doesn't prevent damage or save significant money. It dilutes the MVP's focused value proposition.
- **When:** Phase 2 (Year 2) — as an expansion module after leak protection is proven.

#### ❌ Energy Monitoring & Optimization

- No CT clamp energy meters, solar inverter integration, or dynamic load management in MVP
- **Why:** Energy monitoring requires additional hardware (CT clamps, Modbus meters) and calibration. It's a Phase 2 feature that builds on the same platform architecture.
- **When:** Phase 2 (Year 2) — Smart Apartment Plus package.

#### ❌ Security & Access Control

- No door/window sensors, motion detectors, cameras, or smart locks in MVP
- **Why:** Security has different regulatory requirements, liability considerations, and customer expectations. The MVP proves the platform with the simplest, highest-ROI use case (leak protection).
- **When:** Phase 3 (Year 3) — as an expansion module.

#### ❌ Multi-Building Fleet Dashboard (Advanced)

- No cross-building analytics, benchmarking, or fleet-wide AI in MVP
- **Why:** Requires multiple buildings of operational data. MVP starts with individual apartments and one pilot building.
- **When:** Phase 2+ (Year 2–3) — once 3+ buildings are on the platform.

#### ❌ End-User Mobile App with Custom UX

- No white-label resident app, no custom-branded dashboards for developers in MVP
- **Why:** Home Assistant's Lovelace dashboard is sufficient for MVP. Custom UX is a scaling feature, not a validation feature.
- **When:** Phase 3 (Year 3) — as part of the developer platform offering.

### 3.2 What MVP DOES Include (For Absolute Clarity)

| ✅ Included | Description |
|---|---|
| **Leak detection hardware** | ESP32 controller + water leak sensors + relay module + electric ball valve + DIN-rail enclosure |
| **ESPHome firmware** | Pre-configured YAML for leak detection, valve control, and Wi-Fi/MQTT connectivity |
| **Home Assistant automation** | Rule-based automation: IF leak detected → close valve + send alert |
| **Telegram notifications** | Instant alerts to residents and/or building manager |
| **Basic dashboard** | Home Assistant Lovelace UI showing sensor states, valve position, event history |
| **Device registration** | Process to provision a new ESP32 controller and register it in the platform |
| **Apartment model** | Logical grouping: Building → Apartment → Devices |
| **OTA updates** | Over-the-air firmware updates for ESP32 controllers via ESPHome |
| **Local-first operation** | All safety-critical functions work without internet |
| **Installation documentation** | Step-by-step guide for electricians to install and commission the system |
| **Health monitoring** | Controller uptime, Wi-Fi signal strength, sensor connectivity status |

---

## 4. User Personas

### Persona 1 — Apartment Owner (B2C)

```
┌─────────────────────────────────────────────────────────────────┐
│                     PERSONA 1: APARTMENT OWNER                    │
│                                                                   │
│  Name:        Nikola, 35                                         │
│  Role:        Apartment Owner, Marketing Director                 │
│  Location:    Belgrade Waterfront, 76 m² apartment (€420,000)    │
│  Tech Level:  Medium — uses iPhone, Mac, smart TV, but doesn't   │
│               program or DIY electronics                          │
│  Family:      Married, one child (age 3)                         │
│  Income:      €3,500/month (household)                           │
└─────────────────────────────────────────────────────────────────┘
```

#### Pain Points

| Pain | Severity | Context |
|---|---|---|
| **Fear of water damage** | Very High | "I travel for work 2–3 times per month. Every time I leave, I worry: did I forget the water running? What if a pipe bursts while I'm gone?" |
| **No remote visibility** | High | "I have no way to check my apartment when I'm away. If something happens, I'll find out when a neighbor calls — hours or days later." |
| **Cost of incidents** | High | "My colleague had a washing machine hose burst. €8,000 in damage to his apartment and the one below. Insurance covered half. He paid €4,000 out of pocket." |
| **Forgotten appliances** | Medium | "I've left the iron on twice. Nothing happened, but the anxiety is real. I want to know, not guess." |
| **Lack of control** | Medium | "I have a 'smart' thermostat and a 'smart' doorbell. Two different apps. Neither talks to the other. It's not smart — it's remote control." |
| **Energy bills** | Medium | "€150/month for electricity. I'm sure half of it is waste — heating empty rooms, appliances on standby." |

#### Goals

| Goal | Priority |
|---|---|
| **Be protected from water damage** — know that if a leak happens, it will be detected and stopped automatically, whether I'm home or away | Critical |
| **Get immediate notifications** — receive an alert on my phone the moment something is wrong, with clear information about what happened and what was done | Critical |
| **Have peace of mind when traveling** — open an app, see "All systems normal," and stop worrying | High |
| **Save money on energy** — understand where energy is being wasted and get actionable recommendations | Medium (post-MVP) |
| **One unified system** — not five different apps for five different devices. Everything works together. | Medium (post-MVP) |

#### Decision Triggers

- "I had a leak once and it cost me €4,000." → Immediate buyer.
- "My neighbor's apartment flooded and damaged my ceiling." → High intent.
- "I just bought this apartment for €420K. €600 for protection is nothing." → Logical upsell.
- "I'm going on vacation for 2 weeks and I want to know my home is safe." → Trigger event.

#### Quote

> "I don't need my lights to change color. I need to know my apartment won't flood while I'm away. That's worth real money to me."

---

### Persona 2 — Property Developer (B2B2C)

```
┌─────────────────────────────────────────────────────────────────┐
│                   PERSONA 2: PROPERTY DEVELOPER                   │
│                                                                   │
│  Name:        Marko, 48                                          │
│  Role:        CEO, Mid-sized Residential Developer                │
│  Company:     Gradnja Plus d.o.o., Belgrade                       │
│  Scale:       50–200 apartments/year, mid-to-premium segment      │
│  Projects:    2–3 active construction sites in Belgrade           │
│  Revenue:     €5–30M annually                                     │
│  Team:        25–50 employees                                     │
│  Tech Level:  Low-Medium — uses email, WhatsApp, Excel. Has an    │
│               IT person but no in-house software capability.      │
└─────────────────────────────────────────────────────────────────┘
```

#### Pain Points

| Pain | Severity | Context |
|---|---|---|
| **Commodity product** | Very High | "Every developer in Belgrade builds the same apartment: concrete, drywall, parquet. How do I make MY apartments stand out?" |
| **Price pressure** | High | "Buyers negotiate hard on price. If I can't differentiate, the cheapest developer wins. I need a reason to justify my price." |
| **Zero post-sale revenue** | High | "After the apartment is sold, I never hear from the buyer again — unless something goes wrong. All that customer relationship, gone. No recurring revenue, no upgrades, no referrals." |
| **Warranty claims** | High | "We provide a 2-year warranty. Water damage claims in the first year are the most expensive. One pipe fitting fails → €5,000 in repairs across two apartments → our margin is gone." |
| **Competitor pressure** | Medium | "Two competitors in my area already advertise 'smart home features.' It's mostly marketing fluff — a video intercom and a thermostat — but buyers ask about it." |
| **Buyer expectations** | Medium | "Young buyers (30–40) expect technology. They ask: 'Is this apartment smart?' Right now I say: 'We have a video intercom.' I want a better answer." |

#### Goals

| Goal | Priority |
|---|---|
| **Differentiate apartments** — offer a genuine "Smart Apartment" package that competing buildings don't have | Critical |
| **Increase sale price** — achieve 1–5% price premium for smart-enabled apartments vs. standard units | Critical |
| **Reduce warranty claims** — eliminate water damage claims (the most frequent and expensive post-sale issue) | High |
| **Create post-sale relationship** — stay connected to residents after sale; build a base for future upgrades and referrals | High |
| **Marketing advantage** — "AI-Powered Building" in brochures, website, and sales presentations; show the dashboard to prospective buyers | High |
| **Simple integration** — a system that fits into existing construction workflow without requiring new expertise or delaying the build | High |

#### Decision Triggers

- "My competitor is offering something similar. I need a better package." → Competitive pressure.
- "Show me the numbers: how much more can I sell these apartments for?" → ROI case.
- "Can you install it during construction when the walls are open?" → Timing fit.
- "What does this cost me per apartment? €199? That's less than the bathroom tiles." → Price realization.

#### Quote

> "If I can sell an apartment for €2,000 more because it's 'Smart,' and your system costs me €199 — that's a 10× return before the buyer even moves in. Show me the case study and I'll put it in my next building."

---

### Persona 3 — Building Manager (B2B)

```
┌─────────────────────────────────────────────────────────────────┐
│                   PERSONA 3: BUILDING MANAGER                     │
│                                                                   │
│  Name:        Jelena, 41                                         │
│  Role:        Facility Manager                                    │
│  Company:     Upravljanje Zgradama d.o.o., Belgrade               │
│  Portfolio:   12 residential buildings, ~500 apartments           │
│  Team:        5 maintenance technicians                           │
│  Tech Level:  Low-Medium — uses property management software,     │
│               email, WhatsApp. No programming or IoT experience.  │
│  Budget:      €50,000–100,000/year for maintenance & repairs      │
└─────────────────────────────────────────────────────────────────┘
```

#### Pain Points

| Pain | Severity | Context |
|---|---|---|
| **Reactive maintenance** | Very High | "I find out about problems when tenants call angry. 'Water is dripping from my ceiling!' That's my first notification. By then, damage is done." |
| **Cost of emergencies** | Very High | "Last year we spent €16,000 on water damage repairs across 3 buildings. Emergency plumber at 2 AM on a Sunday? €300 just to show up. And the damage to the apartment below? Another €2,000." |
| **No visibility** | High | "I manage 12 buildings. I can't physically check every boiler room, every water main, every basement every day. I'm blind 99% of the time." |
| **Paper logbooks** | High | "We still write maintenance logs on paper. When something breaks, I have no history. Was this valve replaced last year or five years ago? I have to guess." |
| **Tenant complaints** | High | "Every complaint is a fire I have to put out. I want to prevent the fire, not just respond faster." |
| **Inefficient inspections** | Medium | "My technicians spend 40% of their time on routine walk-throughs — checking things that are fine 99% of the time. I want to send them only when something actually needs attention." |

#### Goals

| Goal | Priority |
|---|---|
| **Know before tenants complain** — receive an alert when a system detects a problem, not when a tenant calls about the damage | Critical |
| **Prevent water damage across portfolio** — automated shutoff in every building; zero major leak incidents | Critical |
| **Central dashboard** — see all 12 buildings on one screen: status, alerts, maintenance needs | High |
| **Digital audit trail** — every event logged, every action recorded, searchable history | High |
| **Reduce emergency call-outs** — shift from reactive emergency repairs to scheduled preventive maintenance | High |
| **Data-driven budgeting** — know which buildings need what maintenance and when, based on actual system data | Medium |

#### Decision Triggers

- "We had a major leak last month that cost us €8,000. I never want that to happen again." → Pain-driven.
- "Show me the dashboard. Can I see all my buildings on one screen?" → Feature-driven.
- "How much does this cost per building per month? €29? That's less than one emergency plumber visit." → Price realization.

#### Quote

> "I don't need AI buzzwords. I need to know when Apartment 34 has a leak BEFORE the tenant in Apartment 24 calls me about water coming through their ceiling. If your system can tell me that, I'll buy it for every building I manage."

---

### Persona 4 — Installer / Electrician (B2B Partner)

```
┌─────────────────────────────────────────────────────────────────┐
│                 PERSONA 4: INSTALLER / ELECTRICIAN                │
│                                                                   │
│  Name:        Dejan, 34                                          │
│  Role:        Independent Electrician / System Integrator          │
│  Company:     Self-employed (obrt), Belgrade                       │
│  Experience:  12 years — residential & commercial electrical      │
│  Clients:     5–10 active projects at any time                     │
│  Tech Level:  Medium — comfortable with wiring, DIN-rails,        │
│               relays, basic networking. No programming.           │
│  Income:      €1,200–1,800/month                                   │
└─────────────────────────────────────────────────────────────────┘
```

#### Pain Points

| Pain | Severity | Context |
|---|---|---|
| **Smart home is complex** | Very High | "Clients ask me about 'smart home.' But every system is different — KNX, Loxone, Shelly, Aqara. Each needs different training, different tools, different configuration. I can't learn them all." |
| **No standard installation process** | High | "Every smart home installation I've done was different. Custom programming. Hours of debugging. I never know if I'm making money or losing it until the project is done." |
| **Expensive training & certification** | High | "KNX certification costs €1,500+. Loxone partner program costs €500+/year. I can't invest that much just to TRY a new system. I need something I can learn in a day and install in an afternoon." |
| **Post-installation support burden** | High | "I install a system, and the client calls me every week: 'The app isn't working,' 'How do I add a new sensor?' I become their free tech support forever." |
| **Missed revenue opportunity** | Medium | "Clients want smart home. If I can't offer it, they find someone who can — and that someone might also take the rest of the electrical work." |

#### Goals

| Goal | Priority |
|---|---|
| **Simple, repeatable installation** — same process for every apartment; learn it once, apply it everywhere | Critical |
| **No programming required** — configuration via app or pre-loaded files; no YAML, no Python, no C++ | Critical |
| **Quick deployment** — install and commission an apartment in under 3 hours | High |
| **Reliable — no callbacks** — the system works. I install it, test it, and I don't get support calls. | High |
| **Additional revenue stream** — smart home installation as a premium service I can offer to my existing electrical clients | High |
| **Manufacturer support** — when something goes wrong, I have a number to call. Someone who can diagnose remotely. | Medium |

#### Decision Triggers

- "Show me how to install it. If I can do one apartment in an afternoon, I'm in." → Simplicity.
- "Do I need to buy expensive software or tools? No? Good." → Low barrier to entry.
- "What do I charge the client? €150 for installation? I make €100 profit in 3 hours? I'm interested." → Clear economics.

#### Quote

> "I'm an electrician, not a programmer. Give me a box I can mount on a DIN-rail, connect six wires, scan a QR code, and walk away knowing it works. If it takes more than 3 hours, it's not for me."

---

### Persona 5 — Platform Administrator (B2B Operations)

```
┌─────────────────────────────────────────────────────────────────┐
│               PERSONA 5: PLATFORM ADMINISTRATOR                   │
│                                                                   │
│  Name:        Ana, 29                                            │
│  Role:        Technical Operations / Platform Admin               │
│  Company:     Our company (internal role)                          │
│  Background:  IT systems administrator, some DevOps experience    │
│  Tech Level:  High — Linux, Docker, networking, Python scripting, │
│               Home Assistant power user                           │
│  Responsibility:  Ensuring all installed systems across all       │
│                   apartments and buildings are operational        │
└─────────────────────────────────────────────────────────────────┘
```

#### Pain Points

| Pain | Severity | Context |
|---|---|---|
| **Managing many installations** | Very High | "We're growing from 5 apartments to 50 to 500. I can't SSH into each controller individually. I need fleet management." |
| **No unified health view** | High | "Is Apartment 34's controller online? When was the last time Apartment 12's sensors reported? I need this on one screen." |
| **Configuration drift** | High | "Every apartment has slightly different hardware, different ESPHome configs, different HA automations. How do I keep them consistent? How do I push updates?" |
| **Incident response** | High | "When a leak is detected at 3 AM, I need to know: Was the valve closed? Was the notification sent? Is this a real leak or a false alarm? I need the full event timeline immediately." |
| **Scaling support** | Medium | "When we have 500 apartments, I can't personally investigate every sensor glitch. I need automated diagnostics and tiered alerting." |

#### Goals

| Goal | Priority |
|---|---|
| **Fleet-wide monitoring dashboard** — every controller, every sensor, every valve across all installations on one screen | Critical |
| **Bulk configuration management** — push ESPHome config updates to all controllers of a given type; track versions | Critical |
| **Automated health checks** — system automatically detects offline controllers, unresponsive sensors, low Wi-Fi signal, and alerts the admin before the user notices | High |
| **Event correlation** — when a leak is detected, automatically gather: which sensor, which apartment, valve status, notification delivery status, historical sensor data for false alarm assessment | High |
| **Remote diagnostics** — ability to view logs, restart services, and troubleshoot without physical access to the apartment | High |
| **Provisioning automation** — new apartment setup should be: register in platform → generate config → flash controller → done. Target: <15 minutes per apartment. | Medium |

#### Quote

> "My job is to make sure every apartment is protected 24/7. Give me the tools to see everything, fix problems remotely, and scale from 10 to 1,000 apartments without hiring 10 more people."

---

### Persona Summary Matrix

| Persona | Role | Primary Pain | Primary Goal | Tech Level | Decision Trigger | B2B/B2C |
|---|---|---|---|---|---|---|
| **P1 — Nikola** | Apartment Owner | Fear of water damage | Peace of mind | Medium | Personal experience or neighbor incident | B2C |
| **P2 — Marko** | Developer CEO | Commodity product | Differentiation + higher sale price | Low-Medium | ROI case + competitive pressure | B2B2C |
| **P3 — Jelena** | Building Manager | Reactive maintenance | Proactive monitoring | Low-Medium | Recent costly incident | B2B |
| **P4 — Dejan** | Electrician | Complex installation | Simple, repeatable deployment | Medium | Ease of learning + clear profit | B2B Partner |
| **P5 — Ana** | Platform Admin | Managing scale | Fleet visibility + automation | High | Growth demands scaling tools | Internal |

---

## 5. User Journeys

### 5.1 Use Case 1 — Water Leak Protection (Primary MVP Flow)

**Actor:** System (autonomous) + Resident (notified)
**Trigger:** Water detected by leak sensor
**Criticality:** HIGH — Safety-critical. Must work every time, with or without internet.

#### Flow

```
STEP 1: WATER APPEARS
  Water pools on the floor near the washing machine, boiler, or under the kitchen sink.
  Source: burst hose, failed fitting, overflow, or appliance leak.

STEP 2: SENSOR DETECTS
  A water leak sensor (two exposed conductive traces on a PCB) detects changed resistance.
  The sensor is a binary input: DRY (normal) → WET (alarm).
  Detection occurs within 1–2 seconds of water contact.

STEP 3: ESP32 READS GPIO
  The ESP32 microcontroller reads the GPIO pin state change.
  ESPHome firmware is configured with:
    binary_sensor:
      - platform: gpio
        pin: GPIO34
        name: "Leak Sensor 1 - Washing Machine"
        device_class: moisture
        filters:
          - delayed_on: 500ms    # Debounce: ignore contacts <500ms (condensation)
  The 500ms debounce filter prevents false triggers from momentary contact.

STEP 4: ESP32 SENDS MQTT MESSAGE
  ESP32 publishes MQTT message to the local MQTT broker:
    Topic: home/apt_12/binary_sensor/leak_sensor_1/state
    Payload: "ON"
  QoS: 1 (at least once delivery)
  Latency from GPIO change to MQTT publish: <100ms

STEP 5: HOME ASSISTANT RECEIVES STATE CHANGE
  Home Assistant (connected to the same MQTT broker) receives the state change.
  The entity binary_sensor.apt_12_leak_sensor_1 transitions from "off" to "on".
  Home Assistant fires the state change trigger for any automations watching this entity.

STEP 6: AUTOMATION EXECUTES (PARALLEL ACTIONS)
  Home Assistant executes the "Water Leak Detected" automation blueprint:

  ACTION A: CLOSE VALVE
    service: switch.turn_on
    target:
      entity_id: switch.apt_12_main_valve
    Notes:
    - The valve is "normally open" — relay energized = valve open (fail-safe: power loss → valve closes)
    - Relay triggers 12V DC to the electric ball valve motor
    - Valve closes in 5–8 seconds (motorized ball valve)
    - Total latency: sensor → MQTT → HA → relay → valve movement: <1 second

  ACTION B: SEND NOTIFICATION
    service: notify.telegram
    data:
      message: >
        🚨 WATER LEAK DETECTED
        Apartment: 12
        Sensor: {{ trigger.to_state.attributes.friendly_name }}
        Time: {{ now().strftime('%H:%M:%S') }}
        Action: Valve CLOSED automatically.
        Check apartment immediately.

  ACTION C: LOG EVENT
    service: logbook.log
    data:
      name: "Leak Event"
      message: >
        Leak detected in Apartment 12.
        Sensor: {{ trigger.to_state.name }}.
        Valve closed. Time: {{ now() }}.

STEP 7: USER NOTIFIED
  Resident receives Telegram message on their phone.
  If the resident is subscribed to AI Protect (Tier 2):
    - AI agent reviews the event: checks sensor history for false alarm patterns
    - If pattern suggests real leak: escalates notification priority
    - If pattern suggests false alarm (sensor test, momentary condensation): sends lower-priority notification with context

STEP 8: RESOLUTION
  Resident (or building manager) investigates the apartment.
  If real leak: fixes the source, dries the sensor → sensor returns to DRY → valve can be manually reopened via dashboard or physical button.
  If false alarm: cleans/dries sensor → system returns to normal monitoring state.
  Event is logged with resolution status for future AI training.

#### Alternative Flows

**AF1: Internet is Down**
- All Steps 1–6 execute locally. ESP32 → MQTT → Home Assistant all on local network.
- Step 7 (Telegram notification) fails to send — internet required.
- System logs the event locally. When internet is restored, queued notification is sent with timestamp of actual event.
- **Safety is not compromised. Valve closes regardless of connectivity.**

**AF2: Home Assistant is Down (Rare)**
- If ESP32 is configured with onboard automation (ESPHome `on_press` automation):
  - ESP32 detects leak → directly triggers relay GPIO without HA involvement
  - This is a secondary safety layer for critical deployments
  - HA outage means: no notification, no logging, but valve still closes

**AF3: Multiple Sensors Trigger Simultaneously**
- If sensor 1 AND sensor 2 both trigger within 30 seconds:
  - Automation recognizes "multiple sensor event" → higher confidence of real leak
  - Notification escalates: "🚨🚨 MULTIPLE LEAKS DETECTED in Apartment 12. All valves closing."
  - Building manager is also notified (not just resident)

**AF4: Sensor Test**
- Resident or installer intentionally wets sensor to test system.
- AI (Phase 2) or basic heuristic (Phase 1) can potentially identify test patterns (sensor wet for exactly N seconds, recurring at same time weekly).
- Test events are logged with "test" flag to avoid skewing reliability statistics.

#### Success Criteria

| Given | When | Then |
|---|---|---|
| System is armed and monitoring | Water contacts any leak sensor | Sensor state changes to "WET" within 2 seconds |
| Sensor state = WET | ESP32 processes the GPIO change | MQTT message published within 100ms |
| MQTT message received by HA | Automation trigger fires | Valve relay activates within 500ms |
| Valve relay activated | Valve motor runs | Valve fully closed within 8 seconds |
| Automation action executes | Notification service called | Telegram message delivered within 5 seconds (with internet) |
| Internet is unavailable | Leak is detected | Valve closes locally. Notification queued and sent when connectivity restores. |

---

### 5.2 Use Case 2 — Developer Installation & Apartment Activation (B2B2C)

**Actor:** Developer → Installer → Platform Admin → Resident
**Trigger:** New apartment building construction reaches electrical rough-in phase
**Criticality:** HIGH — This is the primary revenue channel. Must be smooth and repeatable.

#### Flow

```
PHASE A: DEVELOPER SELECTS PACKAGE (Pre-Construction)

STEP A1: DEVELOPER ENGAGEMENT
  Our sales team presents to the developer's CEO/Sales Director.
  Demo: 10-second live leak detection → valve closure → notification.
  Proposal includes: package options, per-apartment pricing, integration timeline.

STEP A2: PACKAGE SELECTION
  Developer selects package tier for the building:
    • Smart Basic:  3 leak sensors + 1 valve + controller (€199/unit)
    • Smart Plus:    5 leak + 2 climate + 2 valves (€399/unit)
    • Smart Premium: 8 leak + 5 climate + 3 valves + energy (€699/unit)
  Package is written into the building's electrical specification.

STEP A3: ARCHITECTURAL INTEGRATION
  Our technical team works with the developer's architect and electrical engineer:
    • Sensor placement plan (water zones: washing machine, boiler, kitchen, bathrooms)
    • Controller location (DIN-rail in electrical panel near water main)
    • Cable routing (low-voltage signal wires from sensors to controller)
    • Wi-Fi coverage requirements (each controller needs signal to building network)

PHASE B: INSTALLATION (During Construction)

STEP B1: PRE-WIRE (Rough-In Phase)
  Electrician runs low-voltage cable (e.g., 4-conductor 22AWG alarm cable) from each sensor location
  to the electrical panel where the controller will be mounted.
  This happens alongside standard electrical rough-in — no additional trade required.

STEP B2: CONTROLLER MOUNTING (Trim-Out Phase)
  Electrician mounts the pre-assembled DIN-rail enclosure in the electrical panel.
  Enclosure contains: ESP32 controller, relay module, DC power supply, terminal blocks.
  Connections:
    • 12V DC power from electrical panel
    • Sensor wires → terminal blocks → ESP32 GPIO pins
    • Relay outputs → valve motor (12V DC)
  All connections use screw terminals. No soldering required on-site.

STEP B3: SENSOR INSTALLATION
  Electrician mounts leak sensors at designated locations:
    • Under/behind washing machine
    • Under boiler / water heater
    • Under kitchen sink
    • Behind toilet (optional for Premium package)
  Sensors are surface-mounted on the floor or wall using adhesive or screws.
  Sensor wires connect to the cable run installed during rough-in.

STEP B4: VALVE INSTALLATION
  Plumber (or electrician) installs the electric ball valve on the apartment's main water line.
  Valve is "normally open" — when de-energized, valve is open (fail-safe: water flows if power is lost).
  Valve motor wires connect to the controller's relay output.

PHASE C: DEVICE PROVISIONING (Commissioning)

STEP C1: CONTROLLER POWER-ON
  Electrician powers on the electrical panel → controller boots.
  ESP32 connects to pre-configured Wi-Fi network (building's IoT SSID).
  ESPHome sends discovery message to Home Assistant.

STEP C2: DEVICE REGISTRATION (Platform Admin)
  Platform Admin (Ana) uses the provisioning dashboard:
    1. Select building: "Vracar Residences"
    2. Create apartment: "Apartment 12"
    3. Discover new ESP32 controller (auto-detected via ESPHome API)
    4. Assign controller to Apartment 12
    5. Verify sensor entities appear: binary_sensor.apt_12_leak_sensor_1, _2, _3
    6. Verify switch entity: switch.apt_12_main_valve
    7. Apply automation blueprint: "Smart Basic — Leak Protection"
    8. Configure notification target: resident's Telegram chat ID (entered later)
  Target: <15 minutes per apartment.

STEP C3: SYSTEM TEST
  Installer performs commissioning test:
    1. Physically wet each sensor with a few drops of water
    2. Verify: sensor state changes to WET within 2 seconds
    3. Verify: valve closes within 8 seconds
    4. Verify: test notification received
    5. Dry sensor → verify: sensor returns to DRY
    6. Manually reopen valve via dashboard or physical button
    7. Document test results in installation report (digital, in dashboard)

STEP C4: APARTMENT ACTIVATED
  Apartment status: "ACTIVE — Monitoring"
  System is now operational. Sensors are monitoring 24/7.

PHASE D: RESIDENT ONBOARDING (At Key Handover)

STEP D1: RESIDENT INTRODUCTION
  During apartment key handover, developer presents:
    "Your apartment comes with Smart Leak Protection, powered by [Platform Name].
     Here's what it does and how it works."

STEP D2: RESIDENT ACCOUNT SETUP
  Resident receives:
    • QR code to access their apartment dashboard (Home Assistant Lovelace — apartment view only)
    • Instructions to set up Telegram notifications
    • Information about AI monitoring subscription tiers
  Resident opts into subscription (or activates free trial period included by developer).

STEP D3: ONGOING
  System monitors 24/7.
  Resident receives health reports (Basic tier) or AI insights (Protect tier).
  If resident doesn't subscribe: system still protects (local automations work), but remote access and AI features are not available.

#### Success Criteria

| Given | When | Then |
|---|---|---|
| Developer has signed contract | Electrical rough-in begins | Sensor cables are installed alongside standard wiring (no delay to construction schedule) |
| Controller is mounted and powered on | Admin provisions apartment in dashboard | All sensors and valve appear as entities within 2 minutes of boot |
| All sensors installed and wired | Installer performs system test | Each sensor detects water within 2 seconds; valve closes; notification sent |
| All tests passed | Apartment is activated | Dashboard shows "ACTIVE — Monitoring" status |
| Resident receives keys | Resident scans QR code | Resident has access to apartment dashboard and can configure notifications |

---

### 5.3 Use Case 3 — Building Monitoring (Multi-Apartment Management)

**Actor:** Building Manager (Jelena) + Platform Admin (Ana)
**Trigger:** Ongoing — continuous monitoring across multiple apartments
**Criticality:** MEDIUM (MVP) → HIGH (Phase 2)

#### Flow

```
STEP 1: DAILY MONITORING (Building Manager View)
  Jelena opens the Building Management Dashboard.
  Dashboard shows:
    ┌─────────────────────────────────────────────────────────┐
    │  BUILDING: Vračar Residences — STATUS: ALL NORMAL       │
    │                                                         │
    │  Apartments: 24/24 Online                               │
    │  Controllers: 24/24 Online                              │
    │  Sensors: 72/72 Operational                             │
    │  Valves: 24/24 Open (Normal)                            │
    │  Events (24h): 0                                        │
    │  Events (7d):  0                                        │
    │                                                         │
    │  ┌──────────────────────────────────────────────────┐   │
    │  │  Apartment  Status     Sensors  Valve   Last     │   │
    │  │                         Online  State   Event    │   │
    │  ├──────────────────────────────────────────────────┤   │
    │  │  Apt 1      🟢 Normal   3/3     Open    —        │   │
    │  │  Apt 2      🟢 Normal   3/3     Open    —        │   │
    │  │  Apt 3      🟡 Warning  2/3     Open    2h ago   │   │
    │  │  Apt 4      🟢 Normal   3/3     Open    —        │   │
    │  │  ...                                              │   │
    │  │  Apt 24     🟢 Normal   3/3     Open    —        │   │
    │  └──────────────────────────────────────────────────┘   │
    └─────────────────────────────────────────────────────────┘

  Apt 3 shows "Warning" — one sensor offline.
  Jelena clicks → details: "Leak Sensor 2 (Boiler) — Last reported: 2 hours ago. Possible wiring issue."
  She creates a maintenance ticket for the technician.

STEP 2: ALERT EVENT (During Monitoring)
  Dashboard alert appears:
    🚨 Apt 12: LEAK DETECTED — Kitchen Sink — Valve CLOSED — 14:32:05

  Jelena clicks the alert → Event Detail View:
    • Sensor: Leak Sensor 3 (Kitchen Sink)
    • Triggered: 14:32:05
    • Valve: CLOSED at 14:32:07 (2 seconds after detection)
    • Notification: Sent to resident at 14:32:08
    • Resident: Not yet acknowledged
    • History: First leak event in this apartment

  Jelena actions:
    1. Calls resident: "Your kitchen sink sensor detected water. Valve is closed. Are you home? Is everything okay?"
    2. If resident confirms real leak → dispatches plumber
    3. If resident says false alarm (e.g., mopping floor, sensor got wet) → logs as false alarm
    4. If resident unreachable → dispatches technician for emergency check

STEP 3: MAINTENANCE ACTION
  Technician arrives at Apt 12.
  Fixes leak source (e.g., tightened fitting under sink).
  Dries sensor.
  Technician reopens valve via physical button on controller or mobile dashboard.
  System returns to normal monitoring.
  Maintenance report logged in dashboard.
  Event closed.

STEP 4: MONTHLY REPORTING (Automated)
  System generates monthly building health report:
    • Total apartments monitored: 24
    • System uptime: 99.7%
    • Leak events: 1 (Apt 12 — resolved, no damage)
    • Sensor issues: 1 (Apt 3 — sensor replaced)
    • False alarms: 0
    • Prevented damage estimate: €0 (minor leak, caught immediately)
    • Maintenance actions: 2 (1 sensor replacement, 1 leak response)
  Report emailed to Jelena and the building owner.

#### Success Criteria

| Given | When | Then |
|---|---|---|
| Building Manager opens dashboard | All apartments are normal | Dashboard shows green status for all units |
| An apartment sensor goes offline | >30 minutes without reporting | Dashboard shows warning; alert is generated |
| A leak is detected in any apartment | Event occurs | Dashboard shows real-time alert with apartment, sensor, action taken |
| Building Manager acknowledges alert | Alert is clicked | Full event detail view with timeline and recommended actions |
| Month ends | System generates report | Report includes: uptime, events, maintenance actions, prevented damage estimate |

---

## 6. MVP Scope

### 6.1 Scope Definition Philosophy

> **Start with money. Start with a single sensor. Prove the entire value chain end-to-end.**

The MVP delivers ONE complete, fully functional use case — water leak protection — and the platform infrastructure to support it. Every feature is evaluated against the question: **"Does this help us prevent water damage and prove the business model?"**

### 6.2 MoSCoW Prioritization

#### MUST HAVE — MVP Cannot Ship Without These

##### Hardware

| # | Component | Specification | Rationale |
|---|---|---|---|
| **HW-1** | ESP32 Controller | ESP32 DevKit (Wi-Fi), pre-flashed with ESPHome | Core edge computing device. Reads sensors, controls relays, communicates via Wi-Fi/MQTT. |
| **HW-2** | Water Leak Sensor Module | 2-wire conductivity sensor; binary output (dry/wet); PCB with exposed gold-plated traces | Detects water presence. €1.50/unit. Simple, reliable, proven. |
| **HW-3** | Relay Module | 2-channel 5V relay module; optocoupler isolation | Controls valve motor (12V DC). Electrical isolation between ESP32 and high-current circuit. |
| **HW-4** | Electric Ball Valve | 12V DC motorized ball valve; ½" or ¾"; normally open; 5–8 second close time | Physically shuts off water supply. Fail-safe: no power = valve open (water flows). Close signal = motor drives valve closed. |
| **HW-5** | DC Power Supply | 12V DC DIN-rail power supply (15–30W); 5V step-down for ESP32 | Powers controller, relay, and valve from standard electrical panel. DIN-rail mount = professional installation. |
| **HW-6** | DIN Enclosure | 3D-printed PETG or off-the-shelf ABS; IP40; DIN-rail mountable; size: approx. 160×120×80mm | Houses all components. Professional appearance. Electrical safety (contained wiring). |
| **HW-7** | Wiring & Connectors | 22AWG signal wire; 18AWG power wire; screw terminals; cable glands | Reliable connections. No soldering required on-site. |

##### Software — Edge (ESPHome)

| # | Component | Specification | Rationale |
|---|---|---|---|
| **SW-1** | ESPHome Base Configuration | YAML configuration: WiFi, MQTT, API encryption, OTA | Core device firmware. Declarative, version-controlled, no C++ required. |
| **SW-2** | Binary Sensor Integration | GPIO binary sensors for leak detection; 500ms debounce filter; `device_class: moisture` | Reliable water detection with false trigger prevention. |
| **SW-3** | Switch (Relay) Integration | GPIO switch for relay control; `restore_mode: ALWAYS_ON` (valve open on boot) | Valve control. Fail-safe: on power cycle, relay defaults to ON → valve open. |
| **SW-4** | Wi-Fi Connectivity | 2.4 GHz Wi-Fi; static IP or DHCP; auto-reconnect; RSSI monitoring | Reliable network connection. ESP32 must reconnect automatically after Wi-Fi outages. |
| **SW-5** | MQTT Communication | QoS 1; TLS optional (local network); Home Assistant auto-discovery | Standard IoT messaging. Native HA integration. |
| **SW-6** | OTA Update Support | `ota:` component enabled; password-protected | Wireless firmware updates after initial USB flash. Essential for installed devices. |
| **SW-7** | Health Telemetry | Wi-Fi signal strength, uptime, free heap memory reported as sensors | Remote diagnostics. Detect connectivity issues before they cause failures. |

##### Software — Automation (Home Assistant)

| # | Component | Specification | Rationale |
|---|---|---|---|
| **SW-8** | Leak Detection Automation | Trigger: any leak sensor = ON → Actions: close valve + send notification + log event | Core automation. The "product" from the resident's perspective. |
| **SW-9** | Notification Service | Telegram bot integration; templated messages with apartment, sensor name, timestamp, action taken | Reliable, free, cross-platform notifications. Instant delivery. |
| **SW-10** | Event Logging | All leak events, valve operations, sensor state changes logged with timestamps | Audit trail. AI training data. Maintenance history. |
| **SW-11** | Basic Dashboard (Lovelace) | Per-apartment view: sensor states, valve position, event history, Wi-Fi signal; responsive (mobile + desktop) | User interface for resident and installer. No custom app needed for MVP. |
| **SW-12** | Multi-Apartment Configuration | Separate HA instance per building OR logical apartment groups within one HA instance | Isolation between apartments. Apartment 12's resident cannot see Apartment 14's sensors. |

##### Platform

| # | Component | Specification | Rationale |
|---|---|---|---|
| **PL-1** | Device Registration | Process to provision a new ESP32 controller: assign to apartment, verify entities, apply automation blueprint | Operational efficiency. Standardized, repeatable provisioning. |
| **PL-2** | Apartment Model | Data model: Building → Apartment → Controller → Sensors/Actuators | Foundation for multi-apartment management. |
| **PL-3** | Basic Admin Dashboard | List of buildings, apartments per building, device status per apartment; color-coded health indicators | Platform Admin visibility. Single-pane-of-glass for operations. |
| **PL-4** | Health Monitoring | Automated checks: controller online/offline, sensor last report time, Wi-Fi signal strength; alert if offline >15 minutes | Proactive issue detection. Fix problems before residents notice. |
| **PL-5** | Installation Documentation | Step-by-step installation guide with photos, wiring diagrams, testing checklist | Enables electricians to install without direct supervision. |

#### SHOULD HAVE — Important but Deferrable if Schedule at Risk

| # | Component | Description | Why Deferrable |
|---|---|---|---|
| **SH-1** | Temperature/Humidity Monitoring | Add BME280 or DHT22 sensors for climate monitoring per apartment | Expands platform beyond leak detection; proves multi-sensor architecture. Defer if leak MVP is delayed. |
| **SH-2** | Multi-Valve Support | Control 2–3 zone valves per apartment (hot water, cold water, heating circuit) | Adds plumbing complexity. Start with single main valve. |
| **SH-3** | Resident Self-Service Portal | Web page where resident can view status, configure notifications, manage subscription | HA Lovelace dashboard covers basic needs. Custom portal is UX polish. |
| **SH-4** | Email Notifications | Email alerts as alternative to Telegram | Telegram covers 90%+ of users in target market. Email adds infra complexity. |
| **SH-5** | Basic Analytics Dashboard | Charts: events over time, sensor health trends, response time metrics | Data for sales and investor materials. Not required for core protection function. |
| **SH-6** | Backup & Restore | Automated HA configuration backup to cloud | Important for disaster recovery. Defer if cloud infra is not yet built. |

#### COULD HAVE — Future / Nice to Have

| # | Component | Description | When |
|---|---|---|---|
| **CO-1** | AI Anomaly Detection | ML model that learns normal patterns and detects unusual sensor behavior | Phase 2 (Year 2) — requires 6+ months of training data |
| **CO-2** | Predictive Maintenance Alerts | "Sensor 2 in Apt 12 has been reporting intermittent values — possible wiring issue" | Phase 2 (Year 2) — requires AI layer |
| **CO-3** | Voice Assistant Integration | "Alexa, is my apartment safe?" → "All sensors normal. Valve open. Last check: 2 minutes ago." | Phase 3 (Year 2–3) — convenience, not protection |
| **CO-4** | Mobile App (Native) | iOS/Android app with push notifications, biometric unlock, widget | Phase 3 (Year 3) — when B2C user base >500 |
| **CO-5** | Energy Monitoring | CT clamp energy meter integration; consumption dashboards; solar/battery monitoring | Phase 2 (Year 2) — Smart Apartment Plus/Total packages |
| **CO-6** | Air Quality Monitoring | CO₂, VOC, PM2.5 sensors; ventilation recommendations | Phase 3 (Year 3) — health/comfort feature |
| **CO-7** | Insurance Integration API | Automated incident reports for insurance claims; premium discount certification | Phase 2+ (Year 2–3) — requires insurance partnerships |
| **CO-8** | Fleet Learning AI | AI models trained across all buildings; cross-building anomaly detection and benchmarking | Phase 3 (Year 3–4) — requires 1,000+ apartments of training data |
| **CO-9** | Developer Branded Dashboard | White-label dashboard with developer's logo and colors for their buildings | Phase 3 (Year 3) — developer platform feature |
| **CO-10** | Public API | REST API for third-party integration; webhook events | Phase 2+ (Year 2–3) — platform ecosystem play |
| **CO-11** | Zigbee/Thread/Matter Gateway | Native support for non-Wi-Fi sensors; Thread border router in controller | Phase 2 (Year 2) — sensor diversity |
| **CO-12** | Installer Mobile App | Guided installation wizard: scan QR → wiring diagram → test routine → report | Phase 2 (Year 2) — installer experience optimization |

---

## 7. Functional Requirements

### 7.1 Functional Requirements Table

| ID | Feature | Description | Priority | User Story |
|---|---|---|---|---|
| **FR-001** | Device Registration | Platform Admin can register a new ESP32 controller: assign to building/apartment, verify discovered entities, apply automation blueprint | Must | As a Platform Admin, I want to register a new device so that I can add apartments to the platform quickly and consistently. |
| **FR-002** | Leak Detection | ESP32 reads water leak sensor state (DRY/WET) via GPIO. State change detected within 2 seconds of water contact. | Must | As a Resident, I want water leaks to be detected immediately so that damage is prevented. |
| **FR-003** | Debounce / False Trigger Prevention | ESPHome applies 500ms `delayed_on` filter to binary sensor. State must be stable for 500ms before triggering. | Must | As a Platform Admin, I want false triggers from condensation or momentary contact to be filtered out so that the system is trustworthy. |
| **FR-004** | Automated Valve Closure | When any leak sensor in an apartment triggers, the corresponding main water valve relay is activated within 1 second. Valve closes within 8 seconds. | Must | As a Resident, I want the water to be shut off automatically when a leak is detected so that damage is minimized even if I'm not home. |
| **FR-005** | Notifications — Telegram | When a leak is detected, send Telegram message to configured chat ID(s). Message includes: apartment identifier, sensor name, timestamp, action taken (valve closed). | Must | As a Resident, I want to be notified immediately on my phone when a leak is detected so that I can take action. |
| **FR-006** | Event Logging | Every leak event, valve operation, and sensor state change is logged with timestamp, apartment ID, and event details. Logs retained for minimum 12 months. | Must | As a Building Manager, I want a complete history of all events so that I can track incidents and demonstrate due diligence. |
| **FR-007** | Local-Only Operation | All safety-critical functions (sensor reading, valve control) operate on the local network without internet dependency. Internet required only for remote notifications and dashboard access. | Must | As a Resident, I want the system to protect my apartment even if the internet is down so that I'm never unprotected. |
| **FR-008** | Fail-Safe Valve Behavior | Valve is "normally open." If controller loses power, relay de-energizes → valve remains open (water flows). Close signal actively drives valve closed. On controller reboot, valve defaults to open (manual re-open after event). | Must | As a Resident, I want the water to continue flowing if the system loses power so that a power outage doesn't cut off my water supply. |
| **FR-009** | Apartment Model | Data structure representing: Building → Apartment → Controller → Devices (sensors, valves). Each apartment is an isolated entity. | Must | As a Platform Admin, I want to organize devices by building and apartment so that I can manage multiple installations. |
| **FR-010** | Multi-Apartment Isolation | Apartment A's resident cannot see, control, or receive notifications for Apartment B's devices. | Must | As a Resident, I want my apartment's data to be private so that my neighbors cannot see my sensor status. |
| **FR-011** | Basic User Dashboard | Web-based dashboard (Home Assistant Lovelace) showing per-apartment: sensor states (DRY/WET), valve position (OPEN/CLOSED), event history, system health. Responsive for mobile and desktop. | Must | As a Resident, I want to see my apartment's status at a glance so that I have peace of mind. |
| **FR-012** | OTA Firmware Updates | ESP32 firmware can be updated wirelessly via ESPHome OTA. Initial flash via USB; all subsequent updates over Wi-Fi. | Must | As a Platform Admin, I want to update device firmware remotely so that I can fix bugs and add features without physical access. |
| **FR-013** | Health Telemetry | Controller reports: Wi-Fi RSSI, uptime, free heap memory. Sensors report: last update time. Dashboard shows online/offline status. | Must | As a Platform Admin, I want to monitor device health remotely so that I can detect and fix issues proactively. |
| **FR-014** | Manual Valve Control | Resident can manually close or open valve via dashboard button. Physical button on controller also toggles valve. | Must | As a Resident, I want to manually control the valve so that I can close water when leaving for vacation or reopen after a resolved leak. |
| **FR-015** | System Test Mode | Installer can trigger a test sequence: simulate leak → verify valve closure → verify notification → log test event. Test events are flagged separately from real events. | Should | As an Installer, I want to test the complete system during commissioning so that I can confirm everything works before handover. |
| **FR-016** | Offline Alert | If a controller does not report for >15 minutes, Platform Admin receives alert. | Should | As a Platform Admin, I want to know when a controller goes offline so that I can investigate before the resident notices. |
| **FR-017** | Multi-User Notification | Notification can be sent to multiple recipients: resident + building manager + platform admin. Configurable per apartment. | Should | As a Building Manager, I want to receive leak alerts for all apartments I manage so that I can respond even if the resident is unavailable. |
| **FR-018** | Subscription Tier Management | Platform supports tiered feature access: Basic (local only) → AI Protect (AI features) → Total Care (priority support). Feature toggles based on subscription status. | Should | As a Platform Admin, I want to manage subscription tiers so that residents can upgrade for additional features. |
| **FR-019** | Sensor Connectivity Monitoring | System detects if a sensor has not changed state for an extended period (configurable, default 7 days) and generates a check reminder. | Could | As a Platform Admin, I want to know if a sensor might be disconnected so that I can verify it's still functional. |
| **FR-020** | Water Usage Estimation | (Phase 2) Basic water flow estimation based on valve open duration and pipe diameter. Coarse approximation, not meter-grade. | Could | As a Resident, I want to understand my water consumption patterns so that I can identify waste. |

---

## 8. Non-Functional Requirements

### 8.1 Reliability

| # | Requirement | Target | Measurement |
|---|---|---|---|
| **NFR-R1** | System uptime (controller) | >99.5% | Monthly: (total minutes - downtime minutes) / total minutes |
| **NFR-R2** | Leak detection reliability | 100% detection rate for real water contact events | Verified during commissioning test; monitored via periodic sensor test |
| **NFR-R3** | False positive rate | <1% of all sensor events | Monthly: false alarms / total events |
| **NFR-R4** | False negative rate | 0% — must never miss a real leak | Continuous monitoring; any missed detection is a critical incident |
| **NFR-R5** | Local operation guarantee | 100% of safety-critical functions operate without internet | Verified during commissioning; tested monthly |
| **NFR-R6** | MQTT message delivery | >99.9% delivery rate (QoS 1) | Broker statistics |
| **NFR-R7** | Controller auto-recovery | Controller must recover from Wi-Fi disconnection, MQTT broker restart, and HA restart without manual intervention | Tested in lab for each failure scenario |

### 8.2 Performance

| # | Requirement | Target | Measurement |
|---|---|---|---|
| **NFR-P1** | Sensor-to-MQTT latency | <100ms from GPIO change to MQTT publish | Measured via ESPHome logs |
| **NFR-P2** | Detection-to-valve latency | <1 second from sensor trigger to relay activation | End-to-end timing in automation trace |
| **NFR-P3** | Valve close time | <8 seconds from relay activation to fully closed | Physical measurement during commissioning |
| **NFR-P4** | Notification delivery | <5 seconds from trigger to Telegram message received (with internet) | Timestamp comparison: trigger time vs. message received time |
| **NFR-P5** | Dashboard load time | <2 seconds for apartment status page | Measured on typical residential broadband |
| **NFR-P6** | Controller boot time | <15 seconds from power-on to MQTT connected | Measured from power-on to first MQTT message |

### 8.3 Security

| # | Requirement | Description |
|---|---|---|
| **NFR-S1** | Encrypted Communication | ESPHome API uses encryption key. MQTT uses TLS (where supported) or at minimum username/password authentication. HTTPS for all web dashboard access. |
| **NFR-S2** | Authentication | All user-facing interfaces require authentication. Home Assistant uses built-in auth system (username/password + optional 2FA). Platform dashboard uses role-based access control (RBAC). |
| **NFR-S3** | Network Segmentation | IoT devices (ESP32, sensors) should be on a separate VLAN or dedicated IoT SSID, isolated from resident's personal devices. Documented as installation requirement. |
| **NFR-S4** | OTA Security | OTA updates are password-protected. Firmware is verified before flashing. |
| **NFR-S5** | No Cloud Dependency for Safety | Safety-critical functions (sensor → valve) operate entirely on the local network. Cloud compromise cannot affect physical safety. |
| **NFR-S6** | Data Minimization | Only essential telemetry data leaves the apartment. Raw sensor data stays local. Cloud stores: event logs, health metrics, aggregated analytics. |
| **NFR-S7** | GDPR Compliance | Resident data stored and processed in accordance with GDPR. Local processing by default. Explicit consent for cloud features. Data export and deletion supported. |

### 8.4 Scalability

| # | Requirement | Description |
|---|---|---|
| **NFR-SC1** | Apartments per Building | Platform must support at minimum 50 apartments per building on a single Home Assistant instance or logical group. |
| **NFR-SC2** | Devices per Apartment | Platform must support at minimum 10 sensors/actuators per apartment. |
| **NFR-SC3** | Concurrent Events | Platform must handle simultaneous leak events in multiple apartments without delay or failure. |
| **NFR-SC4** | Provisioning Speed | New apartment provisioning target: <15 minutes from controller power-on to fully commissioned. |
| **NFR-SC5** | Data Retention | Event logs retained for 12 months minimum. Aggregated analytics retained indefinitely. |

### 8.5 Maintainability

| # | Requirement | Description |
|---|---|---|
| **NFR-M1** | Remote Diagnostics | Platform Admin can view controller logs, sensor states, and health metrics remotely without physical access. |
| **NFR-M2** | Configuration Backup | Home Assistant configuration and ESPHome YAML files are backed up automatically (local + optional cloud). |
| **NFR-M3** | Version Tracking | Platform tracks firmware version, HA version, and automation blueprint version per apartment. |
| **NFR-M4** | Documentation | Installation guide, troubleshooting guide, and API documentation are maintained and version-controlled alongside the product. |
| **NFR-M5** | Modular Architecture | Adding a new sensor type (e.g., temperature) does not require changes to the core automation engine or platform model. |

### 8.6 Usability

| # | Requirement | Description |
|---|---|---|
| **NFR-U1** | Installer Time-to-Competence | An experienced electrician can learn to install and commission the system within 1 day (8 hours) of training. |
| **NFR-U2** | Resident Onboarding Time | A resident can access their dashboard and configure notifications within 5 minutes of receiving the QR code. |
| **NFR-U3** | Dashboard Accessibility | Dashboard is usable on mobile (phone), tablet, and desktop. Critical information (status, last event) visible without scrolling. |
| **NFR-U4** | Notification Clarity | Notifications are in plain language, not technical codes. "🚨 Water leak detected in Kitchen. Valve closed automatically. Check apartment." — not "binary_sensor.apt_12_leak_3 = ON." |

---

## 9. MVP Architecture Overview

### 9.1 Conceptual Architecture

*This section describes the conceptual architecture at a high level. Detailed technical architecture is outside the scope of the PRD and will be defined in SMART_HOME_DOC_006 — System Architecture Document.*

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        MVP SYSTEM ARCHITECTURE                             │
│                        (Conceptual — 5 Layers)                             │
│                                                                           │
│                                                                           │
│  LAYER 5: USER INTERFACES                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐    │  │
│  │  │ Resident │  │ Building │  │ Platform │  │  Installer       │    │  │
│  │  │Dashboard │  │ Manager  │  │ Admin    │  │  (Commissioning) │    │  │
│  │  │(Lovelace)│  │Dashboard │  │Dashboard │  │                  │    │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────────┬─────────┘    │  │
│  │       │             │             │                  │              │  │
│  └───────┼─────────────┼─────────────┼──────────────────┼──────────────┘  │
│          │             │             │                  │                 │
│  LAYER 4: NOTIFICATIONS & ALERTS                                          │
│  ┌───────┼─────────────┼─────────────┼──────────────────┼──────────────┐  │
│  │       └─────────────┴─────────────┴──────────────────┘              │  │
│  │                              │                                      │  │
│  │                    ┌─────────▼─────────┐                            │  │
│  │                    │  Telegram Bot     │                            │  │
│  │                    │  (Notifications)  │                            │  │
│  │                    └───────────────────┘                            │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  LAYER 3: AUTOMATION ENGINE                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  ┌──────────────────────────────────────────────────────────────┐   │  │
│  │  │                    HOME ASSISTANT                             │   │  │
│  │  │                                                               │   │  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │   │  │
│  │  │  │ Automations  │  │  Event Log   │  │ Entity State     │    │   │  │
│  │  │  │ (YAML/UI)    │  │  (Logbook)   │  │ Machine          │    │   │  │
│  │  │  └──────────────┘  └──────────────┘  └──────────────────┘    │   │  │
│  │  │                                                               │   │  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │   │  │
│  │  │  │ Dashboards   │  │ Notifications│  │ Integrations     │    │   │  │
│  │  │  │ (Lovelace)   │  │ (Telegram,   │  │ (ESPHome, MQTT,  │    │   │  │
│  │  │  │              │  │  Email)      │  │  REST)           │    │   │  │
│  │  │  └──────────────┘  └──────────────┘  └──────────────────┘    │   │  │
│  │  └──────────────────────────────────────────────────────────────┘   │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  LAYER 2: MESSAGING & COMMUNICATION                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐     │  │
│  │  │ MQTT Broker  │     │  Wi-Fi AP    │     │  Local Network   │     │  │
│  │  │ (Mosquitto)  │     │  (2.4 GHz)   │     │  (Router/Switch) │     │  │
│  │  └──────────────┘     └──────────────┘     └──────────────────┘     │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  LAYER 1: EDGE DEVICES (Physical — In Apartment)                          │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                                                                      │  │
│  │  ┌────────────────────────────┐    ┌──────────────────────────┐     │  │
│  │  │    ESP32 CONTROLLER        │    │    SENSORS & ACTUATORS   │     │  │
│  │  │    (ESPHome Firmware)      │    │                          │     │  │
│  │  │                            │    │  • Leak Sensor 1         │     │  │
│  │  │  • GPIO → Binary Sensors   │◄───│  • Leak Sensor 2         │     │  │
│  │  │  • GPIO → Relay (Switch)   │───▶│  • Leak Sensor 3         │     │  │
│  │  │  • Wi-Fi → MQTT            │    │  • Electric Ball Valve   │     │  │
│  │  │  • Health Telemetry        │    │                          │     │  │
│  │  │                            │    │  (Up to 8 sensors,       │     │  │
│  │  │  Mounted in DIN Enclosure  │    │   2 valves per controller)│    │  │
│  │  └────────────────────────────┘    └──────────────────────────┘     │  │
│  │                                                                      │  │
│  │  POWER: 12V DC DIN-Rail Power Supply → 5V Step-Down → ESP32         │  │
│  │         (All low-voltage DC inside enclosure. Safe for electrical    │  │
│  │         panel installation.)                                         │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  LAYER 0: PHYSICAL WORLD                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  Water present → Sensor detects → Controller processes → Valve      │  │
│  │  closes → Resident notified → Damage prevented                      │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 9.2 Data Flow — Leak Detection Event

```
                    LEAK EVENT DATA FLOW
                    =====================

WATER
  │
  ▼
[Leak Sensor] ──GPIO──► [ESP32 / ESPHome]
                              │
                              │ MQTT (QoS 1)
                              ▼
                        [MQTT Broker]
                        (Mosquitto)
                              │
                              │ Subscribe
                              ▼
                     [Home Assistant]
                              │
                    ┌─────────┼─────────┐
                    │         │         │
                    ▼         ▼         ▼
              [Automation] [Logbook] [Dashboard]
              executes      logs      updates
                    │         │         │
                    ▼         │         │
              ┌─────┴─────┐   │         │
              │           │   │         │
              ▼           ▼   │         │
         [Relay ON]  [Telegram]│         │
              │        Notify  │         │
              ▼           │   │         │
         [Valve         [Phone]│         │
          CLOSES]         │   │         │
                          │   │         │
                    RESIDENT   │         │
                    NOTIFIED   │         │
                               │         │
                    EVENT LOGGED FOR    │
                    AUDIT & AI TRAINING │
                                        │
                              DASHBOARD UPDATES
                              IN REAL TIME
```

### 9.3 Key Architectural Decisions (MVP)

| Decision | Choice | Rationale |
|---|---|---|
| **Edge Controller** | ESP32 DevKit (off-the-shelf) | €5–7, Wi-Fi, massive community, ESPHome native. Custom PCB is Phase 3. |
| **Firmware** | ESPHome (YAML-configured) | No C++ coding for standard functionality. OTA updates. Native HA integration. Declarative, version-controlled configuration. |
| **Automation Engine** | Home Assistant (open-source) | 2,000+ integrations, proven reliability (1M+ installs), local-first, Python-based, massive community. We productize it — we don't rebuild it. |
| **Messaging Protocol** | MQTT (Mosquitto broker) | Lightweight, reliable, industry standard for IoT. QoS levels for delivery guarantees. |
| **Notification Channel** | Telegram Bot API | Free, instant, cross-platform, well-understood by target users in Serbia/Balkans. Rich message formatting. |
| **User Interface** | Home Assistant Lovelace | Responsive, customizable, zero-additional-development for MVP. Sufficient for status display, event history, manual control. |
| **Network** | Wi-Fi 2.4 GHz (existing building network or dedicated IoT SSID) | Ubiquitous. No additional hub/hardware needed. Sufficient for sensor data (low bandwidth). For >50 devices per building, dedicated IoT network recommended. |
| **Enclosure** | 3D-printed PETG (custom design) | Rapid prototyping at near-zero tooling cost. Professional appearance. DIN-rail mountable. Iterate design in days, not months. |
| **Deployment** | Home Assistant OS on dedicated hardware (Mini PC / Raspberry Pi alternative) per building, OR Docker on existing server | Building-level HA instance provides isolation and local operation. Docker enables flexible deployment. |
| **Data Storage** | HA built-in SQLite (MVP) → PostgreSQL (Phase 2+) | SQLite is zero-config, sufficient for single-building MVP. PostgreSQL for multi-building fleet management. |

### 9.4 Network Topology — Single Building

```
┌─────────────────────────────────────────────────────────────────┐
│                    BUILDING NETWORK                               │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                    INTERNET                                  │ │
│  └────────────────────────┬────────────────────────────────────┘ │
│                           │                                       │
│                  ┌────────▼────────┐                              │
│                  │   ISP ROUTER    │                              │
│                  │  (Firewall/NAT) │                              │
│                  └────────┬────────┘                              │
│                           │                                       │
│           ┌───────────────┼───────────────┐                       │
│           │               │               │                       │
│    ┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐               │
│    │  MANAGEMENT │ │  IOT VLAN   │ │  RESIDENT   │               │
│    │  VLAN       │ │  (isolated) │ │  VLAN       │               │
│    │             │ │             │ │  (optional) │               │
│    │  • HA Server│ │  • ESP32-1  │ │             │               │
│    │  • MQTT     │ │  • ESP32-2  │ │  • Resident │               │
│    │    Broker   │ │  • ESP32-N  │ │    devices  │               │
│    │  • Admin PC │ │             │ │             │               │
│    └─────────────┘ └─────────────┘ └─────────────┘               │
│                                                                   │
│  IoT VLAN:                                                        │
│  • Isolated from internet by default (firewall rule)              │
│  • ESP32 controllers communicate only with MQTT broker             │
│    and HA server (both on Management VLAN, reachable via routing)  │
│  • No direct internet access for ESP32 devices                    │
│  • HA server has controlled internet access (Telegram API,        │
│    remote dashboard relay, OTA updates)                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. Acceptance Criteria

### 10.1 Core Feature — Leak Protection

**The system is considered READY for commercial deployment when:**

#### AC-1: Leak Detection

```
GIVEN:    A water leak sensor is installed and the system is armed
WHEN:     Water makes continuous contact with the sensor electrodes for >500ms
THEN:     • The sensor state changes from DRY to WET within 2 seconds
          • This state change is reflected in Home Assistant within 1 second
          • The event is logged with timestamp, sensor ID, and apartment ID
```

#### AC-2: Automated Valve Closure

```
GIVEN:    A leak sensor has triggered (state = WET)
WHEN:     The Home Assistant automation executes
THEN:     • The valve relay is activated within 1 second of automation trigger
          • The electric ball valve completes closure within 8 seconds
          • The valve state is reported as CLOSED in the dashboard
          • The valve physically prevents water flow (verified by flow test)
```

#### AC-3: User Notification

```
GIVEN:    A leak has been detected and the valve has been closed
WHEN:     The notification service is called
THEN:     • A Telegram message is delivered to the configured chat ID
          • The message includes:
            - Alert emoji/indicator
            - Apartment identifier
            - Sensor name/location (e.g., "Kitchen Sink")
            - Timestamp of detection
            - Action taken (e.g., "Valve CLOSED automatically")
            - Recommended next step (e.g., "Check apartment immediately")
          • Message is delivered within 10 seconds of event (with internet connectivity)
```

#### AC-4: Local Operation (No Internet)

```
GIVEN:    The building's internet connection is DOWN
WHEN:     A leak is detected
THEN:     • The valve closes automatically (Steps AC-1 and AC-2 pass)
          • The event is logged locally
          • When internet is restored, queued notification is sent
          • The notification includes the original event timestamp
```

#### AC-5: System Health Monitoring

```
GIVEN:    The system has been operational for 30 days
WHEN:     The Platform Admin reviews the health dashboard
THEN:     • Controller uptime is displayed (target: >99.5%)
          • Total leak events (real and test) are listed with dates
          • Any offline periods >5 minutes are flagged
          • Wi-Fi signal strength trend is available
```

#### AC-6: Installation & Commissioning

```
GIVEN:    An electrician has completed physical installation (mounting, wiring)
WHEN:     The controller is powered on and registered in the platform
THEN:     • All sensors appear as entities in Home Assistant within 2 minutes
          • The valve appears as a controllable switch
          • The commissioning test (wetting each sensor) triggers the correct automation
          • The test notification is received
          • The apartment status shows "ACTIVE — Monitoring"
```

#### AC-7: Multi-Apartment Isolation

```
GIVEN:    Apartment 12 and Apartment 14 are both on the platform
WHEN:     Apartment 12's resident logs into the dashboard
THEN:     • Resident sees ONLY Apartment 12's sensors, valve, and event history
          • Resident CANNOT see Apartment 14's devices or data
          • A leak in Apartment 14 does NOT trigger a notification to Apartment 12's resident
```

#### AC-8: False Alarm Resistance

```
GIVEN:    The system has been operational for 60 days
WHEN:     All events in the period are reviewed
THEN:     • False positive rate is <1% (false alarms / total events)
          • Zero false negatives (no real leak missed)
```

### 10.2 Developer Pilot — Acceptance Criteria

```
GIVEN:    A developer partner has signed for a pilot building (10–30 apartments)
WHEN:     All apartments are installed and commissioned
THEN:     • Installation time per apartment averages <3 hours
          • 100% of apartments pass commissioning test on first attempt
          • Developer receives access to building-level dashboard
          • Developer sales team is trained to present "Smart Apartment" to buyers
          • At least 60% of residents opt into subscription (free trial or paid)
```

---

## 11. MVP Success Metrics

### 11.1 Technical Metrics

| # | Metric | Target | Measurement Method | Frequency |
|---|---|---|---|---|
| **TM-1** | System Uptime | >99.5% | Controller online minutes / total minutes | Monthly |
| **TM-2** | Leak Detection Latency | <2 seconds (water contact → sensor state change) | Timestamped GPIO event vs. MQTT message | Per event |
| **TM-3** | Valve Closure Latency | <8 seconds (sensor trigger → valve fully closed) | Timestamped automation trigger vs. valve state change | Per event |
| **TM-4** | Notification Delivery Time | <10 seconds (event → Telegram message received) | Timestamp comparison | Per event |
| **TM-5** | False Positive Rate | <1% | False alarms / total events | Monthly |
| **TM-6** | False Negative Rate | 0% | Any missed real leak = critical incident | Continuous |
| **TM-7** | MQTT Message Delivery Rate | >99.9% | Broker delivery statistics | Monthly |
| **TM-8** | Controller Auto-Recovery Success | 100% | Successful reconnection after simulated Wi-Fi outage | Monthly test |
| **TM-9** | OTA Update Success Rate | >99% | Successful updates / total update attempts | Per update cycle |
| **TM-10** | Provisioning Time per Apartment | <15 minutes | Timed from controller power-on to "ACTIVE" status | Per apartment |

### 11.2 Business Metrics

| # | Metric | Target (Year 1) | Measurement Method |
|---|---|---|---|
| **BM-1** | Apartments Installed | 20–30 | Cumulative count of commissioned apartments |
| **BM-2** | Developer Partnerships | 1 pilot (5–15 units) | Signed contracts |
| **BM-3** | Total Revenue | €10,000–20,000 | Sum of hardware + installation + subscription revenue |
| **BM-4** | Subscription Attach Rate | >60% of installed apartments | Active subscribers / total installed apartments |
| **BM-5** | Customer Satisfaction (NPS) | >50 | Survey at 30 days post-installation |
| **BM-6** | Installation Time (Average) | <3 hours per apartment | Measured from arrival to commissioning complete |
| **BM-7** | Referral Rate | >20% of customers refer another customer | Tracked via referral codes and customer surveys |
| **BM-8** | Prevented Damage Incidents | Documented cases where system prevented real damage | Case studies, customer testimonials |

### 11.3 Learning Metrics (Non-Target — Data Collection)

*These metrics are collected to inform product development, not as success/failure criteria:*

| # | Metric | Purpose |
|---|---|---|
| **LM-1** | Most common sensor trigger locations | Inform sensor placement recommendations for future installations |
| **LM-2** | Typical false alarm scenarios | Train AI model for false alarm reduction (Phase 2) |
| **LM-3** | Wi-Fi reliability patterns | Inform networking requirements and controller improvements |
| **LM-4** | Resident dashboard usage frequency | Understand user engagement; inform UX investment |
| **LM-5** | Subscription tier preference | Inform pricing and packaging for Phase 2 |
| **LM-6** | Common support requests | Improve documentation, automation, and self-service |

### 11.4 Go/No-Go Criteria for Phase 2

*At the end of MVP (12 months or 30 apartments, whichever comes first), the following criteria determine whether we proceed to Phase 2 (expansion) with confidence:*

| # | Criterion | Go Threshold | No-Go Threshold |
|---|---|---|---|
| **G1** | Technical reliability proven | >99% uptime; <2% false positive rate; 0 false negatives | Any critical failure (missed real leak) OR >5% false positive rate |
| **G2** | Customer value validated | NPS >50; >80% of customers say they "feel safer" | NPS <20; >30% of customers would not recommend |
| **G3** | Developer channel viable | At least 1 developer pilot completed with positive feedback | No developer interest after approaching 10+ developers |
| **G4** | Unit economics work | Hardware margin >30%; installation margin >50% | Negative gross margin on hardware or installation |
| **G5** | Subscription demand exists | >50% attach rate on subscriptions | <20% attach rate after 3 months of offering |
| **G6** | Platform scales operationally | Provisioning <15 min/apartment; remote diagnostics functional | Manual per-apartment management unsustainable |

---

## 12. Product Roadmap

### 12.1 High-Level Product Evolution

```
PHASE 1: PROTECT (Year 1) — MVP
  ┌─────────────────────────────────────────────────────────────┐
  │  Water Leak Detection → Auto Shutoff → Notifications        │
  │                                                             │
  │  Hardware:  ESP32 + Leak Sensors + Relay + 1 Valve          │
  │  Software:  ESPHome + HA + MQTT + Telegram                  │
  │  Platform:  Device Registration + Apartment Model +         │
  │             Basic Admin Dashboard                           │
  │                                                             │
  │  Target:    20–30 apartments, 1 developer pilot             │
  │  Revenue:   €10K–20K                                        │
  │  Theme:     "Prevent the preventable."                      │
  └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
PHASE 2: COMFORT (Year 2)
  ┌─────────────────────────────────────────────────────────────┐
  │  Climate Monitoring → Energy Optimization → Multi-Valve     │
  │                                                             │
  │  Hardware:  + Temp/Humidity Sensors + Energy Monitoring     │
  │             + 2–3 Valves per Apartment                      │
  │  Software:  + AI Anomaly Detection (Phase 1)                │
  │             + Energy Analytics Dashboard                    │
  │             + Basic Predictive Alerts                       │
  │  Platform:  + Multi-Building Dashboard                      │
  │             + Subscription Management                       │
  │             + Building Manager Portal                       │
  │                                                             │
  │  Target:    100–150 apartments, 3–5 developer partners      │
  │  Revenue:   €60K–80K                                        │
  │  Theme:     "The building adapts to how people live."       │
  └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
PHASE 3: OPTIMIZATION (Year 3)
  ┌─────────────────────────────────────────────────────────────┐
  │  AI Prediction → Fleet Learning → Mobile App                │
  │                                                             │
  │  Hardware:  + Air Quality (CO₂, VOC, PM)                    │
  │             + Custom PCB (cost reduction)                   │
  │             + Matter/Thread Support                         │
  │  Software:  + Predictive Maintenance AI                     │
  │             + Natural Language Interface                    │
  │             + Native Mobile App (iOS/Android)               │
  │  Platform:  + Developer White-Label Dashboard               │
  │             + Public API                                     │
  │             + Fleet Management                              │
  │                                                             │
  │  Target:    350–500 apartments, 5–8 developer partners      │
  │  Revenue:   €160K–190K                                      │
  │  Theme:     "Fix it before it breaks."                      │
  └─────────────────────────────────────────────────────────────┘
                              │
                              ▼
PHASE 4: AUTONOMOUS INTELLIGENCE (Year 4–5)
  ┌─────────────────────────────────────────────────────────────┐
  │  Multi-Agent AI → Self-Optimizing Buildings → Fleet AI      │
  │                                                             │
  │  Hardware:  Purpose-built Edge AI Controllers               │
  │  Software:  + Federated Learning across buildings           │
  │             + Autonomous building optimization              │
  │             + Cross-building anomaly detection              │
  │  Platform:  + Regional partner network                      │
  │             + Platform licensing model                      │
  │             + Insurance & energy market integrations        │
  │                                                             │
  │  Target:    1,200–2,400 apartments, 10+ developer partners  │
  │  Revenue:   €530K–670K                                      │
  │  Theme:     "Buildings that learn from each other."         │
  └─────────────────────────────────────────────────────────────┘
```

### 12.2 Feature Rollout Timeline

| Feature | MVP (Y1) | Phase 2 (Y2) | Phase 3 (Y3) | Phase 4 (Y4–5) |
|---|---|---|---|---|
| **Leak Detection + Auto Shutoff** | ✅ | — | — | — |
| **Telegram Notifications** | ✅ | — | — | — |
| **Basic Dashboard** | ✅ | — | — | — |
| **Device Registration** | ✅ | — | — | — |
| **OTA Updates** | ✅ | — | — | — |
| **Temperature/Humidity Monitoring** | Should | ✅ | — | — |
| **Energy Monitoring** | — | ✅ | — | — |
| **Multi-Valve Support** | Should | ✅ | — | — |
| **Multi-Building Dashboard** | — | ✅ | — | — |
| **AI Anomaly Detection** | — | ✅ | ✅ (advanced) | ✅ (fleet) |
| **Email Notifications** | Should | ✅ | — | — |
| **Resident Self-Service Portal** | — | ✅ | ✅ (app) | — |
| **Air Quality Monitoring** | — | — | ✅ | — |
| **Native Mobile App** | — | — | ✅ | — |
| **Voice Assistant Integration** | — | — | ✅ | — |
| **Custom PCB** | — | — | ✅ | ✅ (v2) |
| **Matter/Thread Support** | — | — | ✅ | — |
| **Public API** | — | — | ✅ | ✅ |
| **Predictive Maintenance AI** | — | — | ✅ | ✅ |
| **Natural Language Interface** | — | — | ✅ | ✅ |
| **Federated Fleet Learning** | — | — | — | ✅ |
| **Insurance Integration** | — | — | ✅ | ✅ |
| **Regional Partner Network** | — | — | — | ✅ |

---

## 13. Backlog Foundation

### 13.1 MVP Epic

**Epic: Smart Leak Protection (MVP)**

> As a **resident**, I want my apartment to be protected from water damage by an intelligent system that detects leaks, shuts off the water automatically, and notifies me immediately — so that I have peace of mind whether I'm home or away.

### 13.2 User Stories — MVP

#### Epic 1: Smart Leak Protection

| Story ID | User Story | Acceptance Criteria | Priority | Persona |
|---|---|---|---|---|
| **US-001** | As a **homeowner**, I want leak sensors to detect water immediately so that I can prevent damage. | Sensor detects water within 2 seconds; state changes to WET; false triggers <1%. | Must | P1 (Nikola) |
| **US-002** | As a **homeowner**, I want the water valve to close automatically when a leak is detected so that damage is minimized even if I'm not home. | Valve closes within 8 seconds of detection; works without internet; fail-safe (power loss = valve open). | Must | P1 (Nikola) |
| **US-003** | As a **homeowner**, I want to receive an instant notification on my phone when a leak is detected so that I know what happened and what was done. | Telegram message delivered within 10 seconds; includes apartment, sensor location, timestamp, action taken. | Must | P1 (Nikola) |
| **US-004** | As a **homeowner**, I want to see my apartment's status (sensors, valve, events) on a simple dashboard so that I have peace of mind when I check. | Dashboard shows all sensors (DRY/WET), valve position, recent events; mobile-responsive. | Must | P1 (Nikola) |
| **US-005** | As a **homeowner**, I want to manually close the water valve from my phone so that I can shut off water when I leave for vacation. | Manual open/close button on dashboard; physical button on controller also works. | Must | P1 (Nikola) |

| Story ID | User Story | Acceptance Criteria | Priority | Persona |
|---|---|---|---|---|
| **US-006** | As an **installer**, I want a standardized device provisioning process so that I can deploy each apartment quickly and consistently. | Register controller → assign to apartment → verify entities → apply automation → test. Target: <15 min. | Must | P4 (Dejan) |
| **US-007** | As an **installer**, I want clear, illustrated installation documentation so that I can install the system correctly without guessing. | Step-by-step guide with wiring diagrams, photos, testing checklist. Electrician can follow without prior experience. | Must | P4 (Dejan) |
| **US-008** | As an **installer**, I want to run a system test after installation so that I can confirm everything works before I leave. | Test mode: wet each sensor → verify valve closes → verify notification → log test result. | Should | P4 (Dejan) |

| Story ID | User Story | Acceptance Criteria | Priority | Persona |
|---|---|---|---|---|
| **US-009** | As a **developer**, I want a building-level dashboard showing the status of all apartments so that I can demonstrate the value to buyers. | Dashboard shows apartment list with status indicators, sensor counts, valve states. Accessible on tablet for sales presentations. | Must | P2 (Marko) |
| **US-010** | As a **developer**, I want smart apartment packages to be clearly defined and priced so that I can offer them to buyers with confidence. | Package definitions (Basic/Plus/Premium) with sensor counts, features, and per-unit pricing. Sales brochure included. | Must | P2 (Marko) |

| Story ID | User Story | Acceptance Criteria | Priority | Persona |
|---|---|---|---|---|
| **US-011** | As a **building manager**, I want to see all apartments on one screen with color-coded status so that I can quickly identify issues. | Dashboard: building name, apartment count, online/offline/warning status per apartment. Green/Yellow/Red indicators. | Should | P3 (Jelena) |
| **US-012** | As a **building manager**, I want to receive leak alerts for all apartments I manage so that I can respond if the resident is unavailable. | Alert includes apartment number, sensor location, time, action taken. Configurable per building. | Should | P3 (Jelena) |

| Story ID | User Story | Acceptance Criteria | Priority | Persona |
|---|---|---|---|---|
| **US-013** | As a **platform admin**, I want a fleet health dashboard so that I can monitor all installations from one screen. | API-based dashboard showing: all buildings, apartments, controller online/offline, sensor health, recent events. | Must | P5 (Ana) |
| **US-014** | As a **platform admin**, I want to push OTA firmware updates to controllers remotely so that I can fix bugs without physical access. | Select controller(s) → compile new ESPHome firmware → push OTA update → verify success. Rollback on failure. | Must | P5 (Ana) |
| **US-015** | As a **platform admin**, I want to receive alerts when a controller goes offline so that I can investigate before the resident notices. | Controller offline >15 minutes → alert to admin dashboard + Telegram. | Should | P5 (Ana) |

#### Epic 2: Platform Foundation (Parallel to Epic 1)

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| **US-016** | As a **platform admin**, I want to model buildings and apartments in the platform so that devices are organized logically. | Create Building → Add Apartments → Assign Controllers → View hierarchy. | Must |
| **US-017** | As a **platform admin**, I want role-based access control so that residents, building managers, and admins see only what they're authorized to see. | Roles: Resident (own apartment), Building Manager (assigned buildings), Admin (all). | Must |
| **US-018** | As a **platform admin**, I want automated configuration backups so that we can recover quickly from hardware failure. | Daily backup of HA config + ESPHome YAML. Stored locally + optional cloud. Restore process documented. | Should |

### 13.3 Story Map (MVP — Must Have)

```
MVP RELEASE
│
├── EPIC 1: SMART LEAK PROTECTION
│   │
│   ├── Sprint 1: Core Detection & Response
│   │   ├── US-001: Leak sensor detects water
│   │   ├── US-002: Valve closes automatically
│   │   └── US-003: Telegram notification sent
│   │
│   ├── Sprint 2: User Interface
│   │   ├── US-004: Resident dashboard
│   │   └── US-005: Manual valve control
│   │
│   ├── Sprint 3: Installation & Provisioning
│   │   ├── US-006: Device provisioning process
│   │   └── US-007: Installation documentation
│   │
│   └── Sprint 4: Multi-Apartment
│       ├── US-009: Developer building dashboard
│       └── US-010: Package definitions & pricing
│
├── EPIC 2: PLATFORM FOUNDATION
│   │
│   ├── Sprint 1: Data Model & Core
│   │   └── US-016: Building/apartment model
│   │
│   ├── Sprint 2: Admin Operations
│   │   ├── US-013: Fleet health dashboard
│   │   └── US-014: OTA update management
│   │
│   └── Sprint 3: Security & Multi-Tenancy
│       └── US-017: Role-based access control
│
└── SPRINT 5: Integration, Testing, Documentation
    ├── End-to-end system test (all acceptance criteria)
    ├── Installation guide finalization
    ├── Developer sales materials
    └── MVP release candidate
```

### 13.4 Backlog — Phase 2 (Post-MVP Preview)

*These stories are defined at a high level for planning purposes. Detailed acceptance criteria will be written during Phase 2 planning.*

| Story ID | Epic | User Story | Dependencies |
|---|---|---|---|
| **US-101** | Climate Monitoring | As a resident, I want temperature and humidity monitoring so that I can ensure my apartment is comfortable and detect HVAC issues. | Additional sensors (BME280) |
| **US-102** | Energy Monitoring | As a resident, I want to see my electricity consumption so that I can identify waste and reduce my bills. | CT clamp energy meter hardware |
| **US-103** | Multi-Valve Control | As a resident, I want separate valves for hot water, cold water, and heating circuits so that I have granular control. | Additional valves + relay channels |
| **US-104** | AI Anomaly Detection | As a resident, I want the system to learn normal patterns and alert me to unusual sensor behavior. | 6+ months of training data |
| **US-105** | Building Manager Portal | As a building manager, I want a dedicated portal with multi-building dashboard, maintenance scheduling, and monthly reports. | Multi-building data aggregation |
| **US-106** | Subscription Management | As a platform admin, I want to manage subscription tiers, billing, and feature toggles. | Payment integration |
| **US-201** | Mobile App (Native) | As a resident, I want a native mobile app with push notifications for a better experience than a web dashboard. | B2C user base >500 |
| **US-202** | Predictive Maintenance | As a building manager, I want AI to predict equipment failures before they happen. | AI models + operational data |
| **US-203** | Voice Assistant | As a resident, I want to ask "Is my apartment safe?" and get an answer from my voice assistant. | Voice platform API integration |

---

## 14. Verification Checklist

| # | Requirement | Status |
|---|---|---|
| 1 | **Product Overview defined** — name, version, description, strategic goal | ✅ Section 1 |
| 2 | **Product Goals defined** — business goals, user goals, technical goals | ✅ Section 2 |
| 3 | **Non-Goals defined** — explicit list of what MVP does NOT include with rationale | ✅ Section 3 |
| 4 | **User Personas created** — minimum 5 personas with pain points, goals, triggers | ✅ Section 4 |
| 5 | **User Journeys documented** — primary use cases with step-by-step flows and success criteria | ✅ Section 5 |
| 6 | **MVP Scope defined** — Must Have / Should Have / Could Have with clear prioritization | ✅ Section 6 |
| 7 | **Functional Requirements included** — structured table with ID, feature, description, priority, user story | ✅ Section 7 |
| 8 | **Non-Functional Requirements included** — reliability, performance, security, scalability, maintainability, usability | ✅ Section 8 |
| 9 | **MVP Architecture Overview included** — conceptual architecture diagram, data flow, key decisions | ✅ Section 9 |
| 10 | **Acceptance Criteria included** — GIVEN/WHEN/THEN format for core features and developer pilot | ✅ Section 10 |
| 11 | **MVP Success Metrics defined** — technical metrics, business metrics, learning metrics, go/no-go criteria | ✅ Section 11 |
| 12 | **Product Roadmap included** — Phase 1–4 evolution, feature rollout timeline | ✅ Section 12 |
| 13 | **Backlog Foundation created** — epic, user stories with acceptance criteria, story map, Phase 2 preview | ✅ Section 13 |
| 14 | **No code written** | ✅ Compliance verified |
| 15 | **No hardware design (PCB, schematics)** | ✅ Compliance verified |
| 16 | **No database schema design** | ✅ Compliance verified |
| 17 | **No UI mockups (beyond conceptual architecture)** | ✅ Compliance verified |
| 18 | **No specific component selection (beyond architecture concepts)** | ✅ Compliance verified |
| 19 | **No production deployment architecture** | ✅ Compliance verified |

---

## Appendix A: Document Governance

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **TASK_ID** | SMART_HOME_DOC_005 |
| **Date** | 2026-07-28 |
| **Author** | Product Team |
| **Status** | Draft — Product Definition |
| **Classification** | Internal / Product Team |
| **Previous Documents** | DOC_001 (Product Vision), DOC_002 (Market Analysis), DOC_003 (Competitor Analysis), DOC_004 (Business Plan) |
| **Next Document** | SMART_HOME_DOC_006 — System Architecture Document |

## Appendix B: Document Dependencies & Traceability

| PRD Section | References | Source Document |
|---|---|---|
| Product Overview | Product name, vision, elevator pitch | DOC_001 — Product Vision §1–2 |
| Product Goals | Business goals, user goals, beachhead strategy | DOC_001 §7, DOC_004 §2–3 |
| Non-Goals | MVP philosophy, scope exclusions | DOC_001 §7.1, DOC_004 §5 |
| User Personas | Customer segments, archetypes | DOC_001 §5, DOC_002 §9 |
| User Journeys | Use cases, system behavior | DOC_001 §4.2, §7.2–7.4 |
| MVP Scope | Feature prioritization, packages | DOC_001 §7.3, DOC_004 §3.2 |
| Functional Requirements | Feature specifications | New — derived from user journeys |
| Non-Functional Requirements | Reliability, security, performance targets | DOC_002 §7 (edge computing), DOC_003 §5 (HA/ESPHome capabilities) |
| Architecture Overview | Conceptual layers, data flow | DOC_001 §4.1, DOC_003 §5 (HA/ESPHome architecture) |
| Success Metrics | Technical KPIs, business KPIs | DOC_002 §11 (Phase 1 success metrics), DOC_004 §9 |
| Product Roadmap | Phase evolution | DOC_001 §9.2, DOC_004 §8 |
| Backlog | User stories, epics | DOC_004 §3 (revenue streams → product packages) |

## Appendix C: Glossary — Product Terms

| Term | Definition |
|---|---|
| **Apartment Model** | Data structure: Building → Apartment → Controller → Devices. The organizational hierarchy of the platform. |
| **Automation Blueprint** | A pre-configured Home Assistant automation template. Install once, apply to multiple apartments. |
| **Commissioning** | The process of testing and activating a newly installed system: verify all sensors, trigger test, confirm notifications, set status to ACTIVE. |
| **Controller** | The ESP32 device mounted in the electrical panel. Runs ESPHome firmware. Reads sensors, controls relays, communicates via MQTT. |
| **Debounce** | A filter that requires a signal to be stable for a minimum time before registering. Prevents false triggers from momentary contact (e.g., 500ms for leak sensors). |
| **DIN-Rail** | Standard European mounting rail for electrical enclosures (35mm wide). Our controller enclosure clips onto a DIN rail. |
| **Entity** | In Home Assistant, a single data point: a sensor reading, a switch state, a binary input. Every device is represented as one or more entities. |
| **ESPHome** | Open-source firmware framework for ESP32/ESP8266. Configured via YAML. Compiles to firmware. Native Home Assistant integration. |
| **Fail-Safe** | Design principle: system defaults to a safe state on failure. Our valve is "normally open" — power loss = valve open = water flows. Closing the valve requires active power. |
| **Lovelace** | Home Assistant's dashboard UI framework. Responsive, card-based, YAML-configurable. |
| **MQTT** | Message Queuing Telemetry Transport. Lightweight publish/subscribe messaging protocol. Industry standard for IoT. |
| **OTA (Over-the-Air)** | Firmware update delivered wirelessly (via Wi-Fi). No USB cable or physical access required after initial flash. |
| **Provisioning** | The process of registering a new controller, assigning it to an apartment, verifying entities, and applying automations. |
| **Smart Apartment Package** | A pre-defined bundle of hardware + software sold to developers or homeowners. Basic (leak only), Plus (+ climate), Total (+ energy + AI). |
| **Telemetry** | Health data reported by the controller: Wi-Fi signal strength, uptime, memory usage. Used for remote diagnostics. |

---

## Appendix D: References

- Product Vision: [01_Product_Vision/product_vision.md](../01_Product_Vision/product_vision.md)
- Market Analysis: [02_Business_Analysis/market_analysis.md](../02_Business_Analysis/market_analysis.md)
- Competitor Analysis: [03_Competitor_Analysis/competitor_analysis.md](../03_Competitor_Analysis/competitor_analysis.md)
- Business Plan: [08_Business_Plan/business_plan.md](../08_Business_Plan/business_plan.md)
- Home Assistant: https://www.home-assistant.io/
- ESPHome: https://esphome.io/
- MQTT (Mosquitto): https://mosquitto.org/
- Telegram Bot API: https://core.telegram.org/bots/api

---

*This document defines WHAT we are building in the MVP — the features, the users, the journeys, the scope, and the success criteria. It does not define HOW we build it. The HOW — system architecture, hardware specifications, software design, communication protocols, security implementation, and deployment architecture — is the subject of the next document:*

**SMART_HOME_DOC_006 — System Architecture Document**

*With the completion of this PRD, the Product Definition Layer is now complete:*

- ✅ *DOC_001 — Product Vision*
- ✅ *DOC_002 — Market Analysis*
- ✅ *DOC_003 — Competitor Analysis*
- ✅ *DOC_004 — Business Plan*
- ✅ *DOC_005 — Product Requirements Document*

*The next phase — Technical Architecture — begins with DOC_006.*
