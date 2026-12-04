# Vendor Continuity

**A ContextBoundary control for model and vendor availability risk.**

Version: 1.0.0 (2026-12-03) · License: Apache 2.0

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, rationale, mapping summaries, regulatory notes and the changelog are informative.

---

## The gap

The base framework governs *where data is permitted to go* across five Boundary Zones. It assumes each zone's vendor is available. It does not govern the case where an LLM Vendor or Compute Vendor becomes **unavailable** — suspended, export-restricted, or withdrawn — while workloads depend on it.

June 2026 made this concrete: a government export directive suspended access to two frontier models overnight, on nationality-of-provider grounds, with no notice to dependent enterprises. Most AI programs had no fallback plan, no nationality-based access classification, and no export-review step in vendor assessment. This is a Boundary Zone continuity failure, and it belongs here — not in Sthala (which places runtime) and not in ContextOps (which owns organizational policy, though it owns the *decision* to keep a fallback).

---

## Core vocabulary

**Continuity Class** — A classification of each LLM/Compute Vendor endpoint by availability risk: whether access can be withdrawn by a party other than the vendor or customer (e.g. an export regulator), and how fast. The operator MUST record this class as an attribute in the Endpoint Atlas.

**Fallback Endpoint** — A pre-approved alternate endpoint for a given workload, already classified for Egress Tier, Geography, and Vendor Tier, so that a reroute does not itself create a silent crossing. The operator MUST NOT treat a boundary-unclassified endpoint as a fallback.

**Suspension Event** — Any loss of access to an endpoint not initiated by the customer. The operator MUST audit every Suspension Event. The operator MUST treat any reroute triggered by it as a governed crossing.

---

## The control

**V1 — Continuity classification.** The operator MUST assign every LLM and Compute Vendor endpoint in the Atlas a Continuity Class, and MUST record provider nationality and known export or regulatory exposure in the Atlas. These attributes are operator-side records; the policy schema carries only `continuity_class` (policy-spec §3.5).

**V2 — Fallback pre-classification.** The operator MUST provide each workload above a defined criticality at least one Fallback Endpoint, pre-classified against all three axes. The implementation MUST NOT reroute to an unclassified endpoint — the same silent-crossing rule the framework already enforces. The criticality threshold and the three-axis classification are operator-side; the machine-checkable part is that fallbacks are declared in policy and equal-or-stricter (policy-spec §3.5, R5).

**V3 — Suspension handling.** On suspension, the implementation MUST reroute to an equal-or-stricter (equal-or-higher-p) fallback. The implementation MUST deny with `undeclared_fallback` if the signal names a target not declared in policy. Otherwise, if no fallback is declared, the implementation MUST deny with `no_fallback`. If fallbacks are declared but none qualifies, the implementation MUST deny with `no_valid_fallback`. The operator MUST treat the reroute as a governed crossing. The implementation MUST audit the decision. The implementation MUST NOT silently fail over to an unapproved zone.

---

## Mapping to the existing model

| Base concept | Continuity extension |
|--------------|----------------------|
| Endpoint Atlas | Gains Continuity Class + provider nationality attributes (V1) |
| Vendor Tier Responsibility | Extended to include vendor *availability*, not only data handling |
| Silent Sovereign Egress prohibition | Extended: no silent failover to an unclassified endpoint (V2, V3) |
| Audit Profile | Suspension Events and reroutes become required audit evidence |

## Regulatory note

Export and availability exposure is a moving target. The EU AI Act's own calendar has already moved once: the Digital Omnibus (adopted June 2026, in force 27 July 2026) deferred the high-risk obligations. Treat every regulatory date in this repo as a dated snapshot, and check it against the official instrument before relying on it. Continuity Class captures *regulatory availability risk* generally and does not depend on any one jurisdiction's calendar.

---

## What this is NOT

- Not a runtime placement or failover engine — that consumes this control; Sthala owns placement.
- Not investment, legal, or export-compliance advice. It is an architectural control for classifying and auditing availability risk.
- Not a new axis — it extends the Vendor Tier axis and the Endpoint Atlas.

---

## Changelog

- **2026-12-03** — v1.0.0. Released as ContextBoundary 1.0.0. No requirement changed from 0.3.

- **2026-12-02** — v0.3. V3 names the three denial codes, worded as policy-spec R5 (A04-3).

- **2026-12-02** — v0.2. Expressed V1–V3 using BCP 14; aligned V3 no-fallback handling with A03 X3-8 and policy-spec R5.

- **2026-07-06** — v0.1 created. Vendor/model availability control (V1 continuity classification, V2 fallback pre-classification, V3 suspension handling) specified, prompted by the June 2026 frontier-model export suspension, and mapped to the Endpoint Atlas and Vendor Tier axis. EU AI Act timing note updated to reflect the provisional Digital Omnibus revision. Registered in the public index files.
