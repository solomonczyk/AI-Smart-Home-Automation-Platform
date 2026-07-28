# Project Roadmap — AI Smart Home Automation Platform

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Living Document — Single Source of Truth
**Classification:** Internal / Strategic
**TASK_ID:** SMART_HOME_ROADMAP_001

---

## Table of Contents

1. [Purpose of This Document](#1-purpose-of-this-document)
2. [Document Chain](#2-document-chain)
3. [Architecture Decisions](#3-architecture-decisions)
4. [Current Status](#4-current-status)
5. [Development Phases & Milestones](#5-development-phases--milestones)
6. [Next Milestones — Detailed](#6-next-milestones--detailed)
7. [Document Creation Queue](#7-document-creation-queue)
8. [Key Risks & Open Questions](#8-key-risks--open-questions)
9. [Governance](#9-governance)

---

## 1. Purpose of This Document

### 1.1 Why This Roadmap Exists

As of 2026-07-28, the AI Smart Home Automation Platform has **9 documents** across **8 directories** but no **single source of truth** that ties them together. This roadmap is that source.

It answers, for any stakeholder (founder, investor, engineer, partner):

- **What documents exist and how do they relate?** → Section 2
- **What key architectural decisions have been made?** → Section 3
- **Where are we right now?** → Section 4
- **Where are we going next?** → Sections 5–6
- **What documents are coming?** → Section 7

### 1.2 Governing Principle

> **This roadmap is the authoritative index.** If a document contradicts this roadmap, the roadmap wins until the document is updated and the roadmap is revised accordingly.

### 1.3 Update Cadence

This document is reviewed and updated at every major milestone completion. Minimum: quarterly.

---

## 2. Document Chain

### 2.1 Strategic Hierarchy

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        DOCUMENT CHAIN — STRATEGIC HIERARCHY                │
│                                                                           │
│  WHY:    Business Case & Market Validation                                │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  DOC_001 — Product Vision          (01_Product_Vision)              │  │
│  │  DOC_002 — Market Analysis         (02_Business_Analysis)           │  │
│  │  DOC_003 — Competitor Analysis     (03_Competitor_Analysis)         │  │
│  │  DOC_004 — Business Plan           (08_Business_Plan)               │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                    │                                      │
│  WHAT:   Product Definition                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  DOC_005 — Product Requirements Document (05_MVP_Definition)        │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                    │                                      │
│  HOW:    Technical Architecture & Implementation                         │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  DOC_006 — System Architecture     (04_Product_Architecture)        │  │
│  │  DOC_007 — Hardware Prototype      (06_Technical_Development)       │  │
│  │  DOC_008 — ESPHome Implementation  (07_AI_Automation)               │  │
│  │  DOC_009 — Automation & AI Runtime (09_Project_Management) ← NEXT   │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                    │                                      │
│  PROVE:  Validation & Scale                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  DOC_010 — Prototype Testing & Validation Plan      ← AFTER DOC_009 │  │
│  │  DOC_011 — Pilot Installation Plan                  ← AFTER DOC_010 │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  META:   Governance                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  ROADMAP — This Document (09_Project_Management)                    │  │
│  │  README  — Project Overview (root)                                  │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Document Inventory

| DOC_ID | Document | Directory | Version | Status | Date |
|---|---|---|---|---|---|
| **DOC_001** | Product Vision | `01_Product_Vision/` | 1.0 | ✅ Complete — Foundation | 2026-07-28 |
| **DOC_002** | Market Analysis | `02_Business_Analysis/` | 1.0 | ✅ Complete — Investor-Ready | 2026-07-28 |
| **DOC_003** | Competitor Analysis | `03_Competitor_Analysis/` | 1.0 | ✅ Complete — Investor-Ready | 2026-07-28 |
| **DOC_004** | Business Plan | `08_Business_Plan/` | 1.0 | ✅ Complete — Investor-Ready | 2026-07-28 |
| **DOC_005** | PRD (MVP Definition) | `05_MVP_Definition/` | 1.0 | ✅ Complete — Product Definition | 2026-07-28 |
| **DOC_006** | System Architecture | `04_Product_Architecture/` | 1.0 | ✅ Complete — Technical Architecture | 2026-07-28 |
| **DOC_007** | Hardware Prototype Spec | `06_Technical_Development/` | 1.0 | ✅ Complete — Engineering Spec | 2026-07-28 |
| **DOC_008** | ESPHome Implementation | `07_AI_Automation/` | 1.0 | ✅ Complete — Implementation Spec | 2026-07-28 |
| **DOC_009** | Automation & AI Runtime | `09_Project_Management/` | — | 🔜 **IN PROGRESS** | Target: 2026-07-28 |
| **DOC_010** | Prototype Testing & Validation | `09_Project_Management/` | — | ⏳ Planned | After DOC_009 |
| **DOC_011** | Pilot Installation Plan | `09_Project_Management/` | — | ⏳ Planned | After DOC_010 |
| **README** | Project Overview | `root/` | 1.0 | ⚠️ Needs Update | 2026-07-28 |

### 2.3 Document Dependency Graph

```
DOC_001 (Vision)
   │
   ├──► DOC_002 (Market)
   │       │
   │       └──► DOC_003 (Competition)
   │
   ├──► DOC_004 (Business Plan)
   │
   └──► DOC_005 (PRD)
            │
            ├──► DOC_006 (System Architecture)
            │       │
            │       ├──► DOC_007 (Hardware Prototype)
            │       │       │
            │       │       └──► DOC_008 (ESPHome Implementation)
            │       │
            │       └──► DOC_009 (Automation & AI Runtime) ← BUILDING NOW
            │
            └──► DOC_010 (Testing & Validation Plan) ← NEXT
                        │
                        └──► DOC_011 (Pilot Installation Plan)
```

### 2.4 Traceability Matrix

| DOC_001 Section | DOC_002 | DOC_003 | DOC_004 | DOC_005 | DOC_006 | DOC_007 | DOC_008 | DOC_009 |
|---|---|---|---|---|---|---|---|---|
| Vision Statement | Market validation | Competitive positioning | Revenue model | Product goals | Architecture principles | Prototype objective | Firmware strategy | AI principles |
| Target Customers | TAM/SAM/SOM | Win conditions | CAC by segment | User personas | Multi-tenant model | Installation concept | Device classes | AI personas |
| MVP Concept | Beachhead rationale | Gap analysis | Pricing tiers | MVP scope | MVP architecture | BOM & assembly | Device configs | MVP AI scope |
| Technology Stack | Why Now? forces | OSS ecosystem | Unit economics | Tech decisions | Full architecture | Component specs | Component matrix | Tech integration |

---

## 3. Architecture Decisions

### 3.1 Core Architecture Decisions (Recorded in DOC_006)

| # | Decision | Rationale | Alternatives Considered | Reversible? |
|---|---|---|---|---|
| **AD-1** | Home Assistant as automation engine | 1M+ installs, 2,000+ integrations, local-first, Python-native, open-source | Custom automation engine; Node-RED; openHAB | Low — core dependency |
| **AD-2** | ESP32 + ESPHome as edge layer | €3–7 BOM, Wi-Fi, YAML-configurable, OTA updates, native HA integration | Raspberry Pi Pico W; Arduino; custom firmware | Medium — ESPHome is replaceable |
| **AD-3** | MQTT as primary messaging protocol | Lightweight, QoS levels, industry standard, HA-native, decoupled pub/sub | HTTP/WebSocket only; AMQP; CoAP | Low — architectural backbone |
| **AD-4** | Edge-first, local safety logic | Safety-critical actions (leak → close valve) must work without internet/cloud | Cloud-dependent logic; hybrid with local fallback | Not reversible — safety principle |
| **AD-5** | One HA instance per building | Cost efficiency, centralized management, cross-apartment analytics | Per-apartment HA; cloud-only HA | Medium — can split if scale demands |
| **AD-6** | AI as recommendation layer, NOT control layer | AI suggests; Automation executes; Safety rules override AI | AI directly controls actuators; AI as primary decision engine | Not reversible — safety principle |
| **AD-7** | Off-the-shelf components (no custom PCB for MVP) | 3–6 month savings, €5K–15K tooling savings, proven reliability | Custom PCB from day one | Reversible — custom PCB planned for Phase 3 |
| **AD-8** | Telegram for notifications (MVP) | Free, instant, cross-platform, widely used in Balkans | Custom mobile app; SMS; Email | Reversible — mobile app planned for Phase 3 |
| **AD-9** | 3D-printed PETG enclosures (prototype) | Rapid iteration, €0 tooling cost, professional appearance | Off-the-shelf enclosures; injection molding | Reversible — injection molding for production |
| **AD-10** | SQLite → PostgreSQL migration path | SQLite for MVP (zero-config); PostgreSQL for multi-building fleet | PostgreSQL from day one; MongoDB; InfluxDB | Reversible — data store is abstracted |

### 3.2 DOC_009 Architecture Decisions (To Be Codified)

These decisions have been made in previous documents and will be formalized in DOC_009:

| # | Decision | Source Document | Status |
|---|---|---|---|
| **AD-11** | Three-level fail-safe hierarchy | DOC_006 §2, DOC_007 §3.3, DOC_008 §9.4 | Defined — DOC_009 formalizes |
| **AD-12** | AI output = sensor entity in HA (never direct actuator control) | DOC_006 §3.5, DOC_006 §8 | Defined — DOC_009 formalizes |
| **AD-13** | AI is async — analyzes history, not real-time safety | DOC_006 §3.5, DOC_006 §8 | Defined — DOC_009 formalizes |
| **AD-14** | Fleet learning across buildings without raw data sharing | DOC_006 §8.3 | Defined — DOC_009 formalizes |
| **AD-15** | Deterministic rules = safety; probabilistic AI = optimization | DOC_006 Principle 4 | Defined — DOC_009 formalizes |

### 3.3 Key Technology Choices — Summary

```
┌─────────────────────────────────────────────────────────────────┐
│                  TECHNOLOGY STACK — AT A GLANCE                   │
│                                                                   │
│  LAYER              TECHNOLOGY              STATUS               │
│  ─────────────────  ──────────────────────  ──────────────────── │
│  Physical           Commodity sensors       Selected — DOC_007    │
│  Edge Controller    ESP32 DevKit            Selected — DOC_007    │
│  Firmware           ESPHome (YAML)          Selected — DOC_008    │
│  Messaging          MQTT (Mosquitto)        Selected — DOC_006    │
│  Automation Engine  Home Assistant          Selected — DOC_006    │
│  Platform Backend   Python / PostgreSQL     Selected — DOC_006    │
│  AI Layer           Python / scikit-learn   Selected — DOC_009    │
│  Dashboard          HA Lovelace (MVP)       Selected — DOC_005    │
│  Notifications      Telegram Bot API        Selected — DOC_005    │
│  Deployment         Docker / HA OS          Selected — DOC_006    │
│  Enclosure          3D-printed PETG         Selected — DOC_007    │
│  Network            Wi-Fi 2.4GHz / IoT VLAN Selected — DOC_006    │
│  Interoperability   Matter (Phase 3)        Planned — DOC_006     │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Current Status

### 4.1 Project State — 2026-07-28

| Dimension | Status | Detail |
|---|---|---|
| **Phase** | Pre-Seed / Documentation | Creating foundational documents; assembling hardware lab |
| **Documentation** | 8 of 11 documents complete (73%) | DOC_009 in progress; DOC_010–011 planned |
| **Hardware** | Components specified | ESP32, sensors, valves, PSU — BOM defined in DOC_007 |
| **Software** | Architecture defined | ESPHome configs, MQTT topics, HA automations specified |
| **Prototype** | Not yet assembled | V0 (breadboard) is the next physical step |
| **Legal Entity** | Not yet registered | Planned for Phase 1 |
| **Revenue** | €0 (pre-revenue) | First revenue target: Year 1, €10K–20K |
| **Team** | 1 (founder) | First hire planned: installer/electrician |

### 4.2 Document Completion Dashboard

```
DOC_001 ████████████████████████████████ 100% — Product Vision
DOC_002 ████████████████████████████████ 100% — Market Analysis
DOC_003 ████████████████████████████████ 100% — Competitor Analysis
DOC_004 ████████████████████████████████ 100% — Business Plan
DOC_005 ████████████████████████████████ 100% — PRD
DOC_006 ████████████████████████████████ 100% — System Architecture
DOC_007 ████████████████████████████████ 100% — Hardware Prototype
DOC_008 ████████████████████████████████ 100% — ESPHome Implementation
DOC_009 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0% — Automation & AI Runtime ← CREATING NOW
DOC_010 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0% — Testing & Validation Plan
DOC_011 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0% — Pilot Installation Plan
```

### 4.3 What Has Been Decided

- ✅ Product vision, target customers, value proposition
- ✅ Market size, trends, beachhead strategy (Serbia → Balkans)
- ✅ Competitive landscape, positioning, win conditions
- ✅ Business model: hardware + installation + subscription + platform
- ✅ MVP scope: WaterGuard Smart Leak Protection System
- ✅ Technology stack: ESP32 + ESPHome + MQTT + Home Assistant + Python
- ✅ Three-level fail-safe architecture
- ✅ AI as recommendation layer, not control layer
- ✅ Per-building HA deployment model
- ✅ 3D-printed enclosures for prototype phase
- ✅ Telegram notifications for MVP
- ✅ Off-the-shelf components (no custom PCB for MVP)

### 4.4 What Is Still Open

- 🔜 Automation & AI Runtime specification → DOC_009 (in progress)
- 🔜 Prototype testing & validation plan → DOC_010
- 🔜 Pilot installation plan → DOC_011
- ⏳ Custom PCB design (Phase 3 decision)
- ⏳ Mobile app architecture (Phase 3 decision)
- ⏳ Matter/Thread certification timeline
- ⏳ Insurance partnership specifics
- ⏳ Exact legal entity structure

---

## 5. Development Phases & Milestones

### 5.1 Phase Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     DEVELOPMENT PHASES — HIGH LEVEL                        │
│                                                                           │
│  NOW        Q3 2026      Q4 2026      Q1 2027    2027–2028   2029+       │
│  ─────────  ───────────  ───────────  ──────────  ──────────  ──────────  │
│                                                                           │
│  ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Phase 0: Documentation & Planning                                        │
│  ├─ 8 docs complete                                                       │
│  ├─ DOC_009 in progress                                                   │
│  └─ DOC_010–011 planned                                                   │
│                                                                           │
│  ░░░░░░░░████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│           Phase 0: Lab Prototype                                          │
│           ├─ Assemble V0 breadboard                                       │
│           ├─ Prove sensor → ESP32 → MQTT → HA → Notification              │
│           └─ Cost: €30–50                                                  │
│                                                                           │
│  ░░░░░░░░░░░░░░░░████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                   Phase 1: Home Prototype                                 │
│                   ├─ V1/V2 enclosure assembly                             │
│                   ├─ Install in real apartment                            │
│                   ├─ 30-day continuous operation test                     │
│                   └─ Cost: €200–400                                       │
│                                                                           │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                               Phase 2: Pilot Installation                 │
│                               ├─ 3–5 apartments + 1 developer building    │
│                               ├─ Paid customers                           │
│                               └─ Revenue: €10K–20K                       │
│                                                                           │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░████████████░░░░░░░░░░░░░░░░░░░░░  │
│                                       Phase 3: Commercial Package         │
│                                       ├─ Sellable product                 │
│                                       ├─ Developer partnerships           │
│                                       └─ Revenue: €60K–190K              │
│                                                                           │
│  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░███████████████████  │
│                                                     Phase 4: Regional     │
│                                                     ├─ Balkans expansion  │
│                                                     └─ Revenue: €380K–670K│
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Phase Gates

Each phase has a **mandatory go/no-go gate** before proceeding to the next.

#### Phase 0 → Phase 1 Gate

| Criterion | Threshold | Status |
|---|---|---|
| All 11 documents complete | 100% | 🟡 73% (8/11) |
| Component BOM sourced and ordered | Components in hand | ⬜ Not started |
| ESPHome development environment set up | `esphome compile` succeeds | ⬜ Not started |
| Home Assistant test instance running | HA instance accessible | ⬜ Not started |

#### Phase 1 → Phase 2 Gate

| Criterion | Threshold | Status |
|---|---|---|
| V0 breadboard proof chain complete | All 7 V0 criteria passed | ⬜ Not started |
| V1 functional prototype assembled | DIN enclosure with all components | ⬜ Not started |
| 48-hour continuous run test passed | Zero anomalies | ⬜ Not started |
| Installation documentation draft | Electrician can follow without questions | ⬜ Not started |

#### Phase 2 → Phase 3 Gate

| Criterion | Threshold | Status |
|---|---|---|
| 20–30 apartments installed | Cumulative installations | ⬜ Not started |
| 1 developer pilot completed | Signed contract + positive feedback | ⬜ Not started |
| System uptime >99.5% | 6+ months of data | ⬜ Not started |
| False positive rate <1% | 6+ months of data | ⬜ Not started |
| Customer NPS >50 | Survey results | ⬜ Not started |
| First revenue achieved | €10K–20K | ⬜ Not started |

---

## 6. Next Milestones — Detailed

### 6.1 Immediate (Next 30 Days)

| # | Milestone | Owner | Deliverable | Dependencies |
|---|---|---|---|---|
| **M1** | Complete DOC_009 | Product Team | Automation & AI Runtime Specification | None |
| **M2** | Complete DOC_010 | Product Team | Prototype Testing & Validation Plan | DOC_009 |
| **M3** | Complete DOC_011 | Product Team | Pilot Installation Plan | DOC_010 |
| **M4** | Update README.md | Product Team | Reflect all 11 documents, correct links | DOC_009–011 |
| **M5** | Order Lab Components | Product Team | ESP32 DevKit x2, leak sensors x5, relay modules x2, breadboard, jumper wires, multimeter | None |

### 6.2 Short-Term (30–90 Days)

| # | Milestone | Owner | Deliverable | Dependencies |
|---|---|---|---|---|
| **M6** | V0 Breadboard Prototype | Product Team | Working proof chain: sensor → ESP32 → MQTT → HA → notification | M5 |
| **M7** | ESPHome YAML Repository | Product Team | Version-controlled ESPHome configurations for WaterGuard V1 | M6 |
| **M8** | Home Assistant Test Instance | Product Team | Docker-based HA with MQTT broker, Telegram integration | M6 |
| **M9** | 3D Printer Acquisition & Setup | Product Team | Calibrated printer, PETG filament, test prints | None |
| **M10** | V1 Enclosure Design (CAD) | Product Team | 3D-printable STL files for DIN-rail enclosure | M9 |

### 6.3 Medium-Term (90–180 Days)

| # | Milestone | Owner | Deliverable | Dependencies |
|---|---|---|---|---|
| **M11** | V1 Functional Prototype | Product Team | Self-contained DIN enclosure with 3 sensors, valve, PSU | M7, M10 |
| **M12** | 48-Hour Continuous Run Test | Product Team | Test report with zero anomalies | M11 |
| **M13** | First Real Apartment Installation | Product Team | Own/friend apartment — full system live | M11, M12 |
| **M14** | Installation Documentation v1 | Product Team | Step-by-step guide with photos | M13 |
| **M15** | 30-Day Operational Test | Product Team | Reliability data: uptime, false positives, detection latency | M13 |

### 6.4 Milestone Timeline — Gantt

```
                    Jul 28  Aug 04  Aug 11  Aug 18  Aug 25  Sep 01  Sep 08  ...
                    ──────  ──────  ──────  ──────  ──────  ──────  ──────
DOC_009 Creation    ██
DOC_010 Creation        ████
DOC_011 Creation            ████
README Update                  ██
Order Components    ██
V0 Breadboard           ██░░░░████
ESPHome YAML Repo           ████████░░░░
HA Test Instance            ██░░░░████
3D Printer Setup        ████████
V1 Enclosure CAD                ████████░░░░
V1 Assembly                             ████████░░░░
48-Hour Test                                    ██
First Apartment Install                             ████████░░░░
30-Day Test                                                  ████████████████
```

---

## 7. Document Creation Queue

### 7.1 Completed Documents

| # | DOC_ID | Document | Directory | Completed |
|---|---|---|---|---|
| 1 | DOC_001 | Product Vision | `01_Product_Vision/` | 2026-07-28 |
| 2 | DOC_002 | Market Analysis | `02_Business_Analysis/` | 2026-07-28 |
| 3 | DOC_003 | Competitor Analysis | `03_Competitor_Analysis/` | 2026-07-28 |
| 4 | DOC_004 | Business Plan | `08_Business_Plan/` | 2026-07-28 |
| 5 | DOC_005 | PRD | `05_MVP_Definition/` | 2026-07-28 |
| 6 | DOC_006 | System Architecture | `04_Product_Architecture/` | 2026-07-28 |
| 7 | DOC_007 | Hardware Prototype Spec | `06_Technical_Development/` | 2026-07-28 |
| 8 | DOC_008 | ESPHome Implementation | `07_AI_Automation/` | 2026-07-28 |

### 7.2 Pending Documents (Priority Order)

| # | DOC_ID | Document | Directory | Priority | Estimated Effort | Blocks |
|---|---|---|---|---|---|---|
| 9 | **DOC_009** | Automation & AI Runtime Spec | `09_Project_Management/` | **CRITICAL** | 1 document | Nothing — unblocks DOC_010 |
| 10 | **DOC_010** | Prototype Testing & Validation Plan | `09_Project_Management/` | **HIGH** | 1 document | Lab prototype execution |
| 11 | **DOC_011** | Pilot Installation Plan | `09_Project_Management/` | **HIGH** | 1 document | First paid installations |

### 7.3 Future Documents (Phase 2+)

| DOC_ID | Document | When | Depends On |
|---|---|---|---|
| DOC_012 | Custom PCB Design Specification | Phase 3 | DOC_007, production volume |
| DOC_013 | Mobile Application Architecture | Phase 3 | DOC_006, B2C scale |
| DOC_014 | Installer Certification Program | Phase 2 | DOC_011, 50+ installations |
| DOC_015 | Matter/Thread Integration Specification | Phase 3 | DOC_006, ESP32-C6 availability |
| DOC_016 | AI Model Training & Deployment Guide | Phase 2 | DOC_009, 6+ months of data |
| DOC_017 | Security Audit & Penetration Test Report | Phase 2 | DOC_006, DOC_008 |
| DOC_018 | Developer Partnership Legal Templates | Phase 2 | DOC_004, first developer deal |
| DOC_019 | Regional Expansion Playbook | Phase 3 | DOC_004, Serbia market proven |
| DOC_020 | API Reference & Integration Guide | Phase 2 | DOC_006, platform layer built |

---

## 8. Key Risks & Open Questions

### 8.1 Top Risks (from DOC_004 §11)

| # | Risk | Impact | Mitigation Status |
|---|---|---|---|
| **R1** | Hardware failures undermine trust | HIGH | Testing plan (DOC_010) will address; fail-safe hierarchy designed |
| **R2** | Slow developer adoption | HIGH | Pilot strategy defined; first developer case study is critical |
| **R3** | Competitor entry into Balkan mid-market | MEDIUM | 36–48 month window identified; AI data flywheel as moat |
| **R4** | Cybersecurity incident | HIGH | Edge-first architecture reduces surface; IoT VLAN specified |
| **R5** | Key person dependency | HIGH | Documentation strategy in place; first hire: installer |

### 8.2 Open Questions for Resolution

| # | Question | Raised In | Proposed Resolution Timeline |
|---|---|---|---|
| Q1 | Exact legal entity structure (LLC vs. Sole Proprietor in Serbia)? | DOC_004 | Before first paid installation |
| Q2 | CE marking certification path for DIN-rail enclosure? | DOC_007 | Phase 1 — research; Phase 2 — certify |
| Q3 | Insurance partnership specifics — premium discount certification? | DOC_004 | Phase 2 — after 50+ installations with data |
| Q4 | Exact Home Assistant multi-tenancy approach (per-building vs. logical segregation)? | DOC_006 | Phase 1 — validate with test instance |
| Q5 | B2C payment processing in Serbia (subscription billing)? | DOC_004 | Phase 2 — before subscription launch |
| Q6 | Open-source license for platform components we build? | General | Before first code release |
| Q7 | Data retention and GDPR compliance specifics for Serbia? | DOC_006 | Phase 1 — legal consultation |

---

## 9. Governance

### 9.1 Document Maintenance

| Rule | Description |
|---|---|
| **Single Source of Truth** | This roadmap is the authoritative index for the project. All other documents derive their authority from alignment with this document. |
| **Update Trigger** | This document is updated when: (a) a document is completed, (b) a milestone is reached, (c) a phase gate is passed, (d) a major architecture decision is made or reversed, (e) a new risk is identified, (f) quarterly review. |
| **Version Control** | All documents, including this roadmap, are stored in git. Version history is preserved. |
| **Review Cadence** | Quarterly minimum. Monthly during active development phases. |
| **Approval** | Major changes (phase gate decisions, architecture reversals) require explicit review. Document completions and status updates are at author discretion. |

### 9.2 Document Standards

All project documents follow these conventions:

| Standard | Description |
|---|---|
| **Location** | `{NN}_{Category}/` directories (e.g., `09_Project_Management/`) |
| **Format** | Markdown (.md) with UTF-8 encoding |
| **Versioning** | Semantic versioning within document header |
| **Header** | Version, date, author, status, classification, TASK_ID |
| **Naming** | `snake_case.md` for filenames |
| **Cross-Referencing** | Relative links to other documents using `[text](../path/to/doc.md)` |
| **TASK_ID** | `SMART_HOME_DOC_XXX` for traceability |

### 9.3 Status Definitions

| Status | Meaning |
|---|---|
| **Draft** | Work in progress. Content may change significantly. Not approved. |
| **Review** | Complete draft. Under review by stakeholders. |
| **Approved** | Reviewed and approved. Stable. Minor corrections only. |
| **Investor-Ready** | Approved + polished for external readers. |
| **Living** | Continuously updated document (this roadmap). |
| **Deprecated** | Superseded by a newer document. Retained for history. |

### 9.4 Decision Record

| Date | Decision | Rationale | Impact |
|---|---|---|---|
| 2026-07-28 | Keep existing document chain. DOC_008 unchanged. | Existing 8 documents form a coherent chain. No rework needed. | DOC_009 continues from DOC_008. No revisions to DOC_001–008. |
| 2026-07-28 | Create roadmap before DOC_009 | Project needs single source of truth before adding more specifications | Roadmap (this document) created first. |
| 2026-07-28 | DOC_009 scope: Automation Runtime + AI Intelligence Layer | Covers the intelligence layers between devices and users | DOC_009 bridges DOC_008 (ESPHome) to user-facing platform. |
| 2026-07-28 | DOC_010 and DOC_011 created after DOC_009 | Logical sequence: architecture → testing → pilot | Documents follow the phase progression. |

---

## Appendix A: Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-07-28 | Product Team | Initial roadmap created. Captures state of all 8 existing documents. Defines document chain, architecture decisions, milestones, and document queue. |

---

## Appendix B: Quick Reference — All Documents

```
AI-Smart-Home-Automation-Platform/
├── README.md                                        # Project overview
├── .gitignore
├── 01_Product_Vision/
│   └── product_vision.md                            # DOC_001 — Product Vision
├── 02_Business_Analysis/
│   └── market_analysis.md                           # DOC_002 — Market Analysis
├── 03_Competitor_Analysis/
│   └── competitor_analysis.md                       # DOC_003 — Competitor Analysis
├── 04_Product_Architecture/
│   └── system_architecture.md                       # DOC_006 — System Architecture
├── 05_MVP_Definition/
│   └── prd.md                                       # DOC_005 — Product Requirements
├── 06_Technical_Development/
│   └── hardware_prototype_specification.md          # DOC_007 — Hardware Prototype
├── 07_AI_Automation/
│   └── esphome_implementation_specification.md      # DOC_008 — ESPHome Implementation
├── 08_Business_Plan/
│   └── business_plan.md                             # DOC_004 — Business Plan
└── 09_Project_Management/
    ├── roadmap.md                                   # THIS DOCUMENT
    ├── automation_ai_runtime_specification.md       # DOC_009 ← NEXT
    ├── prototype_testing_validation_plan.md          # DOC_010 ← PLANNED
    └── pilot_installation_plan.md                   # DOC_011 ← PLANNED
```

---

*This roadmap is the single source of truth for the AI Smart Home Automation Platform. It will be updated at every major milestone. All other documents derive their authority from alignment with this document.*

*Next immediate action: Create SMART_HOME_DOC_009 — Automation & AI Runtime Specification.*
