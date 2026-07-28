# Product Vision Document

## AI Smart Home Automation Platform

---

**Document Version:** 1.0  
**Date:** 2026-07-28  
**Author:** Product Team  
**Status:** Draft — Foundation Document  
**Classification:** Internal / Investor-Ready

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Vision Statement](#2-vision-statement)
3. [Market Problem](#3-market-problem)
4. [Solution Description](#4-solution-description)
5. [Target Customers](#5-target-customers)
6. [Value Proposition](#6-value-proposition)
7. [MVP Concept](#7-mvp-concept)
8. [Business Opportunities](#8-business-opportunities)
9. [Long-Term Vision](#9-long-term-vision)

---

## 1. Product Overview

### 1.1 Product Name

**AI Smart Home Automation Platform**

*Working tagline:* "AI-Powered Intelligent Building Automation Platform"

### 1.2 Product Category

**B2B/B2C IoT Automation Platform** — System Integration + AI Automation Layer

### 1.3 Elevator Pitch

> We do not sell smart light bulbs. We sell **intelligent building infrastructure** — a unified platform where sensors, edge controllers, and AI agents work together to prevent accidents, reduce operating costs, and keep building owners connected to their properties 24/7.

### 1.4 One-Sentence Description

An open, AI-driven platform that unifies IoT sensors, ESP32 edge controllers, Home Assistant automation, and AI agents into a single intelligent infrastructure layer for apartments, homes, and small commercial buildings.

### 1.5 Core Components

| Layer | Role |
|---|---|
| **Physical Layer** | Sensors, actuators, valves, relays |
| **Edge Layer** | ESP32 controllers running ESPHome |
| **Network Layer** | Wi-Fi, MQTT, Zigbee, Matter-ready |
| **Automation Layer** | Home Assistant — rules, scenes, triggers |
| **AI Layer** | Predictive analytics, anomaly detection, natural language control |
| **Business Layer** | Multi-tenant dashboard, alerts, subscription management |

---

## 2. Vision Statement

### 2.1 Vision

> To become the leading open-platform integrator of AI-powered building automation in Eastern Europe and the Balkans — starting with a single sensor and scaling to entire buildings.

### 2.2 Mission

To make intelligent building automation **accessible, affordable, and AI-driven** for every apartment, home, and small commercial property — not just luxury villas.

### 2.3 Core Philosophy

| Principle | Meaning |
|---|---|
| **Open by Default** | We build on open standards (ESPHome, Home Assistant, MQTT, Matter). No walled gardens. |
| **Start Small, Scale Big** | From one leak sensor to a 50-apartment building on the same platform. |
| **AI as a Differentiator** | Automation is not about "turn on lights by voice." It's about preventing floods before they happen. |
| **Integrator, Not Manufacturer** | We do not invent new sensors. We integrate, configure, install, and maintain the best available components — and wrap them in AI intelligence. |
| **Revenue-Driven Engineering** | Every feature ties to a monetizable outcome. No technology for technology's sake. |

### 2.4 Strategic Positioning

```
┌─────────────────────────────────────────────────────────┐
│               THE MARKET TODAY                           │
│                                                         │
│  Apple HomeKit ─── "Control devices"                    │
│  Google Home   ─── "Voice assistant"                    │
│  Amazon Alexa  ─── "Shopping + control"                 │
│  KNX/Loxone    ─── "Expensive wired automation"         │
│                                                         │
│                      VS                                  │
│                                                         │
│  US ─── "Intelligent Building Infrastructure"           │
│                                                         │
│  • Process automation, not device control               │
│  • AI-driven prevention, not reactive commands          │
│  • Open platform, not vendor lock-in                    │
│  • Affordable for mid-market, not just luxury           │
│  • Building-wide intelligence, not room-by-room         │
└─────────────────────────────────────────────────────────┘
```

---

## 3. Market Problem

### 3.1 The Three Core Problems

#### Problem 1: Smart Homes Are Still Dumb

Most "smart home" systems today are little more than **remote controls with a mobile app.**

| What Users Get | What Users Actually Need |
|---|---|
| Turn on lights from phone | Lights that adapt to occupancy and time of day |
| Voice-controlled speaker | A system that detects a water leak and shuts off the valve |
| Motion sensor → notification | Motion sensor → AI analysis → predictive action |
| 5 different apps for 5 devices | One unified dashboard |

**Root cause:** The market sells *devices*, not *outcomes*.

#### Problem 2: Developers Leave Money on the Table

Residential developers (especially in Eastern Europe/Balkans) install **only basic infrastructure:**

| What They Install | What They Could Install |
|---|---|
| Video intercom | + Leak detection |
| Basic heating control | + Per-room climate optimization |
| Smoke detector (standalone) | + Integrated safety system |
| — | + AI monitoring subscription |

**The bigger loss:** After the apartment is sold, the developer **loses all contact with the resident.** There is no ongoing service relationship, no recurring revenue, no platform for future upgrades.

#### Problem 3: Property Managers Operate Blind

Building managers discover problems **when tenants complain** — not when systems detect them.

| Current State | Desired State |
|---|---|
| "Apartment 34 called — water is dripping from the ceiling" | "Leak sensor in Apt 34 triggered. Valve closed automatically. Maintenance dispatched." |
| Manual boiler room inspection once per week | Continuous monitoring with anomaly alerts |
| Paper logbooks | Digital audit trail + predictive maintenance |

### 3.2 Market Pain Quantification

| Pain Point | Annual Cost (per 100-unit building) |
|---|---|
| Water damage from undetected leaks | €15,000–€80,000 in repairs |
| Energy waste from unoptimized heating | €8,000–€25,000 |
| Emergency call-outs (reactive) | €3,000–€10,000 |
| Tenant churn due to comfort complaints | 5–15% vacancy increase |

**Source:** Industry estimates, insurance claim data, property management interviews (to be validated in Phase 1).

### 3.3 Why Now?

1. **ESP32/ESPHome maturity** — Microcontrollers are powerful, cheap ($3–7), and easy to flash. The hardware barrier has collapsed.
2. **Home Assistant adoption** — The open-source automation platform has crossed 1M+ active installations. It is stable, well-documented, and has a massive community.
3. **AI/LLM capability leap** — AI agents can now reason about sensor data, generate automation rules, and communicate with residents in natural language. This was science fiction 3 years ago.
4. **Matter standard rollout** — The industry is finally converging on interoperability. Early mover advantage in Matter + AI integration is up for grabs.
5. **Eastern Europe is underserved** — Most smart home companies target Germany/France/UK. The Balkan and Eastern European market is wide open for a local integrator with AI capabilities.
6. **3D printing accessibility** — Custom enclosures, DIN-rail mounts, and sensor housings can be prototyped in-house for €200–400. Small-batch manufacturing is feasible without large upfront tooling costs.

---

## 4. Solution Description

### 4.1 The Platform Architecture

```
                        ┌──────────────────────┐
                        │    USER INTERFACES    │
                        │  Mobile • Web • Voice │
                        └──────────┬───────────┘
                                   │
                        ┌──────────▼───────────┐
                        │     AI AGENT LAYER    │
                        │  Anomaly Detection   │
                        │  Predictive Alerts    │
                        │  NLP Commands         │
                        │  Automation Suggestions│
                        └──────────┬───────────┘
                                   │
                        ┌──────────▼───────────┐
                        │   AUTOMATION ENGINE   │
                        │  Home Assistant Core  │
                        │  Rules • Scenes • MQTT│
                        └──────────┬───────────┘
                                   │
            ┌──────────────────────┼──────────────────────┐
            │                      │                      │
    ┌───────▼───────┐     ┌───────▼───────┐     ┌───────▼───────┐
    │  ESP32 Node 1  │     │  ESP32 Node 2  │     │  ESP32 Node N  │
    │  Leak Sensors   │     │  Climate       │     │  Security       │
    └───────┬───────┘     └───────┬───────┘     └───────┬───────┘
            │                      │                      │
    ┌───────▼──────────────────────▼──────────────────────▼───────┐
    │                     PHYSICAL WORLD                          │
    │  Water • Temperature • Humidity • CO₂ • Doors • Energy • …  │
    └─────────────────────────────────────────────────────────────┘
```

### 4.2 How It Works — The Water Leak Example

This is the **reference use case** that demonstrates the full value chain:

```
Step 1: WATER APPEARS
  Water pools on the floor near the washing machine.

Step 2: SENSOR DETECTS
  A €2 water sensor changes resistance → GPIO signal to ESP32.

Step 3: EDGE PROCESSES
  ESP32 running ESPHome reads the binary sensor state: "LEAK".

Step 4: MESSAGE SENT
  ESP32 sends MQTT message over Wi-Fi to Home Assistant.
  Latency: < 500ms from detection to message delivery.

Step 5: AUTOMATION TRIGGERS
  Home Assistant executes the automation:
  • Close electric ball valve (via relay on GPIO)
  • Send Telegram alert: "🚨 Water leak detected in Apartment 12"
  • Log event to database

Step 6: AI LAYER ANALYZES
  AI agent reviews the event:
  • Was this a false alarm? (sensor history check)
  • Is the valve confirmed closed? (current sensor on valve)
  • Should building maintenance be notified? (severity assessment)
  • Pattern detection: "3 leaks in this zone in 2 weeks → pipe inspection recommended"

Step 7: HUMAN NOTIFIED
  Resident gets: "Leak detected and stopped. Valve closed. No further action needed."
  Property manager gets: "Apt 12: leak event #3 in 14 days. Recommend pipe inspection."
```

### 4.3 Key Differentiators

| Feature | Traditional Smart Home | Our Platform |
|---|---|---|
| **Architecture** | Closed, proprietary hub | Open, ESP32 + Home Assistant + MQTT |
| **Intelligence** | Rule-based (if-this-then-that) | AI-augmented (prediction, anomaly detection, NLP) |
| **Scope** | Room-level device control | Building-level process automation |
| **Multi-tenant** | Single home / single user | 50+ apartments, role-based access |
| **Maintenance** | User-managed | Remote monitoring, OTA updates, proactive alerts |
| **Integration** | Limited ecosystem | Any ESPHome/MQTT/Zigbee/Matter device |
| **Price Point** | €500–€5,000+ per apartment | Target: €200–€1,500 per apartment (depending on sensor count) |

### 4.4 Technology Stack — Why These Choices

| Technology | Role | Why Chosen |
|---|---|---|
| **ESP32** | Edge controller | €3–7, Wi-Fi + Bluetooth, massive community, ESPHome support |
| **ESPHome** | Firmware | No-code YAML configuration, OTA updates, native Home Assistant integration |
| **Home Assistant** | Automation engine | Open-source, 1M+ installs, proven reliability, huge integration library |
| **MQTT** | Messaging protocol | Lightweight, reliable, industry standard for IoT |
| **Python** | AI/backend services | Rich AI/ML ecosystem, Home Assistant is Python-native |
| **PostgreSQL** | Data storage | Time-series capable, proven, open-source |
| **Docker** | Deployment | Reproducible, scalable, industry standard |
| **3D Printing (PETG)** | Enclosures | Rapid prototyping, €200 printer entry point, IP40-ready |

---

## 5. Target Customers

### 5.1 Customer Segmentation

```
┌──────────────────────────────────────────────────────────────┐
│                     TARGET SEGMENTS                           │
│                                                              │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────┐  ┌───────┐│
│  │  SEGMENT 1  │  │  SEGMENT 2   │  │ SEGMENT 3 │  │ SEG 4 ││
│  │             │  │              │  │           │  │       ││
│  │  Homeowners │  │  Developers  │  │ Property  │  │ Small ││
│  │   (B2C)     │  │  (B2B2C)     │  │ Managers  │  │  Biz  ││
│  │             │  │              │  │  (B2B)    │  │ (B2B) ││
│  └──────┬──────┘  └──────┬───────┘  └─────┬─────┘  └──┬────┘│
│         │                │                │            │     │
└─────────┼────────────────┼────────────────┼────────────┼─────┘
          │                │                │            │
          ▼                ▼                ▼            ▼
```

### 5.2 Segment Details

#### Segment 1: Private Homeowners (B2C)

| Attribute | Detail |
|---|---|
| **Profile** | Owners of apartments and houses, 30–55 years old, tech-aware but not tech experts |
| **Geography** | Serbia, Montenegro, Bosnia, Ukraine, Poland — mid-to-upper income |
| **Pain** | Fear of water damage, high energy bills, desire for security when traveling |
| **Willingness to Pay** | €200–€1,500 installation + €5–€15/month monitoring |
| **Decision Trigger** | "I had a leak once and it cost me €3,000" or "I want to know my home is safe when I'm away" |
| **Channels** | Facebook/Instagram ads, local electrician referrals, real estate agency partnerships |

#### Segment 2: Residential Developers (B2B2C)

| Attribute | Detail |
|---|---|
| **Profile** | Companies building 10–200 unit apartment buildings, selling to middle/upper-middle buyers |
| **Geography** | Serbia (Belgrade, Novi Sad, Niš), Montenegro (coastal), growing urban markets |
| **Pain** | Want to differentiate their units, increase sale price, reduce post-sale warranty claims |
| **Willingness to Pay** | €300–€2,000 per apartment (built into sale price or offered as upgrade package) |
| **Decision Trigger** | "Our competitor offers smart home features. We need a better package." |
| **Channels** | Direct B2B sales, construction industry events, architectural firm partnerships |

#### Segment 3: Property Management Companies (B2B)

| Attribute | Detail |
|---|---|
| **Profile** | Companies managing 5–50+ residential or mixed-use buildings |
| **Geography** | Urban centers across Balkans and Eastern Europe |
| **Pain** | High maintenance costs, reactive repairs, tenant complaints, energy inefficiency |
| **Willingness to Pay** | €500–€5,000 per building + €30–€200/month for AI monitoring dashboard |
| **Decision Trigger** | "We spent €12,000 on water damage repairs last year." |
| **Channels** | Industry associations, facility management trade shows, LinkedIn outreach |

#### Segment 4: Small Business (B2B)

| Attribute | Detail |
|---|---|
| **Profile** | Hotels (10–50 rooms), restaurants, offices, warehouses |
| **Geography** | Tourist areas (coastal Montenegro, Belgrade, Kyiv), commercial zones |
| **Pain** | Equipment failure (refrigeration, HVAC), energy costs, security gaps |
| **Willingness to Pay** | €1,000–€5,000 installation + €20–€100/month |
| **Decision Trigger** | "Our freezer failed overnight and we lost €2,000 in inventory." |
| **Channels** | Industry-specific referrals, hotel/restaurant associations |

### 5.3 Beachhead Segment

**Primary entry point: Segment 2 — Residential Developers (B2B2C)**

**Rationale:**
1. **Highest volume per deal** — One contract = 10–200 apartments
2. **Recurring revenue structure** — Developer pays installation; residents pay subscription
3. **Lower customer acquisition cost** — One sale, multiple end users
4. **Referenceability** — One successful building → case study for the next 10 developers
5. **Barrier to entry for competitors** — Once embedded in a developer's spec, switching costs are high

**Secondary entry point:** Segment 1 — Individual homeowners in Serbia (validates B2C channel, generates cash flow, provides real-world testing).

---

## 6. Value Proposition

### 6.1 Value by Segment

#### For the Homeowner

> "Your home watches itself. You get peace of mind."

| Before | After |
|---|---|
| "Did I leave the water running?" | Confirmation that all valves are closed, with sensor data to prove it |
| Come home to a flooded kitchen | Get a Telegram alert before damage spreads. Valve is already closed. |
| 4 different apps for 4 devices | One dashboard. Everything works together. |
| Call an electrician when something breaks | System detects anomalies before failure. Maintenance is proactive. |

#### For the Developer

> "Add an intelligent infrastructure layer to your building. Sell apartments faster, at a higher price, with fewer warranty claims."

| Before | After |
|---|---|
| Standard apartment = commodity | "Smart Apartment" package = differentiation |
| Warranty claims for water damage | Leak prevented before damage occurs |
| Zero post-sale revenue | Subscription revenue share from AI monitoring |
| Buyer asks "Is it smart?" → "We have a video intercom" | "Every apartment comes with AI-powered protection. Here's the dashboard." |

#### For the Property Manager

> "See every building system in real time. Fix problems before tenants notice."

| Before | After |
|---|---|
| Reactive: fix when broken | Predictive: fix before failure |
| Manual inspections once per week | Continuous digital monitoring |
| One-off emergencies → expensive call-outs | Scheduled maintenance based on actual system health |
| Paper logbooks, no history | Full digital audit trail, analytics, trend reports |

### 6.2 The Core Value Pyramid

```
                        ┌──────────────┐
                        │    PEACE     │
                        │    OF MIND   │
                        │              │
                        │ "I know my   │
                        │ home/building│
                        │ is safe."    │
                        └──────┬───────┘
                               │
                    ┌──────────▼──────────┐
                    │    COST REDUCTION    │
                    │                      │
                    │ • Prevent damage     │
                    │ • Lower energy bills │
                    │ • Fewer emergency    │
                    │   call-outs          │
                    └──────────┬───────────┘
                               │
                 ┌─────────────▼─────────────┐
                 │    CONVENIENCE & CONTROL   │
                 │                            │
                 │ • One dashboard for all    │
                 │ • Remote monitoring        │
                 │ • Automated responses      │
                 │ • AI-powered insights      │
                 └────────────────────────────┘
```

### 6.3 Quantitative Value Claims (To Be Validated)

| Metric | Expected Impact |
|---|---|
| Water damage incidents | 90%+ reduction with automated shutoff |
| Energy consumption | 15–25% reduction with optimized heating schedules |
| Emergency maintenance calls | 60%+ reduction via predictive alerts |
| Apartment sale price premium | 3–8% increase for "Smart Apartment" designation |
| Resident satisfaction (NPS) | +20–30 points for smart-enabled units vs. standard |

---

## 7. MVP Concept

### 7.1 MVP Philosophy

> **Start with money. Start with a single sensor. Prove the entire value chain end-to-end.**

We will **not** build:
- A mobile app
- Voice control
- AI chatbots
- A custom PCB
- A full building management dashboard

We **will** build:
- One working device that prevents the most expensive problem in any building: **water damage.**

### 7.2 MVP #1: Smart Leak Protection System

**Product Name (Working):** *"WaterGuard"* or *"Smart Leak Shield"*

**The Promise:** If water appears near your washing machine, boiler, or under the sink — the system detects it within seconds, shuts off the water supply automatically, and notifies you immediately.

#### Bill of Materials (Per Unit — Prototype)

| Component | Qty | Unit Cost (€) | Total (€) |
|---|---|---|---|
| ESP32 DevKit (Wi-Fi) | 1 | 5.00 | 5.00 |
| Water leak sensor module | 3 | 1.50 | 4.50 |
| 2-channel relay module | 1 | 3.00 | 3.00 |
| 12V electric ball valve (½" or ¾") | 1 | 45.00 | 45.00 |
| 12V DC power supply (DIN-rail) | 1 | 12.00 | 12.00 |
| 5V DC step-down (for ESP32) | 1 | 3.00 | 3.00 |
| Junction box / DIN enclosure | 1 | 8.00 | 8.00 |
| Wires, terminals, hardware | — | 10.00 | 10.00 |
| **Total Prototype BOM** | | | **~€90** |

> **Note on BOM Cost:** ~€90 is a rounded prototype estimate. The precise calculated product BOM for the "Smart Apartment Basic" package is **€92.50** (see [Business Plan](../08_Business_Plan/business_plan.md), Section 3.2). The prototype BOM in [DOC_007](../06_Technical_Development/hardware_prototype_specification.md) is ~€103.50 for V1 (includes additional items: fuse holder, cable glands, RGB LED). All figures are consistent within their respective scope — the difference is rounding and prototype vs. product configuration.

**Target Production BOM (50+ units):** €55–65

#### System Architecture

```
┌─────────────────────────────────────────────────┐
│                 APARTMENT                        │
│                                                  │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐   │
│  │  Leak    │    │  Leak    │    │  Leak    │   │
│  │ Sensor 1 │    │ Sensor 2 │    │ Sensor 3 │   │
│  │(Washing) │    │ (Boiler) │    │ (Kitchen)│   │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘   │
│       │               │               │          │
│       └───────────────┼───────────────┘          │
│                       │ GPIO                    │
│               ┌───────▼───────┐                  │
│               │   ESP32       │                  │
│               │  (ESPHome)    │                  │
│               └───────┬───────┘                  │
│                       │ GPIO                    │
│               ┌───────▼───────┐                  │
│               │   Relay       │                  │
│               └───────┬───────┘                  │
│                       │                         │
│               ┌───────▼───────┐                  │
│               │ Electric      │                  │
│               │ Ball Valve    │                  │
│               │ (Normally     │                  │
│               │  Open)        │                  │
│               └───────────────┘                  │
│                                                  │
│         MAIN WATER LINE ───► APARTMENT           │
│                                                  │
└──────────────────┬──────────────────────────────┘
                   │ Wi-Fi / MQTT
                   │
┌──────────────────▼──────────────────────────────┐
│              HOME ASSISTANT SERVER                │
│                                                   │
│  Automation:                                      │
│  IF leak_sensor = ON                              │
│  THEN close_valve + send_telegram_alert           │
│                                                   │
└──────────────────┬───────────────────────────────┘
                   │
                   ▼
          ┌────────────────┐
          │   TELEGRAM     │
          │   NOTIFICATION │
          │                │
          │ 🚨 Leak in     │
          │ Apartment 12!  │
          │ Valve CLOSED.  │
          └────────────────┘
```

### 7.3 MVP Development Phases

#### Phase 0 — Lab Prototype (Current)

**Goal:** Prove the technology works on a desk.

| Milestone | Deliverable | Success Criteria |
|---|---|---|
| ESP32 + leak sensor assembly | Breadboard prototype | Sensor state changes when water touches contacts |
| ESPHome configuration | `water_guard.yaml` | Device appears in Home Assistant |
| Home Assistant automation | Automation YAML | Virtual "leak" triggers relay and notification |
| Relay + valve test | Valve opens/closes on command | Relay toggles 12V to valve motor |

**Estimated Time:** 1–2 weeks (part-time)  
**Estimated Cost:** €100–150 (components for 2 prototypes)

#### Phase 1 — Home Prototype

**Goal:** Deploy in a real environment (own apartment/house).

| Milestone | Deliverable | Success Criteria |
|---|---|---|
| 3D-printed enclosure | DIN-mountable case | All components fit securely |
| Real installation | Unit mounted near water main | Professional appearance, secure wiring |
| Multi-sensor deployment | 3 leak sensors in target zones | Each sensor independently triggers |
| Live testing | 30-day operational test | Zero false positives, 100% detection rate |
| Documentation | Installation guide + user manual | Another person can install following the guide |

**Estimated Time:** 2–4 weeks  
**Estimated Cost:** €100–200

#### Phase 2 — Pilot Installation

**Goal:** Install in one real apartment/house (friend, family, or paid pilot customer).

| Milestone | Deliverable | Success Criteria |
|---|---|---|
| Customer installation | Working system in a real home | Customer confirms: "I feel safer" |
| Feedback collection | Structured interview results | Identified top 3 improvement areas |
| Reliability data | 60-day uptime log | >99.5% uptime |
| Iteration | v1.1 hardware/software improvements | All Phase 1 issues resolved |

**Estimated Time:** 4–8 weeks  
**Estimated Cost:** €200–400

#### Phase 3 — Commercial Package

**Goal:** Create a sellable product with defined pricing, packaging, and support.

| Milestone | Deliverable |
|---|---|
| "Smart Apartment Basic" package | Leak protection (3 sensors + 1 valve + controller) |
| "Smart Apartment Plus" package | Leak + climate (temperature, humidity) + energy monitoring |
| Installation service | 2-hour professional installation, testing, customer walkthrough |
| Support package | 30-day warranty, Telegram support bot, optional monitoring subscription |
| Pricing sheet | Clear B2C and B2B pricing tiers |

### 7.4 Why Water Leak Protection First?

| Factor | Rationale |
|---|---|
| **Universally understood problem** | Everyone fears water damage. No education needed. |
| **High perceived value** | €90 in hardware prevents €5,000+ in damage. ROI is obvious. |
| **Simple to demonstrate** | Pour water on sensor → valve closes → phone buzzes. 10-second demo. |
| **Expands naturally** | Add climate sensors. Add more valves. Add more apartments. Same architecture. |
| **Low technical risk** | ESPHome has native binary_sensor and switch components. No custom code needed. |
| **Recurring revenue path** | "Leak monitoring + AI prediction" = €5–15/month subscription after install. |

---

## 8. Business Opportunities

### 8.1 Revenue Streams

| Revenue Stream | Type | Description | Target Contribution |
|---|---|---|---|
| **Hardware Installation** | One-time | Installation of sensor packages in apartments/buildings | 40% of Year 1 revenue |
| **Hardware Margin** | One-time | Markup on sensors, controllers, valves, enclosures | 20% of Year 1 revenue |
| **AI Monitoring Subscription** | Recurring (monthly) | Cloud/on-premise AI monitoring, alerts, analytics dashboard | 25% of Year 1 revenue |
| **B2B Platform License** | Recurring (monthly/annually) | Multi-building dashboard for developers and property managers | 10% of Year 1 revenue |
| **Maintenance & Support** | Recurring/On-demand | Extended warranty, priority support, annual system health check | 5% of Year 1 revenue |

### 8.2 Pricing Model — Preliminary

#### B2C Packages

| Package | Sensors | Price (Installation) | Monitoring (Monthly) |
|---|---|---|---|
| **Smart Apartment Basic** | 3 leak sensors + 1 valve | €299 | €4.99 |
| **Smart Apartment Plus** | 5 leak + 3 climate + 2 valves | €599 | €9.99 |
| **Smart Apartment Total** | 8 leak + 5 climate + 3 valves + energy | €999 | €14.99 |

#### B2B (Per Apartment, 10+ Units)

| Package | Price per Unit | Platform Fee (Monthly, per Building) |
|---|---|---|
| **Developer Basic** | €199 | €29 |
| **Developer Pro** | €399 | €49 |
| **Custom** | Quoted | Quoted |

### 8.3 Business Model Canvas — Summary

| Canvas Block | Summary |
|---|---|
| **Value Proposition** | AI-powered building automation that prevents damage, saves energy, and provides peace of mind |
| **Customer Segments** | Homeowners, developers, property managers, small businesses |
| **Channels** | Direct sales, developer partnerships, electrician referrals, trade shows |
| **Customer Relationships** | Installation + onboarding, subscription support, annual check-ups |
| **Revenue Streams** | Installation, hardware margin, subscription, B2B licensing |
| **Key Resources** | ESP32/ESPHome expertise, Home Assistant configuration, AI agents, installation network |
| **Key Activities** | Hardware integration, software development, AI training, installation, support |
| **Key Partners** | Component suppliers, 3D printing services, electricians, real estate agencies |
| **Cost Structure** | Hardware COGS, server infrastructure, AI API costs, installation labor, sales & marketing |

### 8.4 Scalability Path

```
Year 1: 10–20  apartments (prove model)
         │
Year 2: 50–100 apartments (Serbia market)
         │
Year 3: 200–500 apartments (Balkans expansion)
         │
Year 4: 1,000+ apartments (Eastern Europe, B2B platform)
         │
Year 5: Platform licensing, partner installer network
```

---

## 9. Long-Term Vision

### 9.1 The End State

We are building toward a future where:

> **Every building is a living system** — aware of its own state, capable of autonomous responses, and continuously optimized by AI. The building tells you what it needs before you notice something is wrong.

### 9.2 Product Evolution Roadmap (Visionary)

```
PHASE 1: PROTECT (Year 1)
  Leak detection → Auto shutoff → Alerts
  "Prevent the preventable."

PHASE 2: OPTIMIZE (Year 2)
  Climate → Energy → Air quality → Occupancy
  "The building adapts to how people actually live."

PHASE 3: PREDICT (Year 3)
  AI anomaly detection → Predictive maintenance → Pattern recognition
  "Fix it before it breaks."

PHASE 4: AUTONOMOUS (Year 4–5)
  Multi-agent AI → Self-optimizing buildings → Fleet learning
  "Buildings that learn from each other."
```

### 9.3 Technology Evolution

| Today (Year 1) | Tomorrow (Year 3) | Future (Year 5) |
|---|---|---|
| ESP32 + ESPHome | Custom ESP32-based DIN modules | Purpose-built edge AI controllers |
| Home Assistant on RPi | HA cluster for 100+ apartments | Distributed automation fabric |
| Telegram notifications | Mobile app + push notifications | Ambient awareness (no notification needed) |
| Rule-based automations | ML-based anomaly detection | Multi-agent AI reasoning |
| Single-building dashboard | Multi-building management console | City-scale infrastructure intelligence |
| Manual installation | Certified installer network | Plug-and-play, self-configuring |

### 9.4 Strategic Moats (How We Defend)

| Moat | Description | Time to Build |
|---|---|---|
| **Installation network** | Trained, certified installers who know our stack | 2–3 years |
| **Developer relationships** | Embedded in building specs before construction starts | 2–4 years |
| **Data network effects** | 1,000+ apartments → AI models trained on real building behavior → better predictions → more customers | 3–5 years |
| **Open-platform stickiness** | Customers own their data and configuration → no vendor lock-in fear → higher trust → higher retention | Ongoing |
| **Local market knowledge** | Regulations, language, cultural expectations in Eastern Europe/Balkans | 1–2 years |

### 9.5 Exit / Expansion Scenarios

| Scenario | Description | Timeline |
|---|---|---|
| **Regional Leader** | Become the go-to smart building integrator in the Balkans → expand to Eastern Europe | 5–7 years |
| **Platform Acquisition** | Acquired by a major building automation company (Siemens, Schneider, Bosch, Loxone) seeking AI/IP and Balkan presence | 4–6 years |
| **Vertical SaaS** | Pivot to pure software: license the AI monitoring platform to existing integrators worldwide | 3–5 years |
| **Developer Ecosystem** | Open the platform for third-party integrators; earn revenue from platform fees, not hardware | 5–7 years |

### 9.6 The Dream

> A developer in Belgrade builds a 100-apartment complex. Every apartment comes with our system pre-installed. Residents move in and their home is already intelligent — protecting, optimizing, and learning. The developer earns ongoing revenue from the monitoring platform. Property managers see all 100 apartments on one screen. AI agents detect patterns across the entire building: "Apartment 23's heating usage is 40% above the building average — possible window seal failure."
>
> Nobody had to "set up their smart home." The building was born intelligent.

---

## Appendix A: Document Governance

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **Last Updated** | 2026-07-28 |
| **Next Review** | 2026-08-28 (or after MVP Phase 0 completion) |
| **Author** | Product Team |
| **Approved By** | [Pending] |
| **Classification** | Internal / Investor-Ready |

## Appendix B: Glossary

| Term | Definition |
|---|---|
| **B2B2C** | Business-to-Business-to-Consumer — we sell to developers who provide our system to residents |
| **BOM** | Bill of Materials — list of all components and their costs |
| **COGS** | Cost of Goods Sold — direct cost of producing the hardware |
| **DIN Rail** | Standard mounting rail for electrical enclosures (common in Europe) |
| **ESPHome** | Open-source firmware for ESP32/ESP8266, configured via YAML |
| **GPIO** | General Purpose Input/Output — pins on a microcontroller for connecting sensors/actuators |
| **Home Assistant** | Open-source home automation platform (Python-based) |
| **MQTT** | Message Queuing Telemetry Transport — lightweight IoT messaging protocol |
| **OTA** | Over-the-Air — firmware updates sent wirelessly (no USB cable needed) |

## Appendix C: References

- Home Assistant: https://www.home-assistant.io/
- ESPHome: https://esphome.io/
- ESP32 Documentation: https://docs.espressif.com/projects/esp-idf/en/latest/
- Matter Standard: https://csa-iot.org/all-solutions/matter/
- KNX Standard: https://www.knx.org/

---

*This document is the foundation of the AI Smart Home Automation Platform. It defines what we are building, why we are building it, who we are building it for, and how we will win. Every subsequent document — market analysis, competitor analysis, technical architecture, business plan — derives from and aligns with this vision.*

*Next document: [02_Business_Analysis/market_analysis.md](../02_Business_Analysis/market_analysis.md)*
