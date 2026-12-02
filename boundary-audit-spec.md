# Boundary Audit Spec (D4)

**The evidential half of the thesis: reconstruct what happened from logs + policy alone.**
Version 0.2.2 (2026-12-02) · Status: **Pending review (G2.8 keyword pass)** · Author: Kannan
Normative. Belongs in the ContextBoundary framework repo (not the gateway). Pairs with boundary-policy-spec.md v0.5.0 and boundary-conformance-scenarios.md v0.3.1.
Supersedes v0.2.1. This draft expresses existing legacy requirements with explicit BCP 14 keywords.

---

## 0. Claim and guarantee level

ContextBoundary's enforcement half proves decisions are *made* correctly at the boundary. This spec covers the other half: that they can be *proven* after the fact.

> With the session log, the policy artifact in force and the appropriate verification key, a reviewer can verify integrity and, where replay evidence is sufficient, reconstruct the authority path. The reconstruction claim without trusting the gateway operator applies only to an `ed25519` seal verified with an independently authenticated public key whose private key the operator cannot use to rewrite the log. In a self-hosted deployment the operator usually holds the gateway's private key, so the claim generally requires the key to be held outside the operator's control, or the seal to be anchored (§4.5).

- Guarantee level (ratified): **tamper-evident** — the log MUST enable a verifier to detect missing, reordered, truncated, or altered events (§5). Strength of "tamper-evident" is set by the configurable seal method (DA-3, §4.5).
- Correlation model (ratified): **full trace** — the implementation MUST correlate events through session / span / parent-span (§3).
- Sink model (ratified): **sink-neutral** — the implementation MUST preserve the sink-neutral emission contract and verification procedure. Concrete sinks are binding profiles (§7).

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “NOT RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

Examples, notes, historical descriptions and the changelog are informative.

## 1. Privacy invariant (hard rule)

**Audit events MUST NOT contain raw payloads, matched secret bytes, PII, or any Tier-I content.** Recorded values MUST be classifications, identifiers, tiers, rule IDs, reason codes from the enumerated vocabulary, hashes, signatures, sequence numbers, counts, booleans, or timestamps. All other value kinds MUST NOT appear. Schema objects and arrays group these values. A field defined as nullable MAY use JSON `null` to represent absence.
- The implementation MUST record that a detector fired and the resulting tier. The implementation MUST NOT record the matched content.
- Consequence: the audit log carries no Tier-I content, so it is storable and shippable **without violating its own egress tiers**. A log embedding what it caught would be un-exportable.
- The verifier MUST replay recorded classifications. The verifier MUST NOT replay raw data.

## 2. The audit event envelope

```yaml
# --- trace band (§3) ---
session_id, span_id, parent_span_id
seq:         <int, 0-based, monotonic, NO gaps>
event_type:  <session.start | discover | invoke | egress | reroute | session.seal | session.delete>

# --- chain band (§4) ---
prev_hash, event_hash
hash_alg:    <recorded per event; default sha-256; pluggable — DA-1>

# --- decision band (policy-spec fields) ---
agent_id, accountable_owner, tier_in_force, action,
decision (allow|deny|approve|modify|defer — policy-spec §3.9), rule_id, reason,
egress_tier_seen (I|II|III|null), detector_id (|null), obligation (|null)

# --- remediation + deferral band (policy-spec §3.9) ---
transform_id, original_action_hash, resulting_action_hash   # iff decision == modify, subject to §2.1
resume_token, defer_reason                                  # iff decision == defer, subject to §2.1

# --- context band (§6) ---
policy_hash: <hash of exact policy artifact in force>
replay_inputs: <rule inputs in §6, limited to the value kinds in §1>
timestamp:   <RFC3339; descriptive, not the ordering key — seq is>
```

### 2.1 Conditional decision fields

`transform_id`, `original_action_hash` and `resulting_action_hash` MUST be present exactly when `decision == modify`, and `resume_token` and `defer_reason` MUST be present exactly when `decision == defer`, subject to the exception below. Action hashes MUST be SHA-256 over the canonical action. Identifiers and reason codes MUST satisfy §1. These fields MUST NOT carry payload.

A resumption is an ordinary decision event whose `action.type` is `deferred.resume`. **Exception:** that event MUST carry `resume_token` and the resumed action's `resulting_action_hash` regardless of its decision. The ordinary presence rules for the other fields still apply.

If the deferred record cannot be retrieved, the resumption MUST be denied with reason `deferred_record_unavailable`. That event MUST carry `resume_token` and MUST omit `resulting_action_hash`, because no action exists to hash.

> **Reference implementation divergence** — verified 2026-09-20 against the gateway source. `contextboundary-gw` emits `rule_id: "E1"` on pre-rule identity failures (`identity_unverified`, `replay_detected`). `E1` is an enforcement-control id (agent-authority-enforcement.md), not one of the five canonical rules, so a verifier written from the former `R1..R5` constraint would reject a valid record. The constraint is dropped above; which ids are admissible follows from the rule set in force. **This note records the divergence; it does not sanction it.**

TODO(chanakya): §2.1 describes E1 as an unsanctioned divergence, but A02-5 and policy-spec v0.5.0 now specify the invocation identity outcome. Resolve the historical divergence note's status.

## 3. Spans and event types

The implementation MUST represent one agent interaction per session. The implementation MUST represent one decision per span. The implementation MUST form a causal span tree via `parent_span_id`.

| event_type | when | parent |
|---|---|---|
| session.start | The implementation MUST emit this event when the session opens, recording agent, owner, tier and policy_hash. | none (seq 0) |
| discover | The implementation MUST emit this event when the discovery filter runs (R2). | session.start |
| invoke | The implementation MUST emit this event when an invocation is decided (R1/R2/R3). | the discover that surfaced it |
| egress | The implementation MUST emit this event when a response crossing is decided (R4). | the invoke that produced it |
| reroute | The implementation MUST emit this event for continuity reroute/deny (R5). | the invoke/egress that hit suspension |
| session.seal | MUST carry `seal_kind`: `terminal` at close, or `checkpoint` at an optional checkpoint. Seals and signs the preceding prefix and carries retention (§4.5). | session.start |
| **session.delete** | The implementation MUST emit this tombstone when a sealed session is deleted at retention expiry (DA-2, §4.6). | references the sealed session |

> **Reference implementation divergence** — verified 2026-09-20 against the gateway source. Two points.
>
> (a) `contextboundary-gw` emits a seventh chain event type, `envelope.amend`, when an action requires an amendment to the session's intent envelope. The intent-envelope subsystem it belongs to is not specified here, so the type is recorded rather than adopted.
>
> (b) `defer` and `deferred.resume` are **not** chain event types. `defer` is a decision (§2) on an ordinary `invoke` or `egress` event; a resumption is recorded as `event_type: invoke` with `action.type: deferred.resume`. Both names do appear as event types in the gateway's in-session action trace, which is a different structure from the audit chain and is not covered by this specification.
>
> **This note records the divergences; it does not sanction them.**

A producer MAY emit checkpoint seals. A verifier MUST accept and verify valid checkpoint seals as prefix evidence. A checkpoint does not satisfy the terminal-seal requirement. A verifier MUST treat a seal without `seal_kind` as `terminal`. The current reference gateway emits only terminal seals and omits `seal_kind`; this rule keeps its receipts conformant.

## 4. Chain construction (tamper-evident)

The implementation MUST maintain a signed hash chain per session.
1. **Canonical form.** Hash and signature preimages MUST use the ContextBoundary canonical JSON profile: serialize the event after removing its top-level `event_hash` and `seal_sig`. For objects, sort unescaped property names lexicographically by unsigned UTF-16 code units and serialize them recursively. Preserve array order and insert no whitespace between tokens. Serialize primitives and property names using ECMAScript `JSON.stringify` rules: binary64 numbers use ECMAScript number-to-string formatting (`-0` becomes `0`); non-finite JavaScript numbers serialize as `null`. Escape quotes, backslashes and control characters as ECMAScript JSON serialization does, including lowercase `\u` escapes where applicable. Preserve Unicode without normalization; the runtime escapes lone surrogates. Encode the result as UTF-8 without a BOM. This reproduces the gateway's serializer and is not RFC 8785 JCS: the gateway does not enforce the JCS input restrictions.
2. **Genesis.** For seq 0, the implementation MUST set `prev_hash = H(hash_alg, "cb-audit-genesis" || session_id || policy_hash)` — binds the chain to one session + one policy version.
3. **Link.** The event hash MUST be `H(hash_alg, canonical(event without event_hash and seal_sig))`. The preimage includes `prev_hash`, so each link commits to its predecessor.
4. **Continuity.** The implementation MUST set event n's `prev_hash` to event n-1's `event_hash`.

### 4.5 Seal (DA-2, DA-3)
`session.seal` carries:
- The seal MUST record `event_count` and `sealed_final_hash`, which holds the last pre-seal event's `event_hash`.
- **`retention` (DA-2):** The implementation MUST include `{expires_at: <RFC3339>, policy: <retention-policy-id>}` in the seal. A session with no retention is **non-conformant**. The operator MUST set expiry at deploy time.
- **`seal_alg` (DA-3):** the seal MUST identify its algorithm. In this version the only value is `ed25519`, and it is the default. The field keeps the algorithm pluggable and self-describing: a later minor version MAY add algorithms, each recorded in `seal_alg`. A symmetric MAC seal cannot support the operator-independence claim in §0. Publishing the seal hash to an append-only store outside operator control (anchoring) remains a designed, unspecified extension.
- **`seal_sig`:** the signer MUST authenticate the UTF-8 canonical bytes of the entire seal object after excluding both top-level `seal_sig` and `event_hash`. For `ed25519`, `seal_sig` MUST be the unpadded base64url encoding of the Ed25519 signature over those bytes. The seal MUST identify the verification key by `gateway_key_id`.

Strength note: the reconstruction claim without trusting the operator applies only to a verified `ed25519` seal under the key trust conditions in §0.

### 4.6 Deletion tombstone (DA-2)
When a sealed session reaches `expires_at`, its events MAY be deleted, but a `session.delete` tombstone MUST remain: `{session_id, sealed_final_hash, deleted_at, retention_policy, deletion_sig}`. A valid tombstone is evidence of lawful expiry for that session. The implementation MUST audit and sign deletion.

Algorithms (DA-1 and DA-3): `hash_alg` and `seal_alg` MUST be recorded in their respective artifacts and MUST be pluggable. The defaults MUST be `sha-256` for event hashing and `ed25519` for sealing. Verification MUST use the algorithm recorded for the artifact.

## 5. Verification: gap + tamper detection

Given a session's events (+ the public key identified by `gateway_key_id` for the recorded `seal_alg`):
1. **Order + gaps.** A live chain MUST have gapless seq 0..N, exactly one `session.start` at seq 0, and exactly one terminal seal. A verifier MUST accept a valid `session.delete` tombstone as evidence of lawful expiry in place of the deleted chain. Each checkpoint MUST verify the prefix before it, and the verifier MUST accept valid checkpoints before the terminal seal. For a missing seq the verifier MUST report `gap_detected`. With no terminal seal and no valid tombstone the verifier MUST report `unsealed_session`.
2. **Recompute hashes.** Each `event_hash` recomputed using the §4 preimage MUST match. On a mismatch the verifier MUST report `event_altered`.
3. **Continuity.** The verifier MUST check each `prev_hash` against the prior `event_hash`. The verifier MUST check genesis against this session_id + policy_hash. On failure the verifier MUST report `chain_broken` or `policy_substituted`.
4. **Seal.** For each seal, `event_count` and `sealed_final_hash` MUST match the number of preceding events and the last preceding event's hash. The verifier MUST verify `seal_sig` under the recorded `seal_alg` using the §4.5 preimage. `retention.expires_at` MUST be present. On a failed seal check the verifier MUST report `seal_invalid`.
On any failure the verifier MUST reject the log as reconstruction evidence. The verifier MUST name the failure reason. All checks passing establishes intact completion (or lawful expiry, if a tombstone).

A single log can prove integrity of its own evidence, not completeness of the session set. A verifier cannot infer that a wholly absent session existed from that session's log alone. An optional session-index profile could close this gap by recording session identifiers and their `session.start` hashes in an index anchored outside operator control. That profile is outside this specification.

## 6. Reconstruction (replay)

Replay evaluates each rule over three sources: the event's decision band (§2), its `replay_inputs`, and the policy artifact whose hash is `policy_hash`. Each rule needs the inputs below.

| `rule_id` | Replay needs | Recorded by the reference gateway |
|---|---|---|
| R1 | `accountable_owner` (decision band) | yes |
| R2 | `agent_id` and the capability in `action` (decision band); that agent's `trusted_sources` and the capability's source (policy) | yes |
| R3 | `tier_in_force` and the capability in `action` (decision band); the capability's `required_tier` (policy) | yes |
| R4 | `agent_id` and capability in `action` (decision band); the identity's bound endpoint `zone` and the capability floor (policy); `payload_egress_tier` and `detector_firings` (`replay_inputs`). `crossing_egress_tier` is an optional tightening tag in `replay_inputs`. | yes |
| R5 | `replay_inputs`: `endpoint_suspended` (boolean) and `fallback_endpoint` (identifier or `null`) | **no** |

`E1` events (pre-rule identity verification) are not replayable from the log: the check is cryptographic, and its evidence is the agent signature (AARM R6), not policy replay.

A verifier MUST report `replay_insufficient`, distinct from `log_policy_divergence`, for any decision event whose required inputs are absent. Bookkeeping events (`session.start`, `session.seal`, and the recorded `envelope.amend` divergence) carry an empty `replay_inputs` object and are not replayed.

For R4 under policy spec v0.4.0, the verifier MUST resolve `agent_id` to the identity's declared endpoint using the policy artifact identified by `policy_hash`. It MUST use that endpoint's zone as the ceiling and apply the optional tightening tag as defined by R4. An absent or null tightening tag leaves the policy ceiling in force.

> **Reference implementation divergence**: verified 2026-12-01 against the gateway source. `contextboundary-gw` records the three R4 keys on every decision event, and does not record `endpoint_suspended` or `fallback_endpoint`. R5 events from the current gateway therefore replay as `replay_insufficient`. **This note records the divergence; it does not sanction it.**

The verifier MUST use an intact log and the policy whose hash == events' `policy_hash` before replay:
1. For each decision span, the verifier MUST re-evaluate the named `rule_id` against the inputs above. The verifier MUST compare recomputed `decision` + `rule_id` to the recorded values. On mismatch the verifier MUST report `log_policy_divergence`. The verifier MUST NOT re-run detectors on raw data (none present). The verifier MUST consume recorded `detector_firings`.
2. The verifier MUST walk the span tree in seq order. The verifier MUST emit the authority path per span: `<agent> as <owner> at <tier> → <action> → <decision> by <rule_id> (<reason>)`, egress spans showing `egress_tier_seen` + `detector_id`.
3. The verifier MUST output the reviewer's restated story, provably the one enforced under that exact policy.

With an intact chain and sufficient policy replay evidence, reconstruction without trusting the operator can be claimed only for an `ed25519` seal verified under the key trust conditions in §0.

## 7. Sink neutrality + profiles

A conformant sink MUST preserve per-session ordering, exact values, chain fields verbatim, seal + tombstone durability. A conformant sink MUST NOT reorder, coalesce or drop events or mutate canonical hashes.
- **Profile A — JSONL (reference, harness target):** the sink MUST write one envelope per line, append-only, per session. This is the system of record.
- **Profile B — Workers Analytics Engine:** the sink MUST map bands to blobs/doubles/indexes. Because AE samples/aggregates and can fail to retain every event losslessly, the operator MUST NOT use AE as the sole sink. The operator MUST use JSONL (or an equivalent durable append-only sink) as the system of record, with AE as a queryable mirror.

## 8. Conformance impact (supersedes provisional S-AUD-02)

- **S-AUD-01** (extended): the implementation MUST emit a full envelope (trace+chain+decision+context bands) for every decision.
- **S-AUD-02** (redefined): the harness MUST assert events, parentage and replay match for discover→invoke→egress reconstructing (§6) to the correct authority path.
- **S-AUD-03** (gap): the harness MUST expect `gap_detected` when an event is dropped.
- **S-AUD-04** (tamper): the harness MUST expect `event_altered` / `seal_invalid` for an unsigned alteration in a sealed log.
- **S-AUD-05** (policy substitution): the harness MUST expect `policy_substituted` / `log_policy_divergence` when verifying an intact log against a different policy.
- **S-AUD-06** (expiry ≠ suppression): the harness MUST accept a deleted expired session with a valid tombstone as lawful. The harness MUST expect `gap_detected` for the same session with events gone and no tombstone.
Adds 4 scenarios (21 → 25).

TODO(chanakya): §8 retains the provisional scenario assertions and count; the corpus and A02-7 require reconciliation in G3. Is S-AUD-02 replay equivalence to remain a separate assertion from ordered evidence, and which proposed scenarios will become executable?

## 9. Decisions — RATIFIED 2026-07-10
- **DA-1 hash algorithm:** the implementation MUST default to SHA-256. The implementation MUST use pluggable, self-describing algorithms (`hash_alg` recorded per event). The verifier MUST keep old logs verifiable after defaults change. Rationale: framework must be configurable, not hardcoded.
- **DA-2 retention:** the implementation MUST include `retention.expires_at` in every seal. A session without it is non-conformant. Deletion at expiry MUST leave a signed `session.delete` **tombstone** as evidence of lawful expiry for that session (§4.6). Rationale: audit cannot be open-ended; it must expire.
- **DA-3 amended 2026-12-01 (ruling A02-4):** the field is `seal_alg` and the default is `ed25519`. `hmac-sha256` is withdrawn until an implementation exists, because no reference implementation emits or verifies it and a MAC seal cannot support operator independence. Anchoring stays designed and unspecified. Pluggable and self-describing, unchanged. See §4.5.

## Non-goals (documented)
Not a SIEM / not real-time alerting. The operator MUST configure retention duration at deploy time (DA-2). Not encryption-at-rest (§1 means no Tier-I content in the log). Detector *correctness* is proven by policy conformance, not here.

## Changelog
- 2026-12-02 — v0.2.2 pending review. G2.8 keyword pass on legacy requirements, with explicit obligated parties.
- 2026-12-01 — v0.2.1. R4 replay derives the ceiling from the recorded identity and its policy-bound endpoint (policy-spec v0.4.0), with an optional tightening tag.
- 2026-12-01 — v0.2.0 RATIFIED (DA-3 amended). Breaking: the seal algorithm field is `seal_alg`, default `ed25519`; `hmac-sha256` withdrawn. Added: resumption field exception, `seal_kind` checkpoints, the canonical JSON profile and the seal preimage (no longer circular), the explicit privacy allowlist, per-rule replay inputs with `replay_insufficient`, and limits on operator-independent reconstruction and on session-set completeness. Drafted by Hanuman (A-02/A-03 rulings), finalised by Chanakya.
- 2026-09-20 — v0.1.2. Envelope §2: decision enum extended to the five values of policy-spec §3.9; remediation + deferral band added (`transform_id`, `original_action_hash`, `resulting_action_hash`, `resume_token`, `defer_reason`); the `R1..R5` constraint on `rule_id` dropped. New §2.1. Three reference-implementation divergences recorded (§2.1 `rule_id` `E1`; §3 `envelope.amend`, and `defer` / `deferred.resume` not being chain event types). No mechanics changed and no guarantee restated.
- 2026-07-10 — v0.1.1 RATIFIED. DA-1/2/3 folded: pluggable self-describing `hash_alg` (default sha-256) and `seal_method` (default hmac-sha256, ed25519/anchored available); mandatory `retention.expires_at` in seal; `session.delete` tombstone event so expiry ≠ suppression; S-AUD-06 added (21→25); §9 moved from open → ratified. No other mechanics changed.
- 2026-07-10 — v0.1 DRAFT. Envelope, span+parent model, signed hash chain, gap+tamper verification, policy-replay reconstruction, sink-neutral contract, privacy invariant, S-AUD redefinition, open DA-1..3.
