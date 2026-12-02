# Agent Authority Enforcement

**A ContextBoundary runtime control set for agentic AI.**

Version: 0.2 (2026-12-02) · Pending review (G2.8 keyword pass) · License: Apache 2.0

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, rationale, mapping summaries, notes and the changelog are informative.

---

## Scope

ContextOps defines agent-authority governance (`ContextOps/agent-authority.md`): accountable ownership, Autonomy Tier, Least Agency, Tool Supply Policy. This document specifies the runtime controls that enforce those decisions at the boundary. It does not restate the governance rationale — it translates governance into enforcement, consistent with the doctrine that discovery is itself a boundary concern.

The base ContextBoundary framework governs *data egress*. Agent authority adds a second enforcement question: **not only may this data leave, but may this agent discover and invoke this capability at all.**

---

## Three controls

**E1 — Identity at invocation.** The implementation MUST bind every tool or agent-to-agent invocation to the accountable identity of the calling agent (governance A1). The implementation MUST record the agent, accountable owner, Autonomy Tier in force and invocation in the audit record. The implementation MUST deny an invocation with a missing or unverified identity, recording `rule_id: E1` and `reason: identity_unverified`. The implementation MUST block invocations that cannot be bound to an accountable identity. This extends the existing Sovereign Egress logging obligation from data crossings to action crossings.

**E2 — Autonomy-tier gating.** The implementation MUST gate discovery, invocation and approval requirements on the agent's Autonomy Tier (governance A2). The implementation MUST keep capability visibility as a separate grant; a higher tier does not widen discovery by default. The implementation MUST use the approval path defined for the crossing when actions exceed the agent's tier. This applies the framework's existing approval-workflow and invocation-control posture to agent autonomy.

TODO(chanakya): E2's above-tier approval path is unconditional here, whereas policy-spec R3 distinguishes approvable invocations from under-tier invocations without an approval path (deny). Confirm whether E2's clause is intended to require an approval path for every such crossing. Also confirm the meaning of a separate visibility grant relative to policy-spec's discovery minimum tier and trusted-source predicates.

**E3 — Tool supply-chain filtering.** The implementation MUST make discoverable only tools and MCP capabilities whose source carries an acceptable trust classification (governance A4). The implementation MUST filter untrusted-source capabilities at discovery, before invocation is possible. Exposing an available capability already reveals information and increases risk.

TODO(chanakya): E3 refers to acceptable trust classification; policy-spec v0.5.0 requires exact trusted-source IDs and a discovery minimum tier, with a source-trust recheck at invocation. Confirm the relationship between classification and the exact-ID grant rather than treating them as interchangeable.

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

- **2026-12-02** — v0.2 pending review. Expressed E1–E3 in BCP 14 and named obligated parties, with overlaps reviewed against policy-spec v0.5.0.

- **2026-07-06** — v0.1 created. Three runtime controls (E1 identity-at-invocation, E2 autonomy-tier gating, E3 tool supply-chain filtering) specified and mapped to existing ContextBoundary concepts. Registered in `README.md`, `llms.txt`, `llms-full.txt`, and `ARCHITECTURE.md`.
