# ContextBoundary

When AI systems process data, that data moves — into prompts, embeddings, logs, vendor infrastructure. Most organisations have no governing policy for where it is permitted to go. That gap is a compliance failure waiting to happen.

ContextBoundary is the egress governance specification that closes it. Deployment-agnostic, regulatory-mapped, enforceable at the network layer.

Version: 1.1.0 (2026-12-05, [`RELEASES.md`](./RELEASES.md)) · License: Apache 2.0 · [Not the DDD term, UIKit API, or video alignment research](https://github.com/kannanokannan/ContextBoundary)

---

## The Problem

Modern AI systems let interpretation, decision-making, and execution share one trust boundary. That lets probabilistic systems directly own deterministic consequences — the root cause of prompt injection, unsafe automation, context contamination, and authority confusion.

This project is part of the context-stack, which separates interpretation from authority: intelligence proposes, governance validates, execution authorizes. Intelligence can suggest anything. Authority stays deterministic.

Full doctrine: https://github.com/kannanokannan/context-stack

---

## What is ContextBoundary

ContextBoundary is an open-source specification that defines where AI-processed data is permitted to flow — and where it is not. Every outbound flow is tagged with an Egress Tier and a regulatory jurisdiction before it crosses the boundary, producing a written, auditable, enforceable contract between any AI system and the external services it touches.

ContextBoundary is also a policy boundary for AI agents. MCP exposes or connects capabilities; ContextBoundary governs whether those capabilities are visible, callable, approval-required, denied, or constrained by Egress Tier and Audit Profile policy.

It is deployment-agnostic. The specification does not decide where the AI runs. It decides where data is allowed to go, which boundary controls apply, and which audit evidence must exist before or after a crossing.

## Normative status of each document

What a conformance suite can test is not the same question as what this framework requires. Both are normative; only one is automatable. The documents divide three ways.

**Conformance-testable.** `boundary-policy-spec.md`, `boundary-conformance-scenarios.md`, `boundary-audit-spec.md` and `CONFORMANCE.md`. An implementation can be tested against these, and the reference gateway is. If you are building an implementation, these are the contract.

**Normative but organizational.** The crossing rules in `tier-classification.md` and the legal-instrument requirements in `FRAMEWORK.md`. These are obligations on the adopting organization — declare the intent, name the receiving endpoint, cover the crossing with an instrument, log it. No conformance suite can check them, and they are required anyway.

**Descriptive.** The five Boundary Zones diagram, the Audit Profiles, and the Endpoint Atlas. Models and reference material for reasoning about a deployment. They carry no machine representation in v0 and none is implied.

A reader building software should start at `boundary-policy-spec.md`. A reader governing an estate should start at `FRAMEWORK.md`. Neither is the whole specification.

See also the scope of automatic enforcement in `FRAMEWORK.md`: the reference mechanism classifies response payloads, not outbound request content.

**Out of scope: the intent-envelope subsystem.** The declared-intent envelopes behind AARM R2/R3 are implemented and tested in `contextboundary-gw`, but no document in this repository specifies their format, issuance, amendment or expiry. They are not a ContextBoundary requirement, and they are out of scope for ContextBoundary 1.0: conforming to ContextBoundary neither requires nor implies them. `boundary-audit-spec.md` §3 already records the gateway's `envelope.amend` event as a divergence on the same grounds. They come into scope only when a normative envelope specification is written and ratified.

It is the technical-layer companion to [**ContextOps**](https://github.com/kannanokannan/ContextOps) (organisational governance) and is consumed by [**Sthala**](https://github.com/kannanokannan/Sthala) (reference implementation for governed runtime placement).

---

## Why Now

Regulatory obligations are converging on the 2026–2028 window:

- **EU AI Act** — the June 2026 Digital Omnibus amendment deferred High-Risk AI obligations to **December 2, 2027** (standalone Annex III systems) and **August 2, 2028** (AI embedded in Annex I regulated products). Prohibitions and GPAI obligations already apply. Fines up to €35M or 7% of global turnover.
- **India DPDP Act** — DPDP Rules notified November 2025, legally constituting the Data Protection Board (no Chairperson or Members appointed as of November 2026). Consent Manager provisions in force since November 13, 2026. Remaining Data Fiduciary obligations apply from May 13, 2027.
- **GDPR cross-border enforcement** — Regulation (EU) 2025/2518 in force since January 2026 with 15-day investigation deadlines. €1.2B in fines issued in 2025 alone.

Existing solutions do not close the gap.

Hyperscaler "data residency" provides geography, not sovereignty — US-domiciled providers remain subject to the CLOUD Act regardless of where their servers sit. Open-source AI firewalls (Pipelock, LlamaFirewall, Trylon Gateway) handle injection defence and PII redaction but do not map flows to specific regulatory tiers. For runtime action governance, an open standard now exists — the Cloud Security Alliance's **AARM v1.0** — but AARM is action-authorization-centric: it names data exfiltration as a threat and specifies no data-sensitivity, sovereignty, or vendor-continuity model.

ContextBoundary fills exactly that space: an AARM-aligned specification for the egress side of the boundary.

---

## The Three Egress Tiers

| Tier | Egress Rule | Applies To |
|------|-------------|------------|
| **Tier I** | Never leaves the system by default | Sovereign data, PII, regulated records |
| **Tier II** | Anonymised or aggregated only, with consent or contractual basis | Behavioural metrics, derived insights |
| **Tier III** | Explicit per-call API escalation | Public data, sanctioned external lookups |

Every outbound request is tagged before it crosses the boundary. The boundary enforces. The audit trail records.

---

## The Canonical Boundary Diagram

```
┌───────────┬───────────┬───────────┬───────────┬───────────┐
│ CUSTOMER  │  AMS /    │ PRODUCT   │ COMPUTE   │   LLM     │
│ SOVEREIGN │  SERVICE  │ VENDOR    │ VENDOR    │   VENDOR  │
│  ZONE     │  VENDOR   │           │           │           │
├───────────┼───────────┼───────────┼───────────┼───────────┤
│ Capture   │ Ingestion │ Vector DB │ GPU/NPU   │ Inference │
│ PII redact│ ETL       │ Embedding │ hosting   │ Generation│
│ Audit/WORM│ Orchestr. │ Reranking │ Storage   │           │
│ Identity  │ Monitoring│ App layer │ custody   │           │
├───────────┼───────────┼───────────┼───────────┼───────────┤
│ Tier I    │ Tier II   │ Tier II   │ Tier II/III│ Tier II/III│
├───────────┼───────────┼───────────┼───────────┼───────────┤
│ Customer  │ MSA + DPA │ License + │ Cloud     │ BAA/DPA + │
│accountable│           │ DPA       │ agreement │ contract  │
└───────────┴───────────┴───────────┴───────────┴───────────┘
   ▲                                                   ▲
   │                                                   │
GDPR / DPDP / RBI                            BAA, SCC, DPA
jurisdiction-bound                            contract-bound
```

Five zones. Four boundary crossings. Three axes of constraint. One diagram that answers: *where does our accountability end and the vendor ecosystem begin?*

---

## The Three Axes

| Axis | What it classifies | Established |
|------|--------------------|-------------|
| **Egress Tier** | Egress permission: Tier I (never leaves by default) → Tier II (anonymised or aggregated, with consent or contractual basis) → Tier III (explicit API escalation) | Yes — codified here |
| **Geography / Jurisdiction** | Which regulatory regime governs the flow: GDPR, DPDP, RBI, HIPAA, EU AI Act, LGPD, CCPA, SOC2 | Partially — codified here as Audit Profiles |
| **Vendor Tier Responsibility** | Which vendor zone operates the workload: Customer, AMS, Product, Compute, LLM | No — ContextBoundary's specific contribution |

The intersection of all three is the complete boundary picture.

---

## Why Deployment-Agnostic Matters: The CLOUD Act Gap

Hyperscaler solutions like AWS Cross-Region Inference and Azure EU Data Boundary provide geographic residency. They do not provide legal sovereignty. US-domiciled corporations remain subject to the CLOUD Act regardless of server location.

ContextBoundary is deployment-agnostic by design. The same specification governs egress across customer-operated, managed-service, cloud, hybrid, edge, and regional deployments. The boundary travels with the workload, not the provider.

---

## Alignment with AARM

ContextBoundary positions itself as an **AARM-aligned strict-determinism profile — all Core requirements (R1–R6) implemented and CI-verified; independent conformance review not yet undertaken.** It is not a competing category. AARM v1.0 (Cloud Security Alliance Agentic Control Plane Initiative, arXiv:2602.09433) specifies what a runtime control plane for agent actions must do: intercept before execution, evaluate against policy, decide, and record tamper-evident receipts.

- **Architecture:** ContextBoundary's gateway implementation maps to AARM's Protocol Gateway reference architecture.
- **Profile:** strict determinism - no model in the enforcement path. Where AARM Extended points to probabilistic mechanisms, this profile uses deterministic authorization envelopes and envelope-drift counting. The deviation is documented, not hidden.
- **Extensions, in the areas AARM leaves open:** Egress Tiers (I/II/III), vendor and jurisdiction zones with Audit Profiles, and vendor-continuity controls (V1-V3). AARM specifies none of these.
- **Status:** R1–R6 are implemented and CI-verified: transparent interception; owner-declared session context and intent envelopes; deterministic policy evaluation against those envelopes; all five decisions (ALLOW, DENY, STEP_UP, MODIFY, DEFER); tamper-evident receipts; and per-agent Ed25519 identity binding. R7 is a designed deterministic divergence using envelope-drift counting, and R8 OpenTelemetry export is implemented. The reference gateway is verifiable from a clean clone; production deployment remains pending. R6 proves that the registered agent key signed an action, not the human principal behind it. Production operation and independent CSA TWG evidence review remain required before any AARM conformance claim. No AARM approval claim is made.

---

## Architectural Alignment

ContextBoundary also aligns with the architectural patterns the AI security community is converging on:

- **Context Isolation over in-context guardrails.** The specification assumes the LLM cannot police its own outputs and enforces separation at the network boundary, not inside the prompt.
- **Agent-External Attestation.** Egress events are designed to be signed and audited by infrastructure outside the agent's trust boundary, not by the agent itself.
- **Rule of Two compatibility.** Tier classification maps directly to Simon Willison's framing — Tier I prevents agents from combining untrusted input, private data, and external state.

ContextBoundary is the specification. Runtime products (firewalls, gateways, proxies) implement it. An existing AI firewall can implement the ContextBoundary boundary pattern by tagging every egress with the tier + regulation schema and emitting a verifiable audit trail.

---

## Hero Artifacts

1. **The Boundary Diagram** — the five-zone canonical view
2. **Egress Tier Classification** — Tier I / II / III definitions and routing rules
3. **Vendor Tier Responsibility Matrix** — pipeline stages mapped to vendor zones
4. **Audit Profiles** — regulation-specific overlays (ships with GDPR)
5. **Endpoint Atlas** — registry classifying common AI vendors and services by zone
6. **ContextOps Mapping** — bridge to the organisational governance layer

---

## How to Use ContextBoundary

A CIO reading the canonical diagram against the organisation's current state lands in one of three diagnostic positions:

1. **No defined boundary.** Workloads cross zones without classification or contract review. Intervention: full boundary engagement, starting with Egress Tier classification.
2. **Boundary defined but leaking.** Some zones classified, but specific crossings are silent. Intervention: targeted audit using the relevant Audit Profile, followed by contract remediation.
3. **Boundary defined and enforced.** All zones documented, all crossings governed by named instruments, all jurisdictional constraints active. Intervention: maturity assessment and ongoing drift monitoring.

All three are buyable outcomes. ContextBoundary makes the diagnosis legible.

---

## What is in 1.0

- Core framework specification ([FRAMEWORK.md](./FRAMEWORK.md))
- Conformance clause and declaration checklist ([CONFORMANCE.md](./CONFORMANCE.md), [CONFORMANCE-CHECKLIST.md](./CONFORMANCE-CHECKLIST.md)); release record ([RELEASES.md](./RELEASES.md))
- Architecture documentation: boundary diagram, tier classification, vendor tier matrix
- One complete Audit Profile: GDPR
- Endpoint Atlas with starter vendor entries
- ContextOps connector mapping
- Agent-authority enforcement controls for identity at invocation, autonomy-tier gating, and tool supply-chain filtering ([agent-authority-enforcement.md](./agent-authority-enforcement.md))
- Vendor-continuity controls for continuity classification, fallback pre-classification, and suspension handling ([vendor-continuity.md](./vendor-continuity.md))
- Adoption patterns for runtime boundaries, MCP filtering, and controlled wrapper deployments ([patterns/](./patterns/))
- Example policy shape for discovery, invocation, approvals, and audit ([examples/policy.yaml](./examples/policy.yaml))
- Practitioner kit for AI boundary assessment: engagement shapes, SOW skeleton, scoring worksheet, contract review, stakeholder approval, and executive readout ([consulting/](./consulting/))

---

## The Family

ContextOps and ContextBoundary are the specification layer. contextboundary-gw, Sthala and Griha are reference implementations that apply it. The composition is defined once, in [COMPOSITION.md](https://github.com/kannanokannan/context-stack/blob/main/COMPOSITION.md).

ContextBoundary is one of the two specifications: it governs where data is allowed to go. Its reference gateway is [contextboundary-gw](https://github.com/kannanokannan/contextboundary-gw). Sthala consumes ContextBoundary's egress contract.

---

## What ContextBoundary is NOT

- Not a SaaS product, gateway, or tool. Existing gateways implement parts of the specification.
- Not a replacement for ITIL, TOGAF, COBIT, NIST AI RMF, or any regulation. It overlays them at the egress layer.
- Not tied to any cloud provider, hardware vendor, or model family.
- Not a definition of organisational AI governance. That is ContextOps.
- Not a hardware sovereignty claim. ContextBoundary governs data flows, not silicon.
- Not legal advice. Audit Profiles describe architectural responses to regulation. Legal interpretation remains the responsibility of the adopting organisation.
- Not a guarantee of compliance. Adoption supports defensible audit posture; it does not produce it automatically.

---

## Repository Structure

```
contextboundary/
├── README.md                          # Project overview
├── FRAMEWORK.md                       # Core specification
├── ARCHITECTURE.md                    # Five-zone egress boundary model
├── RATIONALE.md                       # Design rationale and positioning
├── agent-authority-enforcement.md     # Agent authority runtime controls
├── vendor-continuity.md               # Vendor/model availability controls
├── CLAUDE.md                          # Agent briefing
├── LICENSE                            # Apache 2.0
├── CONTRIBUTING.md                    # Contribution guidelines
├── boundary-diagram.md                # Canonical diagram with annotations
├── tier-classification.md             # Egress Tier I/II/III definitions
├── vendor-tier-matrix.md              # Five-zone responsibility matrix
├── gdpr.md                            # GDPR profile (v0.1 reference)
├── vendors.md                         # Starter vendor registry
├── contextops-mapping.md              # Bridge to ContextOps methodology
├── maturity-ladder.md                 # Runtime-side maturity ladder for enforcement-point configuration
├── llms.txt                           # LLM discoverability summary
├── llms-full.txt                      # Full LLM digest
├── consulting/                        # Practitioner kit: engagement shapes, worksheet, readout
│   ├── README.md
│   ├── engagement-shapes.md
│   ├── sow-skeleton.md
│   ├── scoring-worksheet.md
│   ├── workshop-agenda.md
│   ├── egress-assessment.md
│   ├── demonstration-guide.md
│   ├── cloud-act-contract-checklist.md
│   ├── stakeholder-playbook.md
│   ├── executive-readout-template.md
│   └── case-study-decision-without-a-receipt.md
├── patterns/                          # Adoption and implementation patterns
│   ├── README.md
│   ├── runtime-boundary.md
│   ├── mcp-boundary.md
│   └── local-first-wrapper.md
└── examples/                          # Concrete sample policy and demo assets
    ├── README.md
    └── policy.yaml
```

---

## Framework Disclosure

ContextBoundary is itself a framework, and its adoption is subject to the same caution every framework deserves. Implement it selectively. Apply one Audit Profile, one boundary clarification, one vendor reclassification at a time. A reference architecture applied dogmatically replaces one form of confusion with another.

Use ContextBoundary to make the boundary visible. The decisions about what to do with that visibility belong to the organisation.

---

ContextBoundary 1.1.0. Licensed under Apache 2.0. Feedback welcome via GitHub Issues.

---

## Part of the Stack

The stack's composition is stated once in this file, under [The Family](#the-family).

Canonical terminology and cross-project decisions: [context-stack](https://github.com/kannanokannan/context-stack)
