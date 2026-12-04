# Conformance checklist — ContextBoundary 1.0

Version: 1.0.0 (2026-12-03). Pairs with `CONFORMANCE.md` 1.0.0. Released with ContextBoundary 1.0.0 (`RELEASES.md`).

This is the checklist a claimant declares against under `CONFORMANCE.md` §3.4 and §5. Every item is a requirement that the 1.0 corpus does **not** test. A claimant marks each one `implemented`, `not_implemented` or `not_applicable` (with a one-line reason). **A declaration is the claimant's statement. Nobody verifies it**, and the claim keeps it apart from the corpus result (`CONFORMANCE.md` §4).

**Plan** says what happens next to each item: *1.x test planned* means a scenario is intended in a later corpus, and the item then leaves this list; *declaration only* means a scenario is not planned.

**Derivation.** Generated from the A-04 gap triage (2026-12-02): every requirement classed `1.x` or `declare-only`, plus those whose only planned test was S-AUD-06 (moved to 1.x by ruling A04-4) or S-R4-17 (ruling J17-6). Requirements that bind the test harness rather than the claimant, and `MAY` statements, are left out. A requirement restated in more than one place is one item citing every source. The Q-ids are A-04 row ids. The wording of each item paraphrases its source; **the cited section governs.**

## Implementation class

| ID | Requirement | Source | Plan |
|---|---|---|---|
| D-001 | **MUST** (implementation) require explicit per-call escalation for Tier III | policy-spec §0 CANON ALIGNMENT (Q0003) | 1.x test planned |
| D-002 | **MUST NOT** (compiler) invert the protection ordering | policy-spec §0 CANON ALIGNMENT (Q0004) | 1.x test planned |
| D-003 | **MUST** (compiler) define p(I)=3, p(II)=2, p(III)=1 | policy-spec §0 CANON ALIGNMENT; policy-spec §7 JSON Schema (Q0005,Q0154) | 1.x test planned |
| D-004 | **MUST** (implementation) express all egress comparisons using protection ordinal p | policy-spec §0 CANON ALIGNMENT (Q0006) | 1.x test planned |
| D-005 | **MUST** (implementation) return the same decision for the same policy and request | policy-spec §1 Design constraints (Q0007) | 1.x test planned |
| D-006 | **MUST NOT** (implementation) use a model in the decision path | policy-spec §1 Design constraints (Q0008) | declaration only |
| D-007 | **MUST** (compiler) compile policy into lookup structures at deploy time | policy-spec §1 Design constraints (Q0009) | declaration only |
| D-008 | **MUST NOT** (implementation) interpret policy per request | policy-spec §1 Design constraints (Q0010) | declaration only |
| D-009 | **MUST NOT** (implementation) lower protection through a detector | policy-spec §1 Design constraints; policy-spec §3.7 egress_detectors; policy-spec §8 Resolved design questions (Q0014,Q0050,Q0161) | 1.x test planned |
| D-010 | **MUST** (implementation) escalate uncertainty | policy-spec §1 Design constraints; policy-spec §3.7 egress_detectors; policy-spec §8 Resolved design questions (Q0015,Q0051,Q0162) | 1.x test planned |
| D-011 | **MUST** (implementation) compare discovery and invocation against ordinal tiers | policy-spec §3.1 tiers (Q0019) | 1.x test planned |
| D-012 | **MUST** (implementation) treat a grant of Tn as including Tn and all lower tiers | policy-spec §3.1 tiers (Q0020) | 1.x test planned |
| D-013 | **MUST** (implementation) use one global ordinal ladder T0<T1<T2<T3 | policy-spec §3.1 tiers; policy-spec §8 Resolved design questions (Q0022,Q0156) | 1.x test planned |
| D-014 | **MUST** (validator) reject domain under contextboundary/v0 | policy-spec §3.1 tiers; policy-spec §7 JSON Schema (Q0023,Q0151) | 1.x test planned |
| D-015 | **MUST** (validator) reject an identity lacking accountable_owner | policy-spec §3.3 identities (Q0029) | 1.x test planned |
| D-016 | **MUST** (validator) accept an empty trusted_sources list | policy-spec §3.3 identities (Q0033) | 1.x test planned |
| D-017 | **MUST** (validator) warn on empty trusted_sources | policy-spec §3.3 identities; policy-spec §7 JSON Schema; policy-spec §8 Resolved design questions (Q0034,Q0153,Q0158) | 1.x test planned |
| D-018 | **MUST** (implementation) return no discoverable capabilities for an identity with empty trusted_sources | policy-spec §3.3 identities (Q0035) | 1.x test planned |
| D-019 | **MUST** (implementation) use declared capability egress_tier as the protection floor | policy-spec §3.7 egress_detectors; policy-spec §8 Resolved design questions (Q0048,Q0160) | 1.x test planned |
| D-020 | **MUST** (compiler) resolve match to a named set with max_payload_chars and ordered patterns at deployment | policy-spec §3.7 egress_detectors (Q0053) | 1.x test planned |
| D-021 | **MUST** (compiler) reject unknown pattern-set names | policy-spec §3.7 egress_detectors (Q0054) | 1.x test planned |
| D-022 | **MUST** (compiler) include resolved pattern_set in the compiled record | policy-spec §3.7 egress_detectors (Q0055) | declaration only |
| D-023 | **MUST** (compiler) derive min_protection from p(min_tier) | policy-spec §3.7 egress_detectors (Q0056) | 1.x test planned |
| D-024 | **MUST** (implementation) apply at least the credential-pattern baseline with min_tier I and credential-patterns | policy-spec §3.7 egress_detectors (Q0057) | 1.x test planned |
| D-025 | **MUST** (implementation) use max_payload_chars of 65,536 UTF-16 code units for the baseline | policy-spec §3.7 egress_detectors (Q0058) | 1.x test planned |
| D-026 | **MUST** (implementation) keep additional patterns bounded and escalation-only | policy-spec §3.7 egress_detectors (Q0060) | 1.x test planned |
| D-027 | **MUST** (implementation) compile pattern regexes before evaluation with ECMAScript semantics and only i flag | policy-spec §3.7 egress_detectors (Q0061) | 1.x test planned |
| D-028 | **MUST** (implementation) reproduce ECMAScript regex semantics in another language for the listed constructs | policy-spec §3.7 egress_detectors (Q0062) | 1.x test planned |
| D-029 | **MUST** (implementation) bound added regex evaluation with linear-time matching or a work/time limit | policy-spec §3.7 egress_detectors (Q0063) | 1.x test planned |
| D-030 | **MUST** (implementation) treat exhausted regex evaluation limits as a match | policy-spec §3.7 egress_detectors (Q0064) | 1.x test planned |
| D-031 | **MUST** (implementation) traverse response payload depth-first using ECMAScript Object.entries ordering | policy-spec §3.7 egress_detectors (Q0066) | 1.x test planned |
| D-032 | **MUST** (implementation) visit array-index keys numerically, remaining own enumerable string keys in creation order | policy-spec §3.7 egress_detectors (Q0067) | 1.x test planned |
| D-033 | **MUST** (implementation) visit array elements by enumerable index keys | policy-spec §3.7 egress_detectors (Q0068) | 1.x test planned |
| D-034 | **MUST** (implementation) generate key=value using immediate key and ECMAScript String(value) | policy-spec §3.7 egress_detectors (Q0069) | 1.x test planned |
| D-035 | **MUST** (implementation) emit only value for root scalar or empty key | policy-spec §3.7 egress_detectors (Q0070) | 1.x test planned |
| D-036 | **MUST** (implementation) skip null and undefined | policy-spec §3.7 egress_detectors (Q0071) | 1.x test planned |
| D-037 | **MUST** (implementation) join entries with a single LF | policy-spec §3.7 egress_detectors (Q0072) | 1.x test planned |
| D-038 | **MUST** (implementation) apply the length bound to complete detector text measured in UTF-16 code units | policy-spec §3.7 egress_detectors (Q0073) | 1.x test planned |
| D-039 | **MUST** (implementation) treat extraction failure or oversize as a match without evaluating patterns | policy-spec §3.7 egress_detectors (Q0074) | 1.x test planned |
| D-040 | **MUST** (implementation) test full text at the limit | policy-spec §3.7 egress_detectors (Q0075) | 1.x test planned |
| D-041 | **MUST** (implementation) return empty string for successful extraction with no entries | policy-spec §3.7 egress_detectors (Q0076) | 1.x test planned |
| D-042 | **MUST** (implementation) compute effective protection as maximum of declared floor and matching detector minima | policy-spec §3.7 egress_detectors (Q0077) | 1.x test planned |
| D-043 | **MUST** (implementation) start with declared protection and empty detector_id, visiting detectors in policy order | policy-spec §3.7 egress_detectors (Q0078) | 1.x test planned |
| D-044 | **MUST** (implementation) update effective protection and detector_id only when matched minimum strictly exceeds current level | policy-spec §3.7 egress_detectors (Q0079) | 1.x test planned |
| D-045 | **MUST** (implementation) classify only response payloads under v0 | policy-spec §3.7 egress_detectors (Q0082) | 1.x test planned |
| D-046 | **MUST NOT** (implementation) claim outbound request content classification under v0 | policy-spec §3.7 egress_detectors (Q0084) | declaration only |
| D-047 | **MUST** (validator) reject wildcard characters in trusted_sources | policy-spec §7 JSON Schema (Q0152) | 1.x test planned |
| D-048 | **MUST NOT** (compiler) derive p from array index | policy-spec §7 JSON Schema (Q0155) | 1.x test planned |
| D-049 | **MUST** (validator) accept exact source IDs only | policy-spec §8 Resolved design questions (Q0157) | 1.x test planned |
| D-050 | **MUST** (implementation) enable verifier to detect truncation | audit-spec §0 Claim and guarantee level (Q0168) | 1.x test planned (was S-AUD-06) |
| D-051 | **MUST** (implementation) preserve sink-neutral emission contract and verification procedure | audit-spec §0 Claim and guarantee level (Q0171) | declaration only |
| D-052 | **MUST** (implementation) emit tombstone when sealed session is deleted at retention expiry | audit-spec §3 Spans and event types; audit-spec §9 Decisions (Q0204,Q0284) | 1.x test planned (was S-AUD-06) |
| D-053 | **MUST** (implementation) sort object keys by unsigned UTF-16 code units recursively | audit-spec §4 Chain construction (Q0210) | 1.x test planned |
| D-054 | **MUST** (implementation) preserve array order and omit token whitespace | audit-spec §4 Chain construction (Q0211) | 1.x test planned |
| D-055 | **MUST** (implementation) serialize primitives and names using ECMAScript JSON.stringify number and escaping rules | audit-spec §4 Chain construction (Q0212) | 1.x test planned |
| D-056 | **MUST** (implementation) preserve Unicode without normalization and encode UTF-8 without BOM | audit-spec §4 Chain construction (Q0213) | 1.x test planned |
| D-057 | **MUST** (implementation) retain signed session.delete tombstone with session_id, sealed_final_hash, deleted_at, retention_policy and deletion_sig | audit-spec §4.6 Deletion tombstone (Q0227) | 1.x test planned (was S-AUD-06) |
| D-058 | **MUST** (implementation) audit and sign event deletion | audit-spec §4.6 Deletion tombstone (Q0228) | 1.x test planned (was S-AUD-06) |
| D-059 | **MUST** (implementation) keep hash and seal algorithms pluggable | audit-spec §4.6 Deletion tombstone; audit-spec §9 Decisions (Q0230,Q0281) | declaration only |
| D-060 | **MUST** (implementation) preserve session ordering, exact values, chain fields and seal/tombstone durability in sink | audit-spec §7 Sink neutrality + profiles (Q0267) | 1.x test planned |
| D-061 | **MUST NOT** (implementation) reorder, coalesce or drop events or mutate canonical hashes in sink | audit-spec §7 Sink neutrality + profiles (Q0268) | 1.x test planned |
| D-062 | **MUST** (implementation) write one envelope per JSONL line append-only per session | audit-spec §7 Sink neutrality + profiles (Q0269) | 1.x test planned |
| D-063 | **MUST** (implementation) map envelope bands to analytics blobs, doubles and indexes | audit-spec §7 Sink neutrality + profiles (Q0270) | declaration only |
| D-064 | **MUST** (implementation) bind every agent-to-agent invocation to calling agent accountable identity | agent-authority-enforcement Three controls (Q0339) | 1.x test planned |
| D-065 | **MUST** (implementation) enforce authority through the three controls on existing axes | agent-authority-enforcement Mapping to the existing model; agent-authority-enforcement What this is NOT (Q0350,Q0351) | declaration only |
| D-072 | **MUST** (implementation) keep using the identity's declared endpoint ceiling after a reroute | policy-spec §3.5 endpoints (Q0042) | 1.x test planned (was S-R4-17) |

## Verifier class

| ID | Requirement | Source | Plan |
|---|---|---|---|
| D-066 | **MUST** (verifier) accept and verify valid checkpoint seals as prefix evidence | audit-spec §3 Spans and event types (Q0206) | 1.x test planned |
| D-067 | **MUST** (verifier) accept valid session.delete tombstone as lawful expiry instead of deleted chain | audit-spec §5 Verification: gap + tamper detection (Q0236) | 1.x test planned (was S-AUD-06) |
| D-068 | **MUST** (verifier) verify checkpoint prefix before checkpoint | audit-spec §5 Verification: gap + tamper detection (Q0237) | 1.x test planned |
| D-069 | **MUST** (verifier) accept valid checkpoints before terminal seal | audit-spec §5 Verification: gap + tamper detection (Q0238) | 1.x test planned |
| D-070 | **MUST** (verifier) report unsealed_session when terminal seal and valid tombstone absent | audit-spec §5 Verification: gap + tamper detection (Q0240) | 1.x test planned (was S-AUD-06) |
| D-071 | **MUST** (verifier) keep old logs verifiable after defaults change | audit-spec §9 Decisions (Q0282) | 1.x test planned |
