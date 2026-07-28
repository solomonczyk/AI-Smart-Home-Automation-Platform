# Automation & AI Runtime Specification — AI Smart Home Automation Platform

---

**Document Version:** 1.0
**Date:** 2026-07-28
**Author:** Product Team
**Status:** Draft — Architecture Specification
**Classification:** Internal / Technical
**TASK_ID:** SMART_HOME_DOC_009

---

## Table of Contents

1. [Document Positioning](#1-document-positioning)
2. [The Critical Rule](#2-the-critical-rule)
3. [Architecture Overview — The Intelligence Stack](#3-architecture-overview--the-intelligence-stack)
4. [Automation Runtime](#4-automation-runtime)
   - 4.1 [Event Processing Engine](#41-event-processing-engine)
   - 4.2 [Automation Rules](#42-automation-rules)
   - 4.3 [Scenes](#43-scenes)
   - 4.4 [Workflows](#44-workflows)
   - 4.5 [Safety Boundaries](#45-safety-boundaries)
   - 4.6 [Deterministic Rule Catalog](#46-deterministic-rule-catalog)
5. [AI Intelligence Layer](#5-ai-intelligence-layer)
   - 5.1 [AI Architecture Principles](#51-ai-architecture-principles)
   - 5.2 [Recommendation Engine](#52-recommendation-engine)
   - 5.3 [Anomaly Detection Framework](#53-anomaly-detection-framework)
   - 5.4 [Optimization Engine](#54-optimization-engine)
   - 5.5 [Learning Loop](#55-learning-loop)
   - 5.6 [AI Output as Platform Entities](#56-ai-output-as-platform-entities)
6. [End-to-End Data Flow](#6-end-to-end-data-flow)
   - 6.1 [The Complete Chain](#61-the-complete-chain)
   - 6.2 [Real-Time Safety Path](#62-real-time-safety-path)
   - 6.3 [Async Intelligence Path](#63-async-intelligence-path)
   - 6.4 [Human-in-the-Loop Path](#64-human-in-the-loop-path)
   - 6.5 [Cross-Building Fleet Path](#65-cross-building-fleet-path)
7. [The Intelligence Pipeline](#7-the-intelligence-pipeline)
   - 7.1 [Stage 1: Collection](#71-stage-1-collection)
   - 7.2 [Stage 2: Processing](#72-stage-2-processing)
   - 7.3 [Stage 3: Analysis](#73-stage-3-analysis)
   - 7.4 [Stage 4: Recommendation](#74-stage-4-recommendation)
   - 7.5 [Stage 5: Feedback](#75-stage-5-feedback)
8. [MVP AI Scope](#8-mvp-ai-scope)
9. [Phase 2+ AI Evolution](#9-phase-2-ai-evolution)
10. [Platform Intelligence — Cross-Building](#10-platform-intelligence--cross-building)
11. [Integration Interfaces](#11-integration-interfaces)
12. [Verification Checklist](#12-verification-checklist)
13. [Appendices](#13-appendices)

---

## 1. Document Positioning

### 1.1 Purpose

This document defines the **Automation Runtime** and **AI Intelligence Layer** — the two layers that sit between raw device data and the human user. Together, they form the **intelligence core** of the AI Smart Home Automation Platform.

### 1.2 Document Chain Position

```
WHY:   DOC_001 — Product Vision / DOC_002 — Market Analysis
       DOC_003 — Competitor Analysis / DOC_004 — Business Plan

WHAT:  DOC_005 — Product Requirements Document (PRD)

HOW:   DOC_006 — System Architecture Document
       DOC_007 — Hardware Prototype Specification
       DOC_008 — ESPHome Implementation Specification
  →    DOC_009 — Automation & AI Runtime Specification  ← YOU ARE HERE

PROVE: DOC_010 — Prototype Testing & Validation Plan (next)
       DOC_011 — Pilot Installation Plan
```

### 1.3 Prerequisite Knowledge

This document assumes the reader is familiar with:
- **DOC_006** — system-level architecture, fail-safe hierarchy, MQTT topology, security domains
- **DOC_007** — ESP32 pin assignments, sensor/actuator electrical interfaces, enclosure design
- **DOC_008** — ESPHome configuration architecture, MQTT topic scheme, device lifecycle, OTA mechanism

### 1.4 What This Document Is

- The **behavioral specification** for the Automation Runtime — how events become actions
- The **architectural specification** for the AI Intelligence Layer — how data becomes insight
- The **contract** between the automation engine and the AI layer
- The **safety doctrine** — the rules that prevent AI from causing harm

### 1.5 What This Document Is NOT

- ❌ A Home Assistant tutorial or configuration guide (see [home-assistant.io](https://www.home-assistant.io))
- ❌ A machine learning implementation guide (no model architectures, no training scripts)
- ❌ A cloud architecture document (covered in DOC_006 §7)
- ❌ A production AI infrastructure specification (GPU clusters, model serving, MLOps)
- ❌ A training specification for custom LLMs
- ❌ Authorization for autonomous dangerous actions

---

## 2. The Critical Rule

### 2.1 The Rule

```
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                        THE CRITICAL RULE — DOC_009                        │
│                                                                          │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                                                                   │  │
│   │   1. AI SUGGESTS.                                                 │  │
│   │      AI analyzes data, detects patterns, makes recommendations.   │  │
│   │      AI output is ALWAYS a SUGGESTION — never a command.          │  │
│   │                                                                   │  │
│   │   2. AUTOMATION EXECUTES.                                         │  │
│   │      The Automation Runtime validates, decides, and acts.         │  │
│   │      Automation is the SOLE AUTHORITY for all actuator commands.   │  │
│   │                                                                   │  │
│   │   3. SAFETY RULES OVERRIDE AI.                                    │  │
│   │      Deterministic safety rules ALWAYS take precedence over       │  │
│   │      probabilistic AI recommendations.                            │  │
│   │      When AI and Safety conflict → Safety wins. No exceptions.    │  │
│   │                                                                   │  │
│   └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.2 What The Rule Means — A Concrete Example

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    THE RULE IN ACTION — LEAK DETECTION                     │
│                                                                           │
│  SCENARIO: Humidity in Apartment 23 has been slowly rising for 3 hours.   │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AI LAYER (analyzing historical data, async):                       │ │
│  │                                                                      │ │
│  │  "Humidity in Apt 23 Kitchen rose 18% over 3 hours.                 │ │
│  │   No valve open event recorded. Temperature stable.                 │ │
│  │   Pattern matches: slow pipe leak behind drywall.                   │ │
│  │   Confidence: 73%.                                                   │ │
│  │                                                                      │ │
│  │   RECOMMENDATION: Inspect kitchen wall behind sink for              │ │
│  │   moisture. Possible slow pipe leak."                               │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                       │
│                                    ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AUTOMATION RUNTIME (real-time, deterministic):                      │ │
│  │                                                                      │ │
│  │  Evaluating AI recommendation:                                       │ │
│  │  • Is there a confirmed leak sensor trigger? → NO                    │ │
│  │  • Has a safety threshold been breached? → NO (humidity < 80%)       │ │
│  │  • Does this require immediate automated action? → NO                │ │
│  │                                                                      │ │
│  │  ACTION:                                                             │ │
│  │  • Create MEDIUM-priority notification to resident:                 │ │
│  │    "Unusual humidity pattern detected in kitchen.                    │ │
│  │     AI suggests pipe inspection. No immediate danger."               │ │
│  │  • Create LOW-priority task for building manager dashboard           │ │
│  │  • DO NOT close valve (no leak confirmed)                            │ │
│  │  • DO NOT dispatch emergency plumber                                  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ─────────────────────────────────────────────────────────────────────── │
│                                                                           │
│  CONTRAST: If a leak sensor HAD triggered:                                │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AUTOMATION RUNTIME:                                                 │ │
│  │                                                                      │ │
│  │  • Leak sensor Apt 23 Kitchen = WET → CONFIRMED                      │ │
│  │  • Safety rule TRIGGERED: "IF leak = ON THEN close valve"            │ │
│  │  • ACTION: Close valve IMMEDIATELY (Level 1 + Level 2)               │ │
│  │  • ACTION: Send CRITICAL notification to resident + manager          │ │
│  │  • AI recommendation is SECONDARY — the safety rule already acted    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  THIS IS THE RULE:                                                        │
│  AI says "Possible leak pattern detected."                                │
│  Automation says "Close valve because sensor confirmed leak."             │
│  Safety rules override AI. Always.                                        │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.3 The Decision Hierarchy

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        DECISION HIERARCHY                                  │
│                                                                           │
│  LEVEL 0: PHYSICAL SAFETY (Hardwired)                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Cannot be overridden by ANY software.                               │ │
│  │  • Manual valve override handle (physical)                          │ │
│  │  • Circuit breaker (physical disconnect)                            │ │
│  │  • Fail-safe: power loss → NC valve opens                            │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                      │
│                           OVERRIDES ▼                                     │
│                                                                           │
│  LEVEL 1: SAFETY RULES (Deterministic, on-device)                         │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  IF leak_sensor == WET → close valve. No conditions. No delays.     │ │
│  │  Runs on ESP32. No network needed. No AI needed.                    │ │
│  │  Can be overridden ONLY by Level 0 (physical).                      │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                      │
│                           OVERRIDES ▼                                     │
│                                                                           │
│  LEVEL 2: AUTOMATION RULES (Deterministic, HA-based)                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Multi-sensor correlation, notification routing, scene management.   │ │
│  │  IF safety rule conflicts with automation rule → safety wins.        │ │
│  │  Can add conditions (time-of-day, user presence) but CANNOT          │ │
│  │  override a Level 1 safety action.                                   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                      │
│                           OVERRIDES ▼                                     │
│                                                                           │
│  LEVEL 3: AI RECOMMENDATIONS (Probabilistic, platform-based)              │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  "Based on pattern analysis, I recommend..."                         │ │
│  │  AI recommendations are INPUTS to Level 2 rules — never commands.    │ │
│  │  Automation validates before acting.                                 │ │
│  │  Cannot override ANY Level 0–2 action.                               │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Architecture Overview — The Intelligence Stack

### 3.1 Where This Document Fits

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     THE INTELLIGENCE STACK                                  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 7: USER INTERFACES                                           │ │
│  │  Dashboards · Notifications · Reports · Voice (future)              │ │
│  │  ◄── Covered in DOC_005 (PRD), DOC_006 (Architecture)               │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    ▲                                      │
│                     AI output surfaces here                                │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 6: AI INTELLIGENCE LAYER   ◄── THIS DOCUMENT (Part 2)        │ │
│  │  Recommendations · Anomaly Detection · Optimization · Learning Loop │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    ▲                                      │
│                     AI reads from Platform                                 │
│                     AI writes recommendations TO Automation               │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 5: PLATFORM LAYER                                            │ │
│  │  Multi-Tenant · Device Registry · Event Aggregation · Analytics     │ │
│  │  ◄── Covered in DOC_006 §7                                          │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    ▲                                      │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 4: AUTOMATION RUNTIME   ◄── THIS DOCUMENT (Part 1)           │ │
│  │  Event Processing · Rules · Scenes · Workflows · Safety Boundaries  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    ▲                                      │
│                     MQTT messages from ESP32                               │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 3: EDGE CONTROL (ESP32 + ESPHome)                            │ │
│  │  ◄── Covered in DOC_008                                             │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    ▲                                      │
│                     GPIO / I²C / UART                                     │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYERS 1–2: PHYSICAL WORLD + SENSORS/ACTUATORS                     │ │
│  │  ◄── Covered in DOC_007                                             │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 3.2 The Two Engines

This document defines two engines that operate on fundamentally different principles:

| Dimension | Automation Runtime | AI Intelligence Layer |
|---|---|---|
| **Philosophy** | Deterministic: IF X THEN Y | Probabilistic: "Based on patterns, P(outcome) = 73%" |
| **Temporal Mode** | Real-time (sub-second to seconds) | Async (minutes to hours to days) |
| **Output** | Actions (valve close, notification send) | Recommendations (inspect pipe, adjust schedule) |
| **Authority** | Authoritative — executes directly | Advisory — suggests; automation validates |
| **Failure Mode** | Fail-safe: default to safe state | Fail-quiet: stop suggesting; automation continues |
| **Latency Requirement** | <1 second (safety-critical) | Minutes to hours (analysis window) |
| **Data Scope** | Current state + recent history | Historical patterns + cross-apartment correlations |
| **Update Mechanism** | YAML configuration changes | Model retraining on new data |
| **Safety Certification** | Must be verifiable and auditable | Must be overridable and explainable |

---

## 4. Automation Runtime

### 4.1 Event Processing Engine

#### 4.1.1 Event Architecture

The Automation Runtime is an **event-driven state machine**. Everything that happens in the platform is an event. The runtime consumes events, evaluates rules, and produces actions.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        EVENT PROCESSING ARCHITECTURE                       │
│                                                                           │
│  EVENT SOURCES                    EVENT PROCESSING         EVENT OUTPUTS   │
│  ─────────────                    ────────────────         ─────────────   │
│                                                                           │
│  ┌──────────────┐                ┌──────────────┐        ┌──────────────┐│
│  │ ESP32/ESPHome│──MQTT─────────►│              │        │  Valve       ││
│  │ (sensors)    │                │              │        │  CLOSE/OPEN  ││
│  └──────────────┘                │              │        └──────────────┘│
│                                  │              │                        │
│  ┌──────────────┐                │   HOME       │        ┌──────────────┐│
│  │ User Action  │──WebSocket────►│  ASSISTANT   │───────►│  Telegram    ││
│  │ (dashboard)  │                │              │        │  Notification││
│  └──────────────┘                │  EVENT BUS   │        └──────────────┘│
│                                  │              │                        │
│  ┌──────────────┐                │              │        ┌──────────────┐│
│  │ AI Engine    │──REST API─────►│              │───────►│  Log Entry   ││
│  │ (recommend.) │                │              │        │  (database)  ││
│  └──────────────┘                └──────────────┘        └──────────────┘│
│                                                                           │
│  ┌──────────────┐                                                         │
│  │ Time / Cron  │──Scheduler─────────────────────────────────────────────│
│  │ (schedules)  │                                                         │
│  └──────────────┘                                                         │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.1.2 Event Taxonomy

| Event Category | Source | Examples | Processing Priority |
|---|---|---|---|
| **SAFETY** | ESP32 GPIO, MQTT | `leak_sensor_1 = ON`, `smoke_detector = ALARM` | **CRITICAL** — processed immediately, bypasses all queues |
| **STATE_CHANGE** | ESP32, HA entities | `valve = CLOSED`, `temperature = 24.5°C`, `controller = OFFLINE` | **HIGH** — processed within 500ms |
| **USER_ACTION** | Dashboard, API | `user closed valve manually`, `scene activated` | **HIGH** — processed within 500ms |
| **AI_RECOMMENDATION** | AI Engine → REST API | `anomaly_score = 85`, `maintenance_alert = valve_wear` | **MEDIUM** — processed within 5 seconds |
| **DIAGNOSTIC** | ESP32 telemetry | `wifi_rssi = -52`, `free_heap = 184320`, `uptime = 86400` | **LOW** — processed within 30 seconds |
| **SCHEDULED** | Time/cron | `02:00 — daily health check`, `Monday 09:00 — weekly report` | **LOW** — processed at scheduled time |

#### 4.1.3 Event Processing Pipeline

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        EVENT PROCESSING PIPELINE                            │
│                                                                           │
│  EVENT INBOUND                                                            │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 1: NORMALIZE                                                │  │
│  │  • Extract: event_type, entity_id, new_state, old_state, timestamp │  │
│  │  • Enrich: add apartment_id, building_id, device_class, location   │  │
│  │  • Standardize: every event has the same schema regardless of      │  │
│  │    source (MQTT, WebSocket, REST, scheduler)                       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 2: CLASSIFY                                                 │  │
│  │  • SAFETY: bypasses all queues, executes immediately               │  │
│  │  • STATE_CHANGE: enters rule evaluation queue                      │  │
│  │  • AI_RECOMMENDATION: enters validation queue                      │  │
│  │  • DIAGNOSTIC: enters metrics pipeline                             │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 3: EVALUATE                                                 │  │
│  │  • Find all automations triggered by this event                    │  │
│  │  • Evaluate conditions (AND/OR/NOT, templates, time, state)        │  │
│  │  • Resolve conflicts (safety > automation > AI recommendation)     │  │
│  │  • Deduplicate (same action requested by multiple rules → execute  │  │
│  │    once)                                                            │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 4: EXECUTE                                                  │  │
│  │  • Call services (switch.turn_on, notify.telegram, logbook.log)    │  │
│  │  • Wait for confirmations (valve state change, message delivered)  │  │
│  │  • If action fails → retry (configurable) → escalate on failure    │  │
│  │  • Log action result with correlation_id                            │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STAGE 5: RECORD                                                   │  │
│  │  • Write to event log (SQLite → PostgreSQL)                        │  │
│  │  • Update entity state history                                     │  │
│  │  • Publish to analytics stream (for AI pipeline)                   │  │
│  │  • Update dashboard in real-time (WebSocket)                       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.1.4 Event Schema

Every event in the platform conforms to a standard schema:

```json
{
  "event_id": "evt_a1b2c3d4",
  "correlation_id": "corr_x7y8z9",
  "timestamp": "2026-07-28T14:32:05.123Z",
  "source": "mqtt",
  "event_type": "state_change",
  "priority": "critical",
  "entity_id": "binary_sensor.apt_12_leak_sensor_1",
  "old_state": "off",
  "new_state": "on",
  "context": {
    "building_id": "bldg_01",
    "apartment_id": "apt_12",
    "device_class": "water-guard-v2",
    "device_id": "water-guard-v2-01",
    "location": "Kitchen Sink",
    "trigger_source": "gpio"
  },
  "attributes": {
    "device_class": "moisture",
    "friendly_name": "Leak Sensor 1 - Kitchen"
  }
}
```

### 4.2 Automation Rules

#### 4.2.1 Rule Architecture

Automation rules are the **deterministic core** of the platform. They follow the Home Assistant automation model: **Trigger → Condition → Action**.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        AUTOMATION RULE ANATOMY                              │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  TRIGGER                                                             │ │
│  │  ┌───────────────────────────────────────────────────────────────┐  │ │
│  │  │  What starts the automation?                                   │  │ │
│  │  │                                                                │  │ │
│  │  │  • State change: entity goes from X to Y                      │  │ │
│  │  │  • Numeric state: value crosses threshold                     │  │ │
│  │  │  • Time: at specific time, recurring schedule                 │  │ │
│  │  │  • Event: custom event fired                                  │  │ │
│  │  │  • MQTT: specific topic published                             │  │ │
│  │  │  • Webhook: external system triggers                          │  │ │
│  │  │  • AI Recommendation: ai_anomaly_score > threshold            │  │ │
│  │  └───────────────────────────────────────────────────────────────┘  │ │
│  │                           │                                         │ │
│  │                           ▼                                         │ │
│  │  ┌───────────────────────────────────────────────────────────────┐  │ │
│  │  │  CONDITION (Optional)                                          │  │ │
│  │  │  ┌─────────────────────────────────────────────────────────┐  │  │ │
│  │  │  │  Must be true for action to execute.                     │  │  │ │
│  │  │  │                                                          │  │  │ │
│  │  │  │  • State condition: entity is in specific state          │  │  │ │
│  │  │  │  • Numeric condition: value above/below threshold        │  │  │ │
│  │  │  │  • Time condition: before/after specific time            │  │  │ │
│  │  │  │  • Zone condition: person is in specific zone            │  │  │ │
│  │  │  │  • Template condition: custom Jinja2 expression          │  │  │ │
│  │  │  │  • AND/OR/NOT: combine conditions                        │  │  │ │
│  │  │  │                                                          │  │  │ │
│  │  │  │  SAFETY RULE: Safety automations have NO conditions.     │  │  │ │
│  │  │  │  IF leak = ON → close valve. Always. No exceptions.      │  │  │ │
│  │  │  └─────────────────────────────────────────────────────────┘  │  │ │
│  │  └───────────────────────────────────────────────────────────────┘  │ │
│  │                           │                                         │ │
│  │                           ▼                                         │ │
│  │  ┌───────────────────────────────────────────────────────────────┐  │ │
│  │  │  ACTION                                                         │  │ │
│  │  │  ┌─────────────────────────────────────────────────────────┐  │  │ │
│  │  │  │  What the automation does.                               │  │  │ │
│  │  │  │                                                          │  │  │ │
│  │  │  │  • Call service: switch.turn_on, light.turn_off          │  │  │ │
│  │  │  │  • Send notification: notify.telegram, notify.email      │  │  │ │
│  │  │  │  • Log event: logbook.log                                │  │  │ │
│  │  │  │  • Activate scene: scene.turn_on                         │  │  │ │
│  │  │  │  • Run script: script.emergency_shutoff                  │  │  │ │
│  │  │  │  • Delay / Wait: wait for condition or time              │  │  │ │
│  │  │  │  • Repeat / Loop: repeat action N times                  │  │  │ │
│  │  │  │  • Choose (if/else): conditional action branching        │  │  │ │
│  │  │  │  • Parallel: execute multiple actions simultaneously     │  │  │ │
│  │  │  └─────────────────────────────────────────────────────────┘  │  │ │
│  │  └───────────────────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.2.2 Rule Categories

| Category | Priority | Has Conditions? | Example |
|---|---|---|---|
| **SAFETY** | CRITICAL | **NO** — always executes | IF leak = ON → close valve |
| **PROTECTION** | HIGH | YES — context-aware | IF leak = ON AND time is 00:00–06:00 → close valve + call building manager |
| **COMFORT** | MEDIUM | YES — user-aware | IF temperature < 18°C AND occupancy = YES → turn on heating |
| **NOTIFICATION** | MEDIUM | YES — routing logic | IF event_type = leak → notify resident; IF resident unresponsive → escalate to manager |
| **MAINTENANCE** | LOW | YES — scheduled or threshold | IF valve_cycles > 1000 → create maintenance ticket |
| **AI_AUGMENTED** | MEDIUM | YES — AI recommendation + rule validation | IF ai_leak_probability > 0.8 AND humidity > 60% → send inspection recommendation |

#### 4.2.3 Rule Templates (Blueprints)

Rules are instantiated from **blueprints** — parameterized templates that can be applied to any apartment:

```yaml
# Blueprint: Water Leak — Immediate Shutoff (SAFETY)
# This blueprint is instantiated per apartment with apartment_id substituted.
# Category: SAFETY. No conditions. Always executes.

blueprint:
  name: Water Leak — Safety Shutoff
  description: >
    IMMEDIATE valve closure when ANY leak sensor in the apartment triggers.
    No conditions. No delays. This is a SAFETY rule — it always executes.
  domain: automation
  input:
    apartment_id:
      name: Apartment ID
      selector:
        text:
    leak_sensors:
      name: Leak Sensor Entities
      selector:
        entity:
          domain: binary_sensor
          device_class: moisture
          multiple: true
    valve_switch:
      name: Valve Control Switch
      selector:
        entity:
          domain: switch
    notification_targets:
      name: Notification Chat IDs
      selector:
        text:
    building_manager_chat_id:
      name: Building Manager Chat ID
      selector:
        text:

trigger:
  - platform: state
    entity_id: !input leak_sensors
    to: "on"

condition: []  # NO CONDITIONS — this is a safety rule

action:
  # ACTION 1: Close valve IMMEDIATELY
  - service: switch.turn_on
    target:
      entity_id: !input valve_switch

  # ACTION 2: Send critical notification to resident
  - service: notify.telegram
    data:
      target: !input notification_targets
      message: >
        🚨 WATER LEAK DETECTED
        Apartment: {{ apartment_id }}
        Sensor: {{ trigger.to_state.attributes.friendly_name }}
        Time: {{ now().strftime('%H:%M:%S') }}
        Action: Valve CLOSED automatically.
        Check apartment immediately.

  # ACTION 3: Send alert to building manager
  - service: notify.telegram
    data:
      target: !input building_manager_chat_id
      message: >
        🚨 LEAK ALERT — {{ apartment_id }}
        Sensor: {{ trigger.to_state.attributes.friendly_name }}
        Valve: CLOSED
        Resident notified: YES

  # ACTION 4: Log event
  - service: logbook.log
    data:
      name: "SAFETY: Leak Shutoff"
      message: >
        SAFETY RULE EXECUTED. Apartment: {{ apartment_id }}.
        Sensor: {{ trigger.to_state.name }}.
        Valve closed. Timestamp: {{ now() }}.
```

#### 4.2.4 Rule Conflict Resolution

When multiple rules fire simultaneously and produce conflicting actions:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        RULE CONFLICT RESOLUTION                              │
│                                                                           │
│  PRIORITY ORDER (highest wins):                                           │
│                                                                           │
│  1. SAFETY rules (e.g., close valve on leak)                             │
│     ↓ overrides                                                           │
│  2. PROTECTION rules (e.g., close valve on high humidity + AI warning)   │
│     ↓ overrides                                                           │
│  3. COMFORT rules (e.g., adjust temperature)                             │
│     ↓ overrides                                                           │
│  4. MAINTENANCE rules (e.g., schedule inspection)                        │
│     ↓ overrides                                                           │
│  5. AI_AUGMENTED rules (e.g., send recommendation notification)          │
│                                                                           │
│  CONFLICT EXAMPLE:                                                        │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Rule A (COMFORT): IF temperature < 22°C → OPEN heating valve      │  │
│  │  Rule B (SAFETY): IF leak_sensor = ON → CLOSE all valves           │  │
│  │                                                                     │  │
│  │  RESOLUTION: Rule B wins. All valves close. Heating stops.         │  │
│  │  Safety overrides comfort. Always.                                  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Scenes

#### 4.3.1 Scene Definition

A **scene** is a named collection of target states for a set of entities. Activating a scene sets all specified entities to their target states simultaneously.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        SCENE ARCHITECTURE                                   │
│                                                                           │
│  SCENE: "Night Mode"                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Entity                          Target State                       │ │
│  │  ───────                         ────────────                       │ │
│  │  switch.apt_12_main_valve        CLOSED (safety — water off at      │ │
│  │                                   night when asleep)                 │ │
│  │  automation.leak_response        ARMED (sensitivity: high — no      │ │
│  │                                   background humidity from cooking)  │ │
│  │  notify.telegram                 ENABLED (critical only — don't     │ │
│  │                                   wake resident for low-priority)    │ │
│  │  light.bedroom                   OFF                                │ │
│  │  climate.living_room             SETBACK 18°C                        │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  SCENE: "Vacation Mode"                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Entity                          Target State                       │ │
│  │  ───────                         ────────────                       │ │
│  │  switch.apt_12_main_valve        CLOSED (water off when away)       │ │
│  │  switch.apt_12_hot_water_valve   CLOSED                              │ │
│  │  automation.leak_response        ARMED (sensitivity: high)           │ │
│  │  notify.telegram                 ESCALATED (notify resident AND     │ │
│  │                                   building manager on any event)     │ │
│  │  climate.all                     OFF (no heating/cooling)            │ │
│  │  sensor.health_check_interval    4 hours (increased monitoring)      │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  SCENE: "Home — Normal"                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Entity                          Target State                       │ │
│  │  ───────                         ────────────                       │ │
│  │  switch.apt_12_main_valve        OPEN (normal water use)            │ │
│  │  automation.leak_response        ARMED (standard sensitivity)       │ │
│  │  notify.telegram                 STANDARD (all events to resident)   │ │
│  │  climate.living_room             COMFORT 22°C                        │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.3.2 Scene Safety Constraints

| Constraint | Rule |
|---|---|
| **Scene cannot disable safety automations** | A scene may adjust notification routing but CANNOT disable the leak detection automation |
| **Scene activation is logged** | Every scene activation is recorded with: who, when, which scene |
| **Scene state is visible** | Current active scene is displayed on dashboard |
| **Scene auto-deactivation** | Safety events (leak detected) auto-deactivate comfort scenes and activate "Emergency" scene |
| **Scene conflicts** | If two scenes specify different states for the same entity, the last-activated scene wins — unless a safety rule has set that entity, in which case the safety state is preserved |

### 4.4 Workflows

#### 4.4.1 Workflow Definition

A **workflow** is a multi-step sequence of actions with branching logic, waits, and error handling. Workflows are more complex than simple automations — they model business processes, not just reactive rules.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        WORKFLOW: LEAK INCIDENT RESPONSE                     │
│                                                                           │
│  TRIGGER: leak_sensor = ON                                                │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 1: IMMEDIATE SAFETY RESPONSE                                 │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  • Close main valve (Level 1 + Level 2)                      │  │  │
│  │  │  • Close zone valves if multi-valve system                   │  │  │
│  │  │  • Log event with timestamp                                  │  │  │
│  │  │  • Set apartment status = "LEAK_ACTIVE"                      │  │  │
│  │  │  • Latency target: <1 second                                 │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  │                           │                                         │  │
│  │                           ▼                                         │  │
│  │  STEP 2: NOTIFY RESIDENT                                            │  │
│  │  ┌──────────────────────────────────────────────────────────────┘  │  │
│  │  │  • Send CRITICAL Telegram message to resident                  │  │
│  │  │  • Include: apartment, sensor location, timestamp, action      │  │
│  │  │  • Request acknowledgment: "Reply YES to confirm receipt"       │  │
│  │  │  • Start acknowledgment timer: 5 minutes                       │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  │                           │                                         │  │
│  │                           ▼                                         │  │
│  │  STEP 3: WAIT FOR ACKNOWLEDGMENT OR TIMEOUT                         │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  BRANCH A: Resident acknowledges within 5 minutes             │  │  │
│  │  │  • Log: "Resident acknowledged at {time}"                     │  │  │
│  │  │  • Send: "Thank you. Valve is closed. Please check apartment."│  │  │
│  │  │  • Proceed to Step 4                                          │  │  │
│  │  │                                                               │  │  │
│  │  │  BRANCH B: NO acknowledgment within 5 minutes                 │  │  │
│  │  │  • Escalate: notify building manager                          │  │  │
│  │  │  • Escalate: call resident's phone number (if available)      │  │  │
│  │  │  • Proceed to Step 4 with escalated flag                      │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  │                           │                                         │  │
│  │                           ▼                                         │  │
│  │  STEP 4: AI ANALYSIS (async)                                        │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  • AI reviews: sensor history, duration, other sensors        │  │  │
│  │  │  • AI classifies: real leak / false alarm / test              │  │  │
│  │  │  • AI outputs classification and confidence                   │  │  │
│  │  │  • If confidence > 90%: attach AI analysis to notification    │  │  │
│  │  │  • If classified as false alarm: send lower-priority update   │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  │                           │                                         │  │
│  │                           ▼                                         │  │
│  │  STEP 5: RESOLUTION                                                │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │  • Leak source fixed, sensor dried, valve manually reopened   │  │  │
│  │  │  • Resident or technician sets status = "RESOLVED"            │  │  │
│  │  │  • System logs resolution: time, who resolved, action taken   │  │  │
│  │  │  • AI records outcome for future training                     │  │  │
│  │  │  • Apartment returns to normal monitoring                     │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.4.2 Workflow Catalog

| Workflow | Trigger | Steps | Safety-Critical? |
|---|---|---|---|
| **Leak Incident Response** | `leak_sensor = ON` | Close valve → notify resident → wait ack → escalate → AI analysis → resolution | **YES** — Step 1 is safety |
| **Apartment Provisioning** | Admin action: "Provision Apartment" | Register building → register apartment → flash controller → verify entities → apply blueprints → test → activate | No |
| **Device Decommissioning** | Admin action: "Decommission Device" | Maintenance mode → verify no automations → clear MQTT → erase Wi-Fi → remove from registry | No |
| **OTA Fleet Update** | New firmware published | Check compatibility → stage devices → notify residents → update in batches → verify → rollback on failure | No — but affects safety devices |
| **Monthly Health Report** | Cron: 1st of month | Aggregate metrics → detect trends → compare to baseline → generate report → email to stakeholders | No |
| **Emergency Building Evacuation** | Multiple smoke detectors OR manual trigger | Close all gas valves → open all electronic locks → activate sirens → notify fire department → notify all residents | **YES** — fire safety |
| **Resident Move-In** | Admin action: "Activate Resident" | Create user account → assign to apartment → configure notifications → activate dashboard → start trial subscription | No |
| **Resident Move-Out** | Admin action: "Deactivate Resident" | Deactivate dashboard access → stop notifications → export data → offer data deletion → mark apartment vacant | No |

### 4.5 Safety Boundaries

#### 4.5.1 The Safety Boundary Concept

A **safety boundary** is a hard limit that software cannot cross — regardless of user input, AI recommendation, or automation logic.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        SAFETY BOUNDARIES                                    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                    SOFTWARE DOMAIN                                    │ │
│  │  ┌───────────────────────────────────────────────────────────────┐  │ │
│  │  │  AI RECOMMENDATIONS                                            │  │ │
│  │  │  • "Increase heating to 24°C based on learned preference"     │  │ │
│  │  │  • "Close valve — 73% probability of leak pattern"            │  │ │
│  │  │  • "Schedule valve replacement within 60 days"                │  │ │
│  │  └───────────────────────────────────────────────────────────────┘  │ │
│  │                           │                                         │ │
│  │  ┌───────────────────────────────────────────────────────────────┐  │ │
│  │  │  AUTOMATION RULES                                              │  │ │
│  │  │  • IF leak_sensor = ON → close valve                          │  │ │
│  │  │  • IF temperature < 18°C → turn on heating                    │  │ │
│  │  │  • IF valve_cycles > 1000 → create maintenance ticket         │  │ │
│  │  └───────────────────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                    │                                      │
│              ═══════════════════════╪═══════════════════════              │
│              ▎               SAFETY BOUNDARY               ▎              │
│              ═══════════════════════╪═══════════════════════              │
│                                    │                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                    HARD CONSTRAINTS (Software Cannot Cross)           │ │
│  │                                                                      │ │
│  │  1. VALVE CLOSURE IS ALWAYS AVAILABLE                                │ │
│  │     • Leak sensor → valve close path runs on ESP32 without HA       │ │
│  │     • Software cannot disable the ESP32 local fail-safe              │ │
│  │     • Software cannot add conditions to the Level 1 safety rule      │ │
│  │                                                                      │ │
│  │  2. VALVE REOPEN REQUIRES HUMAN CONFIRMATION                         │ │
│  │     • After a safety shutoff, valve reopens ONLY by:                 │ │
│  │       - Physical manual override handle                              │ │
│  │       - Explicit dashboard/API command from authenticated user       │ │
│  │     • Valve NEVER reopens automatically after a safety event         │ │
│  │     • AI CANNOT reopen a valve                                       │ │
│  │                                                                      │ │
│  │  3. MAXIMUM VALVE CYCLE RATE                                         │ │
│  │     • Valve cannot cycle more than 4 times per hour                  │ │
│  │     • Prevents oscillation: leak → close → dry → open → leak → ...  │ │
│  │     • Enforced at ESP32 level (Level 1)                              │ │
│  │                                                                      │ │
│  │  4. CRITICAL NOTIFICATIONS ARE ALWAYS SENT                           │ │
│  │     • Safety events generate notifications regardless of user        │ │
│  │       "Do Not Disturb" settings                                      │ │
│  │     • Escalation path: resident → building manager → platform admin  │ │
│  │     • Each escalation step has a timeout; if no ack, auto-escalate   │ │
│  │                                                                      │ │
│  │  5. POWER LOSS = SAFE STATE                                          │ │
│  │     • All valves fail OPEN (NC relay de-energized)                   │ │
│  │     • Exceptions (fire safety valves) must be explicitly justified   │ │
│  │       and documented in architecture review                          │ │
│  │                                                                      │ │
│  │  6. AI CANNOT DIRECTLY CONTROL ACTUATORS                             │ │
│  │     • AI output is treated as a sensor entity in HA                  │ │
│  │     • Only automation rules can send commands to actuators           │ │
│  │     • AI has NO direct MQTT publish access to command topics         │ │
│  │                                                                      │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 4.5.2 Safety Boundary Enforcement

| Boundary | Enforcement Point | Mechanism | Cannot Be Overridden By |
|---|---|---|---|
| **Valve closure always available** | ESP32 firmware | Level 1 `on_press` automation in ESPHome YAML | OTA update, HA restart, MQTT disconnect, any software |
| **Valve reopen requires human** | Home Assistant | Switch entity with confirmation dialog; no auto-reopen automation | AI recommendation, time-based automation |
| **Max valve cycle rate** | ESP32 firmware | Counter + timer in ESPHome `script`; resets hourly | Any MQTT command |
| **Critical notifications always sent** | Home Assistant | Separate notification action in safety automations; bypasses user prefs | User "Do Not Disturb" setting |
| **Power loss = safe state** | Hardware design | NC relay; spring-return valve; `restore_mode: ALWAYS_OFF` in ESPHome | Any software configuration |
| **AI cannot control actuators** | MQTT broker ACL | AI service account has PUBLISH permission only on `sensor/ai_*` topics; no PUBLISH on `switch/*/command` | Any AI engine update |

#### 4.5.3 Safety Invariants

These statements must be **provably true** at all times:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        SAFETY INVARIANTS                                    │
│                                                                           │
│  INVARIANT 1: At least one level of the fail-safe hierarchy is always     │
│               capable of closing the valve.                               │
│  VERIFICATION: Monthly test — disconnect Wi-Fi AND stop HA → wet sensor   │
│                → valve MUST close (Level 1 on ESP32).                     │
│                                                                           │
│  INVARIANT 2: No single software failure can prevent a safety action.     │
│  VERIFICATION: Code review — every safety action has at least one         │
│                redundant execution path that doesn't share dependencies.  │
│                                                                           │
│  INVARIANT 3: AI recommendation scores are never the sole trigger for     │
│               a safety action. A deterministic sensor reading or          │
│               rule condition must independently trigger the action.       │
│  VERIFICATION: Automation audit — every `switch.*` or `valve.*` action    │
│                traces back to a deterministic trigger, not only an AI     │
│                entity.                                                     │
│                                                                           │
│  INVARIANT 4: The system defaults to the safest state on any               │
│               unrecognized condition.                                      │
│  VERIFICATION: Fault injection testing — corrupt MQTT message, invalid    │
│                sensor reading, partial power loss → system must default   │
│                to safe state (valve open, notification sent).             │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.6 Deterministic Rule Catalog

This is the **complete catalog** of deterministic rules the Automation Runtime is capable of executing. Every rule is traceable to a functional requirement in DOC_005.

#### 4.6.1 MVP Rules (Phase 1)

| Rule ID | Name | Trigger | Condition | Action | Priority |
|---|---|---|---|---|---|
| **R001** | Leak Safety Shutoff | Any leak sensor = ON | None (safety rule) | Close main valve + notify resident + notify building manager + log event | **CRITICAL** |
| **R002** | Multi-Sensor Leak Escalation | Second leak sensor = ON within 30s of first | R001 already executed | Escalate notification: "MULTIPLE LEAKS — all valves closing" + notify platform admin | **CRITICAL** |
| **R003** | Controller Offline Alert | Controller status = OFFLINE for >15 min | Apartment is occupied | Notify platform admin: "Controller {name} offline" + create maintenance ticket | **HIGH** |
| **R004** | Sensor Unresponsive Alert | Sensor last_updated > 7 days ago | Apartment is occupied | Notify resident: "Sensor {name} may need checking" + create low-priority ticket | **MEDIUM** |
| **R005** | Valve Cycle Count Warning | Valve cycle count > 1000 | None | Create maintenance ticket: "Valve {name} approaching service interval" | **LOW** |
| **R006** | Daily Health Check | Time = 02:00 | System armed | Run self-test: verify all sensors report DRY, valve OPEN, controller ONLINE → log result | **LOW** |
| **R007** | Wi-Fi Signal Warning | RSSI < -80 dBm for >5 min | None | Notify platform admin: "Poor Wi-Fi at {device}" | **LOW** |
| **R008** | Manual Valve Control | User clicks "Close Valve" in dashboard | None | Close valve + log: "Manual valve closure by {user}" | **HIGH** |

#### 4.6.2 Phase 2 Rules

| Rule ID | Name | Trigger | Condition | Action | Priority |
|---|---|---|---|---|---|
| **R009** | AI-Augmented Leak Alert | `sensor.ai_leak_probability` > 0.80 | Humidity > 60% for >1 hour | Notify resident: "AI detected unusual humidity pattern. Recommend sensor check." + log | **MEDIUM** |
| **R010** | AI Maintenance Alert | `binary_sensor.ai_maintenance_alert_valve` = ON | None | Create maintenance ticket with AI recommendation details | **MEDIUM** |
| **R011** | Energy Anomaly Alert | `sensor.ai_energy_anomaly_score` > 80 | Occupancy = YES | Notify resident: "Unusual energy consumption detected" | **LOW** |
| **R012** | Temperature Out of Range | Temperature < 5°C or > 35°C | Apartment occupied | Notify resident + building manager: "Extreme temperature detected" | **HIGH** |
| **R013** | Fog/Freeze Protection | Temperature < 5°C | Valve position = CLOSED (night/vacation) | Open valve slightly (drip) to prevent pipe freeze — ONLY if explicitly enabled by resident | **MEDIUM** |

---

## 5. AI Intelligence Layer

### 5.1 AI Architecture Principles

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        AI ARCHITECTURE PRINCIPLES                            │
│                                                                           │
│  P1: AI IS A SENSOR, NOT A CONTROLLER                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AI output is published to the platform as sensor entities —        │ │
│  │  exactly like a temperature reading or a leak detector state.       │ │
│  │  Automation rules consume AI output as input.                       │ │
│  │  AI NEVER directly calls a service or actuates a device.            │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  P2: AI IS ASYNC                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AI analyzes historical data — minutes, hours, days of context.     │ │
│  │  AI does NOT participate in real-time safety decisions.             │ │
│  │  The automation engine handles sub-second responses independently. │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  P3: AI IS EXPLAINABLE                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Every AI recommendation includes:                                  │ │
│  │  • WHAT: The finding or suggestion                                  │ │
│  │  • WHY: The data and pattern that triggered it                      │ │
│  │  • CONFIDENCE: A numeric score (0–100)                              │ │
│  │  • EVIDENCE: Specific sensors, time ranges, threshold breaches      │ │
│  │  Users must be able to understand WHY the AI suggested something.   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  P4: AI IS OVERRIDABLE                                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • Any AI recommendation can be dismissed by a human                │ │
│  │  • Dismissal is recorded with: who, when, reason (optional)         │ │
│  │  • Dismissal data feeds back into AI training (learning loop)       │ │
│  │  • Repeatedly dismissed recommendations are suppressed              │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  P5: AI RESPECTS PRIVACY                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • AI models run on aggregate, anonymized data where possible       │ │
│  │  • Raw sensor data stays in the building's HA instance              │ │
│  │  • Fleet learning uses model gradients, not raw data (Phase 3+)     │ │
│  │  • Residents can opt out of AI features entirely                    │ │
│  │  • Opt-out means: AI models for that apartment are disabled;        │ │
│  │    deterministic safety automations continue unaffected             │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Recommendation Engine

#### 5.2.1 Recommendation Architecture

The Recommendation Engine transforms AI analysis into actionable, human-readable suggestions. It is the **primary user-facing output** of the AI layer.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        RECOMMENDATION ENGINE                                 │
│                                                                           │
│  INPUT                                OUTPUT                              │
│  ─────                                ──────                              │
│                                                                           │
│  ┌──────────────────┐               ┌──────────────────┐                 │
│  │ Anomaly Scores   │               │                  │                 │
│  │ (from §5.3)      │──────────────►│  RECOMMENDATION  │                 │
│  └──────────────────┘               │                  │                 │
│                                     │  "Based on       │                 │
│  ┌──────────────────┐               │   analysis,      │                 │
│  │ Predictions      │──────────────►│   we recommend:  │                 │
│  │ (from §5.4)      │               │   ..."           │                 │
│  └──────────────────┘               │                  │                 │
│                                     └────────┬─────────┘                 │
│  ┌──────────────────┐                        │                           │
│  │ Historical       │                        ▼                           │
│  │ Patterns         │──────────────► ┌──────────────────┐                 │
│  └──────────────────┘               │                  │                 │
│                                     │  NOTIFICATION    │                 │
│  ┌──────────────────┐               │  GENERATION      │                 │
│  │ Cross-Apartment  │──────────────►│                  │                 │
│  │ Benchmarks       │               │  • Resident      │                 │
│  └──────────────────┘               │  • Building Mgr  │                 │
│                                     │  • Platform Admin│                 │
│                                     └──────────────────┘                 │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 5.2.2 Recommendation Schema

Every AI recommendation follows a standard schema:

```json
{
  "recommendation_id": "rec_x1y2z3",
  "timestamp": "2026-07-28T14:32:05.123Z",
  "target": {
    "apartment_id": "apt_23",
    "building_id": "bldg_01",
    "user_roles": ["resident", "building_manager"]
  },
  "category": "maintenance",
  "priority": "medium",
  "finding": "Unusual humidity rise detected in kitchen zone",
  "recommendation": "Inspect kitchen wall behind sink for moisture. Possible slow pipe leak.",
  "confidence": 73,
  "evidence": [
    {
      "sensor": "sensor.apt_23_humidity_kitchen",
      "observation": "Rose from 45% to 63% over 3 hours",
      "baseline": "Typically 42-48% at this time of day",
      "deviation": "+18 percentage points"
    },
    {
      "sensor": "binary_sensor.apt_23_leak_kitchen",
      "observation": "No leak trigger (still DRY)",
      "relevance": "Leak may be behind drywall, not yet reaching floor sensor"
    },
    {
      "sensor": "switch.apt_23_main_valve",
      "observation": "No valve operation in window",
      "relevance": "Excludes: faucet left running, appliance leak with visible water"
    }
  ],
  "suggested_action": "NOTIFY_RESIDENT",
  "automation_trigger": false,
  "requires_human_validation": true,
  "auto_dismiss_after": "2026-08-04T14:32:05.123Z",
  "entity_mapping": {
    "sensor.ai_humidity_anomaly_apt_23": 73,
    "binary_sensor.ai_pipe_leak_pattern_apt_23": "ON"
  }
}
```

#### 5.2.3 Recommendation Categories

| Category | Description | Example | Default Action |
|---|---|---|---|
| **MAINTENANCE** | Predictive — component may need service | "Valve motor current 18% above baseline. Recommend inspection." | Create maintenance ticket |
| **EFFICIENCY** | Optimization — resource usage can be improved | "Heating usage 40% above building average. Recommend schedule adjustment." | Notify resident with suggestion |
| **ANOMALY** | Unusual pattern — investigate | "Humidity rising without valve open event. Possible hidden leak." | Notify resident + manager |
| **SAFETY_ADVISORY** | Elevated risk — preventive action recommended | "Multiple apartments in building show pressure drop. Possible main pipe issue." | Notify building manager; escalate if multiple sensors confirm |
| **COMFORT** | Quality of life improvement | "Living room typically occupied 18:00–22:00. Pre-heat schedule recommended." | Notify resident (low priority) |
| **INSIGHT** | Interesting pattern — no action needed | "Your energy consumption this month is 12% lower than last month." | Include in monthly report |

#### 5.2.4 Recommendation Routing

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        RECOMMENDATION ROUTING MATRIX                        │
│                                                                           │
│  CATEGORY           RESIDENT        BUILDING MGR     PLATFORM ADMIN       │
│  ─────────          ────────        ────────────     ───────────────      │
│  MAINTENANCE        Notify          Create ticket    Log (metrics)        │
│  EFFICIENCY         Notify          Log (aggregate)  Log (benchmark)      │
│  ANOMALY            Notify          Notify           Log                   │
│  SAFETY_ADVISORY     Notify          NOTIFY +         NOTIFY +             │
│                                       ESCALATE        MONITOR              │
│  COMFORT             Notify          —                —                    │
│  INSIGHT             Monthly report  Monthly report   Dashboard            │
│                                                                           │
│  ROUTING RULES:                                                           │
│  • Confidence < 50%: Log only. Do not notify.                            │
│  • Confidence 50–70%: Include in weekly summary or low-priority notify.  │
│  • Confidence 70–90%: Notify with recommendation.                        │
│  • Confidence > 90%: Notify + create actionable ticket.                  │
│  • SAFETY_ADVISORY with confidence > 60%: Always notify.                 │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Anomaly Detection Framework

#### 5.3.1 What Anomaly Detection Does

Anomaly detection identifies **deviations from expected behavior** in sensor data. It answers the question: "Is this normal?"

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        ANOMALY DETECTION FRAMEWORK                           │
│                                                                           │
│  DETECTION METHODS (by Phase):                                            │
│                                                                           │
│  PHASE 1 (MVP): Statistical Thresholds                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • Moving average ± N standard deviations                           │ │
│  │  • Fixed thresholds: humidity > 80%, temp > 35°C, temp < 0°C       │ │
│  │  • Rate-of-change: humidity rise > 10%/hour → flag                 │ │
│  │  • These are deterministic rules, not ML — they run in HA          │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  PHASE 2 (Year 2): Statistical + Heuristic                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • Rolling z-score: is this value unusual for this sensor?          │ │
│  │  • Time-of-day / day-of-week baselines                              │ │
│  │  • Multi-sensor correlation: humidity rises but temp drops?         │ │
│  │  • Rule-based pattern matching: "3 anomalies in 7 days = pattern"   │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  PHASE 3+ (Year 3+): Machine Learning                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • Isolation Forest for unsupervised anomaly detection              │ │
│  │  • LSTM autoencoders for time-series anomaly detection              │ │
│  │  • Cross-apartment baseline comparison (fleet learning)             │ │
│  │  • NOTE: ML implementation is OUT OF SCOPE for this document.       │ │
│  │    This section defines WHAT anomaly detection must do;             │ │
│  │    the ML architecture will be specified in DOC_016.                │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ANOMALY TYPES:                                                           │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  TYPE                EXAMPLE                   OUTPUT                │ │
│  │  ────                ───────                   ──────                │ │
│  │  POINT_ANOMALY       Single unusual reading    anomaly_score,        │ │
│  │                       (temp spike to 45°C)     sensor, timestamp      │ │
│  │                                                                      │ │
│  │  CONTEXTUAL_ANOMALY  Normal at noon,           anomaly_score,        │ │
│  │                       unusual at 3 AM           sensor, time_context  │ │
│  │                                                                      │ │
│  │  COLLECTIVE_ANOMALY  Sequence of readings      anomaly_score,        │ │
│  │                       that together are         sensor_group,         │ │
│  │                       unusual (slow drift)      time_range            │ │
│  │                                                                      │ │
│  │  CROSS_ENTITY_       Humidity rises but        anomaly_score,        │ │
│  │  ANOMALY             temperature stable —      entity_group,         │ │
│  │                       physically unlikely       explanation           │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 5.3.2 Anomaly Detection — Use Cases

| Use Case | Sensors | Anomaly Pattern | AI Output | Automation Response |
|---|---|---|---|---|
| **Slow pipe leak** | Humidity, temperature, leak sensor (DRY) | Humidity rises steadily over hours; no temp change; no leak trigger | `anomaly_score: 73`, `type: contextual`, `explanation: "Humidity rising without temperature change. Possible hidden leak."` | Notify resident with inspection recommendation (MEDIUM) |
| **Valve motor wear** | Valve current draw, cycle count | Current draw rising 2% per 100 cycles over baseline | `anomaly_score: 82`, `type: collective`, `explanation: "Valve motor current draw trending upward. Possible mechanical wear."` | Create maintenance ticket (LOW) |
| **Sensor drift** | Temperature (multiple sensors in same apartment) | One sensor reads 3°C higher than others consistently | `anomaly_score: 65`, `type: cross_entity`, `explanation: "Sensor reading deviates from peer sensors."` | Flag sensor for recalibration (LOW) |
| **Unoccupied water use** | Water flow sensor, occupancy | Water flow detected but apartment unoccupied | `anomaly_score: 95`, `type: contextual`, `explanation: "Water flowing in unoccupied apartment. Possible leak or forgotten tap."` | Notify resident URGENTLY; if no response → close valve (requires explicit user opt-in for auto-shutoff on this trigger) |
| **Freeze risk** | Temperature | Temperature dropping below 5°C; approaching 0°C | `anomaly_score: 98`, `type: point`, `explanation: "Pipe freeze risk. Temperature approaching 0°C."` | Notify resident CRITICAL; if valve closed (vacation mode), suggest drip mode |

### 5.4 Optimization Engine

#### 5.4.1 What Optimization Does

The Optimization Engine identifies opportunities to **reduce resource consumption** without compromising safety or comfort.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        OPTIMIZATION ENGINE                                  │
│                                                                           │
│  OPTIMIZATION DOMAINS:                                                    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  DOMAIN              INPUTS                   OUTPUT                  │ │
│  │  ──────              ──────                   ──────                  │ │
│  │  ENERGY              Temperature, occupancy,  Heating/cooling         │ │
│  │                       weather forecast,       schedule suggestion     │ │
│  │                       energy prices                                  │ │
│  │                                                                      │ │
│  │  WATER               Valve open duration,     Leak risk score,       │ │
│  │                       flow sensor, pressure    conservation tips      │ │
│  │                                                                      │ │
│  │  MAINTENANCE          Valve cycles, uptime,   Optimal service        │ │
│  │  SCHEDULING           sensor health,           interval prediction    │ │
│  │                       failure history                                │ │
│  │                                                                      │ │
│  │  COMFORT              Occupancy patterns,     Optimal temperature    │ │
│  │                       user adjustments,       schedule per room       │ │
│  │                       time of day                                    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  OPTIMIZATION PRINCIPLE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  Optimization NEVER sacrifices safety for efficiency.                │ │
│  │                                                                      │ │
│  │  EXAMPLE:                                                            │ │
│  │  ❌ "Turn off heating to save energy" — when temperature is 2°C     │ │
│  │  ✅ "Reduce heating setpoint by 2°C during unoccupied hours;        │ │
│  │      maintain minimum 16°C for pipe freeze protection"              │ │
│  │                                                                      │ │
│  │  Every optimization recommendation includes a SAFETY CONSTRAINT     │ │
│  │  that the automation runtime MUST enforce if the recommendation      │ │
│  │  is applied.                                                         │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 5.4.2 Optimization Recommendation Schema

```json
{
  "recommendation_id": "opt_a1b2c3",
  "domain": "energy",
  "finding": "Apartment heating runs at full schedule despite being unoccupied 10 hours/day on weekdays.",
  "recommendation": "Set back thermostat by 3°C during 09:00–17:00 on weekdays.",
  "estimated_savings": {
    "value": 180,
    "unit": "EUR",
    "period": "year",
    "confidence": 78,
    "calculation_basis": "Average Serbian electricity price €0.12/kWh × estimated 1,500 kWh/year heating reduction"
  },
  "safety_constraints": [
    "Minimum temperature: 16°C (pipe freeze protection)",
    "Override if apartment occupied (door sensor or motion)",
    "Restore comfort temperature by 17:00 (before typical return time)"
  ],
  "requires_user_approval": true,
  "automation_blueprint": "energy_setback_schedule",
  "rollback_condition": "User manually adjusts thermostat >2× in first week"
}
```

### 5.5 Learning Loop

#### 5.5.1 The Learning Cycle

The platform improves over time through a **closed-loop learning process**:

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        THE LEARNING LOOP                                    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │                                                                      │ │
│  │    ┌──────────┐                                                    │ │
│  │    │ COLLECT  │  Sensor data, events, user actions, outcomes       │ │
│  │    └────┬─────┘                                                    │ │
│  │         │                                                           │ │
│  │         ▼                                                           │ │
│  │    ┌──────────┐                                                    │ │
│  │    │ ANALYZE  │  Find patterns, detect anomalies,                  │ │
│  │    │          │  compare to baselines                               │ │
│  │    └────┬─────┘                                                    │ │
│  │         │                                                           │ │
│  │         ▼                                                           │ │
│  │    ┌──────────┐                                                    │ │
│  │    │ SUGGEST  │  Generate recommendation                           │ │
│  │    └────┬─────┘                                                    │ │
│  │         │                                                           │ │
│  │         ▼                                                           │ │
│  │    ┌──────────┐                                                    │ │
│  │    │  HUMAN   │  User accepts, dismisses, or modifies              │ │
│  │    │ DECIDES  │  recommendation                                     │ │
│  │    └────┬─────┘                                                    │ │
│  │         │                                                           │ │
│  │         ├── Accept ──► Automation applies recommendation           │ │
│  │         │                                                        │ │
│  │         ├── Dismiss ─► Record: who, when, why (optional)          │ │
│  │         │                                                        │ │
│  │         └── Modify ──► User adjusts parameters; automation        │ │
│  │                        applies modified version                      │ │
│  │         │                                                           │ │
│  │         ▼                                                           │ │
│  │    ┌──────────┐                                                    │ │
│  │    │  LEARN   │  Update baselines, adjust thresholds,              │ │
│  │    │          │  retrain models with outcome data                   │ │
│  │    └────┬─────┘                                                    │ │
│  │         │                                                           │ │
│  │         └──────────► (back to COLLECT)                              │ │
│  │                                                                      │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 5.5.2 What the System Learns

| Learning Target | Input Signal | Improvement Over Time |
|---|---|---|
| **Normal baselines** | Historical sensor data | More accurate anomaly detection (narrower "normal" bands) |
| **False alarm patterns** | User dismissals of recommendations | Fewer false alarms; higher precision recommendations |
| **User preferences** | Manual overrides, scene activations, accepted/rejected recommendations | More personalized, higher-acceptance recommendations |
| **Component degradation curves** | Valve current draw trends, cycle counts | Earlier, more accurate predictive maintenance |
| **Apartment-specific patterns** | Occupancy, temperature preferences, water use | Personalized optimization (comfort + efficiency) |
| **Cross-apartment benchmarks** | Aggregated, anonymized metrics across fleet | "Your usage is X% above similar apartments" |

#### 5.5.3 Feedback Collection

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        FEEDBACK COLLECTION MECHANISMS                        │
│                                                                           │
│  EXPLICIT FEEDBACK:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • "Was this recommendation helpful?" [Yes] [No] [Partially]        │ │
│  │  • "This was a false alarm" (on leak notification)                  │ │
│  │  • "This was a real incident" (confirms AI prediction)              │ │
│  │  • Star rating on monthly report insights                           │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  IMPLICIT FEEDBACK:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  • User manually reopened valve after AI-suggested closure          │ │
│  │    → AI suggestion was likely incorrect                              │ │
│  │  • User manually closed valve before sensor triggered               │ │
│  │    → User detected leak before system; learn what user noticed      │ │
│  │  • User adjusted thermostat after AI-suggested schedule applied     │ │
│  │    → AI schedule didn't match user preference; adjust               │ │
│  │  • User dismissed recommendation within 30 seconds                  │ │
│  │    → Low engagement; recommendation may be poorly timed or worded   │ │
│  │  • User dismissed recommendation after 2+ minutes                   │ │
│  │    → User read and considered it; more useful signal                │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  OUTCOME TRACKING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  For every AI recommendation, track:                                 │ │
│  │  • Was it viewed? (dashboard impression)                             │ │
│  │  • Was it acted on? (user clicked "Apply")                          │ │
│  │  • Was the outcome positive? (user marked "resolved")               │ │
│  │  • Did the predicted event occur? (maintenance alert → actual       │ │
│  │    failure within predicted window)                                  │ │
│  │  • Time-to-resolution (from recommendation to outcome)              │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.6 AI Output as Platform Entities

#### 5.6.1 AI Entity Model

AI output surfaces in Home Assistant as **sensor entities** — the same as any physical sensor. This is the **critical architectural decision** that enforces the "AI suggests, Automation executes" rule.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        AI ENTITY MODEL                                      │
│                                                                           │
│  AI OUTPUT → HA ENTITIES → AUTOMATION RULES → ACTIONS                     │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AI ENTITY                          TYPE          RANGE/PATTERN      │ │
│  │  ────────                           ────          ─────────────      │ │
│  │  sensor.ai_anomaly_score            sensor        0–100              │ │
│  │  sensor.ai_leak_probability         sensor        0.00–1.00          │ │
│  │  sensor.ai_humidity_anomaly         sensor        0–100              │ │
│  │  sensor.ai_energy_efficiency_gap    sensor        0–100 (%)          │ │
│  │  sensor.ai_valve_health_score       sensor        0–100              │ │
│  │  sensor.ai_comfort_score            sensor        0–100              │ │
│  │  binary_sensor.ai_maintenance_alert binary_sensor ON/OFF             │ │
│  │  binary_sensor.ai_pipe_leak_pattern binary_sensor ON/OFF             │ │
│  │  binary_sensor.ai_false_alarm_likely binary_sensor ON/OFF             │ │
│  │  sensor.ai_heating_optimization_potential sensor   0–100 (%)         │ │
│  │  sensor.ai_water_conservation_potential sensor     0–100 (%)         │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  ENTITY PUBLICATION:                                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  AI entities are published to Home Assistant via:                    │ │
│  │                                                                      │ │
│  │  OPTION A: MQTT Discovery (preferred for MVP)                        │ │
│  │  ┌──────────────────────────────────────────────────────────────┐  │ │
│  │  │  AI Engine → MQTT publish to homeassistant/sensor/.../config  │  │ │
│  │  │  HA auto-discovers the entity                                  │  │ │
│  │  │  AI Engine → MQTT publish to smarthome/ai/.../state           │  │ │
│  │  │  HA updates entity state                                       │  │ │
│  │  └──────────────────────────────────────────────────────────────┘  │ │
│  │                                                                      │ │
│  │  OPTION B: REST API (for complex recommendations)                    │ │
│  │  ┌──────────────────────────────────────────────────────────────┐  │ │
│  │  │  AI Engine → REST POST to HA /api/states/...                   │  │ │
│  │  │  HA creates/updates entity                                     │  │ │
│  │  └──────────────────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  HOW AUTOMATION CONSUMES AI ENTITIES:                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  # Automation: AI-Augmented Leak Alert                              │ │
│  │  trigger:                                                            │ │
│  │    - platform: numeric_state                                        │ │
│  │      entity_id: sensor.ai_leak_probability_apt_23                   │ │
│  │      above: 0.80                                                     │ │
│  │  condition:                                                          │ │
│  │    - condition: numeric_state                                       │ │
│  │      entity_id: sensor.apt_23_humidity_kitchen                      │ │
│  │      above: 60                                                       │ │
│  │  action:                                                             │ │
│  │    - service: notify.telegram                                       │ │
│  │      data:                                                           │ │
│  │        message: "AI detected unusual humidity pattern..."           │ │
│  │                                                                      │ │
│  │  NOTE: The automation triggers on the AI entity, checks a REAL      │ │
│  │  sensor condition, and sends a NOTIFICATION — not an actuator       │ │
│  │  command. This is the pattern: AI → Rule + Real Sensor → Action.    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘

---

## 6. End-to-End Data Flow

### 6.1 The Complete Chain

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     COMPLETE DATA FLOW — DEVICE TO USER                     │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 1–2: PHYSICAL + SENSORS                                       │ │
│  │                                                                      │ │
│  │  Water contacts sensor PCB → resistance changes → voltage changes   │ │
│  │  Latency: <100ms (physical → electrical)                            │ │
│  └────────────────────────────────┬────────────────────────────────────┘ │
│                                   │ GPIO / voltage                        │
│                                   ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 3: ESP32 + ESPHOME                                            │ │
│  │                                                                      │ │
│  │  ESP32 GPIO interrupt → debounce (500ms) → state change detection   │ │
│  │  → Level 1 fail-safe (close relay immediately if safety rule)       │ │
│  │  → MQTT publish: smarthome/wg-v2-01/binary_sensor/leak_1/state     │ │
│  │  → ESPHome Native API: encrypted state push to HA                  │ │
│  │  Latency: <100ms (GPIO → MQTT)                                      │ │
│  └────────────────────────────────┬────────────────────────────────────┘ │
│                                   │ MQTT (QoS 1) + ESPHome Native API     │
│                                   ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 4: AUTOMATION RUNTIME (Home Assistant)                        │ │
│  │                                                                      │ │
│  │  MQTT message received → entity state updated                       │ │
│  │  → Event bus: state_changed event fired                             │ │
│  │  → Rule evaluation: find all automations triggered by this entity   │ │
│  │  → Condition check (if any)                                         │ │
│  │  → Action execution:                                                 │ │
│  │      • Level 2: close valve (MQTT command → ESP32 → relay)         │ │
│  │      • Send notification (Telegram API call)                        │ │
│  │      • Log event (database)                                         │ │
│  │      • Update dashboard (WebSocket push)                            │ │
│  │  Latency: <500ms (MQTT → action execution)                          │ │
│  └────────────────────────────────┬────────────────────────────────────┘ │
│                                   │ REST API / WebSocket                  │
│                                   ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 5: PLATFORM LAYER                                             │ │
│  │                                                                      │ │
│  │  Event received → enriched with building/apartment/user context     │ │
│  │  → Stored in event database (PostgreSQL)                            │ │
│  │  → Aggregated for cross-apartment analytics                         │ │
│  │  → Published to analytics stream (for AI pipeline)                  │ │
│  │  Latency: <1 second (HA → platform storage)                         │ │
│  └────────────────────────────────┬────────────────────────────────────┘ │
│                                   │ Event stream / REST API               │
│                                   ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 6: AI INTELLIGENCE LAYER                                      │ │
│  │                                                                      │ │
│  │  Event consumed from analytics stream                               │ │
│  │  → Historical context loaded (previous events, sensor trends)       │ │
│  │  → Analysis executed: anomaly detection, pattern matching           │ │
│  │  → Recommendation generated: finding + confidence + evidence        │ │
│  │  → AI entity updated in HA: sensor.ai_anomaly_score = 85            │ │
│  │  → (If applicable) Notification queued for human review             │ │
│  │  Latency: 30s–5min (async — not real-time)                          │ │
│  └────────────────────────────────┬────────────────────────────────────┘ │
│                                   │ AI entities + notifications           │
│                                   ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  LAYER 7: USER INTERFACES                                            │ │
│  │                                                                      │ │
│  │  Resident: Telegram notification, dashboard status update           │ │
│  │  Building Manager: Dashboard alert, event timeline, recommended     │ │
│  │    actions                                                            │ │
│  │  Platform Admin: Fleet health dashboard, anomaly trends,            │ │
│  │    system metrics                                                     │ │
│  │  Latency: <10 seconds (event → user notification, with internet)    │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Real-Time Safety Path

The **latency-critical path** for safety events. It operates entirely without AI.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     REAL-TIME SAFETY PATH (NO AI)                           │
│                                                                           │
│  WATER CONTACTS SENSOR                                                    │
│       │                                                                   │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  LEVEL 1: ESP32 Local (0–10ms)                                     │  │
│  │  GPIO interrupt → ESPHome on_press automation → relay ON           │  │
│  │  Valve begins closing. NO network. NO HA. NO MQTT.                 │  │
│  │  This is the last line of defense. Must always work.               │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │ (simultaneously)                                                  │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  LEVEL 2: Home Assistant Local (100–500ms)                         │  │
│  │  MQTT message → HA entity update → automation triggers             │  │
│  │  → close valve (redundant) → send notification → log event         │  │
│  │  Requires: local network, MQTT broker, HA. NO internet.            │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│       │ (asynchronously)                                                  │
│       ▼                                                                   │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  LEVEL 3: Cloud Notification (2–10 seconds)                        │  │
│  │  HA → Cloud Relay → Telegram API → User's phone                    │  │
│  │  Requires: internet. Gracefully degraded if offline.               │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  TOTAL LATENCY (water → valve moving):     <10ms (Level 1)               │
│  TOTAL LATENCY (water → valve closed):     <8 seconds (motorized)        │
│  TOTAL LATENCY (water → notification):     <10 seconds (with internet)   │
│                                                                           │
│  AI IS NOT IN THIS PATH.                                                  │
│  AI contribution: post-event analysis, false alarm classification.       │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Async Intelligence Path

The **AI analysis path**. Operates on historical data after the safety path has executed.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ASYNC INTELLIGENCE PATH (AI)                             │
│                                                                           │
│  EVENT OCCURS → SAFETY PATH EXECUTES (T+0s, see §6.2)                    │
│       │                                                                   │
│       ▼                                                                   │
│  T+5s:  AI RECEIVES EVENT + loads historical context                     │
│  T+10s: AI ANALYSIS — false alarm check, pattern analysis,               │
│         severity assessment                                               │
│  T+15s: AI PUBLISHES RESULTS — updates AI entities in HA,                │
│         generates recommendation if applicable                           │
│  T+30s: FEEDBACK LOOP — outcome recorded when human marks                │
│         event as "Real" or "False Alarm"                                 │
│                                                                           │
│  AI runs ASYNC. Safety path is NOT waiting for AI.                        │
│  AI analysis is advisory — it does not change the safety action           │
│  already taken. It informs the NEXT steps and FUTURE prevention.          │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.4 Human-in-the-Loop Path

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     HUMAN-IN-THE-LOOP PATH                                  │
│                                                                           │
│  For AI recommendations that require human validation:                    │
│                                                                           │
│  AI GENERATES RECOMMENDATION → SENT TO HUMAN →                           │
│                                                                           │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                           │
│  │  ACCEPT  │    │ DISMISS  │    │  MODIFY  │                           │
│  │ Execute  │    │ Log      │    │ Apply    │                           │
│  │ action   │    │ reason   │    │ modified │                           │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘                           │
│       │               │               │                                  │
│       ▼               ▼               ▼                                  │
│  ACTION EXECUTED BY AUTOMATION RUNTIME                                   │
│  Logged with: who decided, when, what                                    │
│  Outcome tracked for AI learning loop                                    │
│                                                                           │
│  SAFETY EXCEPTION: SAFETY_ADVISORY with confidence > 90% escalates       │
│  to building manager regardless of resident acknowledgment.              │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.5 Cross-Building Fleet Path (Phase 2+)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     CROSS-BUILDING FLEET PATH                                │
│                                                                           │
│  BUILDING A ──┐      BUILDING B ──┐      BUILDING C ──┐                 │
│  (HA Instance) │     (HA Instance) │     (HA Instance) │                 │
│  Local Data    │     Local Data    │     Local Data    │                 │
│       │        │          │        │          │        │                 │
│       │   Aggregated,    │        │          │        │                 │
│       │   anonymized     │        │          │        │                 │
│       │   metrics only   │        │          │        │                 │
│       └──────────┼───────┘──────────┼──────────┘        │                 │
│                  │                  │                   │                 │
│                  ▼                  ▼                   ▼                 │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  PLATFORM LAYER: Fleet-wide aggregation, cross-building analytics,  │ │
│  │  benchmarking, fleet health monitoring, pattern detection            │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  PRIVACY: Raw sensor data NEVER leaves the building.                     │
│  Only aggregated, anonymized metrics flow to platform.                   │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 7. The Intelligence Pipeline

### 7.1 Stage 1: Collection

| Data Type | Source | Retention |
|---|---|---|
| Sensor readings | MQTT from ESP32 | 90 days (local HA) |
| Actuator events | HA automation log | 365 days (platform DB) |
| User actions | HA logbook | 365 days |
| AI recommendations | AI engine output | 365 days |
| Human feedback | Dashboard/Telegram | 365 days |
| System health | ESP32 diagnostics | 90 days |
| Weather data (ext.) | Weather API | 30 days (rolling) |

**Explicitly NOT collected:** Audio, video, biometric data, resident personal device traffic.

### 7.2 Stage 2: Processing

- **Normalize:** Standardize timestamps (UTC ISO 8601), convert to SI units, map device IDs
- **Enrich:** Add building/apartment/device/temporal/weather context
- **Window:** Real-time (5min, 1s resolution), short-term (24h, 1min), medium-term (30d, 1h), long-term (365d, 1d), baseline (same hour-of-day, 90d rolling avg)

### 7.3 Stage 3: Analysis

**Phase 1 (MVP):** Fixed thresholds (temp < 0°C, humidity > 80%), rate-of-change flags, health scoring via template sensors. All deterministic, running in HA.

**Phase 2 (Year 2):** Rolling z-score with seasonal decomposition, multi-sensor correlation rules, heuristic pattern matching. Runs on platform server.

**Phase 3+ (Year 3+):** ML models (Isolation Forest, LSTM autoencoders), fleet-learned patterns, cross-building anomaly detection. Specified in DOC_016. **Out of scope for this document.**

### 7.4 Stage 4: Recommendation

Recommendations generated when: anomaly detected AND confidence ≥ 50% AND not suppressed (dismissed within 7 days, already active, apartment in maintenance mode, resident opted out).

Recommendation includes: finding, recommendation text, confidence score (0–100), evidence list, suggested action, routing targets, whether human validation is required.

### 7.5 Stage 5: Feedback

**Collection points:** User marks recommendation helpful/not, marks event real/false alarm, maintenance ticket outcome (fixed/no issue), implicit signals (user overrode AI suggestion).

**Learning cycle:** Baselines recalculated daily, thresholds adjusted weekly, recommendation effectiveness reviewed monthly. Phase 2+: models retrained quarterly with minimum 6 months data and 1,000 labeled events.

---

## 8. MVP AI Scope

### 8.1 What MVP AI Does (Phase 1)

The MVP AI layer is **intentionally minimal**. It collects data and proves the pipeline.

| Capability | Implementation | Purpose |
|---|---|---|
| Event logging | Every event logged with structured metadata | Training data generation |
| Basic statistics | Event counts, uptime %, sensor health | Operational visibility |
| Rule-based false alarm hints | Sensor ON duration < 10s → flag "possible test" | Early false alarm awareness |
| Simple thresholds | Humidity > 80%, temp < 0°C/40°C → notify | Deterministic safety net |
| Health scoring | Controller uptime, RSSI, sensor responsiveness → 0–100 | Proactive maintenance |
| Data export | CSV/JSON export for manual analysis | Phase 2 AI preparation |

### 8.2 What MVP AI Does NOT Do

| NOT in MVP | Why | When |
|---|---|---|
| ❌ Train ML models | Requires 6+ months labeled data | Phase 2 (Year 2) |
| ❌ Automated ML anomaly detection | Requires training data | Phase 2 |
| ❌ Predictive maintenance (ML) | Requires failure data | Phase 2 |
| ❌ Energy optimization | Requires climate sensors (Phase 2 HW) | Phase 2 |
| ❌ Natural language queries | Requires LLM integration | Phase 3 |
| ❌ Fleet learning | Requires multiple buildings | Phase 3 |
| ❌ Real-time AI decision-making | Violates Critical Rule | Never |

---

## 9. Phase 2+ AI Evolution

### 9.1 AI Capability Roadmap

```
PHASE 1 (Year 1)           PHASE 2 (Year 2)            PHASE 3 (Year 3+)
─────────────────          ────────────────            ─────────────────
Data Collection             Statistical Models          ML Models
• Event logging             • Rolling z-score           • Isolation Forest
• Basic stats               • Heuristic rules           • LSTM autoencoders
• Fixed thresholds          • False alarm classifier    • Fleet learning
• Health scoring            • Trend analysis            • NLP queries

Data: 0 months             Data: 6+ months             Data: 18+ months
Apts: 1–30                 Apts: 30–500                Apts: 500–2,400
No ML training             Statistical + heuristics     ML training + fleet
```

### 9.2 Phase 2 AI Capabilities (Year 2)

Trigger: 6+ months data from 30+ apartments; 1,000+ labeled events.

| Capability | Technique | Output |
|---|---|---|
| False alarm classification | Heuristic rules + statistical scoring | `false_alarm_probability` (0–1) |
| Leak pattern recognition | Multi-sensor correlation rules | Anomaly type + confidence |
| Valve health scoring | Statistical process control | `valve_health_score` (0–100) |
| Basic benchmarking | Statistical comparison to building avg | "X% above average" alerts |
| Energy baseline | Moving average + seasonal decomposition | Normal consumption baseline |

### 9.3 Phase 3 AI Capabilities (Year 3+)

Trigger: 18+ months data; 10,000+ events; 500+ apartments.

> **Note:** Detailed ML implementation is OUT OF SCOPE. Phase 3 AI will be specified in DOC_016. This section defines capability targets only.

| Capability | Safety Constraint |
|---|---|
| ML anomaly detection | Advisory only. Safety rules unchanged. |
| Predictive maintenance | Never delay safety-critical replacement. |
| Energy optimization | Min safe temp maintained. Manual override always available. |
| Fleet learning | Resident opt-out. Anonymization verified. |
| NLP queries | Read-only. No actuator commands via NLP. |

---

## 10. Platform Intelligence — Cross-Building

### 10.1 Fleet Intelligence Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     PLATFORM INTELLIGENCE — FLEET LEVEL                       │
│                                                                           │
│  BUILDING A ──┐    BUILDING B ──┐    BUILDING C ──┐                     │
│  (HA Instance) │   (HA Instance) │   (HA Instance) │                     │
│  Local Data    │   Local Data    │   Local Data    │                     │
│       │        │        │        │        │        │                     │
│       │ Aggregated metrics (hourly)           │        │                     │
│       └────────┼────────┼────────┼────────┘        │                     │
│                │        │        │                 │                     │
│                ▼        ▼        ▼                 │                     │
│  ┌─────────────────────────────────────────────────────────────────────┐ │
│  │  PLATFORM: Benchmarking, Fleet Health, Cross-Building Patterns,     │ │
│  │  Fleet OTA Monitoring, Common Failure Mode Detection                │ │
│  └─────────────────────────────────────────────────────────────────────┘ │
│                                                                           │
│  PRIVACY: Raw data NEVER leaves building. Aggregated + anonymized only.  │
│  Minimum 5 apartments per aggregation group. Opt-out supported.          │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Fleet Intelligence Examples

| Insight | Value |
|---|---|
| "Valve model X has 3× higher failure rate after 500 cycles" | Informs component sourcing |
| "Buildings in Zone A consume 25% more energy than Zone B (same construction)" | Identifies insulation issues |
| "OTA v2025.12.5: Wi-Fi reconnect rate +18% across fleet" | Early firmware regression detection |
| "Leak events spike in November — correlates with first cold snap" | Proactive customer communication |
| "Apartments with >2 leak sensors have 60% fewer undetected leaks" | Data-driven upsell |

---

## 11. Integration Interfaces

### 11.1 Automation ↔ AI Interface

| Direction | What | How | Frequency | Latency |
|---|---|---|---|---|
| Automation → AI | Event stream | REST/WebSocket to platform | Real-time | <1s |
| AI → Automation | AI entity updates + recommendations | MQTT discovery or REST API to HA | Async (30s–5min after event) | N/A (not real-time by design) |
| AI → Platform | Fleet metrics, cross-building insights | Platform DB write; dashboard reads via REST | Hourly (metrics), daily (analysis) | N/A |

### 11.2 External Integration Points (Phase 2+)

| Integration | Direction | Purpose |
|---|---|---|
| Weather API | Inbound poll | Outdoor temp, humidity, forecast for energy optimization |
| Energy Price API | Inbound poll | Dynamic pricing for load shifting |
| Insurance API | Outbound push | Automated incident reports; premium discounts |
| Payment Gateway | Outbound push | Subscription billing |
| Email/SMS Gateway | Outbound push | Notification fallback |

---

## 12. Verification Checklist

### 12.1 Critical Rule Verification

- [ ] **VR-001:** AI entities defined as `sensor`/`binary_sensor` — never as `switch` or actuator control
- [ ] **VR-002:** AI service account has MQTT PUBLISH only on `sensor/ai_*` and discovery topics
- [ ] **VR-003:** AI service account has NO PUBLISH on `switch/*/command` or actuator command topics
- [ ] **VR-004:** Every safety automation has zero conditions (`condition: []`)
- [ ] **VR-005:** Level 1 fail-safe (`on_press`) exists on ESP32 for every safety actuator
- [ ] **VR-006:** Monthly test: disconnect Wi-Fi AND stop HA → wet sensor → valve closes
- [ ] **VR-007:** AI recommendation includes: finding, confidence, evidence, suggested_action, requires_human_validation
- [ ] **VR-008:** No automation triggers actuator solely on AI entity — deterministic sensor condition always included

### 12.2 Automation Runtime Verification

- [ ] **VR-010:** All events conform to standard event schema (§4.1.4)
- [ ] **VR-011:** SAFETY events bypass all queues and execute immediately
- [ ] **VR-012:** Rule conflict: SAFETY > PROTECTION > COMFORT > MAINTENANCE > AI_AUGMENTED
- [ ] **VR-013:** All safety automations instantiated from blueprints — no ad-hoc safety rules
- [ ] **VR-014:** Scene activation logged with: who, when, which scene
- [ ] **VR-015:** Safety events auto-deactivate comfort scenes
- [ ] **VR-016:** Valve reopen after safety event requires explicit human action

### 12.3 AI Layer Verification

- [ ] **VR-020:** AI analysis is async — does not block real-time safety path
- [ ] **VR-021:** Recommendations with confidence < 50% logged but not sent to users
- [ ] **VR-022:** Dismissed recommendations not re-sent to same user within 7 days
- [ ] **VR-023:** Resident AI opt-out preserves deterministic automations
- [ ] **VR-024:** Feedback collection points exist for every recommendation type
- [ ] **VR-025:** No raw sensor data leaves building HA instance (Phase 1–2)

### 12.4 Data Flow Verification

- [ ] **VR-030:** Sensor trigger → valve movement < 1 second end-to-end
- [ ] **VR-031:** Internet loss does not affect valve closure
- [ ] **VR-032:** HA outage does not affect valve closure (Level 1 on ESP32)
- [ ] **VR-033:** AI outage does not affect any safety function
- [ ] **VR-034:** Event → Telegram notification < 10 seconds (with internet)

---

## 13. Appendices

### Appendix A: Document Governance

| Field | Value |
|---|---|
| **Version** | 1.0 |
| **TASK_ID** | SMART_HOME_DOC_009 |
| **Date** | 2026-07-28 |
| **Author** | Product Team |
| **Status** | Draft — Architecture Specification |
| **Classification** | Internal — Technical |
| **Previous Document** | DOC_008 — ESPHome Implementation Specification |
| **Referenced Documents** | DOC_001, DOC_005, DOC_006, DOC_007, DOC_008 |
| **Next Document** | DOC_010 — Prototype Testing & Validation Plan |

### Appendix B: Glossary

| Term | Definition |
|---|---|
| **Automation Runtime** | HA-based event processing, rule evaluation, and action execution. Deterministic. Real-time. |
| **AI Intelligence Layer** | Platform-based analysis, recommendation, and learning. Probabilistic. Async. Advisory. |
| **Safety Boundary** | Hard limit software cannot cross. Enforced at hardware, firmware, or broker ACL level. |
| **Safety Invariant** | Provably true statement about system safety that must hold at all times. |
| **Recommendation** | AI output: finding + confidence + evidence + suggested action. Requires validation. |
| **Blueprint** | Parameterized automation template instantiated per apartment. |
| **Workflow** | Multi-step sequence with branching, waits, error handling. Models business process. |
| **Scene** | Named collection of target entity states. Activate to set all at once. |
| **Fleet Learning** | AI model improvement across buildings without raw data sharing (Phase 3+). |
| **Learning Loop** | Closed cycle: collect → analyze → suggest → human decides → learn → repeat. |

### Appendix C: The Critical Rule — Printable Reference

```
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                        THE CRITICAL RULE — DOC_009                        │
│                                                                          │
│   1. AI SUGGESTS.                                                        │
│      AI output is ALWAYS a SUGGESTION — never a command.                 │
│                                                                          │
│   2. AUTOMATION EXECUTES.                                                │
│      Automation is the SOLE AUTHORITY for all actuator commands.         │
│                                                                          │
│   3. SAFETY RULES OVERRIDE AI.                                           │
│      When AI and Safety conflict → Safety wins. No exceptions.           │
│                                                                          │
│   Example:                                                               │
│   AI:     "Possible leak pattern detected"                              │
│   Rule:   "Close valve because sensor confirmed leak"                   │
│   Result: Valve closes. AI provides post-event analysis.                 │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Appendix D: Document Chain Position

```
WHY:   DOC_001 → DOC_002 → DOC_003 → DOC_004

WHAT:  DOC_005

HOW:   DOC_006 → DOC_007 → DOC_008
                              │
                              ▼
       DOC_009 (Automation & AI Runtime) ← YOU ARE HERE
       │
       ├── Part 1: Automation Runtime — Event Processing, Rules,
       │           Scenes, Workflows, Safety Boundaries
       │           (Home Assistant. Deterministic. Real-time.)
       │
       └── Part 2: AI Intelligence Layer — Recommendations,
                   Anomaly Detection, Optimization, Learning Loop
                   (Platform Server. Probabilistic. Async. Advisory.)

PROVE: DOC_010 → DOC_011
```

---

## Document Closure

This document completes the **intelligence layer specification**. Together, DOC_006 (Architecture), DOC_007 (Hardware), DOC_008 (ESPHome), and DOC_009 (Automation & AI Runtime) form a **complete technical specification** for the platform:

- **DOC_006** — Where things run, how they connect, how they scale
- **DOC_007** — What hardware they run on, how it's assembled
- **DOC_008** — How edge devices are configured, deployed, and maintained
- **DOC_009** — **How the platform thinks, decides, learns, and stays safe**

The Critical Rule — **AI suggests. Automation executes. Safety rules override AI.** — governs every design decision in this document.

**What remains:** DOC_010 (Prototype Testing & Validation Plan) will translate the architecture from DOC_006–009 into concrete test cases, validation procedures, and go/no-go gates for each prototype phase.

---

*Next document: [SMART_HOME_DOC_010 — Prototype Testing & Validation Plan](prototype_testing_validation_plan.md)*
