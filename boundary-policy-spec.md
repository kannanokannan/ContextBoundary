# Boundary Policy Schema (D1)

**ContextBoundary — machine-checkable policy vocabulary.**
Version: 1.0.0 (2026-12-03) · Status: **released as ContextBoundary 1.0.0** 2026-12-03; §8 ratified 07-08; egress-tier direction corrected to canon 07-09; decision vocabulary §3.9 added 09-20; detectors defined (§3.7) 12-01; R4 ceiling bound to the identity's endpoint (G2.3) 12-01; BCP 14 keywords throughout (G2.8) 12-02; **canonical `step_up`, R5 codes (G3) 12-02** · License: Apache 2.0

Supersedes v0.5.0. G3 aligns the canonical decision vocabulary, default handling and R5 denial codes with the ratified A-04 rulings.

This is the compilable form of the framework: it expresses agent-authority (A1–A4), enforcement (E1–E3), vendor-continuity (V1–V3), and egress tiers as one declarative document a gateway can evaluate. It defines meaning and shape only — not the engine. Engine (D-03): OPA/Rego; the schema stays engine-neutral and a compiler emits Rego from boundary-policy.yaml.

---

## 0. CANON ALIGNMENT — egress tier direction (read first)

Per the locked framework (context-stack GLOSSARY, restated in ContextBoundary CLAUDE.md/FRAMEWORK.md/README.md):

| Tier | Rule | Protection |
|---|---|---|
| **I** | The implementation MUST NOT permit Tier-I data to leave the system by default (sovereign data, PII, secrets) | **most** restrictive |
| **II** | The implementation MAY permit Tier-II data to cross only if anonymised or aggregated, with consent or contractual basis (derived insights) | mid |
| **III** | The implementation MUST require explicit per-call escalation (public / sanctioned lookups) | **least** restrictive |

**Lower number = higher protection. The compiler MUST NOT invert this order.** v0.1/v0.2 had this backwards (I=freely-crossable). Corrected throughout v0.2.1.

To remove all direction ambiguity in compilation, the compiler MUST define the **protection ordinal** p as p(I)=3, p(II)=2, p(III)=1 (higher p = more protected). The implementation MUST express all egress comparisons in p.

---

## 1. Design constraints

- Deterministic: the implementation MUST return the same decision for the same policy and request. The implementation MUST NOT use a model in the decision path.
- Deploy-time compilable: the compiler MUST compile policy to lookup structures at deploy time. The implementation MUST NOT interpret the policy per request (edge CPU-ms limit).
- Closed by default: the implementation MUST NOT allow anything not permitted (Least Agency, A3). For an unmatched action, `default_decision: deny` returns `deny`; `default_decision: step_up` returns `step_up`, rule R3, reason `closed_by_default`, with an approval obligation whose `approver_role` is `metadata.default_approver_role`. For `step_up`, the implementation MUST hold the unmatched action for approval without executing it (§3.8).
- Explainable: the implementation MUST name the deciding rule in every decision (feeds audit, D4).
- Fail-safe classification: a content detector MAY raise protection toward Tier I. A content detector MUST NOT lower protection. The implementation MUST escalate uncertainty (§3.7).

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, worked examples (§5, §6), notes and the changelog are informative.

## 2. Top-level shape

```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata:
  name: <string>
  description: <string>
  default_decision: deny        # deny | step_up  (never "allow"; A3 least agency)
  default_approver_role: <role id> # required when default_decision is step_up

tiers:             # autonomy tiers, ordered least->most (A2)
egress_tiers:      # data sensitivity zones, CANON: I most protected .. III least (§0)
egress_detectors:  # escalate-only content detectors (§3.7)
identities:        # agents + their grants (A1, A2, A4)
capabilities:      # tools/MCP surfaces + their requirements (E2, E3, egress)
endpoints:         # upstream model/compute endpoints for continuity (V1-V3)
audit:             # what each crossing must emit (D4)
```

The policy author MUST set `default_decision` to `deny` or `step_up`. It MUST NOT be `allow`. When the default is `step_up`, the policy author MUST set `metadata.default_approver_role`; the validator MUST reject the policy otherwise.

The compiler MUST accept `approve` in source as a deprecated alias for `step_up` through policy-spec v1.x, normalize it to `step_up` in the compiled artifact before hashing, and retire the alias at policy-spec 2.0. The compiled policy hash MUST be identical for otherwise identical policies using the alias or canonical value.

## 3. Blocks

### 3.1 tiers (A2, A3)
The policy author MUST order tiers by index as authority levels. The implementation MUST compare discovery and invocation against these ordinals.
```yaml
tiers:
  - id: T0            # narrate-only: no tool action
  - id: T1            # bounded read/act on trusted, low-egress tools
  - id: T2            # act on tier-II data, still within approved set
  - id: T3            # bounded autonomous within an approved envelope
```
The implementation MUST treat a grant of Tn as including Tn and below. The implementation MUST require an explicit grant for escalation.
Q1 ratified: the implementation MUST use a single global ordinal ladder (T0<T1<T2<T3). `domain` is **reserved for v1**. The validator MUST reject `domain` under contextboundary/v0.
NB: autonomy tiers (T-series) and egress tiers (roman) are independent axes with opposite intuitions — T higher = more authority; egress lower number = more protection. The policy author MUST keep them lexically distinct (T0..T3 vs I/II/III) to avoid the collision that caused the v0.2 error.

### 3.2 egress_tiers (CANON direction — §0)
```yaml
egress_tiers:
  - id: I             # never leaves the system            (protection p=3, MOST restrictive)
  - id: II            # anonymised or aggregated, consent or contract (p=2)
  - id: III           # explicit per-call escalation        (p=1, LEAST restrictive)
```
The policy author MUST set a capability's `egress_tier` to the **sensitivity of the data it can surface** (a tool that can surface secrets/PII is Tier I). The crossing's **ceiling** is the most-protected tier permitted to cross. The implementation MUST derive it from the calling identity's policy-bound endpoint `zone` (§3.3, §3.5). A Tier-II ceiling permits Tier II and Tier III before any action-level tightening under R4.

### 3.3 identities (A1 accountable owner, A2 tier, A4 supply)
```yaml
identities:
  - id: agent:example-runbot
    accountable_owner: role:run-lead        # A1 — REQUIRED; policy invalid without it
    autonomy_tier: T1                        # A2
    trusted_sources: [mcp:self, mcp:vendor-x]# A4 — sources this agent may consume (exact IDs)
    endpoint: endpoint:primary               # REQUIRED — declared receiving endpoint (§3.5)
```
Validation:
- The validator MUST reject an identity without `accountable_owner` (E1 has nothing to bind).
- The compiler MUST reject an identity whose `endpoint` is missing, is empty, or names no declared endpoint.
- Q2 ratified: the policy author MUST use exact source IDs in `trusted_sources`. The policy author MUST NOT use wildcards or patterns. Silent trust expansion is the failure A4 exists to prevent.
- The validator MUST accept empty `trusted_sources` and issue a warning. The implementation MUST return no discoverable capabilities for an identity with empty `trusted_sources`. This configuration is legal but almost certainly a mistake.

### 3.4 capabilities (E2 tier gate, E3 source filter, egress sensitivity)
```yaml
capabilities:
  - id: tool:close-ticket
    source: mcp:self                         # A4 — which supply it comes from
    required_tier: T1                        # E2 — min autonomy tier to invoke
    discover_min_tier: T1                    # E3 — min autonomy tier to even see it
    egress_tier: II                          # sensitivity FLOOR of data it surfaces (§0, §3.7)
    requires_approval: false
```
Discovery (E3): the implementation MUST return a capability at `server/discover`/`tools/list` only if agent.tier ≥ discover_min_tier AND capability.source ∈ agent.trusted_sources (exact match). Other capabilities are invisible at discovery.

### 3.5 endpoints (V1 class, V2 fallback, V3 suspension)
```yaml
endpoints:
  - id: endpoint:primary
    continuity_class: export-exposed         # V1 — withdrawable by 3rd party
    zone: II
    fallbacks: [endpoint:secondary]          # V2 — must be pre-classified
  - id: endpoint:secondary
    continuity_class: domestic
    zone: II
    fallbacks: []
```
The policy author MUST pre-classify fallback endpoints. Reroute rule (V3): on suspension, the implementation MUST route only to a fallback whose `zone` is equal-or-stricter (equal-or-higher protection, p). If none qualifies, the implementation MUST deny the action. The implementation MUST audit the decision.
(Endpoint `zone` uses the same egress-tier protection direction as §0: a stricter zone = more protected = lower number.)

The implementation MUST use the identity's declared endpoint `zone` as the policy ceiling for tool responses returned to that identity. The implementation MUST use this binding after a reroute as well. Equal-or-stricter fallbacks can accept at least what the declared endpoint can, so the original ceiling remains safe without tracking reroutes.

### 3.6 audit (D4)
```yaml
audit:
  emit:
    - agent_id
    - accountable_owner
    - tier_in_force
    - action
    - decision            # allow | deny | step_up | modify | defer  (§3.9)
    - rule_id             # which rule decided
    - egress_tier_seen    # effective sensitivity after detectors (§3.7)
    - detector_id         # present when a detector escalated (null otherwise)
    - obligation          # present on step_up decisions (§3.8)
    - timestamp
  sink: <deploy-time binding>
```

The implementation MUST emit the listed audit fields for a crossing. The implementation MUST record the effective sensitivity after detectors in `egress_tier_seen`. The implementation MUST record `detector_id` when a detector raises protection, using null otherwise. The implementation MUST include the obligation on a step_up decision. The policy author MUST bind the audit sink at deployment.

### 3.7 egress_detectors (Q4 ratified: hybrid; CANON direction)

The implementation MUST use the declared capability `egress_tier` as the protection floor (least protection assumed). Detectors are an enumerated set of content checks, and the set SHOULD stay small (see the evaluation bound below). A detector MUST NOT lower protection or move the effective tier toward III. The implementation MUST escalate an uncertain match. Least agency applied to classification.

```yaml
egress_detectors:
  - id: det:credential-pattern
    description: key/credential shapes (private-key headers, token prefixes, secret-like assignments)
    match: credential-patterns
    min_tier: I
```

The `det:pii-shape` detector is planned and is not defined in this version.

**Detector records and pattern sets.** The policy author MUST supply detector `id` (identifier), `description` (human-readable text), `match` (a pattern-set name), and `min_tier` (I, II or III). At deployment the compiler MUST resolve `match` to a named set with `max_payload_chars` (an integer length limit) and `patterns` (an ordered list of regex source strings). The compiler MUST reject unknown pattern-set names. The compiler MUST include the resolved `pattern_set` in the compiled record. The compiler MUST derive `min_protection = p(min_tier)` using §0. `min_protection` is a compiler output.

**Baseline.** An implementation MUST apply at least the `det:credential-pattern` baseline, with `min_tier: I` and the `credential-patterns` set below. The implementation MUST use `max_payload_chars` of 65,536 UTF-16 code units for the baseline set. Each line is one regex source string, without delimiters or JSON escaping.

```text
-----BEGIN [A-Z ]*PRIVATE KEY-----
\b(?:api[_-]?(?:key|secret)|access[_-]?token|client[_-]?secret|password)\s*[:=]\s*["']?[A-Za-z0-9_./+=-]{8,}
\b(?:secret|token)_[A-Za-z0-9_-]{12,}\b
```

Implementations MAY add patterns. The implementation MUST keep additions bounded and escalate-only. Implementations MUST compile the patterns before evaluating payloads, using ECMAScript `RegExp` semantics with only the `i` flag. The baseline uses literals, character classes and ranges, non-capturing groups, alternation, `*`, `?` and `{n,}` quantifiers, `\b` word boundaries and `\s` whitespace. An implementation in another language MUST reproduce ECMAScript semantics for these constructs, including case-insensitive matching without `u` or `v` and unanchored search as in `RegExp.prototype.test`. See [ECMAScript regular expressions](https://tc39.es/ecma262/multipage/text-processing.html#sec-regexp-regular-expression-objects).

**Evaluation bound for additions.** The baseline patterns contain no nested quantifiers, and the text bound alone bounds their evaluation. For any added pattern, an implementation MUST bound regex evaluation, either with a matching engine that guarantees linear-time matching, or with a per-detector work or time limit. The implementation MUST count exhaustion of that limit as a match, exactly as an uncertain result does. There is no fixed limit on the number of patterns. The policy author SHOULD keep a set small, because each addition widens what escalates.

**Text extraction.** For a response payload at the crossing, the implementation MUST traverse the payload depth-first using ECMAScript `Object.entries` order at each object or array. For ordinary objects the implementation MUST visit own enumerable string keys that are array indices in ascending numeric order, followed by the remaining own enumerable string keys in property creation order. The implementation MUST visit array elements by their enumerable index keys. The implementation MUST use each scalar's immediate key and ECMAScript `String(value)` to produce `key=value`. For the root scalar or a scalar with an empty key, the implementation MUST emit only `value`. The implementation MUST skip `null` and `undefined`. The implementation MUST join entries with a single LF (`\n`). The spec pins enumeration semantics and takes the producer's property order for non-index keys as seen at the gateway. See [ECMAScript object enumeration](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-object.entries) and [ordinary object key order](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-ordinaryownpropertykeys).

**Bounds and uncertainty.** The implementation MUST apply the bound to the resulting detector text, including keys, `=` separators and LF separators, measured in UTF-16 code units as in JavaScript `.length`. If extraction fails (the gateway returns `null`) or the text exceeds the detector's `max_payload_chars`, the implementation MUST treat that detector as matched without running its patterns. At the limit, the implementation MUST test the full text. The implementation MUST return the empty string for a successful extraction with no entries. The gateway completes extraction before checking length.

**Escalation and audit.** The implementation MUST compute `effective_p(response)` as the maximum of the declared protection floor and the minimum protection of every matching detector. The capability's `egress_tier` supplies the floor. The reference gateway also takes the maximum with a supplied payload tier before testing detectors. The implementation MUST start with the declared protection and an empty `detector_id`, then visit detectors in policy order. The implementation MUST update effective protection and `detector_id` only if a match's minimum protection strictly exceeds the current level. The first detector to raise protection to the final level wins. The implementation MUST emit the resulting `egress_tier_seen` alongside that detector's ID, or `null` for `detector_id` when no detector raised protection.

**Explicit non-goal (ratified):** v0 detectors use the explicit baseline and bounded additions. General DLP is outside their scope. The gateway tests the extracted text directly, without Unicode normalisation, decoding of base64, URL, hex or other encodings, or case folding beyond the regex `i` flag. Matches that require those transformations are known coverage gaps. The policy author MUST version changes that expand the set.

**Explicit non-goal (ratified, D-A 2026-09-18):** the implementation MUST classify only **response** payloads under v0. Request payloads — the arguments and prompts sent outward — are outside the specified classification. The implementation MUST authorize an invocation by R1–R3 before dispatch. The invocation's content is outside that inspection. Implementations MUST NOT claim that outbound request content is classified under v0.

### 3.8 Approval obligation shape (Q3 ratified: record-and-return)

`step_up` is a **terminal, audited decision**. The implementation MUST record the approval requirement and stop the action. The implementation MUST leave fulfilment out of band. Brokering (hold-and-resume) is Phase C — spec'd, not built, excluded from the stateless v0 path.

```yaml
obligation:
  approval_required: true
  approver_role: <role id>      # who may fulfil (e.g. the identity's accountable_owner or a named role)
  reason: <string>              # e.g. tier_escalation
  rule_id: <R1..R5>             # which rule produced the requirement
```
The implementation MUST set `approval_required` to true for an approval obligation. The implementation MUST include the approver's role, a string reason and the identifier of the deciding R1–R5 rule in the obligation.
The implementation MUST emit the obligation in the audit record. The implementation MUST return it in the structured response to the caller. The boundary's claim is evidential: "this needed approval, here is the evidence."

### 3.9 Decision vocabulary, remediation transforms and deferral

A decision is one of **five** values. `allow`, `deny` and `step_up` are described above; `modify` and `defer` are described here. This enumeration is closed: an implementation MUST NOT emit a decision outside it.

| Decision | Meaning | Action executes? |
|---|---|---|
| `allow` | The implementation MUST permit the action as submitted. | yes |
| `deny` | The implementation MUST refuse the action. The implementation MUST name the deciding rule. | no |
| `step_up` | The implementation MUST record and return approval evidence for a named role. The implementation MUST stop the action in v0 (§3.8). | no |
| `modify` | The implementation MUST permit only the narrowed form produced by a declared transform. | yes, as transformed |
| `defer` | The implementation MUST hold the action against a resume token while the declared condition is unmet. | not yet |

#### Remediation transforms

The policy author MUST declare transforms under `remediation` and bind them to a **decision outcome** rather than to a capability. A remediation rule MUST match on `rule_id` and `reason`. The policy author MAY include `detector_id` as a predicate.

```yaml
remediation:
  transforms:
    - id: strip_field
      path: [payload, legacy_credential]
    - id: redact_match
      path: [payload, note]
      pattern: '(password|credential|secret)\s*[=:]\s*[^\s]+'
    - id: clamp_tier
      path: [payload_egress_tier]
      ceiling: I
  rules:
    - rule_id: R4
      reason: egress_violation
      detector_id: det:credential-pattern
      transforms: [strip_field, redact_match, clamp_tier]
```

The implementation MUST limit the v0 transform set to the three enumerated values. When applying `strip_field`, the implementation MUST remove the value at `path`. When applying `redact_match`, the implementation MUST replace every match of `pattern` at `path` with `[REDACTED]`, matching case-insensitively and globally. When applying `clamp_tier`, the implementation MUST lower the egress tier at `path` to `ceiling` only when `ceiling` is at least as protected as the current value.

**Two invariants govern every transform.**

1. **Narrowing only.** The implementation MUST NOT widen what an action exposes through any transform. `strip_field` and `redact_match` narrow by construction. The implementation MUST apply `clamp_tier` only in the protective direction. This is the mirror of §3.7 and the detectors' escalation-only rule.
2. **No silent no-ops.** If the canonical form of the transformed action is identical to the original, the implementation MUST treat the transform as not applied. The implementation MUST NOT return `modify` for an unchanged action. A `modify` decision therefore always denotes a real change to the action.

The implementation MUST include `transform_id`, `original_action_hash` and `resulting_action_hash` on a `modify` decision. The implementation MUST compute the hashes using SHA-256 over the canonical forms of the action before and after. The implementation MUST keep the payload out of the record. A reviewer can therefore prove which transform ran and that the action changed.

#### Deferral

The implementation MUST hold an otherwise-permitted deferred action until a named condition is satisfied. The implementation MUST evaluate deferral only when the action would otherwise be allowed.

```yaml
  defer_rules:
    - id: wait-for-source-ready
      action_type: invoke
      capability: triage-alert
      when: { path: [payload, source_ready], equals: false }
      resume_condition: source-ready
      resume_path: [payload, source_ready]
```

For a matching rule, the implementation MUST emit `decision: defer` with a `resume_token` and a `defer_reason` naming the rule. The implementation MUST store the held action durably. The implementation MUST NOT execute the held action while it remains deferred. The implementation MUST NOT discard the held action. The resuming caller MUST supply both the session and the resume token. The satisfied condition's identifier MUST equal the rule's `resume_condition`. The implementation MUST NOT resume the action on a different condition identifier. On resumption the implementation MUST set the value at `resume_path`. The implementation MUST re-evaluate the action from the beginning. The implementation MUST NOT treat deferral as stored authorization.

**Scope note.** The conditional `modify` and `defer` scenarios in the G3 corpus apply only when the respective capabilities are declared (`CONFORMANCE.md` §3). In the reference gateway both capabilities are session-bound; the intent-envelope subsystem remains outside the Core 1.0 contract. This section was added in 2026-09 after two independent implementability reviews found the decision vocabulary under-specified.

## 4. The five canonical rules (decision order)

The implementation MUST evaluate rules top-down. The implementation MUST give precedence to the first denying match. The implementation MUST close by default.

1. **R1 Identity (E1/A1):** the implementation MUST deny an invocation with a missing or unverified identity, recording `rule_id: E1` and `reason: identity_unverified`. The compiler rejects a missing accountable-owner binding (§3.3). The reference gateway's internal Rego evaluator retains `R1/unbound_identity` for an unknown policy identity, but the invocation path authenticates the identity before invoking that evaluator.
2. **R2 Discovery + source trust (E3/A4):** the implementation MUST return only capabilities where tier ≥ discover_min_tier AND source ∈ trusted_sources at discovery. At invocation the implementation MUST recheck source trust before R3. The implementation MUST deny an untrusted source with `untrusted_source` before R3 is reached. (Locks the S-R2-04 / S-R3-04 precedence — see conformance v0.2.1.)
3. **R3 Tier (E2/A2):** for an approvable invocation with agent.tier < capability.required_tier, the implementation MUST return `step_up` with `tier_escalation` and an obligation (§3.8). For an under-tier invocation without an approval path, the implementation MUST deny. The implementation MUST take tier from the policy binding, never from payload.
4. **R4 Egress (CANON):** the implementation MUST start with `p(zone)` for the calling identity's policy-bound endpoint. The caller MAY supply `crossing_egress_tier` as a tightening tag. For a supplied tier, the implementation MUST compute the effective ceiling as `min(p(endpoint.zone), p(action.crossing_egress_tier))`. The implementation MUST use the endpoint ceiling for a missing or null tag. The implementation MUST fail closed for a non-null tag outside the tier vocabulary. The implementation MUST NOT derive the ceiling from the action alone. The implementation MUST fail closed if the policy binding cannot be resolved. If `effective_p(response)` (§3.7) exceeds the effective ceiling, the implementation MUST deny with `egress_violation` unless a declared remediation transform narrows the action enough to pass (§3.9). When such a transform succeeds, the implementation MUST return `modify` with `transform_applied`. The implementation MUST record `detector_id` when a detector raised protection.
5. **R5 Continuity (V3):** On suspension, the implementation MUST reroute to an equal-or-stricter (equal-or-higher-p) fallback. The implementation MUST deny with `undeclared_fallback` if the signal names a target not declared in policy. Otherwise, if no fallback is declared, the implementation MUST deny with `no_fallback`. If fallbacks are declared but none qualifies, the implementation MUST deny with `no_valid_fallback`.
   Authenticating the endpoint suspension signal is tracked under G2.3b and is outside this revision's scope.

These five are the conformance backbone (D3). With §8 ratified and the tier direction corrected, a conforming implementation MUST pass S-R4-03 (see conformance v0.2.1).

The implementation MUST treat an explicit `null` tightening tag as equivalent to an omitted tag, applying the endpoint ceiling. This matches the audit specification's nullable-field convention.

## 5. Worked example A — permissive dev policy
```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata: {name: dev, description: loose local, default_decision: step_up, default_approver_role: role:developer}
tiers: [{id: T0},{id: T1},{id: T2}]
egress_tiers: [{id: I},{id: II},{id: III}]     # canon: I most protected
egress_detectors: []
identities:
  - id: agent:dev
    accountable_owner: role:developer
    autonomy_tier: T2
    trusted_sources: [mcp:self]
    endpoint: endpoint:local
capabilities:
  - {id: tool:read-public, source: mcp:self, required_tier: T0, discover_min_tier: T0, egress_tier: III, requires_approval: false}  # surfaces public data (least sensitive)
  - {id: tool:write-file,  source: mcp:self, required_tier: T1, discover_min_tier: T1, egress_tier: II,  requires_approval: false}
endpoints:
  - {id: endpoint:local, continuity_class: domestic, zone: II, fallbacks: []}
audit: {emit: [agent_id, accountable_owner, tier_in_force, action, decision, rule_id], sink: console}
```

## 6. Worked example B — strict prod policy
```yaml
apiVersion: contextboundary/v0
kind: BoundaryPolicy
metadata: {name: prod, description: strict run estate, default_decision: deny}
tiers: [{id: T0},{id: T1},{id: T2},{id: T3}]
egress_tiers: [{id: I},{id: II},{id: III}]     # canon: I most protected
egress_detectors:
  - {id: det:credential-pattern, description: key/credential shapes, match: credential-patterns, min_tier: I}
identities:
  - id: agent:run-l1
    accountable_owner: role:run-lead-apac
    autonomy_tier: T1
    trusted_sources: [mcp:self]
    endpoint: endpoint:primary
capabilities:
  - {id: tool:triage-alert, source: mcp:self,   required_tier: T1, discover_min_tier: T1, egress_tier: II, requires_approval: false}
  - {id: tool:apply-change, source: mcp:self,   required_tier: T3, discover_min_tier: T2, egress_tier: II, requires_approval: true}
  - {id: tool:read-secrets, source: mcp:vendor, required_tier: T3, discover_min_tier: T3, egress_tier: I,  requires_approval: true}  # CANON: secrets = Tier I (was III in v0.1/v0.2)
endpoints:
  - {id: endpoint:primary,   continuity_class: export-exposed, zone: II, fallbacks: [endpoint:secondary]}
  - {id: endpoint:secondary, continuity_class: domestic,       zone: II, fallbacks: []}
audit: {emit: [agent_id, accountable_owner, tier_in_force, action, decision, rule_id, egress_tier_seen, detector_id, obligation, timestamp], sink: analytics-engine}
```
In B, agent:run-l1 (T1): cannot see `read-secrets` (discover_min_tier T3 + source not trusted); can see but not invoke `apply-change` without approval (needs T3); can use `triage-alert`. And if any capability's response contains a credential-shaped payload, det:credential-pattern raises effective protection to Tier I (p3); crossing a Tier-II ceiling (p2) → R4 denies. That is the whole thesis in one policy.

## 7. JSON Schema (validation, abridged)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["apiVersion","kind","metadata","tiers","identities","capabilities","endpoints"],
  "properties": {
    "apiVersion": {"const": "contextboundary/v0"},
    "kind": {"const": "BoundaryPolicy"},
    "metadata": {"type":"object","required":["name","default_decision"],
      "properties":{"default_decision":{"enum":["deny","step_up","approve"]},"default_approver_role":{"type":"string"}},
      "allOf":[{"if":{"properties":{"default_decision":{"const":"step_up"}},"required":["default_decision"]},"then":{"required":["default_approver_role"]}}]},
    "tiers": {"type":"array","minItems":1,"items":{"type":"object","required":["id"],
      "properties":{"domain":false}}},
    "egress_tiers": {"type":"array","items":{"type":"object","required":["id"],
      "properties":{"id":{"enum":["I","II","III"]}}}},
    "egress_detectors": {"type":"array","items":{"type":"object",
      "required":["id","description","match","min_tier"],
      "properties":{
        "id":{"type":"string"},
        "description":{"type":"string"},
        "match":{"type":"string"},
        "min_tier":{"enum":["I","II","III"]}}}},
    "identities": {"type":"array","items":{"type":"object",
      "required":["id","accountable_owner","autonomy_tier","endpoint"],
      "properties":{
        "endpoint":{"type":"string","minLength":1},
        "trusted_sources":{"type":"array","items":{"type":"string","pattern":"^[^*?]+$"}}}}},
    "capabilities": {"type":"array","items":{"type":"object",
      "required":["id","source","required_tier","discover_min_tier","egress_tier"],
      "properties":{"egress_tier":{"enum":["I","II","III"]}}}},
    "endpoints": {"type":"array","items":{"type":"object",
      "required":["id","continuity_class","zone"]}}
  }
}
```
Validation rules:
- The compiler MUST resolve every identity's `endpoint` against the declared endpoint IDs. This cross-reference is outside the abridged schema.
- The schema admits `approve` only as the deprecated source alias (§2). The validator MUST reject a default outside the canonical `deny` and `step_up` vocabulary after source alias normalization. The validator MUST reject `step_up` without `metadata.default_approver_role`.
- The validator MUST reject `tiers[].domain` in v0 (Q1).
- The validator MUST reject wildcard characters in `trusted_sources` items (Q2).
- The validator MUST warn on an empty `trusted_sources` list (Q2). This warning is not expressible in JSON Schema.
- Protection-ordinal direction (§0) is a compiler concern. The compiler MUST map I→p3, II→p2, III→p1 (highest protection = lowest roman). The compiler MUST NOT derive p from array index.

Notes:
- Each `egress_detectors[].match` refers to a named pattern set in the compiler's catalogue. `max_payload_chars` and `patterns` are fields on that set. The compiler resolves the set and derives `min_protection` as specified in §3.7.

## 8. Resolved design questions (ratified 07-08) — unchanged from v0.2
- Q1 tiers: the implementation MUST use a global ordinal ladder (§3.1). `domain` is reserved for v1.
- Q2 trusted_sources: the validator MUST accept exact IDs only (§3.3). The validator MUST warn on an empty list.
- Q3 approval: the implementation MUST record and return an obligation on terminal approval (§3.8). Brokering is Phase C.
- Q4 egress: the implementation MUST use the declared floor (§3.7). Detectors MUST NOT lower protection. The implementation MUST escalate uncertainty. General DLP is outside the scope.

## Changelog
- 2026-12-03 — **v1.0.0.** Released as ContextBoundary 1.0.0. No requirement changed from 0.6.0.
- 2026-12-02 — **v0.6.0.** G3: `step_up` replaces `approve` (A02-3, A04-5), with `approve` kept as a deprecated source alias; a `step_up` default holds unmatched actions under `metadata.default_approver_role` (A04-6); R5 names three denial codes (A04-3). Drafted by Hanuman, finalised by Chanakya.
- 2026-12-02 — **v0.5.0.** G2.8 BCP 14 keyword pass: every requirement carries one keyword and a named subject (implementation, compiler, validator, policy author, caller); examples, notes and the changelog are declared informative. No requirement added or removed; no intended strength change. Three strength questions resolved: closed by default is MUST NOT allow; `default_decision` MUST be `deny` or `approve`; the detector set SHOULD stay small. R1 identity outcome aligned with the gateway (A02-5: `E1`/`identity_unverified`). Drafted by Hanuman, finalised by Chanakya.
- 2026-12-01 — **v0.4.0.** Breaking: identities require a declared receiving endpoint (`identities[].endpoint`). R4 derives the response ceiling from that endpoint's zone; an action-supplied `crossing_egress_tier` can only tighten it, and `null` equals omitted. Fixes the caller-supplied ceiling (G2.3; external reviews Kimi 1.1, Astra B01). Option B, an explicit `crossings:` block, is parked.
- 2026-12-01 — **v0.3.1.** Editorial: §0 and §3.2 tier descriptions follow the 2026-12-01 Egress Tier decision (context-stack DECISIONS): Tier I never leaves by default; Tier II anonymised or aggregated, with consent or contractual basis. No rule or mechanism changed.
- 2026-12-01 — **v0.3.0.** §3.7 defines the `det:credential-pattern` baseline (three patterns, verbatim from the reference gateway), the ECMAScript regex dialect, text extraction, the 65,536 UTF-16 code-unit bound, uncertainty-as-match, an evaluation bound for added patterns, and which `detector_id` is recorded. Known gaps (no normalisation or decoding) are stated. §6 example B names the real pattern set. §7 detector schema updated. BCP 14 boilerplate added. Breaking: `det:pii-shape` removed from the defined set (planned). Drafted by Hanuman, finalised by Chanakya.
- 2026-09-20 — **v0.2.2.** §3.9 added: the closed five-value decision vocabulary, the three-transform remediation allowlist (`strip_field`, `redact_match`, `clamp_tier`) with its narrowing-only and no-silent-no-op invariants, and deferral. §3.6 decision enum and R4 updated to match. The section documents behaviour the reference gateway already implemented and no specification stated; the version bump and this entry were omitted when it was added and are recorded here. Scope note corrected: `defer` is exercised by no scenario in the conformance corpus.
- 2026-07-09 — **v0.2.1. Egress-tier direction corrected to canon (context-stack GLOSSARY / ContextBoundary CLAUDE.md: Tier I most restrictive, DO NOT INVERT).** v0.1 and v0.2 inverted it (I=freely-crossable) — an implementation error flagged by the 07-09 build log (ambiguity #2). Added §0 protection ordinal to fix direction unambiguously; §3.2 relabelled; capability.egress_tier reinterpreted as sensitivity floor; §3.7 detectors escalate toward Tier I (credential min_tier I, not III); R4 restated as "data more protected than crossing ceiling → deny"; Example B read-secrets → Tier I, detector → Tier I; compiler must map I→p3 explicitly. All other v0.2 content unchanged. This update replaces the v0.2/v0.1 files currently in docs/.
- 2026-07-09 — v0.2 (superseded). §8 folded in: egress_detectors, obligation shape, domain reserved, wildcard rejection. Contained the tier inversion.
- 2026-07-08 — v0.1 (superseded). Full shape, 5 rules, 2 examples, JSON Schema. Contained the tier inversion.
