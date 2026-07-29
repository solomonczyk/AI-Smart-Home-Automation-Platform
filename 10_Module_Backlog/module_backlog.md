# Module Backlog — Short Stubs (Not Build-Ready Specs)

**Status:** Reference backlog only. None of these are approved for DeepSeek implementation yet.
**Purpose:** Capture scope and rough sizing for future modules without writing full TZs before any of them has been physically prototyped.
**Rule:** A stub graduates to a full DOC_0XX build spec (in the format of DOC_010) only after DOC_010 (Water Leak Protection) is physically validated AND a specific stub is deliberately chosen as "next."

Each entry: what pain it solves → hardware needed → rough complexity → key dependency/risk.

---

### 1. CO / Gas Detection (Sleep Safety)
Solves: fear of carbon monoxide poisoning from solid-fuel heating while asleep.
Hardware: electrochemical CO sensor (not CO2/NDIR — different sensor entirely), buzzer/siren, Wi-Fi notification.
Complexity: Low (same GPIO pattern as leak sensor).
Risk: Life-safety critical — false negatives are unacceptable. Needs a certified/reliable sensor module, not the cheapest MQ-series option, before any real deployment.

### 2. Lighting Automation
Solves: convenience, presence simulation, energy waste.
Hardware: none of your own — integrate existing smart bulbs/switches (TP-Link, Aqara, etc.) via Home Assistant.
Complexity: Very low — software/integration only, no firmware work.
Risk: Market already saturated with cheap commodity devices; no reason to build custom hardware here.

### 3. Climate Control (heating, AC, ventilation by CO2/humidity, floor heating, humidifier/dehumidifier)
Solves: comfort, energy efficiency.
Hardware: temp/humidity/CO2 sensor (NDIR, e.g. MH-Z19 or SCD40), relay or smart thermostat integration.
Complexity: Medium — CO2 sensor calibration is fiddlier than binary sensors.
Risk: Overlaps with existing thermostat products (WISE, IMOU already on Serbian market) — differentiate via AI scheduling, not the sensor itself.

### 4. Security (cameras, motion, door/window sensors, siren) — excluding leak
Solves: fear of break-in while away.
Hardware: camera module (ESP32-S3 recommended for on-device detection), PIR sensors, door/window reed switches, siren.
Complexity: High.
Risk: **Regulatory blocker** — installation of technical protection systems in Serbia requires a Ministry of Interior license under the Law on Private Security. Do not scope full implementation without a licensing plan or licensed installation partner.

### 5. Doors and Gates (smart lock, intercom, automatic gate/garage)
Solves: convenience, remote access control.
Hardware: mostly third-party integrations (smart lock APIs, gate motor relays).
Complexity: Medium — physical gate motor integration varies a lot per hardware brand.
Risk: Access control may also fall under the same private security licensing regime as #4 if marketed as a security feature — verify before commercial rollout.

### 6. Windows and Curtains (auto-shades, blinds, ventilation by heat/sunset)
Solves: convenience, passive climate control.
Hardware: motorized curtain/blind actuators (mostly third-party), light sensor.
Complexity: Medium — mechanical integration with existing curtain rails is the hard part, not the electronics.
Risk: None regulatory; mostly a hardware-fit problem per household.

### 7. Power Monitoring & Smart Plugs (auto-shutoff for forgotten appliances)
Solves: fear of leaving an iron/stove on.
Hardware: smart plug with current sensing (ESP32-C3 class chip is sufficient).
Complexity: Low.
Risk: Already commodity (TP-Link Tapo ~€20) — differentiate via AI usage pattern detection ("this appliance is never left on this long normally"), not the hardware.

### 8. Water (irrigation, consumption monitoring, pump/boiler control) — excluding leak protection
Solves: convenience, water waste reduction, appliance protection.
Hardware: flow sensor, valve/pump relay, boiler controller.
Complexity: Medium.
Risk: Low regulatory risk, but overlaps physically with the leak-protection valve — consider whether this shares hardware with DOC_010 output before building separately.

### 9. Kitchen (scheduled coffee machine, hood, fridge monitoring, open-door alerts)
Solves: minor convenience + food-safety alerts (fridge left open).
Hardware: door sensor (reuse leak-sensor-class reed switch), smart plug for scheduled appliances.
Complexity: Low.
Risk: Low value-add versus effort; low priority.

### 10. Cleaning (robot vacuum, window robot, air purifier, pool cleaner)
Solves: convenience.
Hardware: none — pure third-party integration.
Complexity: Very low.
Risk: No differentiation opportunity; integrate, don't build.

### 11. Bedroom (light alarm, auto-dimming, night temperature, white noise)
Solves: comfort/sleep quality.
Hardware: mostly software scenarios on top of lighting/climate modules already listed.
Complexity: Low — this is a scenario, not a hardware module.

### 12. Entertainment (home theater, TV control, multi-room audio, voice control)
Solves: convenience.
Hardware: mostly third-party (Google/Alexa ecosystem already dominates this).
Complexity: High if building voice control yourself (do not — see earlier analysis: this competes directly with Google/Alexa ML investment).
Risk: Avoid as a differentiator; integrate existing voice assistants instead of building your own.

### 13. Yard (irrigation, path lighting, fountain, greenhouse)
Solves: convenience for houses with yards — lower relevance for apartment-focused B2B2C strategy (developers/apartments).
Hardware: mostly third-party irrigation controllers.
Complexity: Medium.
Risk: Doesn't fit the apartment-developer go-to-market from the business plan — deprioritize unless strategy shifts to house-focused market.

### 14. Pets (auto-feeder, auto-waterer, temperature control, camera)
Solves: peace of mind while away — camera piece overlaps with #4's regulatory issue if positioned as "security."
Hardware: mostly third-party feeders + camera module.
Complexity: Medium.
Risk: Niche; low priority unless validated demand appears.

### 15. Notifications Layer (who came home, tank low, window open, gas leak, power outage, laundry done, package at door)
Solves: this is not a hardware module — it's the cross-cutting notification/AI layer that every other module feeds into.
Hardware: none of its own.
Complexity: Software only — this should be built as shared infrastructure (Telegram/push notification service), not duplicated per module.
Risk: None — but do build this as a shared service from day one so every future module (CO, leak, security) reuses the same notification pipeline instead of reinventing it.

### 16. Complex Scenarios ("left home," "arrived home," "goodnight," "vacation," "fire," "leak")
Solves: this is the actual product differentiator — AI logic combining multiple sensors/modules into one intelligent response.
Hardware: none of its own — pure automation logic on top of whatever sensors exist.
Complexity: Low to build (Home Assistant automations), but only as valuable as the sensors feeding it.
Risk: This is worth prototyping in software NOW, using placeholder/manual triggers, even before more physical hardware exists — it's where your actual AI-platform value proposition lives, not in any single sensor.

### 17. Monitoring Dashboard (temperature, humidity, CO2, power, water use, air quality — unified view)
Solves: cross-cutting visibility layer.
Hardware: none of its own.
Complexity: Low-medium (Home Assistant dashboard + Grafana, or custom UI later).
Risk: None — natural to build incrementally as each sensor module comes online.

---

## Suggested Order After DOC_010 Validates

1. Notifications layer (#15) and Complex Scenarios (#16) — pure software, can be built in parallel with hardware work, and is your actual platform differentiator
2. CO detection (#1) — same technical pattern as DOC_010, low incremental cost
3. Power monitoring (#7) — cheap, low risk, but low differentiation; useful for full-apartment demo
4. Climate (#3) — moderate complexity, real local relevance (Belgrade air quality)
5. Everything else — revisit after real user/pilot feedback, not before
