# DOC_010 — Water Leak Protection: Physical Prototype Build & Validation

**Status:** Ready for implementation
**Depends on:** DOC_007 (Hardware Prototype Specification), DOC_007A (Hardware Pin Mapping — Canonical), DOC_008 (ESPHome Implementation)
**Implementer:** DeepSeek-V4-Pro
**Reviewer:** Andrii (physical bench verification required — this task cannot be marked complete from code review alone)

---

## Goal

Build ONE physical, working prototype unit of the Water Leak Protection module end-to-end: bare ESP32 → flashed firmware → wired sensors/relay/valve → live leak detection → automatic valve shutoff → Telegram notification. This is the first physical validation of the entire documentation stack produced so far. No further module documents should be treated as validated until this one physically works on a bench.

---

## Allowed Scope

- One (1) physical prototype unit, breadboard/bench-level — no enclosure, no DIN-rail mounting, no PCB
- ESPHome firmware exactly per `07_AI_Automation/esphome_implementation_specification.md`, using pins exactly as defined in `06_Technical_Development/hardware_pin_mapping.md` (GPIO25 = valve relay, GPIO26 = spare/unused, GPIO34/GPIO35 = leak sensors with external 10kΩ pull-up, `mode: INPUT`)
- Home Assistant automation: leak detected → close valve → send Telegram alert
- A written test log (this document's own deliverable) with pass/fail per step, timestamps, and photo/video evidence
- Minor firmware corrections IF physical testing reveals a real discrepancy (must be logged as an issue and reflected back into DOC_007A/DOC_008, not silently patched)

## Forbidden Actions

- No PCB design or ordering
- No enclosure design or 3D printing at this stage
- No CE/product certification steps (that's a separate future task, see regulatory notes already on file)
- No changes to the canonical pin map without first updating DOC_007A and logging the change in CHANGELOG.md
- No expanding scope to any other module (CO, security, lighting, etc.) inside this task
- No moving to DOC_010 "done" status based on simulated/mocked sensor input alone — a real magnetic float or conductivity leak sensor must physically trigger the chain at least once

---

## Required Implementation — Step by Step

1. **BOM confirmation** — order/gather exactly the components listed in `06_Technical_Development/hardware_prototype_specification.md` (~€90–103 prototype BOM): ESP32 DevKit, water leak sensor (2×), single-channel relay module, 12V solenoid valve, 12V PSU, breadboard, Dupont wires, 10kΩ resistors ×2.
2. **Physical wiring** exactly per the canonical diagram in DOC_007A — no ad-hoc pin substitutions.
3. **Flash firmware** using the MVP ESPHome YAML block from DOC_008 (GPIO25 valve, GPIO34/35 sensors, `mode: INPUT`).
4. **Isolated bench verification, before integration** — confirm each I/O independently:
   - GPIO34 reads LOW (dry) / HIGH (wet) correctly when sensor probes are bridged with water
   - GPIO35 same, independently
   - GPIO25 relay audibly clicks and valve motor responds when switch entity is toggled manually from Home Assistant
5. **Fail-safe verification (safety-critical, do not skip):**
   - Valve must default to CLOSED on power-up
   - Valve must remain in its last commanded safe state (closed) if Wi-Fi drops — log actual observed behavior, since this is the single most safety-relevant property of the whole module
6. **Leak trigger timing** — measure and log the time from physical water contact on the sensor to relay activation (should be sub-second; record actual value)
7. **Telegram delivery** — confirm notification arrives, log delivery latency
8. **Full end-to-end integration test** — simulate a real leak (a few drops of water on the sensor pad) and observe the entire chain fire unassisted: sensor → HA automation → valve closes → Telegram fires. Repeat 3 times for reliability confidence.

---

## Deliverables (Artifacts)

- `06_Technical_Development/prototype_test_log.md` — checklist above with pass/fail, timestamps, and any deviations found
- Photo or short video evidence attached/linked for step 8 (the live trigger)
- CHANGELOG.md entry: "DOC_010 — First physical prototype validated" or, if it failed, an honest entry describing what didn't work
- If any firmware/pin discrepancy was found during bench testing: a corresponding correction PR against DOC_007A/DOC_008, referencing this test log as the reason

## Verification Criteria

- All 8 implementation steps completed and logged
- Fail-safe behavior (step 5) explicitly confirmed — this is a hard gate, not optional
- At least one real (non-simulated) water trigger observed and recorded
- Git working tree clean, single commit for this task

## Tests

- Manual bench test only at this stage (no automated CI needed for a single physical prototype)
- Minimum 3 trigger/reset cycles logged
- 1 Wi-Fi-disconnect resilience test, valve state logged before and after

## Commit

Single commit: `feat: DOC_010 — physical prototype build & validation, Water Leak Protection MVP`

---

## Note on Priority

This task supersedes all module stub documents in `DOC_STUBS_module_backlog.md`. No stub module should receive a full build-spec of this kind until DOC_010 is physically verified — the fail-safe behavior test (step 5) in particular may surface firmware issues that apply to every future module using a relay/valve pattern.
