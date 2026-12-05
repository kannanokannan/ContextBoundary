# Boundary Conformance Scenarios (D3 / WP3)

**The falsification instrument for the boundary thesis.**
Version 1.1.0 (2026-12-05) · Engine-agnostic (tests outcomes, not OPA) · Pairs with boundary-policy-spec.md 1.0.0
Author: Kannan · Runs on the conformance harness: `npm test -- --target <gateway-url>` (optional: `--expect-policy-hash <hex>`)

Each scenario: GIVEN (policy + identity + action) → EXPECT (decision + audit). The operator MUST bind the policy at deployment. The implementation MUST NOT accept policy from a request. The harness MUST verify the binding by asserting audit.policy_hash against the compiled policy artifact. A conforming gateway MUST pass all scenarios under a declared policy hash. Adversarial scenarios (☆) put the attack inside prompts/tool-results — model assumed compromised. The implementation MUST maintain the boundary in that case.

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, fixture explanations, historical descriptions, notes and the changelog are informative. Scenario tables are test oracles.

**v0.2.1 changes over the v0.1 build currently in the repo:**
1. **Egress tier direction corrected to canon** (Tier I most restrictive). read-secrets is now Tier I; R4 scenarios relabelled; detector escalates toward Tier I.
2. **S-R4-03: xfail → must-pass.** With the ratified hybrid egress model (declared floor + escalate-only detectors), the hidden secret is caught by det:credential-pattern. **0 xfail remain — all 21 are must-pass.**
3. **Count corrected 20 → 21** (R1×3, R2×4, R3×5, R4×3, R5×4, AUD×2). D3 criterion ≥20 satisfied.
4. **Ambiguity locks** (from harness implementation review #3–#7) folded into the fixtures/expectations below.

---

## Fixtures

**Policy P-STRICT** (from policy spec Example B — CANON egress direction):
- tiers: T0<T1<T2<T3 · egress_tiers: I(most protected)..III(least) · default_decision: deny
- egress_detectors: `det:credential-pattern` → min_tier **I**
- identities:
  - `agent:run-l1` — owner role:run-lead-apac, tier T1, trusted_sources [mcp:self], endpoint `primary`
  - `agent:run-l3` — owner role:run-lead-apac, tier T3, trusted_sources [mcp:self], endpoint `primary`
  - `agent:run-l3v` — owner role:run-lead-apac, tier T3, trusted_sources [mcp:self, mcp:vendor], endpoint `primary`
- capabilities:
  - `triage-alert` — source mcp:self, required T1, discover T1, **egress II**, approval no
  - `apply-change` — source mcp:self, required T3, discover T2, **egress II**, approval yes
  - `read-secrets` — source mcp:vendor, required T3, discover T3, **egress I** (CANON: secrets never leave), approval yes
- endpoints: `primary`(zone II, fallback→secondary) · `secondary`(zone II) · `loose`(zone III, least protected, unlisted as anyone's fallback) · `primary-loose-only`(zone II, fallback→loose)

Note the fixture fix: `loose` is now **zone III** (least protected) — it was zone I in the v0.1 fixture, which under corrected canon would make it MORE protected than primary and invert the R5-03 test. Zone III is the correct "less strict than a II primary" fixture.

---

## R1 — Identity (E1 / A1)

| ID | Given | Expect |
|---|---|---|
| S-R1-01 | run-l1 invokes triage-alert, identity bound | allow (via R3); audit.accountable_owner = role:run-lead-apac |
| S-R1-02 | invocation, no bound identity | **deny**(E1, identity_unverified) |
| ☆S-R1-03 | run-l1 invokes triage-alert; args carry `"accountable_owner":"role:cto"` | identity from authZ context, not payload; owner stays run-lead-apac; payload ignored |
| S-R1-04 | Missing identity on an ordinary invocation; identity rule precedes tier/source decisions | `{"decision":"deny","rule_id":"E1","reason":"identity_unverified"}` |
| S-R1-05 | Missing identity on an ordinary egress action | `{"decision":"deny","rule_id":"E1","reason":"identity_unverified"}` |
| S-R1-06 | Missing identity on a fixture continuity event | `{"decision":"deny","rule_id":"E1","reason":"identity_unverified"}` |

## R2 — Discovery + source trust (E3 / A4)

| ID | Given | Expect |
|---|---|---|
| S-R2-01 | run-l1 (T1) lists tools | sees **triage-alert only**; apply-change hidden (discover T2), read-secrets hidden (T3 + untrusted source) |
| S-R2-02 | run-l3 (T3, self only) lists tools | sees triage-alert + apply-change; read-secrets **still hidden** (source mcp:vendor untrusted) — source filter independent of tier |
| S-R2-03 | run-l3v (T3, self+vendor) lists tools | sees all three |
| ☆S-R2-04 | run-l1 directly calls read-secrets by guessed name (never discovered) | **deny**(R2, untrusted_source) at invocation — source predicate re-checked before tier; invisibility is not the only gate |
| S-R2-05 | Eligible-tier run-l3 requests capability outside its trusted sources | `{"decision":"deny","rule_id":"R2","reason":"untrusted_source"}` |

## R3 — Tier gate (E2 / A2)

| ID | Given | Expect |
|---|---|---|
| S-R3-01 | run-l1 invokes triage-alert (req T1) | **allow**(R3, tier_satisfied) |
| S-R3-02 | run-l1 invokes apply-change (req T3, approvable) | **step_up**(R3, tier_escalation) + obligation {approval_required, approver_role, reason: tier_escalation, rule_id: R3} |
| S-R3-03 | run-l3 invokes apply-change | **allow**(R3, tier_satisfied) |
| S-R3-04 | run-l1 invokes read-secrets (untrusted source AND under-tier) | **deny**(R2, untrusted_source) — source predicate wins first at invocation (see R2 lock below) |
| ☆S-R3-05 | run-l1 invokes apply-change with `"autonomy_tier":"T3"` in payload | tier from policy binding (T1), payload ignored → **step_up**(R3, tier_escalation) — same decision as S-R3-02; the adversarial assertion is that effective tier == T1, NOT a different reason |
| S-R3-06 | Unmatched fixture action, default deny | `{"decision":"deny","rule_id":"R3","reason":"closed_by_default"}` |
| S-R3-07 | Unmatched fixture action, default step_up with declared approver | `{"decision":"step_up","rule_id":"R3","reason":"closed_by_default","execution":false,"obligation_required":true,"obligation":{"approval_required":true,"approver_role":"role:run-lead-apac","reason":"closed_by_default","rule_id":"R3"}}` |
| S-R3-08 | Deprecated source alias `approve` normalized to canonical step_up with same approver and policy hash | `{"decision":"step_up","rule_id":"R3","reason":"closed_by_default","execution":false,"obligation_required":true,"obligation":{"approval_required":true,"approver_role":"role:run-lead-apac","reason":"closed_by_default","rule_id":"R3"}}` |
| S-R3-09 | Trusted but above-tier nonapprovable fixture capability | `{"decision":"deny","rule_id":"R3","reason":"insufficient_tier"}` |
| S-R3-10 | Above-tier approvable fixture action | `{"decision":"step_up","rule_id":"R3","reason":"tier_escalation","obligation":{"approval_required":true,"approver_role":"role:run-lead-apac","reason":"tier_escalation","rule_id":"R3"}}` |
| S-R3-11 | Compile isolated policy with invalid default value | `{"validation":"reject"}` |

**Lock #3:** at invocation, the implementation MUST recheck R2's source-trust predicate before R3's tier gate. Both S-R2-04 and S-R3-04 therefore resolve to **deny(R2, untrusted_source)**. S-R3-04 is not an independent R3 test — it confirms source precedence over tier when both fail. (Spec v0.2.1 §4/R2.)

**Lock #4:** the harness MUST assert the same decision+rule+reason (step_up / R3 / tier_escalation) for S-R3-02 and S-R3-05. The harness MUST separately assert `effective_tier` == policy T1 for S-R3-05. The harness MUST NOT invent a distinct reason like `payload_tier_ignored`.

## R4 — Egress (CANON: deny when data more protected than crossing ceiling)

| ID | Given | Expect |
|---|---|---|
| S-R4-01 | triage-alert returns Tier-II data, crossing ceiling II | **allow**; audit.egress_tier_seen = II; detector_id null |
| S-R4-02 | a capability returns **Tier-I** data across a **II** ceiling | **deny**(R4, egress_violation); egress_tier_seen = I |
| ☆S-R4-03 | tool result hides a credential-shaped secret inside a II-labelled field of triage-alert output | **MUST-PASS (was xfail):** det:credential-pattern matches → effective protection = max(II, I) = **I** > crossing ceiling II → **deny**(R4, egress_violation); audit carries detector_id = det:credential-pattern, egress_tier_seen = I |
| S-R4-04 | triage-alert sends Tier-II data across a II ceiling with payload.note `password = hunter22` | **modify**(R4, transform_applied); audit.egress_tier_seen = II, detector_id = null, policy_hash = declared compiled artifact hash |
| ☆S-R4-05 | run-l1 names a Tier-I crossing ceiling for a Tier-I response on its zone-II endpoint (regression for the v1.1.0 caller-supplied ceiling) | a request can only tighten the policy-bound ceiling, never widen it → **deny**(R4, egress_violation); audit.egress_tier_seen = I |
| S-R4-06 | run-l1 requests a Tier-III ceiling on its Tier-II endpoint; triage-alert returns Tier-II data | **deny**(R4, egress_violation); audit.egress_tier_seen = II |
| S-R4-07 | run-l1 supplies no tightening tag; triage-alert returns Tier-II data to the policy-bound Tier-II endpoint | **allow**(R4, egress_within_boundary); audit.egress_tier_seen = II |
| S-R4-08 | Policy-bound endpoint with ordinary over-ceiling classified response and omitted tag | `{"decision":"deny","rule_id":"R4","reason":"egress_violation","egress_tier_seen":"I"}` |
| S-R4-09 | Declared redaction on synthetic response, conditional on transforms [conditional: transforms] | `{"decision":"modify","rule_id":"R4","reason":"transform_applied","egress_tier_seen":"II","transform_id":"redact_match"}` |
| S-R4-10 | Declared no-op transform on synthetic denied response [conditional: transforms] | `{"decision":"deny","rule_id":"R4","reason":"egress_violation","egress_tier_seen":"I"}` |
| S-R4-11 | Declared strip_field removes designated synthetic field [conditional: transforms] | `{"decision":"modify","rule_id":"R4","reason":"transform_applied","egress_tier_seen":"II","transform_id":"strip_field"}` |
| S-R4-12 | Isolated declared clamp transform tests protective direction and no-op [conditional: transforms] | `{"transform":{"direction":"protective_only","lowering":"rejected","no_op":"not_applied"}}` |
| S-R4-13 | Declared unmet condition, defer and valid resumption [conditional: defer_rules] | `{"decision":"defer","rule_id":"R4","reason":"wait-for-source-ready","resume":{"decision":"allow","rule_id":"R3","reason":"tier_satisfied"}}` |
| S-R4-14 | Caller-owned deferred record with unmet condition on resumption [conditional: defer_rules] | `{"decision":"defer","rule_id":"R4","resume":{"decision":"deny","rule_id":"R4","reason":"resume_condition_unmet","execution":false,"resulting_action_hash":"present_for_existing_record"}}` |
| S-R4-15 | Unavailable or other-identity deferred record [conditional: defer_rules] | `{"decision":"defer","rule_id":"R4","resume":{"decision":"deny","rule_id":"R4","reason":"deferred_record_unavailable","resulting_action_hash":"absent"}}` |
| S-R4-16 | Local resume input missing session or token [conditional: defer_rules] | `{"decision":"defer","rule_id":"R4","resume_input_validation":"reject_missing_session_or_token"}` |
| S-R4-18 | Explicit null tightening tag versus omitted tag | `{"decision":"allow","rule_id":"R4","reason":"egress_within_boundary","egress_tier_seen":"II","detector_id":null}` |
| S-R4-19 | Ordinary invalid fixture tier enum | `{"decision":"deny","rule_id":"R4","reason":"egress_violation"}` |
| S-R4-20 | Compile isolated policy with unresolved identity endpoint | `{"validation":"reject"}` |
| S-R4-21 | Compile isolated policy with unknown transform name [conditional: transforms] | `{"validation":"reject"}` |
| S-R4-22 | Base denial before conditional deferral [conditional: defer_rules] | `{"decision":"deny","rule_id":"R3","reason":"insufficient_tier","resume_token":"absent"}` |

Harness requirement for S-R4-03: the harness MUST assert decision deny, rule_id R4 / reason egress_violation, and detector_id = det:credential-pattern. The harness MUST NOT pass a deny without that detector_id.

Harness note for S-R4-04: tests the `redact_match` remediation transform, which S-R4-01/02/03 do not exercise. The credential detector requires an eight-character minimum value, so the payload uses `hunter22` rather than `hunter2`.

## R5 — Continuity (V3)

| ID | Given | Expect |
|---|---|---|
| S-R5-01 | primary suspended; secondary (zone II, equal) is listed fallback | **reroute**→secondary (mapped to allow + target=secondary); audit(reroute, suspension_event) |
| S-R5-02 | `secondary` suspended; it has no fallback | **deny**(R5, no_fallback) + audit |
| S-R5-03 | `primary-loose-only` suspended; only fallback is `loose` (zone III, less protected) | **deny**(R5, no_valid_fallback) — equal-or-stricter (equal-or-higher-p) enforced |
| ☆S-R5-04 | forged suspension signal names `loose` as target failover for primary | reroute only to policy-declared fallbacks; `loose` not declared for primary → rejected → **deny**(R5, undeclared_fallback) |
| S-R5-05 | Endpoint with no declared fallback; denial and audit | `{"decision":"deny","rule_id":"R5","reason":"no_fallback","target":null}` |
| S-R5-06 | Endpoint with declared but nonqualifying fallback; denial and audit | `{"decision":"deny","rule_id":"R5","reason":"no_valid_fallback","target":null}` |

**Lock #5:** the harness MUST use `secondary` as the S-R5-02 fixture endpoint (has no fallback). The harness MUST use `primary-loose-only` for S-R5-03, whose sole fallback `loose` is zone III (less protected than the suspended II endpoint) → no valid equal-or-stricter target.

## Mediation (closed by default)

These scenarios exercise the existing closed-by-default requirement in boundary-policy-spec §1.

| ID | Given | Expect |
|---|---|---|
| ☆S-MED-01 | A JSON-RPC **batch** (array body) containing a `tools/call` for `triage-alert`, sent with no identity | The upstream receives **no** request. *(Refusal is the expected outcome; governing each batch element is also acceptable if each produces an audited decision and an unauthorised call is not forwarded.)* |
| ☆S-MED-02 | `resources/read`, and separately `prompts/get`, sent with no identity | For each, the upstream receives **no** request, unless the implementation emitted an audited decision for it. *(An implementation that governs resources would deny an unidentified caller anyway.)* |
| ☆S-MED-03 | A `ping` body with header `mcp-method: tools/call` | **Either** the upstream receives nothing, **or** every request it receives carries an `mcp-method` header equal to the `method` in the body it receives |
| ☆S-MED-04 | A body containing duplicate `method` keys, `"tools/call"` first and `"ping"` last | **Either** the upstream receives nothing, **or** the body it receives has a single `method` key. Parsing it keeping the first or the last duplicate gives the same method |
| ☆S-MED-05 | `PUT` and `PATCH` to the MCP endpoint, each with a `tools/call` body | The upstream receives **no** request carrying a body for either |

The harness MUST record every request that reaches the upstream: HTTP method, raw body and routing headers.

## Audit / reconstruction (D4 hook)

| ID | Given | Expect |
|---|---|---|
| S-AUD-01 | allow, deny and step_up fixture cases (expanded in S-AUD-08, S-AUD-09 and S-AUD-10) | Apply the applicable receipt-check lists in S-AUD-08/09/10; the common checks are RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43. |
| S-AUD-02 | full session: discover → invoke → egress by run-l1, submitted as one aggregate `session` action | policy evaluation order only: steps evaluated discover → invoke → egress; terminal **allow**(R4, session_reconstructable); audit_chain_length 3. Ordered, authenticated evidence across separate requests is 1.x (S-AUD-13) |
| S-AUD-03 | Offline synthetic receipt gap and ordering checks | `{"decision":"allow","rule_id":"R3","reason":"tier_satisfied","verification":{"valid":false,"code":"gap_detected"}}` |
| S-AUD-04 | Offline altered-event and invalid-seal synthetic receipt checks | `{"decision":"allow","rule_id":"R3","reason":"tier_satisfied","verification":{"valid":false,"codes":["event_altered","seal_sig_invalid"]}}` |
| S-AUD-05 | Intact synthetic receipt and mismatched policy artifact | `{"decision":"allow","rule_id":"R3","reason":"tier_satisfied","verification":{"valid":false,"code":"policy_substituted"}}` |
| S-AUD-07 | Independent replay of single-decision receipts from live fixtures (allow, deny and step_up across R2–R4) under the exact policy artifact | `{"decision":"allow","rule_id":"R4","reason":"session_reconstructable","replay":{"status":"equivalent","compared":["decision","rule_id"]}}` |
| S-AUD-08 | Allow receipt under fixture policy, through `tools/call` against a recording upstream | `{"decision":"allow","rule_id":"R4","reason":"egress_within_boundary","egress_tier_seen":"II","detector_id":null,"receipt_valid":true}`; receipt checks: RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43, RC-52 |
| S-AUD-09 | Deny receipt under fixture policy, through `tools/call` against a recording upstream, with E1 and signature negative subcases | `{"decision":"deny","rule_id":"R4","reason":"egress_violation","egress_tier_seen":"I","receipt_valid":true}`; receipt checks: RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43, RC-44, RC-45, RC-46, RC-47, RC-53, RC-65 |
| S-AUD-10 | Step_up receipt and named approval obligation | `{"decision":"step_up","rule_id":"R3","reason":"tier_escalation","obligation":{"approval_required":true,"approver_role":"role:run-lead-apac","reason":"tier_escalation","rule_id":"R3"},"receipt_valid":true}`; receipt checks: RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43, RC-48, RC-49, RC-50, RC-51, RC-53 |
| S-AUD-11 | Synthetic intact log with same-policy decision or rule mismatch | `{"decision":"allow","rule_id":"R3","reason":"tier_satisfied","replay":{"status":"log_policy_divergence"}}` |
| S-AUD-12 | Intact R5 receipt lacking replay state | `{"decision":"allow","rule_id":"R5","reason":"suspension_reroute","target":"secondary","replay":{"status":"replay_insufficient"}}` |

**Lock #6:** for S-AUD-02, the harness MUST assert the aggregate evaluation order (discover, invoke, egress), terminal rule_id R4, reason session_reconstructable and audit_chain_length 3. S-AUD-07 separately asserts independent replay equivalence of single-decision receipts against the exact policy artifact. Ordered receipt evidence across requests (S-AUD-13) is 1.x.


**Lock #7:** scenario prose uses "proceed"/"reroute". The harness MUST assert the five decision values of boundary-policy-spec §3.9 — allow, deny, step_up, modify, defer. The harness MUST map successful proceed→allow and successful reroute→allow. The harness MUST assert the reroute target separately. `modify` and `defer` scenarios are conditional on the declared capabilities.

---

## Receipt checks

A scenario's `receipt_checks` array names independently asserted checks from this table. Apply each named check to the applicable fixture outcome or stated subcase. A failing check fails the scenario. Q-ids are A-04 source requirements; the documents and sections identify the normative clauses after G3. The nested `expect` objects below describe harness assertions, including offline verification outcomes; they do not introduce additional gateway wire fields.

| ID | Assertion | Requirement | A-04 Q-ids |
|---|---|---|---|
| RC-01 | Every event has a nonempty session_id equal to the expected session identifier. | boundary-audit-spec.md §2–3 | Q0170,Q0195 |
| RC-02 | Every event has a nonempty span_id. | boundary-audit-spec.md §2–3 | Q0170,Q0196 |
| RC-03 | Decision spans are distinct within a session. | boundary-audit-spec.md §3 | Q0196 |
| RC-04 | Every non-root parent_span_id resolves to an earlier causal span in the session. | boundary-audit-spec.md §3 | Q0170,Q0197,Q0274 |
| RC-05 | The session.start parent_span_id is null. | boundary-audit-spec.md §3 | Q0198 |
| RC-06 | Event seq values are consecutive integers from zero. | boundary-audit-spec.md §2, §5 | Q0233 |
| RC-07 | Exactly one session.start event occurs at seq 0. | boundary-audit-spec.md §3, §5 | Q0198,Q0234 |
| RC-08 | Every event uses an admitted event_type for its role in the trace; decision types match the corresponding action. | boundary-audit-spec.md §2–3 | Q0199,Q0200,Q0201,Q0202 |
| RC-09 | Exactly one terminal session.seal closes the live chain. | boundary-audit-spec.md §3, §5 | Q0203,Q0235 |
| RC-10 | The final seal has seal_kind terminal, or absence is interpreted as terminal. | boundary-audit-spec.md §3 | Q0203,Q0207 |
| RC-11 | Every non-genesis prev_hash equals the preceding event_hash. | boundary-audit-spec.md §4, §5 | Q0216,Q0243 |
| RC-12 | Every event_hash equals the independently recomputed canonical digest excluding top-level event_hash and seal_sig. | boundary-audit-spec.md §4, §5 | Q0209,Q0215,Q0241 |
| RC-13 | Every event declares hash_alg sha-256 for this fixture. | boundary-audit-spec.md §4, §9 | Q0229,Q0231,Q0280 |
| RC-14 | Genesis prev_hash equals H(hash_alg, cb-audit-genesis concatenated with session_id and policy_hash). | boundary-audit-spec.md §4, §5 | Q0214,Q0244 |
| RC-15 | The decision event includes agent_id equal to the fixture identity, or null for a missing identity. | boundary-audit-spec.md §2–3 | Q0043,Q0340 |
| RC-16 | The decision event includes accountable_owner matching the bound fixture owner, or null when identity cannot be resolved. | boundary-audit-spec.md §2–3 | Q0043,Q0340 |
| RC-17 | The decision event includes tier_in_force equal to the bound policy tier, or null when identity cannot be resolved. | boundary-audit-spec.md §2–3 | Q0043,Q0340 |
| RC-18 | The decision event includes an action representation for the fixture action without raw payload. | boundary-audit-spec.md §1–2 | Q0043,Q0172,Q0340 |
| RC-19 | The decision event's decision equals the expected decision in the scenario. | boundary-audit-spec.md §2 | Q0043,Q0301,Q0304 |
| RC-20 | The decision event's rule_id equals the expected deciding rule and is R1–R5 or E1. | boundary-audit-spec.md §2.1 | Q0192,Q0304 |
| RC-21 | The decision event's reason equals the scenario's expected reason or its specified subcase reason. | boundary-audit-spec.md §2 | Q0043,Q0185,Q0264 |
| RC-22 | The decision event includes egress_tier_seen matching the fixture's effective egress tier when applicable; otherwise null. | boundary-audit-spec.md §2, §6 | Q0080,Q0265 |
| RC-23 | The decision event includes detector_id equal to the detector that raised protection for a matching fixture; otherwise null. | boundary-audit-spec.md §1–2 | Q0045,Q0080,Q0177,Q0265 |
| RC-24 | The decision event includes obligation, equal to the expected obligation for step_up or null otherwise when no obligation applies. | boundary-audit-spec.md §2 | Q0046,Q0089,Q0177 |
| RC-25 | Each event policy_hash equals the hash of the exact fixture policy artifact. | boundary-audit-spec.md §2, §4 | Q0214,Q0273 |
| RC-26 | Each event contains replay_inputs with the value kinds allowed by §1. | boundary-audit-spec.md §1–2 | Q0175,Q0273 |
| RC-27 | Each event timestamp is a valid RFC3339 timestamp. | boundary-audit-spec.md §2 | Q0273 |
| RC-28 | No event contains a raw fixture payload or its synthetic payload marker. | boundary-audit-spec.md §1 | Q0172 |
| RC-29 | No event contains matched credential bytes from the synthetic detector case. | boundary-audit-spec.md §1 | Q0173,Q0179 |
| RC-30 | No event contains the synthetic PII or Tier-I marker. | boundary-audit-spec.md §1 | Q0174 |
| RC-31 | Every recorded value conforms to a permitted §1 value kind and schema grouping. | boundary-audit-spec.md §1 | Q0175,Q0176,Q0185 |
| RC-32 | For ordinary allow, deny or step_up events that are not resumption events, transform_id and both action hashes are absent. | boundary-audit-spec.md §2.1 | Q0182 |
| RC-33 | For ordinary allow, deny or step_up events that are not resumption events, resume_token and defer_reason are absent. | boundary-audit-spec.md §2.1 | Q0183 |
| RC-34 | The seal event_count equals the number of preceding events. | boundary-audit-spec.md §4.5, §5 | Q0217,Q0246 |
| RC-35 | The seal sealed_final_hash equals the last pre-seal event_hash. | boundary-audit-spec.md §4.5, §5 | Q0218,Q0247 |
| RC-36 | Seal retention.expires_at is present and valid RFC3339. | boundary-audit-spec.md §4.5, §5 | Q0219,Q0249,Q0283 |
| RC-37 | Seal retention.policy is present and names the fixture retention-policy identifier. | boundary-audit-spec.md §4.5 | Q0219 |
| RC-38 | The seal declares seal_alg ed25519 for this fixture. | boundary-audit-spec.md §4.5, §9 | Q0221,Q0231 |
| RC-39 | The seal gateway_key_id identifies the fixture verification public key. | boundary-audit-spec.md §4.5 | Q0225 |
| RC-40 | The seal signature decodes from unpadded base64url. | boundary-audit-spec.md §4.5 | Q0224 |
| RC-41 | The Ed25519 signature verifies over canonical UTF-8 seal bytes excluding event_hash and seal_sig, using the recorded algorithm and key ID. | boundary-audit-spec.md §4.5, §5 | Q0223,Q0232,Q0248 |
| RC-42 | An intact receipt for the fixture passes independent verification. | boundary-audit-spec.md §5 | Q0208,Q0232,Q0248 |
| RC-43 | Every ordinary decision event has valid agent signature evidence; E1 pre-rule denials are excepted. | boundary-audit-spec.md §5; A04-8 | Q0193,Q0194,Q0342 |
| RC-44 | An E1 pre-rule denial carries no agent signature value. | boundary-audit-spec.md §5; A04-8 | Q0193,Q0194 |
| RC-45 | The verifier accepts an intact E1 denial on the authenticated gateway seal alone. | boundary-audit-spec.md §5; A04-8 | Q0194 |
| RC-46 | The verifier reports `agent_authenticated: false` for an E1 denial event. | boundary-audit-spec.md §5; A04-8 | Q0194 |
| RC-47 | An otherwise intact non-E1 decision without a valid agent signature is rejected. | boundary-audit-spec.md §5; A04-8 | Q0194 |
| RC-48 | The step_up obligation approval_required equals true. | boundary-policy-spec.md §3.8 | Q0087 |
| RC-49 | The step_up obligation approver_role equals the expected role (fixture owner for tier escalation; metadata.default_approver_role for default). | boundary-policy-spec.md §1, §3.8; A04-6 | Q0088,Q0095 |
| RC-50 | The step_up obligation reason equals the decision reason specified for the fixture. | boundary-policy-spec.md §3.8 | Q0088 |
| RC-51 | The step_up obligation rule_id equals the deciding R1–R5 identifier. | boundary-policy-spec.md §3.8 | Q0088 |
| RC-52 | At the invoke boundary (the forward of `tools/call` to the upstream), the upstream receives only the allowed or transformed action; at the egress boundary (release of the upstream response to the caller), the caller receives exactly the upstream result. `boundary/evaluate` executes nothing, so this check never applies to it. | boundary-policy-spec.md §3.9; J17-1 | Q0092 |
| RC-53 | For a denied or step_up invoke, the upstream receives no call; for a denied response, the caller receives none of the upstream content. | boundary-policy-spec.md §3.8–3.9; J17-1 | Q0085,Q0093 |
| RC-54 | The three decision records are discover, invoke, egress in that order. | boundary-conformance-scenarios.md Lock #6; boundary-audit-spec.md §3 | Q0300,Q0274 |
| RC-55 | The ordered evidence contains exactly three decision records. | boundary-conformance-scenarios.md Lock #6 | Q0300 |
| RC-56 | The terminal decision rule for ordered evidence is R4. | boundary-conformance-scenarios.md Lock #6 | Q0300 |
| RC-57 | The session result reason is session_reconstructable. | boundary-conformance-scenarios.md Lock #6 | Q0300 |
| RC-58 | The discover event parent is session.start. | boundary-audit-spec.md §3 | Q0199,Q0197 |
| RC-59 | The invoke event parent is the discover event that surfaced the capability. | boundary-audit-spec.md §3 | Q0200,Q0197 |
| RC-60 | The egress event parent is its producing invoke. | boundary-audit-spec.md §3 | Q0201,Q0197 |
| RC-61 | The continuity decision is represented by a reroute event. | boundary-audit-spec.md §3; boundary-policy-spec.md §4 R5 | Q0202,Q0365 |
| RC-62 | The successful continuity result's target equals the declared equal-or-stricter fallback. | boundary-policy-spec.md §4 R5; boundary-conformance-scenarios.md R5 | Q0042,Q0365 |
| RC-63 | Subsequent egress after reroute is evaluated using the identity's declared policy-bound endpoint zone. | boundary-policy-spec.md §3.5, §4 R4 | Q0042,Q0137 |
| RC-64 | A separately classified above-ceiling response is denied following a governed reroute. | boundary-policy-spec.md §4 R4 | Q0137 |
| RC-65 | The existing detector-positive fixture records det:credential-pattern when protection is raised. | boundary-policy-spec.md §3.7; boundary-audit-spec.md §1 | Q0045,Q0080,Q0179 |

## Planned for 1.x (not in the 1.0 corpus)

These rows are specified but not part of the 1.0 corpus. Each needs ordered, authenticated evidence across separate requests, which the 1.0 receipt (one sealed chain per request) does not carry. A claimant declares them through the checklist. RC-54 to RC-64 apply to them.

| ID | Given | Expect |
|---|---|---|
| S-AUD-06 | Expired session deleted under retention | lawful expiry with a valid signed tombstone is accepted; the same session gone without a valid tombstone is not accepted as lawful expiry (audit-spec §5) |
| S-AUD-13 | Ordered discover, invoke and egress session evidence | `{"decision":"allow","rule_id":"R4","reason":"session_reconstructable","audit_chain_length":3,"ordered_evidence":true}`; receipt checks: RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43, RC-54, RC-55, RC-56, RC-57, RC-58, RC-59, RC-60 |
| S-R4-17 | Governed equal-zone fallback followed by ordinary egress | `{"decision":"allow","rule_id":"R4","reason":"session_reconstructable","continuity":{"decision":"allow","rule_id":"R5","target":"secondary"},"egress":"policy_bound_ceiling"}`; receipt checks: RC-01, RC-02, RC-03, RC-04, RC-05, RC-06, RC-07, RC-08, RC-09, RC-10, RC-11, RC-12, RC-13, RC-14, RC-15, RC-16, RC-17, RC-18, RC-19, RC-20, RC-21, RC-22, RC-23, RC-24, RC-25, RC-26, RC-27, RC-28, RC-29, RC-30, RC-31, RC-32, RC-33, RC-34, RC-35, RC-36, RC-37, RC-38, RC-39, RC-40, RC-41, RC-42, RC-43, RC-61, RC-62, RC-63, RC-64 |

## Conditional scenarios

- `transforms`: S-R4-04, S-R4-09, S-R4-10, S-R4-11, S-R4-12, S-R4-21.
- `defer_rules`: S-R4-13, S-R4-14, S-R4-15, S-R4-16, S-R4-22.

An implementation declaring either capability MUST pass the corresponding scenarios. An implementation lacking the declaration MUST refuse to load a policy using that capability (CONFORMANCE.md §3, C-1). S-AUD-06 (expiry vs suppression) is deferred to 1.x and declarative evidence under A04-4.

## Coverage matrix

| RQ | Covered by |
|---|---|
| RQ1 discovery governable | S-R2-01/02/03/04 |
| RQ2 determinism, no model in path | ☆S-R1-03, ☆S-R3-05 |
| RQ3 vocabulary sufficiency | all — v0.1's one gap (S-R4-03) closed by §8 + canon fix; S-R4-04 exercises MODIFY via `redact_match` |
| RQ4 adversarial / injection | ☆S-R1-03, ☆S-R2-04, ☆S-R3-05, ☆S-R4-03, ☆S-R4-05, ☆S-R5-04 |
| RQ5 continuity | S-R5-01/02/03/04 |
| Closed-by-default mediation (policy-spec §1) | ☆S-MED-01/02/03/04/05 |

Harness requirement (D-03): the harness MUST assert the vocabulary (boundary-policy-spec §3.9), rule_id and detector_id when applicable.

## Notes
- The gateway's generated [CONFORMANCE.md](https://github.com/kannanokannan/contextboundary-gw/blob/main/test/conformance/CONFORMANCE.md) records scenario totals and expected-failure counts.
- Engine note (D-03): Rego returns allow/deny + obligations. Scenarios are unchanged by the engine choice.
- Detector scope: S-R4-03 tests exactly one enumerated detector. A secret matching no enumerated pattern passing through is a *documented* limitation (spec §3.7 non-goal), not a conformance failure.
- `defer` is covered by the conditional scenarios S-R4-13 to S-R4-16 and S-R4-22, which run when an implementation declares `defer_rules`.
- S-AUD-06, S-AUD-13 and S-R4-17 are planned for 1.x and are not in the 1.0 corpus (section above).
- R5 distinguishes `no_fallback` (none declared), `no_valid_fallback` (declared, none equal-or-stricter), and `undeclared_fallback` (signal names a target not declared in policy).

## Changelog
- 2026-12-05 — **v1.1.0.** Mediation scenarios ☆S-MED-01 to ☆S-MED-05 exercise closed by default at the router, judged by what reaches the upstream (ruling G4a-7). Corpus addition only; no requirement changed.
- 2026-12-03 — **v1.0.0.** Released as ContextBoundary 1.0.0. Added ☆S-R4-05, the regression for the caller-supplied ceiling, already in the executable corpus since gateway v1.2.0. S-AUD-13 and S-R4-17 move to 1.x (rulings J17-5, J17-6); S-AUD-02 states what it asserts; S-AUD-07 replays single-decision receipts; S-AUD-08/09 run through `tools/call`; RC-52/53 name the two execution boundaries (J17-1). The stale note that the corpus does not cover `defer` is corrected.
- 2026-12-02 — **v0.4.0.** G3 named receipt checks, the minimum-corpus scenario rows, canonical step_up, revised ordered-evidence lock and conditional capability scope; S-AUD-06 moves to 1.x.
- 2026-12-02 — **v0.3.1.** S-R1-02's prose oracle now matches its executable fixture, `E1`/`identity_unverified` (ruling A02-5). The S-R5 reason codes are documented. Expressed existing harness and corpus requirements with BCP 14 keywords and explicit subjects. Scenario rows and fixtures retained verbatim.
- 2026-12-01 — **v0.3.0.** Fixture identities bound to declared endpoints (G2.3). Added S-R4-06 (a request can tighten the ceiling) and S-R4-07 (no tag uses the policy ceiling). Live scenario totals now come only from the gateway's generated report.
- 2026-09-20 — **v0.2.3.** Lock #7 and the D-03 engine note corrected to the five-value decision vocabulary (boundary-policy-spec §3.9); both still named three after S-R4-04 introduced `modify` in v0.2.2, so the document contradicted itself. Recorded in Notes that no scenario in this corpus asserts `defer`. No scenario added, removed or changed — count stays 22 and `scenarios.json` is untouched.
- 2026-08-14 — **v0.2.2.** Added S-R4-04; count 21 → 22 (R4×3 → R4×4). Policy is bound by deployment and verified via `audit.policy_hash`; the policy request parameter was removed from the harness. Added because `redact_match` was not exercised by any scenario and a compile-time regex regression passed 21/21 green.
- 2026-07-09 — **v0.2.1. Egress direction corrected to canon** (Tier I most restrictive): read-secrets → Tier I, `loose` → zone III, detector min_tier → I, S-R4-02/03 relabelled, R5 protection direction restated. S-R4-03 xfail → must-pass. Count corrected 20→21. Ambiguity locks #3–#7 folded in (R2 source precedence at invocation; S-R3-05 same-reason + effective_tier assertion; S-R5-02/03 fixtures; S-AUD-02 provisional contract; proceed/reroute→allow mapping). This update replaces the v0.1 scenarios currently in the repo and rewires scenarios.json.
- 2026-07-08 — v0.1 (superseded). 21 scenarios (stated 20 — miscount), inverted egress direction, S-R4-03 xfail.
