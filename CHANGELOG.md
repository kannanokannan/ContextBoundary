# Changelog

- 2026-12-03 — `CONFORMANCE-CHECKLIST.md` (1.0.0-draft): the 1.0 declaration checklist, generated from the A-04 gap triage; `CONFORMANCE.md` §5 names it.
- 2026-12-02 — G3: `CONFORMANCE.md` (1.0.0-draft, Option C: tested minimum plus declared remainder); policy-spec v0.6.0, audit-spec v0.3.0, scenarios v0.4.0, agent-authority-enforcement v0.3, vendor-continuity v0.3. Canonical `step_up` with an `approve` alias; honoured `step_up` default; three R5 denial codes; split resumption failures; named receipt checks; S-AUD-06 to 1.x.
- 2026-12-02 — G2.8 keyword pass on the six remaining documents (audit v0.2.2, scenarios v0.3.1, tier-classification v0.2.0, agent-authority-enforcement v0.2, vendor-continuity v0.2, FRAMEWORK v0.2). E1 adopted as an admissible rule id (A02-5); S-R1-02's prose matches its fixture; E2/E3 and V1–V3 stated in the policy spec's terms; tier infrastructure paragraphs marked informative.
- 2026-12-02 — policy-spec v0.5.0: BCP 14 keyword pass (G2.8); R1 identity outcome aligned with the reference gateway (A02-5).
- 2026-12-01 — G2.3: the R4 egress ceiling comes from policy, not the request. policy-spec v0.4.0 (identities bind a receiving endpoint; a request can only tighten the ceiling), audit-spec v0.2.1 (R4 replay from policy), scenarios v0.3.0 (S-R4-06, S-R4-07). Reference gateway v1.2.0.
- 2026-12-01 — Egress Tier wording reconciled across the repository (context-stack DECISIONS 2026-12-01): Tier I never leaves by default, with the tier-classification exceptions; Tier II anonymised or aggregated, with consent or contractual basis. policy-spec v0.3.1.
- 2026-12-01 — boundary-policy-spec v0.3.0: response detectors defined (baseline credential patterns, regex dialect, extraction, bounds, uncertainty, evaluation bound for additions). Breaking: `det:pii-shape` removed from the defined set (planned).
- 2026-12-01 — boundary-audit-spec v0.2.0: audit mechanics specified (seal preimage, canonical JSON, checkpoints, replay inputs, privacy allowlist) and claim limits stated. Breaking: `seal_alg`, default `ed25519`.
- 2026-11-29 — vendor-tier-matrix: the DPDP, HIPAA and EU AI Act Audit Profile examples are marked as planned for v0.2; only GDPR is specified in v0.1. vendors.md: contribution link fixed.
- 2026-11-29 — README names the intent-envelope subsystem as out of ContextBoundary 1.0 scope: implemented in the reference gateway, not specified here.
- 2026-11-29 — AARM gap analysis refreshed: v1.0 still current; T7 cross-agent propagation added to threat coverage; organisational conformance prerequisites stated; comparator with Microsoft's Agent Governance Toolkit added. Implementation status unchanged.
- 2026-11-29 — regulatory dates brought current: DPDP Consent Manager provisions in force since 13 November 2026 and Data Protection Board appointments still pending (README, FRAMEWORK); vendor-continuity no longer calls the Digital Omnibus provisional.
- 2026-09-08 — consulting/: added engagement shapes (duration, effort, acceptance), SOW skeleton, and scoring worksheet; README reframed as a practitioner kit with a delivery record.
- 2026-07-27 — added runtime maturity ladder for enforcement-point configuration.
- 2026-07-06 — added agent-authority-enforcement (E1–E3) + vendor-continuity (V1–V3); EU AI Act timing updated.
