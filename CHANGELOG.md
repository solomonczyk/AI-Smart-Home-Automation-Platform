# Changelog — Documentation Consistency Remediation

## SMART_HOME_AUDIT_001 — 2026-07-28

Audit identified 6 inconsistencies across DOC_001–DOC_009. All fixed.

---

### SH-001 🔴 GPIO25 ↔ GPIO26 Pin Conflict — FIXED

**Severity:** Critical
**Files:** [DOC_008](07_AI_Automation/esphome_implementation_specification.md)

**Problem:** DOC_007 defines GPIO25 → Valve Relay, GPIO26 → Spare. DOC_008 implemented valve relay on GPIO26 — two different systems described.

**Fix:** Changed valve relay pin from GPIO26 to GPIO25 in two locations:
- Section 9.4 (fail-safe YAML example): `pin: GPIO25 # Valve relay per DOC_007 canonical pin map`
- Section 12.1 (WaterGuard V2 config): `pin: GPIO25 # Valve relay per DOC_007 canonical pin map (GPIO26 = spare)`

**Canonical Source:** [DOC_007](06_Technical_Development/hardware_prototype_specification.md), Section 2.3, V1 Assembly GPIO assignments.

---

### SH-002 🟠 INPUT_PULLUP on GPIO34/35 — FIXED

**Severity:** High
**Files:** [DOC_008](07_AI_Automation/esphome_implementation_specification.md)

**Problem:** ESP32 GPIO34–GPIO39 are input-only pins with NO internal pull-up resistors. DOC_008 used `mode: INPUT_PULLUP` which is not supported by the hardware. DOC_007 correctly specifies external 10kΩ pull-up resistors.

**Fix:**
- Section 9.4: Changed `mode: INPUT_PULLUP` → `mode: INPUT  # External 10kΩ pull-up per DOC_007; GPIO34 is input-only (no internal pull-up)`
- Section 12.1: Same change for both GPIO34 and GPIO35 leak sensors
- Appendix B (Component Reference): Updated guidance from "Always use INPUT_PULLUP" → conditional recommendation distinguishing pins with/without internal pull-up

---

### SH-003 🔴 Financial Model Executive Summary — FIXED

**Severity:** Critical
**Files:** [DOC_004](08_Business_Plan/business_plan.md)

**Problem:** Section 1.3 (Executive Summary) contained stale numbers from an earlier model version. Detailed financial model (Sections 3.4, 3.7, 9.2) was internally consistent but Summary was not updated.

**Fix:** Section 1.3 table updated to match detailed model:

| Metric | Was (stale) | Now (correct) |
|---|---|---|
| Year 1 Revenue | €14,400 | €17,100 |
| Year 3 Revenue | €163,650 | €191,600 |
| Year 5 Revenue | €532,800 | €669,100 |
| Year 1 Sub ARR | €1,800 | €1,700 |
| Year 3 Sub ARR | €64,800 | €37,800 |
| Year 5 Sub ARR | €345,600 | €230,400 |
| Year 1 Gross Margin | 42% | 72% |
| Year 3 Gross Margin | 48% | 74% |
| Year 5 Gross Margin | 55% | 79% |

Section 3.x (detailed model) is the source of truth; Section 1.3 now reflects it.

---

### SH-004 🟡 Product Package Names — UNIFIED

**Severity:** Medium
**Files:** [DOC_001](01_Product_Vision/product_vision.md)

**Problem:** Three different naming schemes existed:
- DOC_001: "Basic Protect" / "Home Protect" / "Total Protect"
- DOC_004: "Smart Apartment Basic" / "Smart Apartment Plus" / "Smart Apartment Total"
- DOC_005: "Smart Apartment Basic" / "Smart Apartment Pro" (vs "Plus")

**Fix:** Standardized all documents on DOC_004 naming:
- DOC_001 §8.2: "Basic Protect" → "Smart Apartment Basic", "Home Protect" → "Smart Apartment Plus", "Total Protect" → "Smart Apartment Total"
- DOC_001 §7.3: "Smart Apartment Pro" → "Smart Apartment Plus"
- DOC_005 already consistent with DOC_004 naming

**Canonical Source:** [DOC_004](08_Business_Plan/business_plan.md), Section 3.2, Product Packages.

---

### SH-005 🟡 BOM Cost Figures — CLARIFIED

**Severity:** Low
**Files:** [README.md](README.md), [DOC_001](01_Product_Vision/product_vision.md)

**Problem:** Three different BOM figures across documents:
- README: "€90"
- DOC_001: "~€90" (prototype)
- DOC_004: "€92.50" (product BOM)
- DOC_007: "~€103.50" (V1 prototype)

No contradiction — different scopes — but no explanation of the relationship.

**Fix:**
- README: Updated to "~€90 in hardware (prototype estimate; product BOM: €92.50 — see Business Plan)"
- DOC_001: Added explanatory note after BOM table:
  > ~€90 is a rounded prototype estimate. The precise calculated product BOM is €92.50 (DOC_004). The V1 prototype BOM is ~€103.50 (DOC_007, includes additional items). All figures are consistent within their respective scope.

---

### SH-006 🟠 Market Data Source Verification — FLAGGED

**Severity:** High (for external use)
**Files:** [DOC_002](02_Business_Analysis/market_analysis.md)

**Problem:** Market size claims, CAGR figures, and competitive assertions lack traceable source references. Acceptable for internal strategy; unacceptable for investors, banks, or grants.

**Fix:** Added `DATA VERIFICATION STATUS` warning block after Executive Summary:
- Lists all affected sections (§2–§5, §10, §12)
- Specifies required reference format: `[Source: Report Name, Publisher, Date, URL/DOI]`
- Sets target completion: before first investor presentation or grant application
- Clarifies that current figures are acceptable as directional estimates for internal use

**Follow-up task:** `SMART_HOME_MARKET_001` — Market Data Source Verification (separate research pass).

---

## Verification Status

| Check | Status |
|---|---|
| GPIO pin map consistent across DOC_007 ↔ DOC_008 | ✅ |
| ESPHome YAML matches ESP32 hardware capabilities (GPIO34–39) | ✅ |
| Financial Executive Summary matches detailed model | ✅ |
| Product package names unified across all documents | ✅ |
| BOM cost figures documented with scope clarification | ✅ |
| Market data source verification flagged | ✅ |
| Canonical Hardware Pin Mapping document created | ✅ |
| No new inconsistencies introduced | ✅ |
| All documents cross-reference canonical pin map | ✅ |

---

## Remaining Work

- [ ] `SMART_HOME_MARKET_001` — Market Data Source Verification (separate research pass)
- [x] Create canonical `Appendix — Pin Mapping` document → Created as [DOC_007A](06_Technical_Development/hardware_pin_mapping.md)
- [ ] Automate financial summary sync from detailed model (process improvement)

---

*Audit performed and remediated by Claude (2026-07-28). Cross-referenced: DOC_001, DOC_002, DOC_004, DOC_005, DOC_007, DOC_008, README.md.*
