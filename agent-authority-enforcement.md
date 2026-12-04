# Agent Authority Enforcement

**A ContextBoundary runtime control set for agentic AI.**

Version: 1.0.0 (2026-12-03) · License: Apache 2.0

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, rationale, mapping summaries, notes and the changelog are informative.

---

## Scope

ContextOps defines agent-authority governance (`ContextOps/agent-authority.md`): accountable ownership, Autonomy Tier, Least Agency, Tool Supply Policy. This document specifies the runtime controls that enforce those decisions at the boundary. It does not restate the governance rationale — it translates governance into enforcement, consistent with the doctrine that discovery is itself a boundary concern.

The base ContextBoundary framework governs *data egress*. Agent authority adds a second enforcement question: **not only may this data leave, but may this agent discover and invoke this capability at all.**

---

## Three controls

**E1 — Identity at invocation.** The implementation MUST bind every tool or agent-to-agent invocation to the accountable identity of the calling agent (governance A1). The implementation MUST record the agent, accountable owner, Autonomy Tier in force and invocation in the audit record. The implementation MUST deny an invocation with a missing or unverified identity, recording `rule_id: E1` and `reason: identity_unverified`. The implementation MUST block invocations that cannot be bound to an accountable identity. This extends the existing Sovereign Egress logging obligation from data crossings to action crossings.

**E2 — Autonomy-tier gating.** The implementation MUST gate discovery, invocation and approval requirements on the agent's Autonomy Tier (governance A2). Capability visibility is a separate grant: the implementation MUST apply each capability's `discover_min_tier` and the agent's `trusted_sources` at discovery (policy-spec §3.4, R2), so a higher tier alone does not widen discovery. When an invocation exceeds the agent's tier, the implementation MUST return `step_up` with an obligation if the capability declares an approval path, and MUST deny otherwise (policy-spec R3). This applies the framework's existing approval-workflow and invocation-control posture to agent autonomy.

**E3 — Tool supply-chain filtering.** The implementation MUST make discoverable only tools and MCP capabilities whose source is listed, by exact ID, in the agent's `trusted_sources` (governance A4; policy-spec §3.3, R2). The implementation MUST recheck source trust at invocation, before R3. The implementation MUST filter untrusted-source capabilities at discovery, before invocation is possible. Exposing an available capability already reveals information and increases risk.

---

## Mapping to the existing model

| Base ContextBoundary concept | Agent-authority extension |
|------------------------------|---------------------------|
| Sovereign Egress logging | Extended from data crossings to action/invocation crossings (E1) |
| Crossing Point + approval workflow | Gated additionally on Autonomy Tier (E2) |
| Discovery as a boundary concern | Applied to agent tool/MCP discovery by source trust (E3) |
| Endpoint Atlas | Gains an agent-tool source-trust attribute per endpoint |

No new axis is introduced. The implementation MUST enforce agent authority through the three controls above, layered on the existing Egress Tier / Geography / Vendor Tier axes.

---

## What this is NOT

- Not the governance definition — that is ContextOps `agent-authority.md`.
- Not an orchestration engine or policy language. The implementation MUST provide the controls specified here.
- Not a replacement for the data-egress controls. The implementation MUST apply authority controls alongside them.

---

## Changelog

- **2026-12-03** — v1.0.0. Released as ContextBoundary 1.0.0. No requirement changed from 0.3.

- **2026-12-02** — v0.3. E2 uses the canonical `step_up` decision (A02-3, A04-5). No other change.

- **2026-12-02** — v0.2. E2 and E3 stated in the policy spec's terms (`discover_min_tier`, exact-ID `trusted_sources`, the R3 approve-or-deny rule). Expressed E1–E3 in BCP 14 and named obligated parties, with overlaps reviewed against policy-spec v0.5.0.

- **2026-07-06** — v0.1 created. Three runtime controls (E1 identity-at-invocation, E2 autonomy-tier gating, E3 tool supply-chain filtering) specified and mapped to existing ContextBoundary concepts. Registered in `README.md`, `llms.txt`, `llms-full.txt`, and `ARCHITECTURE.md`.
